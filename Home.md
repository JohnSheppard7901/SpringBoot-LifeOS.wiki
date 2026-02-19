This project is a backend application built with Spring Boot. The purpose is to learn Spring Boot while developing a functional application.


Implementation Workflow:
1. [Entity](1.-JPA-Entities-&-Annotations) – Define your JPA entities and annotations to model the database tables. 
2. [Database connection](2.-Connecting-Spring-Boot-to-PostgreSQL-using-Docker) – Set up and verify the connection to PostgreSQL, e.g., using Docker.
3. [Repository](3.-Repository-Interface) – Create repository interfaces to handle data access and queries.  
4. [DTOs and Mapping](4.-DTOs-and-Mapping) – Design Data Transfer Objects and mapping logic to separate internal models from API responses.  
5. [Service Layer](5.-Service-Layer) – Implement business logic and coordinate between repositories and controllers. 
6. [REST Controller](6.-Controller) – Expose endpoints to handle HTTP requests and communicate with the service layer.  
7. [API Testing](7.-API-Testing) – Use tools like ApiDog to manually test endpoints and ensure expected behavior.
8. [Simple Unit Tests](8.1.-Unit-Tests-(JUnit)) – Introduction to basic unit testing with JUnit, including test structure, assertions, and setup.
8. [Unit Tests for Service Layer](8.2.-Unit-Testing-the-Service-Layer-with-Mockito) – Writing isolated unit tests for the service layer using Mockito to mock dependencies and verify business logic.
8. [Integration Tests](8.3-Integration-Test) – Testing the interaction between controller and service layers, using MockMvc and Mockito to simulate HTTP requests and mock dependencies without requiring a real database.
