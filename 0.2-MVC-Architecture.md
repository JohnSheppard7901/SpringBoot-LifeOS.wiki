# Model-View-Controller

**MVC** stands for **Model-View-Controller**. It is a design pattern used to structure applications in a way that separates concerns. It divides an application into three main layers, each with a specific responsibility.

---

# 1. **Model**
The **Model** represents the **data** and the **business logic** of the application. It is responsible for managing the state of the application and performing operations on the data.

In a Spring Boot project:  
- **JPA entities** (`@Entity` classes) belong to the Model, defining the structure of the data stored in the database.  
- The **Service layer** is also part of the Model, containing business logic. Services process input from controllers, apply business rules, and interact with repositories to read or write data.

In summary, the Model includes **Entities, Services, and Repositories**.



# 2. **View**
The **View** is the **presentation layer**. It displays data coming from the Model to the user.

In Spring Boot projects:  
- For a backend API serving a front-end framework like Angular, the **View is the JSON response** returned by REST controllers.  
- When using server-side templates (e.g., Thymeleaf), the generated HTML pages are considered the View.

The View does not contain business logic; it only presents information.



# 3. **Controller**
The **Controller** acts as a **bridge** between the Model and the View. It receives input (such as HTTP requests), interacts with the Model to process data, and determines what output to return (the View).

In Spring Boot projects:  
- **REST Controllers** (`@RestController`) fulfill this role. They handle incoming requests, call service methods, and return responses, typically as JSON.



# Benefits of MVC

- **Separation of concerns:** Each layer has a clear responsibility, allowing modifications in one layer without affecting others.  
- **Maintainability:** Changes in presentation do not impact business logic, and vice versa.  
- **Testability:** Services and controllers can be tested independently with unit and integration tests.

Organizing a Spring Boot application according to MVC ensures that **Controllers** handle input/output, **Services** handle business logic, and **Entities/Repositories** handle data, resulting in a scalable and maintainable architecture.
