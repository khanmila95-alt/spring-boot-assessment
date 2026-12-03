# spring-boot-assessment

GitHub Repo: https://github.com/<your-username>/<your-repo-name>

# Spring Boot Cognitive Skills Assessment

**Name:** Meherun Nesa Mila | **ID:** IT24002 | **Department of ICT, MBSTU**

---

## Q1. Framework Basics (Main Class)

**Errors:**
1. The class is missing the `@SpringBootApplication` annotation. It combines `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`. Without it, auto-configuration and component scanning do not work, so the app does not start as a Spring Boot application.
2. The imports for `SpringApplication` and `@SpringBootApplication` are missing.
3. `args` is not passed to `SpringApplication.run`. This is not mandatory, but it is best practice so command-line arguments reach the application.

**Fix:**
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

**Errors:**
1. `OrderService` is annotated with `@Repository`. It is a business-logic class, so it should use `@Service`.
2. `OrderRepository` has no stereotype annotation (`@Repository` / `@Component`), so Spring does not register it as a bean. When `@Autowired` tries to inject it, Spring throws `NoSuchBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).

**Fix:**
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

**Runtime error:** `NullPointerException`

**Cause:** Spring first creates the object by calling the constructor, and only afterwards performs field injection (`@Autowired`). When `gateway.init()` runs inside the constructor, `gateway` is still `null`.

**Fix 1: Constructor injection**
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

**Fix 2: Lifecycle callback (`@PostConstruct`)**
```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();   // runs after dependency injection is complete
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (wrapped inside `UnsatisfiedDependencyException`)

**Cause:** The `Notifier` interface has two beans (`EmailNotifier` and `SmsNotifier`). Spring cannot decide which one to inject into `AlertService`.

**Fix 1: `@Primary`**
```java
@Primary
@Component
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

(Alternative: inject `List<Notifier>` and use all implementations.)

---

## Q5. IoC: Bean Configuration

**IoC violation:** `new AppConfig().dataSource()` creates the object manually. Under IoC, the Spring container is responsible for creating and managing objects, but here the developer takes control back.

**Problems:**
- An `AppConfig` created outside the container is not wrapped by Spring's CGLIB proxy, so singleton behaviour is not guaranteed.
- Every call to `run()` creates a new `DataSource` (a new connection pool), causing resource leaks and poor performance.
- The container-managed lifecycle (init/destroy), configuration and property injection are bypassed.

**Fix:** Inject the container-managed bean.
```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://localhost:3306/test");
        ds.setUsername("root");
        ds.setPassword("password");
        return ds;
    }
}

@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {   // injected by Spring
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## Q6. JPA: Entity Mapping

**Errors:**
1. Missing `@Id`. Every entity needs a primary key; otherwise Hibernate throws `No identifier specified for entity`.
2. Missing semicolon `;` at the end of `private String email` (syntax error).
3. `@GeneratedValue` is missing on the `id` field (needed for auto-increment).
4. Getters and setters are missing, which JPA/Hibernate and Spring need for property access and data binding.
5. JPA imports (`jakarta.persistence.*`) are missing. (Optional: add `@Table(name = "students")`.)

**Fix:**
```java
import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    private int age;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
```

---

## Q7. JPA: Repository

**Errors:**
1. It uses `class` and `extends`, but `JpaRepository` is an interface. It must be `interface StudentRepository extends JpaRepository<...>`; Spring Data generates the implementation itself.
2. The generic is missing the ID type. It must be `JpaRepository<Student, Long>` (two type parameters: entity and ID).
3. `findByNameAndAge(String name)` has two conditions but only one parameter. An `age` parameter is required (and `Student` must have an `age` field).
4. `@Repository` is unnecessary because Spring Data detects repository interfaces automatically. Keeping it is harmless.

**Fix:**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Two major problems:**
1. **Security: SQL injection.** `city` is concatenated directly into the query. For example, `city = "' OR '1'='1"` returns all rows.
2. **Resource management:** `Connection`, `Statement` and `ResultSet` are never closed, causing connection leaks.

**Fix 1: PreparedStatement + try-with-resources**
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

**Fix 2: Spring JdbcTemplate**
```java
public List<String> getNames(String city) {
    String sql = "SELECT name FROM users WHERE city = ?";
    return jdbcTemplate.queryForList(sql, String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors:**
1. `@Controller` is used. Its return value is treated as a view name, so the `User` object is not written as JSON. A REST API needs `@RestController` (= `@Controller` + `@ResponseBody`).
2. `getUser(Long id)` has no `@PathVariable`, so the `{id}` in the URL (e.g. `5`) is not bound to the parameter and `id` stays `null`.
3. `create(User user)` has no `@RequestBody`, so the JSON body is not converted to a `User` object (it is treated as form data, leaving the fields `null`).

**Fix:**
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

**Three problems:**
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when no record exists, so the client receives a 500 Internal Server Error. It should return `404 Not Found` (e.g. using `orElseThrow` or `Optional.map`).
2. **HTTP method / URI convention:** Deletion uses `@PostMapping("/delete/{id}")`. In REST, the URI should not contain a verb; the HTTP method expresses the action. The correct form is `@DeleteMapping("/{id}")`.
3. **Response status code:** After deleting, a plain string `"deleted"` is returned with `200 OK`. The correct response is `204 No Content`, and `404 Not Found` when the id does not exist.

**Fix:**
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
                .map(ResponseEntity::ok)                       // 200 OK
                .orElse(ResponseEntity.notFound().build());    // 404
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();          // 404
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();             // 204
    }
}
```
