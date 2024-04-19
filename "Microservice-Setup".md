# Technical Write-up on Creating Spring Boot Microservices with Spring Cloud

This document outlines the detailed steps for setting up a network of microservices using Spring Boot and Spring Cloud. The architecture includes multiple distinct services within three microservice groups: Microservice A (Services A1 and A2), Microservice B (Service B1), and Microservice C (Services C1 and C2). We will also configure a discovery service using Eureka Server to facilitate communication between these services.

## Table of Contents
1. [Setting Up Discovery Service (Eureka Server)](#1-setting-up-discovery-service-eureka-server)
2. [Creating Microservices A, B, and C](#2-creating-microservices-a-b-and-c)
3. [Deploying and Running Services](#3-deploying-and-running-services)

### 1. Setting Up Discovery Service (Eureka Server)
**Objective:** Establish a central Eureka server that allows service registration and discovery.

#### Step 1: Create a Spring Boot project for Eureka Server
- **Tool:** Use Spring Initializr: [https://start.spring.io/](https://start.spring.io/)
- **Dependencies:** Select `Eureka Server`.

#### Step 2: Configure Application Properties
- **File Location:** `src/main/resources/application.properties`.
```properties
server.port=8761
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```
**Tip:** Disabling `register-with-eureka` and `fetch-registry` makes this instance a standalone Eureka server not looking for other registries.

#### Step 3: Main Application Class
- **File Location:** `src/main/java/com/example/discovery/DiscoveryApplication.java`.
```java
package com.example.discovery;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class DiscoveryApplication {
    public static void main(String[] args) {
        SpringApplication.run(DiscoveryApplication.class, args);
    }
}
```
**Note:** `@EnableEurekaServer` activates the Eureka Discovery Server functionality.

### 2. Creating Microservices A, B, and C
**Objective:** Setup individual microservices and register them with the Eureka server for service discovery.

#### Common Steps for Each Microservice
- **Dependencies:** Include `Spring Web`, `Eureka Discovery Client`, and `Spring Boot Actuator`.
- **Application Properties Example** (Service A1):
```properties
server.port=8081
spring.application.name=service-a1
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
```
**Tip:** Modify `server.port` and `spring.application.name` appropriately for each microservice.

- **Main Class Example** (Service A1):
```java
package com.example.servicea1;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;

@SpringBootApplication
@EnableEurekaClient
public class ServiceA1Application {
    public static void main(String[] args) {
        SpringApplication.run(ServiceA1Application.class, args);
    }
}
```
**Note:** `@EnableEurekaClient` ensures this service can communicate with the Eureka server.

- **Rest Controller for Inter-Service Communication** (from Service A1 to Service B1):
```java
package com.example.servicea1;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.client.discovery.DiscoveryClient;
import org.springframework.cloud.client.ServiceInstance;

import java.util.List;

@RestController
public class ServiceA1Controller {

    @Autowired
    private DiscoveryClient discoveryClient;

    private final RestTemplate restTemplate = new RestTemplate();

    @GetMapping("/call-b1")
    public String callServiceB1() {
        List<ServiceInstance> instances = discoveryClient.getInstances("service-b1");
        if (instances.size() > 0) { // Assuming at least one instance is up
            String url = instances.get(0).getUri().toString() + "/endpoint-in-b1";
            return restTemplate.getForObject(url, String.class);
        }
        return "Service B1 not available";
    }
}
```
**Tip:** This controller uses `RestTemplate` and `DiscoveryClient` to dynamically find and call Service B1.

#### Repeat for Other Services
Adjust port numbers and application names as needed, and define REST endpoints based on each service's functionality.

### 3. Deploying and Running Services
**Objective:** Launch all microservices, ensuring they register with Eureka and can communicate with each other.

1. **Start the Eureka Discovery Server.**
2. **Launch each microservice** ensuring it's registered with Eureka.
3. **Use the exposed endpoints** to facilitate interaction between services.

This setup supports dynamic communication through

 service discovery, ideal for scalable cloud environments.