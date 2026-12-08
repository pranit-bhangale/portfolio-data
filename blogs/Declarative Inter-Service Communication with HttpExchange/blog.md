## Introduction

Calling another service usually ends up as a client class full of the same steps: build the URL, set headers, send the request, map the response, convert status codes into exceptions. Each client does it slightly differently, and the actual API contract is hard to see inside the method bodies.

Spring's HTTP Interface support lets you describe the remote API as a Java interface instead. You annotate it, and Spring generates the implementation at runtime, much like a Spring Data repository.

This post covers the full setup on **Spring Boot 4 (Spring Framework 7) and Java 25**: the interface, registration, error handling, retry (both Spring's built-in support and Resilience4j) and the circuit breaker.

---

## Why Use This Approach

- **The contract is easy to read.** The interface looks like a controller, so reviewing an integration means reading one small file.
- **Less code to maintain.** No URL building, header handling or response mapping per call.
- **Easy to test.** Your services depend on a plain interface, so unit tests just mock it.
- **The transport is replaceable.** The same interface can run on `RestClient` (blocking) or `WebClient` (reactive).

The trade-off is that the HTTP details are hidden, so timeouts and error handling need to be configured deliberately. That is the rest of this post.

---

## Step 1: Define the Interface

```java
@HttpExchange(url = "/api/users", accept = "application/json")
public interface UserApi {

    @GetExchange("/{id}")
    UserDto getUser(@PathVariable long id);

    @GetExchange
    List<UserDto> search(@RequestParam String name);

    @PostExchange
    UserDto create(@RequestBody CreateUserRequest request);

    @DeleteExchange("/{id}")
    ResponseEntity<Void> delete(@PathVariable long id);
}

public record UserDto(long id, String name, String email) {}
public record CreateUserRequest(String name, String email) {}
```

The annotations follow Spring MVC conventions: `@GetExchange`, `@PostExchange`, `@PutExchange`, `@PatchExchange` and `@DeleteExchange` for the verb, and `@PathVariable`, `@RequestParam`, `@RequestHeader` and `@RequestBody` for parameters. Return a plain type to get the body, or `ResponseEntity<T>` when you also need the status or headers. Records work well for the DTOs.

---

## Step 2: Register the Client

Set the Java version and add the RestClient starter:

```xml
<properties>
    <java.version>25</java.version>
</properties>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>
```

Boot 4 registers HTTP interfaces with `@ImportHttpServices`. Clients are organised in groups, usually one per remote service:

```java
@Configuration
@ImportHttpServices(group = "user", types = UserApi.class)
class HttpClientsConfig {
}
```

The base URL and timeouts go in `application.yml`:

```yaml
spring:
  threads:
    virtual:
      enabled: true
  http:
    serviceclient:
      user:
        base-url: https://users.internal.example.com
        connect-timeout: 2s
        read-timeout: 3s
```

`UserApi` can now be injected like any other bean.

Two notes on this config. First, do not skip the timeouts: retry and circuit breaker only react to calls that fail, and a call with no read timeout can hang forever. Second, `RestClient` is blocking, so on Java 25 it pairs well with virtual threads. A request waiting on I/O, or a retry waiting between attempts, no longer ties up a platform thread.

If you are still on Spring Boot 3.x, build the client manually instead: create a `RestClient`, wrap it in `RestClientAdapter.create(restClient)`, and call `HttpServiceProxyFactory.builderFor(adapter).build().createClient(UserApi.class)`. The interface stays the same.

---

## Step 3: Error Handling

`RestClient` throws `HttpClientErrorException` for 4xx responses, `HttpServerErrorException` for 5xx, and `ResourceAccessException` for I/O problems such as timeouts. If these escape into your service layer, everything above it becomes tied to the HTTP client.

A cleaner option is to translate them into your own exceptions at the client boundary, using status handlers on the client group:

```java
@Bean
RestClientHttpServiceGroupConfigurer userClientConfigurer() {
    return groups -> groups.filterByName("user").forEachClient((group, builder) ->
        builder
            .defaultStatusHandler(
                status -> status == HttpStatus.NOT_FOUND,
                (request, response) -> {
                    throw new UserNotFoundException(request.getURI().getPath());
                })
            .defaultStatusHandler(
                HttpStatusCode::is4xxClientError,
                (request, response) -> {
                    throw new RemoteClientException(response.getStatusCode().value());
                })
            .defaultStatusHandler(
                HttpStatusCode::is5xxServerError,
                (request, response) -> {
                    throw new RemoteServiceUnavailableException(response.getStatusCode().value());
                }));
}
```

Handlers run in order, so the specific 404 handler must come before the general 4xx one. You end up with three distinct failure types:

- `UserNotFoundException`: a normal business outcome. Never retry it.
- `RemoteClientException`: the request itself is wrong, so a retry gives the same result.
- `RemoteServiceUnavailableException`: transient, worth retrying.

Translate once more at your own API boundary so callers get a proper response instead of a 500:

```java
@RestControllerAdvice
class RemoteErrorAdvice {

    @ExceptionHandler(UserNotFoundException.class)
    ProblemDetail notFound(UserNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler({RemoteServiceUnavailableException.class, CallNotPermittedException.class})
    ProblemDetail unavailable(RuntimeException ex) {
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.SERVICE_UNAVAILABLE, "Upstream service temporarily unavailable");
    }
}
```

`CallNotPermittedException` is thrown by Resilience4j when the circuit is open, covered below.

---

## Step 4: Retry

Retry covers short, temporary failures such as a network glitch or one bad instance. In this stack you have two options.

### Spring Framework 7 built-in retry

Spring 7 includes retry in the core framework, so no extra dependency is needed. Enable it once:

```java
@Configuration
@EnableResilientMethods
class ResilienceConfig {
}
```

Then annotate the method:

```java
@Retryable(
    includes = {RemoteServiceUnavailableException.class, ResourceAccessException.class},
    excludes = CallNotPermittedException.class,
    maxRetries = 3,
    delay = 300,
    multiplier = 2,
    jitter = 100,
    maxDelay = 2000)
public UserDto getUser(long id) {
    return userApi.getUser(id);
}
```

| Attribute | Meaning |
|---|---|
| `includes` / `excludes` | Exception types to retry, and types that must never be retried |
| `predicate` | Custom `MethodRetryPredicate` for finer decisions |
| `maxRetries` | Retries after the first call (3 means up to 4 calls in total) |
| `delay` | Initial wait in milliseconds |
| `multiplier` | Exponential backoff factor applied to each wait |
| `jitter` | Random extra delay in milliseconds, to avoid synchronized retries |
| `maxDelay` | Upper limit on the wait |

Spring 7 also adds `@ConcurrencyLimit`, which caps how many threads can run a method at once. It is useful as a simple bulkhead around a slow dependency.

For programmatic control, use `RetryTemplate`:

```java
RetryPolicy policy = RetryPolicy.builder()
        .includes(RemoteServiceUnavailableException.class, ResourceAccessException.class)
        .maxRetries(3)
        .delay(Duration.ofMillis(300))
        .multiplier(2)
        .maxDelay(Duration.ofSeconds(2))
        .jitter(Duration.ofMillis(100))
        .build();

RetryTemplate retryTemplate = new RetryTemplate(policy);
UserDto user = retryTemplate.execute(() -> userApi.getUser(id));
```

When all attempts are used up, `RetryTemplate` throws a `RetryException` that carries the last failure. Spring 7 is new, so check the reference documentation for the exact attribute and builder names in your patch version.

### Resilience4j Retry

If you already use Resilience4j, its retry module offers the same idea with more options (`retryOnResult`, `failAfterMaxAttempts`, interval functions):

```yaml
resilience4j:
  retry:
    instances:
      userService:
        max-attempts: 3
        wait-duration: 300ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - com.example.client.RemoteServiceUnavailableException
          - org.springframework.web.client.ResourceAccessException
        ignore-exceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
```

Used with `@Retry(name = "userService")`. Note that `max-attempts` here includes the first call, unlike Spring's `maxRetries`.

---

## Step 5: Circuit Breaker

Spring does not provide a circuit breaker, so this part uses Resilience4j. When a dependency keeps failing, the breaker opens and rejects calls immediately for a while instead of sending more load to a struggling service. After a wait it lets a few trial calls through (half-open) and closes again if they succeed.

Add the core module:

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-circuitbreaker</artifactId>
</dependency>
```

Configure it in Java. This avoids depending on a Spring Boot starter that may lag behind Boot 4:

```java
@Configuration
class CircuitBreakerConfiguration {

    @Bean
    CircuitBreaker userServiceBreaker() {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
                .slidingWindowType(SlidingWindowType.COUNT_BASED)
                .slidingWindowSize(20)
                .minimumNumberOfCalls(10)
                .failureRateThreshold(50)
                .slowCallDurationThreshold(Duration.ofSeconds(2))
                .slowCallRateThreshold(80)
                .waitDurationInOpenState(Duration.ofSeconds(20))
                .permittedNumberOfCallsInHalfOpenState(3)
                .automaticTransitionFromOpenToHalfOpenEnabled(true)
                .recordExceptions(RemoteServiceUnavailableException.class,
                                  ResourceAccessException.class)
                .ignoreExceptions(UserNotFoundException.class,
                                  RemoteClientException.class)
                .build();

        return CircuitBreaker.of("userService", config);
    }
}
```

| Setting | Meaning |
|---|---|
| `slidingWindowType` / `slidingWindowSize` | Count-based or time-based window used to measure failures |
| `minimumNumberOfCalls` | Calls required before the failure rate is evaluated |
| `failureRateThreshold` | Failure percentage that opens the circuit |
| `slowCallDurationThreshold` / `slowCallRateThreshold` | Treat slow calls as failures and open on a high slow-call rate |
| `waitDurationInOpenState` | How long the circuit stays open |
| `permittedNumberOfCallsInHalfOpenState` | Trial calls allowed in half-open state |
| `automaticTransitionFromOpenToHalfOpenEnabled` | Move to half-open on a timer, without waiting for the next call |
| `recordExceptions` / `ignoreExceptions` | Which errors count as failures, and which are neutral |

A 404 or 400 is listed in `ignoreExceptions` because the remote service is healthy in those cases and should not push the circuit toward open.

---

## Step 6: Put It Together

Wrap the client in a service. Spring's `@Retryable` sits on the outside and the circuit breaker on the inside, so every attempt is recorded by the breaker. A failing service opens the circuit quickly, and once it is open, retries fail immediately instead of adding load:

```java
@Service
public class UserService {

    private final UserApi userApi;
    private final CircuitBreaker breaker;

    public UserService(UserApi userApi, CircuitBreaker userServiceBreaker) {
        this.userApi = userApi;
        this.breaker = userServiceBreaker;
    }

    @Retryable(
        includes = {RemoteServiceUnavailableException.class, ResourceAccessException.class},
        excludes = CallNotPermittedException.class,
        maxRetries = 3, delay = 300, multiplier = 2, jitter = 100)
    public UserDto getUser(long id) {
        return breaker.executeSupplier(() -> userApi.getUser(id));
    }
}
```

`executeSupplier` is one of several decorators. `decorateSupplier`, `decorateCallable` and `decorateRunnable` return a wrapped function you can reuse, and `executeCheckedSupplier` allows checked exceptions.

To handle an open circuit with a fallback, catch `CallNotPermittedException` where degraded data is acceptable:

```java
public UserDto getUserOrDefault(long id) {
    try {
        return getUser(id);
    } catch (CallNotPermittedException ex) {
        return new UserDto(id, "unknown", null);
    }
}
```

If you use the Resilience4j Spring Boot starter, the annotation form is the shorter alternative: `@Retry(name = "userService")` and `@CircuitBreaker(name = "userService", fallbackMethod = "fallback")`, configured under `resilience4j.*` in YAML. Check the Resilience4j release notes for the artifact that supports Boot 4 before choosing that route. In that setup Retry wraps CircuitBreaker by default.

Two rules of thumb:

- Only use a fallback when degraded data is safe. For writes like `create`, fail visibly instead.
- Only retry idempotent operations. Retrying a `POST` can create duplicates unless the remote API supports idempotency keys.

---

## Testing

Unit tests for `UserService` can mock `UserApi` directly, since it is just an interface. For integration tests, point the `user` group's `base-url` at WireMock or `MockWebServer`, then simulate 503 responses and slow replies. Check that the number of attempts matches your retry settings and that the circuit opens once the failure rate passes the threshold. `CircuitBreaker.getState()` and `getMetrics()` make these assertions straightforward.

---

## Key Takeaways

1. An `@HttpExchange` interface is both the contract and the client, and Spring generates the implementation.
2. In Spring Boot 4, register clients with `@ImportHttpServices` and configure base URL and timeouts under `spring.http.serviceclient.<group>`.
3. Convert HTTP status codes into your own exceptions with `defaultStatusHandler`, so retry and breaker rules stay precise.
4. Spring Framework 7 covers retry natively (`@Retryable`, `RetryTemplate`, `@ConcurrencyLimit`). The circuit breaker comes from Resilience4j.
5. Retry and record only transient failures. Keep 404 and other 4xx errors out of both.
6. Enable virtual threads on Java 25 so blocking calls and retry waits stay cheap.