> Virtual threads let you write simple, blocking, imperative Java code while scaling to tens of thousands of concurrent I/O-bound requests.

---

## Why Traditional Platform Threads Bottleneck

In a classic servlet-based Spring Boot application, every incoming HTTP request binds to an OS-backed **platform thread** from Tomcat's pool (typically 200 threads by default). When your handler calls a database, Redis, or an external REST API, that OS thread sits idle waiting for I/O.

- Platform threads consume ~1 MB of stack memory each.
- Context-switching thousands of OS threads degrades CPU cache locality.
- Blocking I/O caps concurrency well before CPU or database limits are reached.

---

## Enabling Virtual Threads in Spring Boot

Turn on virtual threads for Tomcat and `@Async` executors with a single property:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

When enabled, Spring Boot routes incoming requests and async tasks onto lightweight JVM-managed virtual threads mounted on a small ForkJoinPool of carrier threads.

---

## Platform Threads vs. Virtual Threads

| Dimension | Platform Threads | Virtual Threads |
|---|---|---|
| Scheduling | OS Kernel | JVM (`ForkJoinPool` carriers) |
| Stack Memory | ~1 MB fixed reservation | Dynamic, starts at a few KB |
| Blocking I/O Cost | Ties up an OS thread | Unmounts from carrier until ready |
| Best Workload | CPU-bound computation | High-concurrency I/O-bound APIs |

---

## Avoiding Carrier Thread Pinning

When a virtual thread blocks inside a `synchronized` block or JNI call, it can **pin** the underlying carrier thread (mitigated further in JDK 24+ via JEP 491). Prefer `ReentrantLock` around I/O-heavy critical sections:

```java
private final ReentrantLock lock = new ReentrantLock();

public String fetchWithLock() {
    lock.lock();
    try {
        return externalClient.getData();
    } finally {
        lock.unlock();
    }
}
```

---

## Key Takeaways

1. Enable `spring.threads.virtual.enabled=true` for I/O-heavy Spring MVC services.
2. Keep database connection pools (HikariCP) sized to your DB capacity—virtual threads increase request concurrency, not DB core count.
3. Monitor pinning with `-Djdk.tracePinnedThreads=full` (JDK 21–23) or JFR `jdk.VirtualThreadPinned` events.