## 1. Overview
In Spring Boot, **JPA Entities** represent database tables as Java classes. Each entity maps to a table, and each field maps to a column in that table. Entities are the foundation for persisting and querying data using **Spring Data JPA**, allowing you to interact with the database using Java objects rather than SQL statements directly.

---

## 2. Defining an Entity
To create a JPA Entity, annotate a Java class with `@Entity`. You can optionally use `@Table` to specify the table name; otherwise, the class name will be used as the table name by default.

Each entity needs a **primary key** field, usually annotated with `@Id`. For auto-generated IDs, `@GeneratedValue` is used. UUIDs or numeric values can be generated depending on your requirements and Hibernate version.

Example:

```java
@Entity
@Table(name = "custom_todos") 
public class ExampleEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID) // Hibernate 6+
    private UUID id;

    private String name;
}
```

## 3. Field Annotations
Field-level annotations define how class fields are mapped to database columns. Common annotations include:

- `@Column`: Customizes column properties.
  - `nullable = false` → the column cannot be null.
  - `unique = true` → enforces unique values.
  - `length = 255` → sets maximum column length for strings.
  - `columnDefinition = "TEXT"` → allows database-specific column types.


```java
@Column(nullable = false, unique = true, length = 100)
private String title;

@Column(columnDefinition = "TEXT")
private String description;

```


- **Automatic timestamps (creation & update times)**:  
  You can automatically track when an entity is created or updated using `@CreationTimestamp` and `@UpdateTimestamp` (Hibernate-specific annotations). These fields are automatically populated by Hibernate: `createdAt` is set when the entity is first persisted, and `updatedAt` is updated whenever the entity is modified.

```java
@CreationTimestamp
private LocalDateTime createdAt;

@UpdateTimestamp
private LocalDateTime updatedAt;
```


- `@Temporal`: Specifies the type of `Date` field.
  - `TemporalType.DATE` → stores only the date (yyyy-MM-dd).
  - `TemporalType.TIME` → stores only the time.
  - `TemporalType.TIMESTAMP` → stores both date and time.

```java
@Temporal(TemporalType.DATE)
private Date deadline;

```

- `@Enumerated`: Maps enum fields to the database.
  - `EnumType.STRING` → stores enum name as a string.
  - `EnumType.ORDINAL` → stores enum ordinal number.

```java
@Enumerated(EnumType.STRING)
private Status status; // enum type
```


- `@Lob`: Maps large objects like text (`CLOB`) or binary data (`BLOB`).


```java
@Lob
private String longText;
```

- `@Transient`: Fields annotated with this are **not persisted** to the database.


```java
@Transient
private String temporaryValue;
```

## 4. Validation Annotations

You can add Bean Validation annotations to entity fields to enforce constraints:
- `@NotNull` → the field cannot be null.
- `@Size(min = x, max = y)` → string or collection size limits.
- `@Min(value)` / `@Max(value)` → numeric range limits.
- `@Email`, `@Pattern` → validate string formats (emails, regex patterns).

```java
@Column(nullable = false)
@NotNull
@Size(min = 3, max = 100)
private String title;

@Min(1)
@Max(10)
private int priority;

@Email
private String contactEmail;
```