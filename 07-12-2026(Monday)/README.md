**GitHub repository:** https://github.com/mahmud-21/IT24024-ICT-3107-3108-SEPM/tree/main/07-12-2026(Monday)
### Name : Md Mahmudur Rahman
### Id : IT24024
# Spring Boot Cognitive Skills Assessment

Based on Ziaur Rahman’s *Spring Framework and Spring Boot* (MBSTU), chapters 1–7. The examples use Java 17+ and Jakarta annotations. Each public class or interface belongs in its own `.java` file. Routine imports are omitted from the snippets.

## Q1. Framework basics — main class

The snippet has three issues with different effects.

1. **Compilation:** The import for `SpringApplication` is missing, so the compiler cannot resolve the class.
2. **Boot configuration:** The main class lacks `@SpringBootApplication`. This annotation identifies the application configuration, enables auto-configuration, and starts component scanning in `com.example.demo` and its subpackages. Without equivalent configuration elsewhere, a web application can fail to start because the embedded server factory is missing.
3. **Command-line arguments:** `SpringApplication.run(DemoApplication.class)` is a legal call because the second parameter accepts varargs. However, it discards arguments supplied to `main`, such as `--server.port=9090`. Pass `args` through.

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

## Q2. Annotations — stereotypes

`OrderService` contains service-layer logic, so its appropriate stereotype is `@Service`. The original `@Repository` still makes `OrderService` discoverable. The injection failure occurs because `OrderRepository` itself is a plain class and Spring has no bean of that type to inject.

Annotate `OrderRepository` with `@Repository` and place both classes in a scanned package.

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
```

```java
@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

This fixes the bean wiring. The sample `findAll()` remains a stub that returns an empty list.

## Q3. Dependency injection — constructor timing

**Runtime error:** `gateway.init()` throws a `NullPointerException` during bean creation. Spring must construct `PaymentService` before it can inject the `gateway` field. During the constructor call, the field still contains `null`.

Both fixes assume Spring has a registered `PaymentGateway` bean.

### Fix 1. Use constructor injection

Spring resolves the constructor argument before invoking the constructor, so the gateway is available when `init()` runs.

```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

### Fix 2. Use a lifecycle callback

Move `init()` into a method annotated with `@PostConstruct`. Spring invokes that method after field injection.

```java
import jakarta.annotation.PostConstruct;

@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    void initialize() {
        gateway.init();
    }
}
```

## Q4. Dependency injection — ambiguous beans

**Startup exception:** Spring reports an `UnsatisfiedDependencyException` while creating `AlertService`. Its underlying cause is `NoUniqueBeanDefinitionException`.

The constructor requests one `Notifier`, but both `emailNotifier` and `smsNotifier` match. Spring needs a rule for choosing between them.

### Fix 1. Choose a default with `@Primary`

Add `@Primary` to exactly one implementation. Spring then selects that bean for an unqualified `Notifier` dependency.

```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    @Override
    public void send(String msg) {
        // Send the email.
    }
}
```

### Fix 2. Choose a bean at the injection point with `@Qualifier`

Use the bean name on the constructor parameter. This selects email specifically for `AlertService`.

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

## Q5. IoC — bean configuration

The violation occurs in `new AppConfig().dataSource()`. The `@Bean` method is valid, but `new AppConfig()` constructs a configuration object outside Spring. Each call to that object's `dataSource()` method executes `new HikariDataSource()` again. Repeated calls can create separate connection pools outside the container's lifecycle management.

Keep the `DataSource` bean in `AppConfig` and inject it into `ReportService`. The service then reuses the container-managed data source and closes each connection it borrows.

```java
@Service
public class ReportService {
    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() throws SQLException {
        try (Connection connection = dataSource.getConnection()) {
            // Execute the report query using this connection.
        }
    }
}
```

The Hikari data source also needs valid database connection settings before it can supply a connection.

## Q6. JPA — entity mapping

1. **Missing semicolon:** `private String email` must end with `;`. Otherwise, the class fails to compile.
2. **Missing primary-key mapping:** JPA requires an identifier. Add `@Id` to `id`. The field name alone does not declare a primary key.
3. **Missing ID assignment strategy:** With `@Id` alone, application code must assign an ID before persistence. For a database identity column, add `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
4. **No application access to private fields:** The original class gives callers no ordinary way to populate or read `name` and `email`. Add getters and setters for application use. JPA itself can access the fields directly because `@Id` is placed on a field.

The existing public no-argument constructor and `@Column(name = "email")` are valid.

```java
import jakarta.persistence.*;

@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

## Q7. JPA — repository declaration and derived query

1. **Declaration:** `JpaRepository` is an interface. Declare `StudentRepository` as an interface that extends it. Spring Data supplies the implementation. The original concrete class also contains a method declaration without a body.
2. **Generics:** `JpaRepository` requires two type arguments. Use `Student` for the entity and `Long` for its primary key.
3. **Parameters:** `findByNameAndAge` contains two conditions, so it needs both a `name` and an `age` parameter, in that order.
4. **Entity properties:** Spring Data derives the query from Java property names. The `Student` class in Q6 has no `age` field. To use the two-condition query, add `private int age;` to the field-mapped entity and provide a corresponding database column.

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```

`@Repository` is optional on this Spring Data interface. If the entity must stay exactly as shown in Q6, use `List<Student> findByName(String name);`.

## Q8. JDBC — security and resource management

1. **SQL injection:** Concatenating `city` into the SQL allows user input to change the query structure. Use a `?` placeholder and bind `city` as a value.
2. **Resource leak:** The original method never closes the `ResultSet`, `Statement`, or `Connection`. Repeated calls can exhaust available connections. `JdbcTemplate` manages JDBC resource cleanup, including when a query fails.

```java
@Repository
public class UserJdbcRepository {
    private final JdbcTemplate jdbc;

    public UserJdbcRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public List<String> getNames(String city) {
        return jdbc.queryForList(
            "SELECT name FROM users WHERE city = ?",
            String.class,
            city
        );
    }
}
```

Here `String.class` tells Spring how to map the single `name` column, and `city` supplies the value for the placeholder.

## Q9. REST API — controller and request binding

| Problem | Effect | Fix |
|---|---|---|
| `@Controller` has no `@ResponseBody` | Spring MVC can add the returned `User` to the model and attempt to render a view. The API client expects JSON. | Use `@RestController`. |
| `getUser(Long id)` lacks `@PathVariable` | The route matches `/api/users/5`, but Spring does not bind the path segment `5` to `id`. | Use `@PathVariable("id") Long id`. |
| `create(User user)` lacks `@RequestBody` | MVC attempts to populate the object from request parameters. The submitted JSON fields do not populate it. | Use `@RequestBody User user` and send `Content-Type: application/json`. |

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable("id") Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public ResponseEntity<User> create(@RequestBody User user) {
        User saved = userService.save(user);
        URI location = URI.create("/api/users/" + saved.getId());
        return ResponseEntity.created(location).body(saved);
    }
}
```

The POST assumes `save` returns a user with an assigned ID. It responds with `201 Created`, the saved user, and a `Location` header identifying the new resource.

## Q10. REST API — HTTP semantics and error handling

1. **Unsafe `Optional` access:** `repo.findById(id).get()` throws `NoSuchElementException` when the product is missing. Without an exception handler, that typically produces `500 Internal Server Error`. Return `404 Not Found` for a missing product.
2. **Deletion method and URI:** Use `DELETE /api/products/{id}`. The URI identifies the product, and the HTTP method expresses the deletion.
3. **Response status and body:** The original method returns `200 OK` with the text `"deleted"`. For this endpoint, return `204 No Content` after successful deletion and `404 Not Found` when the lookup finds no product.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable("id") Long id) {
        return ResponseEntity.of(repo.findById(id));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable("id") Long id) {
        Optional<Product> product = repo.findById(id);

        if (product.isEmpty()) {
            return ResponseEntity.notFound().build();
        }

        repo.delete(product.get());
        return ResponseEntity.noContent().build();
    }
}
```

For GET, `ResponseEntity.of(...)` returns `200 OK` with the product when present and `404 Not Found` when absent. For DELETE, the early return handles an empty `Optional` before the method accesses its value.
