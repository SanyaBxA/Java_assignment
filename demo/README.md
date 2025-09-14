# Demo Spring Boot Project

This is a Spring Boot application demonstrating a simple order and product management system using best practices such as DTOs, exception handling, AOP logging, and layered architecture.

---

## Project Structure

- `com.example.demo` - Base package containing the application code:
    - `aop` - Aspect-oriented programming classes for logging and other cross-cutting concerns.
    - `controller` - REST controllers that handle HTTP requests and responses (e.g., `OrderController`, `ProductController`).
    - `dto` - Data Transfer Objects used to transfer data between layers (e.g., `OrderRequest`, `ProductRequest`).
    - `entity` - JPA entity classes that map to database tables (e.g., `OrderEntity`, `ProductEntity`).
    - `exception` - Custom exception classes and global exception handling.
    - `repository` - Spring Data JPA repositories responsible for data persistence and retrieval.
    - `service` - Service classes containing business logic (e.g., `OrderService`, `ProductService`).

- `resources` - Contains application configuration files like `application.properties`.

- `test` - Unit and integration tests mirroring the main package structure.

---
## Features

- Manage **Products** and **Orders** with REST APIs.
- Use of **DTOs** to decouple API layer from entity models.
- Global exception handling for meaningful error responses.
- Aspect-Oriented Programming (AOP) for logging order-related operations.
- Layered architecture following Controller-Service-Repository pattern.
- Unit tests for services and exception handling.

---

## Technologies Used

- Java 17+
- Spring Boot 3.x
- Spring Data JPA
- H2 (or any other relational database)
- Maven
- JUnit 5
- AspectJ for AOP logging