This project is a backend application built with Spring Boot.  
The purpose is to learn Spring Boot fundamentals while developing a structured, layered backend application with database integration, testing, and file storage support.

The application follows a clean architecture approach with entities, repositories, services, controllers, and multiple testing strategies.



## Implementation Workflow
0. [Spring Boot Dependencies](Spring-Boot-Dependencies)  
   Define and manage required dependencies in `pom.xml`, including Spring Web, Spring Data JPA, PostgreSQL Driver, Testing libraries, and additional tools.

0. [MVC Architecture](MVC-Architecture)  
    Explain the overall layered architecture and how the components (Entity → Repository → Service → Controller) interact.

0. [Dependency Injection & IoC](0.3-Dependency-Injection-&-IoC)  
   Understand the Inversion of Control principle and how Spring manages beans and dependencies using annotations such as `@Component`, `@Service`, and constructor injection.


1. [JPA Entities & Annotations](1.-JPA-Entities-&-Annotations)  
   Define your JPA entities and configure relationships using annotations to model the database structure.

2. [Connecting Spring Boot to PostgreSQL using Docker](2.-Connecting-Spring-Boot-to-PostgreSQL-using-Docker)  
   Configure the database connection and run PostgreSQL in a Docker container for local development.

3. [Repository Interface](3.-Repository-Interface)  
   Create repository interfaces to handle data access using Spring Data JPA.

4. [DTOs and Mapping](4.-DTOs-and-Mapping)  
   Design Data Transfer Objects and implement mapping logic to separate internal entities from external API representations.

5. [Service Layer](5.-Service-Layer)  
   Implement business logic and coordinate interactions between repositories and controllers.

6. [Controller](6.-Controller)  
   Expose REST endpoints to handle HTTP requests and delegate logic to the service layer.

7. [API Testing](7.-API-Testing)  
   Manually test endpoints using tools such as ApiDog or Postman to verify expected behavior.

8. [Unit Tests (JUnit)](8.1.-Unit-Tests-(JUnit))  
   Introduce basic unit testing concepts using JUnit, including test structure, assertions, and setup.

9. [Unit Testing the Service Layer with Mockito](8.2.-Unit-Testing-the-Service-Layer-with-Mockito)  
   Write isolated unit tests for the service layer using Mockito to mock dependencies and verify business logic.

10. [Integration Test](8.3-Integration-Test)  
    Test the interaction between controller and service layers, simulating HTTP requests without requiring a real database.

11. [File Upload with MinIO](9.-File-Upload-with-MinIO)  
    Implement file upload functionality using MinIO as object storage, including storage abstraction and download support.


