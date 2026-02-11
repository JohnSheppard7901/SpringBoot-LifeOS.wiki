This page documents the dependencies currently used in the project and explains their purpose within the backend architecture.

## Dependencies Overview

- Spring Web
- Spring Data JPA
- PostgreSQL Driver
- Validation
- Lombok

---

# 1. Spring Web

**Dependency Name (Spring Initializr):**  
`Spring Web`

**Maven Artifact:**  
`org.springframework.boot:spring-boot-starter-web`

## Purpose

Provides everything required to build RESTful APIs.

## Includes

- **Spring MVC**
  - `@RestController`
  - `@GetMapping`, `@PostMapping`
  - `@RequestBody`, `@PathVariable`, `@RequestParam`

- **Embedded Tomcat**
  - No external server required

- **Jackson (JSON)**
  - Automatic conversion of Java objects ↔ JSON

- **HTTP Message Converter**
  - Processes JSON automatically

## Used In

- Controller layer  
- REST endpoints  
- JSON communication between frontend and backend  

---

# 2. Spring Data JPA

**Dependency Name (Spring Initializr):**  
`Spring Data JPA`  

**Maven Artifact:**  
`org.springframework.boot:spring-boot-starter-data-jpa`

## Purpose

Enables database access using JPA and Hibernate.

## Includes

- ORM (Object-Relational Mapping)
- `JpaRepository`
- Automatic query generation
- Transaction management

## Used In

- Repository layer  
- Entity persistence  
- Database communication  

---

# 3. PostgreSQL Driver

**Dependency Name (Spring Initializr):**  
`PostgreSQL Driver`  

**Maven Artifact:**  
`org.postgresql:postgresql`

## Purpose

Provides the JDBC driver required for connecting to a PostgreSQL database.

## Used In

- Database connection  
- Runtime communication between application and PostgreSQL  

---

# 4. Validation

**Dependency Name (Spring Initializr):**  
`Validation`  

**Maven Artifact:**  
`org.springframework.boot:spring-boot-starter-validation`

## Purpose

Provides Bean Validation (Jakarta Validation) support.

## Features

- `@NotNull`
- `@NotBlank`
- `@Email`
- `@Size`
- Automatic validation of `@RequestBody`

## Used In

- DTO validation  
- Input validation in controllers  

---

# 5. Lombok

**Dependency Name (Spring Initializr):**  
`Lombok`  

**Maven Artifact:**  
`org.projectlombok:lombok`

## Purpose

Reduces boilerplate code in Java classes.

## Features

- `@Getter`
- `@Setter`
- `@Builder`
- `@AllArgsConstructor`
- `@NoArgsConstructor`

## Used In

- Entities  
- DTOs  
- Data classes  

---

# Architecture Summary

With these dependencies, the project supports:

- REST API development  
- Database persistence  
- PostgreSQL integration  
- Input validation  
- Reduced boilerplate code  

No authentication or authorization mechanisms are included.
