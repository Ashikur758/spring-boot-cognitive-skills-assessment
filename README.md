

# Spring Boot Cognitive Skills Assessment: Answers

---

## Q1. Framework Basics (Main Class)

**Errors**
1. The class is missing `@SpringBootApplication`. Without it there is no auto-configuration, no component scanning and no embedded web server, so the app does not start as a Spring Boot application (it just exits or fails).
2. Missing imports for `SpringApplication` and `@SpringBootApplication` (compile error).
3. `args` is not passed to `run(...)`, so command-line arguments are ignored (not fatal, but wrong practice).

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
1. `@Repository` is on `OrderService`. It is a business-logic class, so it should be `@Service`.
2. `OrderRepository` has no stereotype annotation (`@Repository`/`@Component`), so component scanning never registers it as a bean. `@Autowired` then fails with `UnsatisfiedDependencyException` / `NoSuchBeanDefinitionException`.

**Fix**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {   // constructor injection preferred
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

**Runtime error:** `NullPointerException` in the constructor.
**Why:** Spring must instantiate the object (calling the constructor) *before* it can inject `@Autowired` fields. When `gateway.init()` runs in the constructor, `gateway` is still `null`.

**Fix 1: constructor injection**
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

**Fix 2: lifecycle callback (`@PostConstruct`)**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct   // runs after dependency injection is complete
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`) at startup.
**Cause:** Two beans (`EmailNotifier`, `SmsNotifier`) implement `Notifier`, so Spring cannot decide which one to inject into `AlertService`.

**Fix 1: `@Primary`**
```java
@Primary
@Component
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`**
```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

(Other options: inject `List<Notifier>` / `Map<String, Notifier>`, or use `@Profile`.)

---

## Q5. IoC: Bean Configuration

**Violation:** `new AppConfig().dataSource()` creates the configuration class manually. This bypasses the Spring container:
- The object is not a container-managed bean, and the `@Configuration` CGLIB proxy that guarantees singleton `@Bean` semantics is not applied.
- Every call creates a **new** `HikariDataSource` (a new connection pool each time), which can exhaust DB connections.
- Lifecycle management (initialization, `close()` on shutdown) is lost, causing resource leaks.
- Control is not inverted: the class creates its own dependency instead of receiving it.

Also, `new HikariDataSource()` has no JDBC URL or credentials configured. Better to configure it from properties.

**Fix: let the container inject the bean**
```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource(@Value("${spring.datasource.url}") String url,
                                 @Value("${spring.datasource.username}") String user,
                                 @Value("${spring.datasource.password}") String pass) {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl(url);
        cfg.setUsername(user);
        cfg.setPassword(pass);
        return new HikariDataSource(cfg);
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

---

## Q6. JPA: Entity Mapping

**Errors**
1. **No `@Id`**: every entity needs a primary key, otherwise `AnnotationException: No identifier specified for entity`.
2. **Missing semicolon** after `private String email` (syntax error).
3. No `@GeneratedValue` on the id (the DB or provider will not generate it).
4. Missing imports (`jakarta.persistence.*`; `javax.persistence.*` on older Spring Boot).
5. No getters/setters (needed for use in the app, JSON serialization, etc.). Optional `@Table(name = "student")`.

**Fix**
```java
import jakarta.persistence.*;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

**Errors**
1. It is declared as a `class` that `extends` an interface. A Spring Data repository must be an **interface** that `extends JpaRepository`.
2. `JpaRepository<Student>` is missing the ID type: it needs two generics, `<Student, Long>`.
3. `findByNameAndAge(String name)` has two properties in the method name but only one parameter. It needs `(String name, int age)`, and `Student` needs an `age` field.
4. `@Repository` is not required on Spring Data interfaces (it is detected automatically).

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Problems**
1. **SQL injection:** the query is built by string concatenation, so `city = "x' OR '1'='1"` would break it. Use a `PreparedStatement` with parameters.
2. **Resource leak:** `Connection`, `Statement` and `ResultSet` are never closed. Use try-with-resources.

**Fix (plain JDBC)**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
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

**Fix (Spring `JdbcTemplate`)**
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` instead of `@RestController`. Return values are treated as **view names**, not serialized to JSON, so Spring tries to resolve a view called e.g. "User" and you get an error/404 instead of JSON. (Alternative: add `@ResponseBody`.)
2. `getUser(Long id)` is missing `@PathVariable`. The `{id}` in the URL is not bound to the parameter, so `id` is `null` for `GET /api/users/5`.
3. `create(User user)` is missing `@RequestBody`. Without it Spring binds from form/query parameters, ignoring the JSON body, so the `User` is empty.
4. (Improvement) `POST` should return `201 Created`, and field injection should be replaced with constructor injection.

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
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when the product doesn't exist, producing a `500` error. Should return `404 Not Found`.
2. **HTTP method / URI convention:** `POST /delete/{id}` puts a verb in the URI and uses the wrong method. Use `DELETE /api/products/{id}`.
3. **Response status codes / body:** returning the string `"deleted"` with `200 OK` is not RESTful. Return `204 No Content` on success (and `404` if the resource doesn't exist).
4. (Improvement) Use constructor injection instead of field injection.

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
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)
                   .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

(Alternatively, throw `ResponseStatusException(HttpStatus.NOT_FOUND)` or a custom exception handled by `@RestControllerAdvice`.)
