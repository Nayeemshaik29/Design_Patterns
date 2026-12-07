<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Design Patterns: a class diagram draws itself, a MatchingStrategy interface with two implementations.">
  </picture>
</p>

Runnable Java examples for design patterns, concurrency, API and database design, plus a low-level design problem in progress. Each example is a single file with the definition, the problem it solves and a demo in `main`.

![Java](https://img.shields.io/badge/Java-21-232323?logo=openjdk&logoColor=6EE7B7)
![Examples](https://img.shields.io/badge/examples-74_files-232323?labelColor=232323&color=6EE7B7)
![Status](https://img.shields.io/badge/status-growing-FCD34D?labelColor=232323)

## What is covered

| Folder | Files | Topics |
|---|---|---|
| `creational` | 5 | Abstract Factory, Builder, Factory, Prototype, Singleton |
| `structural` | 7 | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| `behavioral` | 10 | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |
| `MultiThreadingAndConcurrency` | 14 | Thread, Runnable, Callable, Future, thread pools, scheduled executors, synchronization, race conditions, deadlock, locks (`ReentrantLock`, `ReadWriteLock`), `Semaphore`, `AtomicInteger`, producer-consumer |
| `ExceptionsAndErrorHandling` | 7 | Checked vs unchecked, custom exceptions, fail-fast vs fail-safe, retry strategies, circuit breaker, graceful degradation, robust vs brittle systems |
| `BackendAPIDesign` | 11 | REST principles, pagination, sorting, filtering, idempotency keys, rate limiting, API security, DTO contracts, error handling, monitoring, API lifecycle |
| `DatabaseDesignAndIntegration` | 5 | ER modelling, ER-to-class mapping, DAO, Repository, database design from requirements |
| `DependencyInjection` | 3 | With and without DI, the types of DI |
| `InterviewProblems/ParkingLot` | 12 | Domain classes and repositories for a parking lot (in progress) |

Twenty-two of the 23 Gang of Four patterns are here. Interpreter is not.

## Example: Strategy

`behavioral/StrategyPatternDemo.java` matches a rider to a driver. The matching rule is swapped at runtime without touching the service.

```mermaid
classDiagram
    class MatchingStrategy {
        <<interface>>
    }
    class NearestDriverStrategy
    class AirportQueueStrategy
    class SurgePriorityStrategy
    class RideMatchingService
    MatchingStrategy <|.. NearestDriverStrategy
    MatchingStrategy <|.. AirportQueueStrategy
    MatchingStrategy <|.. SurgePriorityStrategy
    RideMatchingService --> MatchingStrategy : uses
```

## Run an example

You need JDK 21 or newer (the examples are plain Java with no dependencies).

```bash
git clone https://github.com/Nayeemshaik29/Design_Patterns.git
cd Design_Patterns
javac -d out src/creational/*.java
java -cp out creational.SingletonDemo
```

Compile one folder at a time, because the files in a folder share a package. Replace `creational` and the class name to run another example, for example `javac -d out src/behavioral/*.java && java -cp out behavioral.StrategyPatternDemo`.

## Known issues

These files do not compile on their own yet:

- `ExceptionsAndErrorHandling/CircuitBreakerExample.java` and `RobustVsBrittleSystem.java`
- `DependencyInjection/OrderServiceWithDependencyInjection.java` and `OrderServiceWithoutDI.java` (public types that share a file with a differently named class)
- Everything under `InterviewProblems/ParkingLot`, which is unfinished (for example, `Receipt` and `Payment` each define their own `PaymentStatus`)

The other folders compile cleanly.

## Project structure

```
src/
├── creational/  structural/  behavioral/
├── MultiThreadingAndConcurrency/  ExceptionsAndErrorHandling/
├── BackendAPIDesign/  DatabaseDesignAndIntegration/  DependencyInjection/
└── InterviewProblems/ParkingLot/{domain,repository}
out/                compiled classes committed by an IDE build
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
