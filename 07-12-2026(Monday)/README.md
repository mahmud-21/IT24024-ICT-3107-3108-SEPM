*** GitHub Repo: https://github.com/mahmud-21/IT24024-ICT-3107-3108-SEPM/tree/main/07-12-2026(Monday))
### Name : Md Mahmudur Rahman
### Id : IT24024
# Spring Boot Cognitive Skills Assessment – Solutions

Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API
(Answers are based on the *Spring Framework and Spring Boot* tutorial, Chapters 1–7.)

---

## Q1. Framework Basics (Main Class)

**Errors**
1. `DemoApplication` is not annotated with `@SpringBootApplication` (which is `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`).
2. `SpringApplication` is never imported (`org.springframework.boot.SpringApplication`), so it does not compile.
3. (Minor) `args` is not passed to `run(...)`, so command-line arguments are ignored.

**Why it fails:** Without the annotation, there is no configuration class, no auto-configuration and no component scanning. Spring cannot create an embedded web server (`ServletWebServerFactory` bean missing → `ApplicationContextException`), and no controllers/services are discovered.

**Fix**
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

**Errors**
1. `OrderService` is annotated with `@Repository`. It is business logic, so it should be `@Service`. (`@Repository` also adds persistence-exception translation that is not meant for a service.)
2. `OrderRepository` has **no stereotype annotation**, so component scanning does not register it as a bean. `@Autowired` therefore fails with `NoSuchBeanDefinitionException` / `UnsatisfiedDependencyException` (no qualifying bean of type `OrderRepository`).
3. (Style) Field injection with `@Autowired` – constructor injection is preferred.

**Fix**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Runtime error:** `NullPointerException` (wrapped in `BeanCreationException` at startup) on `gateway.init()`.

**Why:** Spring first calls the constructor to create the object, and only afterwards injects `@Autowired` fields. When the constructor body runs, `gateway` is still `null` (the "constructor trap").

**Fix 1 – constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;   // already available
        gateway.init();
    }
}
```

**Fix 2 – lifecycle callback (`@PostConstruct`)**
```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct                // jakarta.annotation.PostConstruct
    public void init() {          // runs after injection is complete
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`) – *expected single matching bean but found 2: emailNotifier, smsNotifier*.

**Cause:** Two beans implement `Notifier`; the constructor parameter of type `Notifier` does not tell Spring which to inject.

**Fix 1 – `@Primary`**
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2 – `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
(Other options: name the parameter `emailNotifier`, or inject `List<Notifier>` / `Map<String, Notifier>` to use all of them.)

---

## Q5. IoC: Bean Configuration

**Violation:** `ReportService` creates the configuration class itself with `new AppConfig().dataSource()`. The object is no longer created and managed by the container – the class takes control of creation, which is exactly what IoC inverts.

**Consequences**
- The call bypasses the Spring container: the `@Configuration` CGLIB proxy, singleton scope and the bean life cycle (init/destroy callbacks, `close()` on shutdown) do not apply.
- Every call creates a **new** `HikariDataSource` (a new connection pool each time) → multiple pools, connection exhaustion and resource leaks, instead of the one singleton bean.
- Hard to test or replace (tight coupling).

**Fix – let the container inject the bean**
```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:postgresql://localhost:5432/mydb");
        ds.setUsername("user");
        ds.setPassword("pass");
        return ds;
    }
}

@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {   // injected singleton
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```
(With Spring Boot you can even drop the `@Bean` and configure `spring.datasource.*` in `application.properties`.)

---

## Q6. JPA: Entity Mapping

**Errors**
1. **Missing semicolon** after `private String email` → compile error.
2. **No `@Id`** – every entity needs a primary key; Hibernate throws *"No identifier specified for entity"*.
3. No `@GeneratedValue` – the id is not auto-generated.
4. Missing `jakarta.persistence` imports.
5. No getters/setters – the data cannot be read or set from outside (needed by services, JSON, etc.).
6. (Minor) `@Column(name = "email")` is redundant (the default is already `email`); it is better to add useful constraints such as `nullable = false, unique = true`.

**Fix**
```java
import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(name = "email", nullable = false, unique = true)
    private String email;

    protected Student() {}                 // required by JPA

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

**Errors**
1. `StudentRepository` is a **class**; a Spring Data repository must be an **interface**. Also a class cannot `extends` an interface (it would be `implements`, but Spring Data generates the implementation itself).
2. `@Repository` is not needed on a Spring Data interface (it is detected automatically).
3. `JpaRepository<Student>` is missing the second generic argument – the id type: `JpaRepository<Student, Long>`.
4. `findByNameAndAge(String name)` – a derived query needs **one parameter per property** in the method name: `name` **and** `age`. Also `Student` must have an `age` field.

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Problems**
1. **SQL injection** – the user input `city` is concatenated into the SQL string (e.g. `city = "' OR '1'='1"` returns all rows). Use `PreparedStatement` with `?` placeholders.
2. **Resource leak** – `Connection`, `Statement` and `ResultSet` are never closed (not even on an exception), which exhausts the connection pool. Use try-with-resources.

**Fix 1 – plain JDBC (safe)**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = dataSource.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix 2 – Spring `JdbcTemplate`** (opens/closes resources, binds parameters, translates exceptions)
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` instead of `@RestController` – the returned `User` is treated as a model/view name instead of being written as JSON (`@RestController` = `@Controller` + `@ResponseBody`). The result is a view-resolution error / error page.
2. `getUser(Long id)` has no `@PathVariable`. A simple-typed parameter is treated as an optional **query parameter**, so in `GET /api/users/5` the path segment is ignored and `id` is `null`.
3. `create(User user)` has no `@RequestBody`. A complex-typed parameter is bound as a form/model attribute, so the **JSON body is ignored** and `User` is created with empty fields.
4. Field injection (`@Autowired`) – constructor injection is better.
5. `POST` should return `201 Created` (with a `Location` header) rather than the default `200`.

**Fix**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public ResponseEntity<User> create(@Valid @RequestBody User user) {
        User saved = userService.save(user);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(saved.getId()).toUri();
        return ResponseEntity.created(location).body(saved);
    }
}
```
(Best practice: use DTOs instead of exposing the entity.)

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. **Optional handling** – `repo.findById(id).get()` throws `NoSuchElementException` when the id does not exist, which results in a `500 Internal Server Error`. Use `orElseThrow(...)` with a custom exception mapped to **404 Not Found**.
2. **HTTP method / URI convention** – `POST /delete/{id}` uses a verb in the URI and the wrong method. Deletion should be `DELETE /api/products/{id}`.
3. **Response status codes / body** – the delete method returns the plain string `"deleted"` with status 200. It should return **204 No Content** (and 404 if the product does not exist).
4. (Extra) Field injection → constructor injection.

**Fix**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Product " + id + " not found"));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)      // 204
    public void delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            throw new ResourceNotFoundException("Product " + id + " not found");
        }
        repo.deleteById(id);
    }
}

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) { super(message); }
}

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, String>> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("error", ex.getMessage()));
    }
}
```
