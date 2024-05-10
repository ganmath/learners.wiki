The Spring Framework offers a few different ways to handle asynchronous communication with REST APIs. The `@Async` annotation, `CompletableFuture`, and Spring WebFlux are some of the ways you can implement asynchronous REST communication.

### 1. **Using `@Async` Annotation**
The `@Async` annotation is used to run methods asynchronously in a separate thread pool. It returns a `Future`, `CompletableFuture`, or `ListenableFuture`.

#### Example
1. **Enable Asynchronous Support**:
   ```java
   import org.springframework.boot.SpringApplication;
   import org.springframework.boot.autoconfigure.SpringBootApplication;
   import org.springframework.scheduling.annotation.EnableAsync;

   @SpringBootApplication
   @EnableAsync
   public class AsyncApplication {
       public static void main(String[] args) {
           SpringApplication.run(AsyncApplication.class, args);
       }
   }
   ```

2. **Create an Asynchronous Service**:
   ```java
   import org.springframework.scheduling.annotation.Async;
   import org.springframework.stereotype.Service;

   import java.util.concurrent.CompletableFuture;

   @Service
   public class AsyncService {
       @Async
       public CompletableFuture<String> fetchDataAsync() {
           try {
               Thread.sleep(2000); // Simulate a delay
           } catch (InterruptedException e) {
               e.printStackTrace();
           }
           return CompletableFuture.completedFuture("Data from Async Service");
       }
   }
   ```

3. **Asynchronous REST Controller**:
   ```java
   import org.springframework.beans.factory.annotation.Autowired;
   import org.springframework.web.bind.annotation.GetMapping;
   import org.springframework.web.bind.annotation.RestController;

   import java.util.concurrent.CompletableFuture;

   @RestController
   public class AsyncController {
       @Autowired
       private AsyncService asyncService;

       @GetMapping("/async-data")
       public CompletableFuture<String> getAsyncData() {
           return asyncService.fetchDataAsync();
       }
   }
   ```

### 2. **Using `CompletableFuture` Without `@Async`**
The `CompletableFuture` class in the `java.util.concurrent` package provides an easy way to handle asynchronous computation.

#### Example
```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.concurrent.CompletableFuture;

@RestController
public class CompletableFutureController {
    @GetMapping("/completable-future-data")
    public CompletableFuture<String> getCompletableFutureData() {
        return CompletableFuture.supplyAsync(() -> {
            try {
                Thread.sleep(2000); // Simulate a delay
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            return "Data from CompletableFuture";
        });
    }
}
```

### 3. **Using Spring WebFlux (Reactive Programming)**
Spring WebFlux supports fully asynchronous and non-blocking processing, ideal for reactive programming and high-throughput applications.

#### Example
1. **Reactive REST Controller with Mono**:
   ```java
   import org.springframework.web.bind.annotation.GetMapping;
   import org.springframework.web.bind.annotation.RestController;
   import reactor.core.publisher.Mono;

   @RestController
   public class WebFluxController {
       @GetMapping("/mono-data")
       public Mono<String> getMonoData() {
           return Mono.just("Data from Mono")
                   .delayElement(Duration.ofSeconds(2)); // Simulate a delay
       }
   }
   ```

2. **Reactive REST Controller with Flux**:
   ```java
   import org.springframework.web.bind.annotation.GetMapping;
   import org.springframework.web.bind.annotation.RestController;
   import reactor.core.publisher.Flux;

   import java.time.Duration;

   @RestController
   public class WebFluxController {
       @GetMapping("/flux-data")
       public Flux<String> getFluxData() {
           return Flux.just("Data 1", "Data 2", "Data 3")
                   .delayElements(Duration.ofSeconds(1)); // Simulate delays
       }
   }
   ```

### Summary
- **`@Async` Annotation**: Simple way to handle asynchronous methods via thread pools.
- **`CompletableFuture`**: Direct use for asynchronous processing.
- **Spring WebFlux**: Asynchronous and non-blocking programming model for REST APIs.

### Choosing an Approach
- **`@Async` and `CompletableFuture`** are useful for traditional Spring MVC applications.
- **Spring WebFlux** is ideal for fully reactive applications, offering higher throughput and scalability.

