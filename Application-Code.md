Setting up and running a "Hello World" application using Spring Boot as the backend and Angular as the frontend

# Back end and Frontend code for TDD

This guide provides step-by-step instructions to set up a simple "Hello World" application using Spring Boot as the backend and Angular as the frontend.

## Table of Contents

1. [Setting Up the Spring Boot Backend](#1-setting-up-the-spring-boot-backend)
2. [Setting Up the Angular Frontend](#2-setting-up-the-angular-frontend)
3. [Allowing Cross-Origin Requests](#3-allowing-cross-origin-requests)
4. [Running the Full Application](#4-running-the-full-application)

## 1. Setting Up the Spring Boot Backend

### 1.1. Create a Spring Boot Project

- Use [Spring Initializr](https://start.spring.io/) to generate your project:
  - Select Maven as the build tool.
  - Choose Java as the language.
  - Add the `Spring Web` dependency.
- Download the generated ZIP file and extract it.

### 1.2. Build a REST Controller

- Navigate to `src/main/java/[your-package-name]` in your project.
- Create a new Java class `HelloController`.
- Add the following code to create a simple endpoint that returns "Hello World":

  ```java
  package com.example.demo;

  import org.springframework.web.bind.annotation.GetMapping;
  import org.springframework.web.bind.annotation.RestController;

  @RestController
  public class HelloController {

      @GetMapping("/hello")
      public String sayHello() {
          return "Hello World";
      }
  }
  ```

### 1.3. Run Your Spring Boot Application

- Run the application via your IDE or use the following command:
  ```bash
  ./mvnw spring-boot:run
  ```
- Test the endpoint by navigating to `http://localhost:8080/hello` in your browser.

## 2. Setting Up the Angular Frontend

### 2.1. Install Angular CLI

- Install Angular CLI using npm:
  ```bash
  npm install -g @angular/cli
  ```

### 2.2. Create an Angular Project

- Generate a new project:
  ```bash
  ng new hello-world
  ```
- Navigate into your project directory:
  ```bash
  cd hello-world
  ```


### 2.3. **Verify the Project Structure**
Check the structure of your Angular project. The typical folder layout should look something like this:

```
hello-world/
|-- e2e/
|-- node_modules/
|-- src/
    |-- app/
        |-- app.component.css
        |-- app.component.html
        |-- app.component.spec.ts
        |-- app.component.ts
        |-- app.module.ts  // This is where app.module.ts should be
    |-- assets/
    |-- environments/
    |-- favicon.ico
    |-- index.html
    |-- main.ts
    |-- polyfills.ts
    |-- styles.css
|-- .editorconfig
|-- .gitignore
|-- angular.json
|-- package.json
|-- tsconfig.json
|-- tslint.json
```

### 2.4. Add Angular HTTP Client

- Open app.module.ts and import HttpClientModule:

  ```typescript
  import { HttpClientModule } from '@angular/common/http';
  import { NgModule } from '@angular/core';
  import { BrowserModule } from '@angular/platform-browser';
  import { AppComponent } from './app.component';

  @NgModule({
    imports: [
      BrowserModule,
      HttpClientModule
   ],
   providers: [],
  })
  export class AppModule { } 
```

### 2.5. Update AppComponent

- Open app.module.ts and import HttpClientModule:

  ```typescript
  import { HttpClientModule } from '@angular/common/http';
  import { NgModule } from '@angular/core';
  import { BrowserModule } from '@angular/platform-browser';
  import { AppComponent } from './app.component';

  @NgModule({
    imports: [
      BrowserModule,
      HttpClientModule
   ],
   providers: [],
  })
  export class AppModule { } 
```




### 2.5. Update AppComponent

- Update app.component.ts to fetch the "Hello World" message from the Spring Boot backend:

  ```typescript
  import { Component, OnInit } from '@angular/core';
  import { HttpClient } from '@angular/common/http';
  import { CommonModule } from '@angular/common'; // Import CommonModule for common directives
  import { HttpClientModule } from '@angular/common/http';

  @Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css'],
    standalone: true , // Marking the component as standalone
    imports: [CommonModule,HttpClientModule]  // Importing CommonModule to use common directives
  })
  export class AppComponent implements OnInit {
    title = 'hello-world';
    message = '';

    constructor(private http: HttpClient) {}

    ngOnInit(): void {
      this.http.get<string>('http://localhost:8080/hello', { responseType: 'text' as 'json' })
        .subscribe(data => {
          this.message = data;
        });
    }
  }
  ```

### 2.6. Update main.ts
  ```typescript
  import { bootstrapApplication } from '@angular/platform-browser';
  import { appConfig } from './app/app.config';
  import { AppComponent } from './app/app.component';


  import { enableProdMode } from '@angular/core';
  import { environment } from './environments/environment';

  if (environment.production) {
      enableProdMode();
  }

  bootstrapApplication(AppComponent, appConfig)
    .catch((err) => console.error(err));
  ```

### 2.7. Update the Component Template

- Modify `app.component.html` to display the message:
  ```html
  <h1>{{ message }}</h1>
  ```

### 2.8. Run the Angular Application

- Start the application:
  ```bash
  ng serve --open
  ```
- The browser should automatically open to `http://localhost:4200/`.

## 3. Allowing Cross-Origin Requests

### 3.1. Add CORS Mapping in Spring Boot

- Add the following configuration to allow requests from your Angular app:

  ```java
  import org.springframework.context.annotation.Bean;
  import org.springframework.context.annotation.Configuration;
  import org.springframework.web.servlet.config.annotation.CorsRegistry;
  import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

  @Configuration
  public class WebConfig implements WebMvcConfigurer {
      @Override
      public void addCorsMappings(CorsRegistry registry) {
          registry.addMapping("/**").allowedOrigins("http://localhost:4200");
      }
  }
  ```

## 4. Running the Full Application

Ensure both

 the Spring Boot and Angular applications are running:
- Spring Boot app should be accessible at `http://localhost:8080/hello`.
- Angular app should be serving at `http://localhost:4200/`.
- Visiting `http://localhost:4200/` should display "Hello World" fetched from your Spring Boot backend.
```