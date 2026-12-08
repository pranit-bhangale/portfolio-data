# Modular Monolith Architecture with Spring Modulith

Most teams don't need microservices on day one; they need a monolith that doesn't turn into a ball of mud. For years the choice looked binary: a single deployable that slowly rots, or a fleet of services with all the operational pain of a distributed system. A **modular monolith** sits between the two. You keep one deployable unit, one database and simple local calls, but you structure the code as a set of strongly isolated modules with explicit boundaries.

In this post we'll look at what a modular monolith is and what a "boundary" really means. Then we'll see how **Spring Modulith** helps Java teams define, enforce, test and document those boundaries, including how modules talk to each other through APIs and events.

## What is a Modular Monolith?

A modular monolith is a single deployable application whose code is divided into independent modules, each owning one business capability. Think `order`, `inventory`, `payment` or `notification` rather than technical layers like `controller`, `service` and `repository`.

The difference from a classic layered monolith is not the deployment, it's the discipline. In a layered monolith, any class can call any other class, so dependencies grow in every direction. In a modular monolith, each module hides its internals and exposes only a small, deliberate surface.

### What is a module boundary?

A boundary is the line that decides what other modules are allowed to see and depend on. A healthy boundary has four properties:

- **Encapsulation:** entities, repositories and internal services are hidden. Only a public API (a service interface, DTOs, events) is visible.
- **Explicit dependencies:** a module declares which other modules it may depend on, so the dependency graph is intentional and acyclic.
- **Data ownership:** each module owns its tables and never reads another module's tables directly. Even with one database, treat schemas as private.
- **Loose coupling:** modules prefer events over direct calls where the interaction is a reaction rather than a query.

### Why it matters

- **Simpler operations:** one build, one deployment, no network hops, no distributed transactions.
- **Easier refactoring:** boundaries are checked at build time, and a change inside a module doesn't ripple outward.
- **A clear path to microservices:** a well-isolated module can be extracted into its own service later, because its dependencies are already explicit.

The catch is that in plain Java nothing stops a developer from importing a class they shouldn't. Boundaries stay a convention until a tool enforces them. That is exactly the gap Spring Modulith fills.

## Spring Modulith: Modules from Package Structure

Spring Modulith is a Spring project that turns your package structure into a verifiable module structure. Its core idea is convention over configuration: every **direct sub-package of your main application package is an application module**.

Add the starter and the BOM to your Maven build:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.modulith</groupId>
      <artifactId>spring-modulith-bom</artifactId>
      <version>${spring-modulith.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.modulith</groupId>
    <artifactId>spring-modulith-starter-core</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.modulith</groupId>
    <artifactId>spring-modulith-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

Now organize an e-commerce application by business capability:

```text
com.shop
├── ShopApplication.java          (main class)
├── order
│   ├── OrderService.java         (public API of the module)
│   ├── OrderPlaced.java          (public event)
│   └── internal
│       ├── OrderRepository.java  (hidden)
│       └── OrderEntity.java      (hidden)
├── inventory
│   ├── InventoryService.java
│   └── internal
│       └── StockRepository.java
└── notification
    └── internal
        └── EmailSender.java
```

Spring Modulith detects `order`, `inventory` and `notification` as modules without any configuration. The rule it applies is simple:

- Types in the **module's base package** (for example `com.shop.order`) form its public API.
- Types in **sub-packages** (for example `com.shop.order.internal`) are internal and must not be accessed from other modules.

That single rule gives you encapsulation by default, which the next section builds on.

## Enforcing Boundaries

Spring Modulith checks your boundaries at test time, so a violation fails the build instead of slipping into production. Three tools work together.

### 1. Verify the module structure

One test is enough to validate the whole architecture:

```java
class ModularityTests {

    ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test
    void verifiesModularStructure() {
        modules.verify();
    }
}
```

`verify()` fails if a module accesses another module's internal types or if modules form a dependency cycle. If `inventory` imports `com.shop.order.internal.OrderRepository`, the build breaks with a clear message naming the offending class.

### 2. Expose sub-packages with named interfaces

Sometimes a module's API is richer than one package. Mark a sub-package as a **named interface** so other modules can depend on it deliberately:

```java
// com/shop/order/spi/package-info.java
@org.springframework.modulith.NamedInterface("spi")
package com.shop.order.spi;
```

### 3. Declare allowed dependencies

By default a module may depend on any other module's public API. To tighten that, declare an explicit allow-list in the module's `package-info.java`:

```java
// com/shop/order/package-info.java
@org.springframework.modulith.ApplicationModule(
    displayName = "Order Management",
    allowedDependencies = { "inventory", "payment::spi" }
)
package com.shop.order;
```

Now `order` may use `inventory`'s API and the `spi` named interface of `payment`, and nothing else. Any other dependency, for example on `notification`, is reported by `verify()`. The `::` syntax targets a named interface.

The result is a dependency graph that is written down, reviewed in pull requests and checked automatically.

## Module Communication: API Calls and Events

Modules can communicate in two ways: a synchronous call through a public API when you need an answer, and an asynchronous event when you only need to announce that something happened. Choosing the right one is what keeps modules loosely coupled.

### Synchronous: calling a module's public API

Use a direct call for queries, or when the caller needs the result right now. The provider exposes an interface in its base package and keeps the implementation internal:

```java
// com.shop.inventory (public API)
public interface InventoryService {
    boolean isInStock(String sku, int quantity);
}

// com.shop.inventory.internal (hidden)
@Service
class DefaultInventoryService implements InventoryService {
    private final StockRepository stock;

    DefaultInventoryService(StockRepository stock) { this.stock = stock; }

    @Override
    public boolean isInStock(String sku, int quantity) {
        return stock.availableFor(sku) >= quantity;
    }
}
```

The `order` module injects the interface and never sees the implementation or repository:

```java
@Service
public class OrderService {
    private final InventoryService inventory;

    public OrderService(InventoryService inventory) { this.inventory = inventory; }

    @Transactional
    public void place(Order order) {
        if (!inventory.isInStock(order.sku(), order.quantity())) {
            throw new IllegalStateException("Out of stock");
        }
        // ... persist the order
    }
}
```

Because the implementation class is package-private inside `internal`, the compiler and `verify()` both stop other modules from reaching it.

### Asynchronous: publishing domain events

Use events when other modules merely *react* to something. The publisher doesn't know who is listening, which removes the dependency from `order` to `notification` entirely:

```java
// com.shop.order (public event)
public record OrderPlaced(UUID orderId, String customerEmail) {}

@Service
public class OrderService {
    private final ApplicationEventPublisher events;

    public OrderService(ApplicationEventPublisher events) { this.events = events; }

    @Transactional
    public void place(Order order) {
        // ... persist the order
        events.publishEvent(new OrderPlaced(order.id(), order.customerEmail()));
    }
}
```

The `notification` module listens with Spring Modulith's `@ApplicationModuleListener`:

```java
// com.shop.notification.internal
@Component
class OrderEventHandler {

    @ApplicationModuleListener
    void on(OrderPlaced event) {
        // send confirmation email
    }
}
```

`@ApplicationModuleListener` is a shortcut for three annotations: `@Async`, `@Transactional(propagation = REQUIRES_NEW)` and `@TransactionalEventListener`. The listener runs after the publisher's transaction commits, in its own transaction, so a slow email never blocks or rolls back the order.

### Which one to use?

| Situation | Choose | Why |
| --- | --- | --- |
| Need a value back now (stock check, price lookup) | Public API call | Simple, type-safe, transactional |
| Announce a fact (order placed, payment captured) | Domain event | Publisher stays unaware of consumers |
| Several modules react to one change | Domain event | Add listeners without touching the publisher |
| Strict consistency across modules required | Public API call | Same transaction, but accept the coupling |

## Reliable Events, Isolated Tests and Living Docs

Beyond boundary checks, Spring Modulith adds three features that make a modular monolith practical day to day.

### Event publication registry

In-memory events are lost if the application crashes before a listener finishes. Spring Modulith's **event publication registry** solves this: when you add a persistence starter such as `spring-modulith-starter-jpa`, every event is stored in an `event_publication` table within the publisher's transaction. A publication is marked complete only after its listener succeeds, and incomplete ones can be resubmitted on restart. This gives you at-least-once delivery between modules, so listeners should be idempotent.

If you later extract a module into a service, the `@Externalized` annotation can route the same event to a broker such as Kafka or RabbitMQ without changing the publishing code.

### Testing one module at a time

`@ApplicationModuleTest` boots only the module under test instead of the whole application, which keeps tests fast and honest about dependencies:

```java
@ApplicationModuleTest
class OrderModuleTests {

    @Test
    void publishesEventWhenOrderIsPlaced(Scenario scenario) {
        scenario.stimulate(() -> orderService.place(sampleOrder()))
                .andWaitForEventOfType(OrderPlaced.class)
                .toArrive();
    }
}
```

The `Scenario` API lets you trigger an action and assert on the events it produces. By default, beans from other modules are not loaded; you can mock them with `@MockitoBean` or widen the scope with the bootstrap mode (`DIRECT_DEPENDENCIES` or `ALL_DEPENDENCIES`).

### Documentation generated from code

Architecture diagrams go stale; generated ones don't. The `Documenter` produces C4 and UML component diagrams plus per-module canvases straight from your code:

```java
@Test
void writeDocumentation() {
    new Documenter(ApplicationModules.of(ShopApplication.class))
        .writeModulesAsPlantUml()
        .writeIndividualModulesAsPlantUml();
}
```

The output lands under `target/spring-modulith-docs` and always reflects the real dependencies.

## Best Practices and Pitfalls

A few habits keep a modular monolith healthy as it grows:

- **Slice by business capability, not by layer.** `order` and `payment` are modules; `controllers` and `repositories` are not.
- **Keep the public API small.** Expose interfaces, DTOs and events; never entities or repositories.
- **Own your data.** Don't join across module tables. Ask the owning module through its API, or keep a read model fed by events.
- **Prefer events for reactions, calls for queries.** Too many synchronous calls recreate the tight coupling you were escaping.
- **Make `verify()` part of CI.** A boundary that isn't checked on every build will erode.
- **Make listeners idempotent.** The registry guarantees at-least-once delivery, so duplicates are possible.
- **Don't over-split.** Start with a handful of coarse modules and split only when a real boundary emerges.

## Conclusion

A modular monolith gives you most of the structural benefits of microservices without their operational cost, but only if the boundaries are real. Spring Modulith makes them real: modules are detected from packages, internals are hidden by default, dependencies are declared and verified, and modules interact through public APIs or reliable events. Tests run per module and documentation is generated from the code.

If you're starting a new Spring Boot system, or untangling an existing one, begin with one `ApplicationModules.verify()` test and let it tell you where the boundaries are already leaking. From there you can tighten them step by step, and keep the option to extract a module into its own service when, and only if, you need to.
