https://github.com/ishtiakahmedayon/SEPM-COURSE-WORK-IT24039/tree/main/Open%20Book%20Long%20CT

# Spring Boot Cognitive Skills Assessment

Name: Ishtiak Ahmed Ayon
ID: IT24039

## Q1. Main Class

**Issues:**
- The main class has no `@SpringBootApplication` annotation. Because of this Spring doesn't know it is the config class, so component scanning and auto-configuration don't happen.
- `SpringApplication` is not imported (`org.springframework.boot.SpringApplication`), so it won't compile.
- `args` is not passed to `run()`. It still runs but command line arguments get ignored.

**Corrected code:**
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

## Q2. Stereotype Annotations

**Issues:**
- `OrderService` has `@Repository` but it is a service class, so it should be `@Service`. It still becomes a bean because `@Repository` is also a `@Component`, but it is the wrong layer. `@Repository` also adds exception translation which we don't need here.
- `OrderRepository` has no stereotype annotation. Component scanning skips it so it never becomes a bean. That is why `@Autowired` can't find it and we get `NoSuchBeanDefinitionException` / `UnsatisfiedDependencyException`.

**Solution:** put `@Service` on `OrderService` and `@Repository` on `OrderRepository`. Constructor injection is also better than field injection.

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
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

## Q3. Dependency Injection

**Issue:** `NullPointerException`.

**Explanation:** Spring creates the object with the constructor first and injects the `@Autowired` field after that. So inside the constructor `gateway` is still null and `gateway.init()` crashes.

**Solution 1: constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

**Solution 2: `@PostConstruct`** (runs after injection is done)
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

## Q4. Ambiguous Dependency Injection

**Issue:** `NoUniqueBeanDefinitionException` (inside `UnsatisfiedDependencyException`) and the app doesn't start.

**Reason:** There are two implementations of `Notifier`, `EmailNotifier` and `SmsNotifier`, and both are beans. When `AlertService` asks for a `Notifier`, Spring can't decide which one to give.

**Solution 1: mark the default one with `@Primary`**
```java
@Primary
@Component
public class EmailNotifier implements Notifier { ... }
```

**Solution 2: use `@Qualifier` to pick one**
```java
public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```
(The default bean name is the class name with a small first letter.)

## Q5. IoC: Bean Configuration

**Issue:** `ReportService` creates `AppConfig` by itself with `new`. So the IoC container is skipped. This goes against IoC because the class is making its own objects instead of letting Spring give them.

**Why multiple instances:** Spring wraps `@Configuration` classes in a CGLIB proxy so the `@Bean` methods always return the same singleton. But a manually created `AppConfig` is a normal object, not the proxy, so every call makes a new `HikariDataSource` with its own connection pool. Spring doesn't manage these either, so no lifecycle or shutdown happens and connections leak.

**Solution:** inject the bean.
```java
@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

## Q6. JPA: Entity Mapping

**Issues:**
- No `@Id`. Every entity needs a primary key, otherwise Hibernate gives an error.
- Missing semicolon after `private String email`. Syntax error.
- No `@GeneratedValue` on `id`, so we would have to set it by hand. Should use `GenerationType.IDENTITY`.
- No import for `jakarta.persistence.*`.
- No getters and setters. Not exactly a JPA error but needed so Spring and our code can access the fields.

**Solution:**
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
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

## Q7. JPA: Repository

**Issues:**
- `StudentRepository` is a class. It should be an interface because Spring Data creates the implementation at runtime.
- A class can't `extend` an interface like that (would need `implements`). Here it should be an interface that extends `JpaRepository`, otherwise compile error.
- Generics are wrong. `JpaRepository` needs two types, the entity and the id type, so `JpaRepository<Student, Long>`.
- `findByNameAndAge(String name)` has only one parameter but the method name has two properties, Name and Age. It needs two parameters in the same order.
- `Student` has no `age` field, so the derived query can't be built. We need to add `private Integer age;` in the entity.
- `@Repository` is not needed on a Spring Data interface.

**Solution:**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

## Q8. JDBC

**Issue 1: SQL injection.**
The city value is joined directly into the query. Someone can enter `' OR '1'='1` and get all the users, or even add other bad commands. We should use `PreparedStatement` with `?` instead.

**Issue 2: resources not closed.**
Connection, Statement and ResultSet are never closed. If an exception happens (or even if not) they stay open and the connection pool will run out in the end. We should use try-with-resources.

**Plain JDBC solution:**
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

**Shorter one with JdbcTemplate:**
```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```
JdbcTemplate opens and closes everything by itself and also handles the exceptions.

## Q9. REST API: Controller

**Issues:**
- It uses `@Controller` instead of `@RestController`. So the returned `User` is treated as a view name, Spring looks for a template with that name and we get an error (or 404) instead of JSON. We should use `@RestController` (which is `@Controller` + `@ResponseBody`) or put `@ResponseBody` on each method.
- `getUser(Long id)` has no `@PathVariable`. So the `{id}` in `/api/users/5` is not linked to the parameter and `id` will be null (or error).
- `create(User user)` has no `@RequestBody`. Spring takes it as form data or query params, so the JSON body is not converted to `User` and the fields stay null.
- (Extra) POST should return status 201.

**Solution:**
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

## Q10. REST API: HTTP and Error Handling

**Issues:**
- `repo.findById(id).get()` is called without checking if the value is there. If nothing is found, `get()` throws `NoSuchElementException` and the client gets 500 Internal Server Error. It should be 404 Not Found.
- Delete is mapped with `@PostMapping("/delete/{id}")`. The HTTP method is wrong. In REST we should use DELETE, like `DELETE /api/products/{id}`, and the URL should only have the resource noun.
- Status codes are not good. Delete returns 200 with the string "deleted". It is better to return 204 No Content, and 404 if the product doesn't exist.
- (Extra) Field injection is used, constructor injection is better.

**Solution:**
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
