To create a Spring Boot project using Cucumber for BDD (Behavior-Driven Development) to test microservices like the ones you've described, follow these step-by-step instructions. We'll cover setting up a separate Spring Boot project for BDD code, integrating Cucumber, and writing tests for a simple scenario.

### Step 1: Project Setup

1. **Create a new Spring Boot project** using [Spring Initializr](https://start.spring.io/):
   - Choose Maven Project.
   - Set the language to Java.
   - Choose Spring Boot version (e.g., 2.5.0 as in your setup).
   - Add dependencies: Spring Web, Spring Boot Test.

2. **Add Cucumber dependencies** in the `pom.xml`:
   ```xml
   <dependencies>
     <!-- Existing dependencies -->
     <dependency>
       <groupId>io.cucumber</groupId>
       <artifactId>cucumber-spring</artifactId>
       <version>7.0.0</version>
       <scope>test</scope>
     </dependency>
     <dependency>
       <groupId>io.cucumber</groupId>
       <artifactId>cucumber-java</artifactId>
       <version>7.0.0</version>
       <scope>test</scope>
     </dependency>
   </dependencies>
   ```

### Step 2: Project Structure

Organize the project into the following structure:
```
src/
├── main/
│   └── java/
│       └── com/
│           └── example/
│               └── bdd/
│                   ├── Application.java
├── test/
│   └── java/
│       └── com/
│           └── example/
│               └── bdd/
│                   ├── CucumberConfiguration.java
│                   ├── stepdefs/
│                   │   └── ServiceStepDefinitions.java
│                   ├── features/
│                       └── service.feature
```

### Step 3: Cucumber Configuration

Create a configuration file for Cucumber in your test directory.

```java
package com.example.bdd;

import io.cucumber.spring.CucumberContextConfiguration;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ContextConfiguration;

@CucumberContextConfiguration
@SpringBootTest(classes = Application.class)
public class CucumberConfiguration {
}
```

### Step 4: Writing Feature Files

Define your BDD scenarios in a `.feature` file under `src/test/resources/features/`.

Example `service.feature`:
```gherkin
Feature: Order service interaction
  Scenario: Fetching an order by ID
    Given I have the order service running
    When I request order with ID "123"
    Then the response should include customer "John Doe"
```

### Step 5: Step Definitions

Implement the steps in Java in your `stepdefs` directory.

```java
package com.example.bdd.stepdefs;

import io.cucumber.java.en.Given;
import io.cucumber.java.en.Then;
import io.cucumber.java.en.When;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.http.ResponseEntity;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class ServiceStepDefinitions {

    @Autowired
    private TestRestTemplate restTemplate;

    private ResponseEntity<String> response;

    @Given("I have the order service running")
    public void i_have_the_order_service_running() {
        // Assuming the service is up and running
    }

    @When("I request order with ID {string}")
    public void i_request_order_with_id(String id) {
        response = restTemplate.getForEntity("/orders/" + id, String.class);
    }

    @Then("the response should include customer {string}")
    public void the_response_should_include_customer(String customerName) {
        assertEquals(true, response.getBody().contains(customerName));
    }
}
```

### Step 6: Running Cucumber Tests

Run your tests either from your IDE or using Maven:
```sh
mvn test
```

This setup provides a foundation for BDD testing in Spring Boot with Cucumber, allowing you to expand and adapt the tests and features to cover more complex scenarios in your microservices architecture.