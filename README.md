**GitHub Repository:** https://github.com/khalidhasan4a/OPEN-BOOK-LONG-CT

# Spring Boot Cognitive Skills Assessment

**Name:** Md Khalid Hasan  **ID:** IT24013
**Topics:** Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API
**Reference:** *Spring Framework and Spring Boot* tutorial (springbasic.pdf)

---

## Summary Table

| # | Topic | Main Error(s) | Key Fix |
|---|-------|---------------|---------|
| 1 | Main class | Missing imports, missing `@SpringBootApplication`, `args` not passed | Add annotation + imports, pass `args` |
| 2 | Stereotypes | `@Repository` on a service; `OrderRepository` has no stereotype | `@Service` on service, `@Repository` on repository |
| 3 | DI timing | `NullPointerException` (field used in constructor) | Constructor injection or `@PostConstruct` |
| 4 | DI ambiguity | `NoUniqueBeanDefinitionException` | `@Primary` or `@Qualifier` |
| 5 | IoC | `new AppConfig()` bypasses the container | Inject `DataSource` via constructor |
| 6 | JPA entity | Missing `;`, missing `@Id`, no `@GeneratedValue`, no accessors | Fix syntax, add `@Id` + generation strategy |
| 7 | JPA repository | Class instead of interface, one generic argument, parameter mismatch | Interface + `<Student, Long>` + two parameters |
| 8 | JDBC | SQL injection + resource leak | `PreparedStatement` + try-with-resources / `JdbcTemplate` |
| 9 | REST controller | `@Controller` instead of `@RestController`, missing `@PathVariable` / `@RequestBody` | Add correct annotations |
| 10 | REST semantics | `.get()` on `Optional`, `POST /delete/{id}`, wrong status codes | `orElseThrow` (404), `@DeleteMapping`, 201/204 |

---

## Q1. Framework Basics (Main Class)

**Given code**

```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

### Errors

1. **Missing imports.** `SpringApplication` is never imported (`org.springframework.boot.SpringApplication`), so the class does not even compile.
2. **Missing `@SpringBootApplication`.** The class is a plain Java class. Without this annotation there is no `@SpringBootConfiguration`, no `@EnableAutoConfiguration` and no `@ComponentScan`. Even if it compiled, no component would be scanned, nothing would be auto-configured, and the embedded Tomcat server would not be started.
3. **`args` is not passed to `run(...)`.** Command-line arguments such as `--server.port=9090` never reach Spring's configuration system.

### Why the app fails

`@SpringBootApplication` is the annotation that tells Spring this class is the primary configuration source. Without it (and without imports) the application cannot start as a Spring Boot application.

### Fix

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

`@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.

---

## Q2. Annotation: Stereotypes

**Given code**

```java
@Repository
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAll() { return orderRepository.findAll(); }
}

public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

### Errors

1. **Annotation misuse:** `@Repository` is placed on `OrderService`, which is a business-layer class. `@Repository` is meant for the persistence layer (it enables persistence-exception translation). It compiles and runs, but it is semantically wrong and misleads readers. It must be `@Service`.
2. **`OrderRepository` has no stereotype.** It carries no `@Repository`, `@Component` or any other stereotype, and it is not a Spring Data interface. Component scanning therefore never registers it, so it **is not a bean**.

### Why `OrderRepository` cannot be injected

`@Autowired` can only inject beans that exist in the container. Since `OrderRepository` is not a bean, startup fails with `NoSuchBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

### Fix

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {   // constructor injection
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

Bonus improvement: field injection (`@Autowired` on a private field) is replaced by constructor injection, which allows `final` fields and easy unit testing.

---

## Q3. Dependency Injection

**Given code**

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        gateway.init();
    }
}
```

### Runtime error

`NullPointerException` while the bean is created (reported by Spring as a `BeanInstantiationException` caused by the NPE).

### Why

In the bean life cycle, step 2 is **instantiation (the constructor runs)** and step 3 is **dependency injection (fields and setters)**. The constructor runs *before* field injection, so when `gateway.init()` is executed, `gateway` is still `null`.

### Fix 1: Constructor injection

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;     // dependency already exists here
        gateway.init();
    }
}
```

### Fix 2: Life-cycle callback (`@PostConstruct`)

```java
import jakarta.annotation.PostConstruct;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct               // runs after injection is complete
    void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Given code**

```java
public interface Notifier { void send(String msg); }

@Component public class EmailNotifier implements Notifier { public void send(String msg) { /* email */ } }
@Component public class SmsNotifier   implements Notifier { public void send(String msg) { /* sms */ } }

@Service
public class AlertService {
    private final Notifier notifier;
    public AlertService(Notifier notifier) { this.notifier = notifier; }
}
```

### Exception at startup

`NoUniqueBeanDefinitionException` (reported inside an `UnsatisfiedDependencyException`), so the application fails to start.

### Cause

Spring resolves dependencies **by type**. Two beans of type `Notifier` exist (`emailNotifier` and `smsNotifier`). `@Primary`, `@Qualifier` and parameter-name matching are all absent, so the container cannot decide which one to inject.

### Fix 1: `@Primary` (default implementation)

```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

### Fix 2: `@Qualifier` at the injection point

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

*(Other valid options: name the parameter `smsNotifier`, or inject `List<Notifier>` / `Map<String, Notifier>` to use all implementations.)*

---

## Q5. IoC: Bean Configuration

**Given code**

```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() { return new HikariDataSource(); }
}

@Service
public class ReportService {
    public void run() {
        DataSource ds = new AppConfig().dataSource();   // <-- problem
        // use ds
    }
}
```

### What violates IoC

`ReportService` creates `AppConfig` itself with `new` and calls the `@Bean` method manually. Under IoC, the *container* must create and supply objects; application code should only declare what it needs. Here the class takes control back from the container.

### Why this creates multiple instances and bypasses the container

- `new AppConfig()` is a plain, **unproxied** object outside the container. Spring normally wraps `@Configuration` classes in a CGLIB proxy that intercepts `@Bean` method calls and returns the existing singleton.
- Because the proxy is bypassed, **every call to `run()` creates a brand-new `DataSource`** (and with Hikari, a brand-new connection pool).
- That object is not a bean: no dependency injection, no life-cycle callbacks (the pool is never closed on shutdown), and it is not shared with other beans. This causes connection and memory leaks.

### Fix: let the container inject the managed bean

```java
@Service
public class ReportService {

    private final DataSource dataSource;     // the single, shared singleton bean

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

General rule: never call `new` on a class that Spring manages and expect it to behave like a bean. Declare it as a constructor parameter instead.

---

## Q6. JPA: Entity Mapping

**Given code**

```java
@Entity
public class Student {

    private Long id;
    private String name;

    @Column(name = "email")
    private String email

    public Student() {}
}
```

### Errors

| # | Error | Type | Explanation |
|---|-------|------|-------------|
| 1 | `private String email` has no semicolon | Syntax | Compilation error. |
| 2 | No `@Id` on `id` | JPA | Every entity needs a primary key; Hibernate fails with "No identifier specified for entity". |
| 3 | No `@GeneratedValue` | JPA | The identifier would have to be assigned manually; use e.g. `GenerationType.IDENTITY` for auto-increment. |
| 4 | No getters/setters | Design | Application code cannot read or modify the fields (and an entity without accessors is of little use). |
| 5 | Public no-arg constructor | Minor | Valid, but JPA only requires it to be `public` or `protected`. `protected` prevents accidental misuse. |

### Fix

```java
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(name = "email", nullable = false, unique = true)
    private String email;                         // semicolon added

    protected Student() { }                       // required by JPA

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public Long getId()              { return id; }
    public String getName()          { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail()         { return email; }
    public void setEmail(String e)   { this.email = e; }
}
```

---

## Q7. JPA: Repository

**Given code**

```java
@Repository
public class StudentRepository extends JpaRepository<Student> {

    List<Student> findByNameAndAge(String name);
}
```

### Errors

1. **Class vs. interface.** A class cannot `extend` an interface (`JpaRepository` is an interface). A Spring Data repository must be declared as an **interface**.
2. **Missing generic argument.** `JpaRepository<T, ID>` needs two type arguments: the entity type **and** the identifier type: `JpaRepository<Student, Long>`.
3. **Derived-query parameter mismatch.** `findByNameAndAge` has two operands (`Name` and `Age`), so it needs **two** parameters. With one parameter, Spring Data rejects the method at startup. (`Student` must also have an `age` property, otherwise `PropertyReferenceException` is thrown.)
4. **`@Repository` is unnecessary.** Spring Data creates a proxy implementation of the interface and registers it as a bean automatically.

### Fix

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Given code**

```java
public List<String> getNames(String city) throws SQLException {
    Connection conn = DriverManager.getConnection(url, user, pass);
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery(
        "SELECT name FROM users WHERE city = '" + city + "'");

    List<String> names = new ArrayList<>();
    while (rs.next()) {
        names.add(rs.getString("name"));
    }
    return names;
}
```

### Problem 1: Security (SQL injection)

The SQL is built by **string concatenation**. If `city` is `x' OR '1'='1`, the database receives
`SELECT name FROM users WHERE city = 'x' OR '1'='1'`, whose condition is always true, so **every row is returned**; with other inputs an attacker could alter or destroy data. The root cause is that user data can change the *structure* of the statement.

### Problem 2: Resource management (leaks)

`Connection`, `Statement` and `ResultSet` are **never closed**, not even when an exception occurs. Each leaked connection occupies one of the database's limited sessions; after enough calls the application exhausts the server and fails.

(Also: `DriverManager` opens a new physical connection per call; a pooled `DataSource` should be used instead.)

### Fix A: `PreparedStatement` + try-with-resources

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = dataSource.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);                    // value sent separately from SQL

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

### Fix B: Spring `JdbcTemplate`

```java
public List<String> getNames(String city) {
    return jdbc.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

Why it is safe: a `PreparedStatement` sends the SQL structure and the parameter values separately, so values are never parsed as SQL. Try-with-resources closes every resource automatically in reverse order. `JdbcTemplate` additionally handles connections and translates `SQLException` into unchecked `DataAccessException`.

---

## Q9. REST API: Controller

**Given code**

```java
@Controller
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping("/{id}")
    public User getUser(Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(User user) {
        return userService.save(user);
    }
}
```

### Errors and why the endpoints misbehave

1. **`@Controller` instead of `@RestController`.** With `@Controller`, a returned object is treated as a *model/view name*, not a response body. Spring tries to resolve a view and returns an error page instead of JSON. `@RestController` = `@Controller` + `@ResponseBody`.
2. **`getUser(Long id)` lacks `@PathVariable`.** A simple-typed parameter without annotation is treated as an optional *query parameter*. In `GET /api/users/5` the path segment `5` is ignored and `id` is `null`.
3. **`create(User user)` lacks `@RequestBody`.** A complex-typed parameter without annotation is bound as a form/query model attribute, so the **JSON body is ignored** and `User` is created with empty fields.
4. **Field injection** (`@Autowired` on a private field) hides dependencies and prevents `final`; constructor injection is preferred.
5. **Response status.** A creation should return `201 Created` with a `Location` header.

### Fix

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
    public User create(@Valid @RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Given code**

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository repo;

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id).get();
    }

    @PostMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        repo.deleteById(id);
        return "deleted";
    }
}
```

### Problems

1. **Unsafe `Optional` handling.** `findById(id).get()` throws `NoSuchElementException` when the product does not exist, which produces a **500 Internal Server Error** instead of a proper **404 Not Found**. Use `orElseThrow(...)` with a domain exception handled globally.
2. **Wrong HTTP method / URI convention.** `POST /delete/{id}` puts a verb in the URI and uses POST for removal. The HTTP method already supplies the verb: use `DELETE /api/products/{id}`. DELETE is idempotent and expresses the intent semantically.
3. **Wrong response status / body.** Returning `200 OK` with the text `"deleted"` is not RESTful. A successful deletion should return **`204 No Content`** with no body; a missing resource should return **404**.
4. *(Extra)* Field injection should be constructor injection, and returning the JPA entity directly should ideally be a DTO.

### Fix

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
    @ResponseStatus(HttpStatus.NO_CONTENT)          // 204
    public void delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            throw new ResourceNotFoundException("Product " + id + " not found");   // 404
        }
        repo.deleteById(id);
    }
}
```

Supporting classes (global handler, so controllers stay free of try-catch):

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) { super(message); }
}

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>> notFound(ResourceNotFoundException ex) {
        Map<String, Object> body = Map.of(
            "status", 404,
            "error", "Not Found",
            "message", ex.getMessage(),
            "timestamp", Instant.now().toString());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(body);
    }
}
```

---

**End of submission**
GitHub: https://github.com/khalidhasan4a/OPEN-BOOK-LONG-CT
