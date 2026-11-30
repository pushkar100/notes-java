# Spring Boot 3 Master Tutorial & Engineering Guide (Zero to Hero)

> **A complete, hands-on, self-study curriculum taking you from core Java building blocks and Spring Core internals all the way to production REST APIs, relational & NoSQL databases, JWT/OAuth2 security, observability, Virtual Threads, microservices, and reactive event streaming.**

### Target Environment & How to Use This Book

* **Target Stack:** Java 21 LTS (fully compatible with Java 17–25), Spring Boot `3.5.x`, Maven `3.9+`, IntelliJ IDEA (Community or Ultimate), and Docker Desktop (for databases/brokers in later chapters, with zero-Docker fallbacks noted wherever possible).
* **Golden Rule of This Guide:** Concepts strictly build one on top of another. You will never be asked to understand database transactions, security filters, or microservices before mastering the foundations they depend on.
* **Hands-On Promise:** Every section includes complete, copy-paste-ready code, exact file paths, expected console or HTTP outputs, ASCII visual mental models, and **up to 3 hands-on exercises** with step-by-step **IntelliJ IDEA minimal project setup** and hidden answers at the bottom of the section.

```text
Your Zero-to-Hero Learning Journey:
================================================================================
[ Ch 0: Core Java Refreshers ]     Packages, Interfaces, Annotations, Records, Lambdas
              │
              ▼
[ Ch 1: Spring Core ]              IoC, DI, ApplicationContext, Scopes, AOP Proxies
              │
              ▼
[ Ch 2: Spring Boot Essentials ]   IntelliJ Setup, pom.xml, Auto-Config, YAML, Profiles
              │
              ▼
[ Ch 3: RESTful Web APIs ]         HTTP, DispatcherServlet, DTOs, Validation, RFC 7807, SSE
              │
              ▼
[ Ch 4: Relational Databases ]     HikariCP, JdbcClient, JPA Entities, N+1, Flyway, @Transactional
              │
              ▼
[ Ch 5: NoSQL & Caching ]          MongoDB Documents, Redis Cache-Aside, Rate Limiting
              │
              ▼
[ Ch 6: Security & OAuth2 ]        SecurityFilterChain, BCrypt, JWT + Refresh, OAuth2/OIDC
              │
              ▼
[ Ch 7: Observability ]            SLF4J/MDC, Actuator, K8s Probes, Prometheus, Zipkin
              │
              ▼
[ Ch 8: Performance & Loom ]       Profiling, Pool Tuning, Java 21 Virtual Threads, ShedLock
              │
              ▼
[ Ch 9–10: Cloud & Reactive ]      Eureka, Gateway, Resilience4j, WebFlux, R2DBC, RabbitMQ, Kafka
              │
              ▼
[ Ch 11–12: Migration & Mastery ]  Boot 2->3 Upgrade, Debugging Traps, Full Capstones
================================================================================
```

---

## Master Table of Contents

- [**Part 0: Zero to Spring Core Foundations**](#part-0-zero-to-spring-core-foundations)
  - [**Chapter 0: Core Java Refreshers for Spring Boot**](#chapter-0-core-java-refreshers-for-spring-boot)
    - [0.1 Packages, Imports & Classpath: How Java Finds Your Code](#01-packages-imports--classpath-how-java-finds-your-code)
    - [0.2 Interfaces & Loose Coupling: The Secret Behind Swappable Code](#02-interfaces--loose-coupling-the-secret-behind-swappable-code)
    - [0.3 Java Annotations & Reflection: Sticky Notes That Frameworks Read](#03-java-annotations--reflection-sticky-notes-that-frameworks-read)
    - [0.4 Java 17+ Records & Text Blocks: Clean Data Carriers](#04-java-17-records--text-blocks-clean-data-carriers)
    - [0.5 Lambdas, Method References & Optional: Modern Java Glue](#05-lambdas-method-references--optional-modern-java-glue)
  - [**Chapter 1: Spring Core Foundations ("Enough Spring to Know")**](#chapter-1-spring-core-foundations-enough-spring-to-know)
    - [1.1 The Plain Java Problem: Tight Coupling & Manual Wiring](#11-the-plain-java-problem-tight-coupling--manual-wiring)
    - [1.2 Inversion of Control (IoC), Dependency Injection & ApplicationContext](#12-inversion-of-control-ioc-dependency-injection--applicationcontext)
    - [1.3 Bean Lifecycle & Scopes (Singleton vs Prototype)](#13-bean-lifecycle--scopes-singleton-vs-prototype)
    - [1.4 Stereotype Annotations & 3-Layer Architecture (@Component, @Service, @Repository)](#14-stereotype-annotations--3-layer-architecture-component-service-repository)
    - [1.5 Spring AOP & Dynamic Proxies: The "Secret Service" Bodyguard](#15-spring-aop--dynamic-proxies-the-secret-service-bodyguard)
- [**Part 1: Spring Boot Basics & Building RESTful Web APIs**](#part-1-spring-boot-basics--building-restful-web-apis)
  - [**Chapter 2: Spring Boot Essentials, IntelliJ Setup & Configuration**](#chapter-2-spring-boot-essentials-intellij-setup--configuration)
    - [2.1 From Classic Spring to Spring Boot: The Three Pillars](#21-from-classic-spring-to-spring-boot-the-three-pillars)
    - [2.2 Creating & Running Your First Spring Boot Project in IntelliJ IDEA](#22-creating--running-your-first-spring-boot-project-in-intellij-idea)
    - [2.3 How Auto-Configuration Actually Works Under the Hood](#23-how-auto-configuration-actually-works-under-the-hood)
    - [2.4 Configuration Mastery: YAML, @Value, @ConfigurationProperties & Profiles](#24-configuration-mastery-yaml-value-configurationproperties--profiles)
    - [2.5 Essential Logging from Day 1 (SLF4J & Logback Basics)](#25-essential-logging-from-day-1-slf4j--logback-basics)
  - [**Chapter 3: Building RESTful Web APIs with Spring Web MVC**](#chapter-3-building-restful-web-apis-with-spring-web-mvc)
    - [3.1 Web & HTTP Fundamentals + Your First @RestController & DispatcherServlet](#31-web--http-fundamentals--your-first-restcontroller--dispatcherservlet)
    - [3.2 Accepting Inputs: @PathVariable, @RequestParam & @RequestHeader](#32-accepting-inputs-pathvariable-requestparam--requestheader)
    - [3.3 JSON Serialization, Record DTOs & Jackson Deep Dive](#33-json-serialization-record-dtos--jackson-deep-dive)
    - [3.4 Complete In-Memory CRUD REST API in Practice](#34-complete-in-memory-crud-rest-api-in-practice)
    - [3.5 Input Validation (@Valid), Global Error Handling (RFC 7807) & Package Architecture](#35-input-validation-valid-global-error-handling-rfc-7807--package-architecture)
    - [3.6 Living API Documentation with OpenAPI & Swagger UI](#36-living-api-documentation-with-openapi--swagger-ui)
    - [3.7 Testing the Web Layer with @WebMvcTest and MockMvc](#37-testing-the-web-layer-with-webmvctest-and-mockmvc)
    - [3.8 Calling Other APIs (RestClient, @HttpExchange, WireMock) & Real-Time SSE](#38-calling-other-apis-restclient-httpexchange-wiremock--real-time-sse)
- [**Part 2: Persistence, Caching & Security**](#part-2-persistence-caching--security)
  - [**Chapter 4: Relational Databases with Spring Data (JDBC, JPA, Flyway & Transactions)**](#chapter-4-relational-databases-with-spring-data-jdbc-jpa-flyway--transactions)
    - [4.1 The Database Abstraction Ladder, HikariCP & Local Database Setup](#41-the-database-abstraction-ladder-hikaricp--local-database-setup)
    - [4.2 Lightweight High-Speed SQL with JdbcClient](#42-lightweight-high-speed-sql-with-jdbcclient)
    - [4.3 Entity Modeling with JPA/Hibernate & The Golden DTO/Entity Architecture](#43-entity-modeling-with-jpahibernate--the-golden-dtoentity-architecture)
    - [4.4 Mastering Entity Relationships & Spring Data Repositories](#44-mastering-entity-relationships--spring-data-repositories)
    - [4.5 Solving the N+1 Query Problem & Schema Migrations with Flyway](#45-solving-the-n1-query-problem--schema-migrations-with-flyway)
    - [4.6 Transaction Management (@Transactional) & Concurrency Locking](#46-transaction-management-transactional--concurrency-locking)
    - [4.7 Integration Testing Persistence with @DataJpaTest, Testcontainers & @ServiceConnection](#47-integration-testing-persistence-with-datajpatest-testcontainers--serviceconnection)
  - [**Chapter 5: NoSQL Databases & Distributed Caching (MongoDB & Redis)**](#chapter-5-nosql-databases--distributed-caching-mongodb--redis)
    - [5.1 The NoSQL Mental Model & MongoDB with Spring Data Mongo](#51-the-nosql-mental-model--mongodb-with-spring-data-mongo)
    - [5.2 Distributed Caching with Redis (@Cacheable & RedisCacheManager)](#52-distributed-caching-with-redis-cacheable--rediscachemanager)
    - [5.3 Production Caching Patterns: TTLs, Cache Stampede, Penetration & StringRedisTemplate](#53-production-caching-patterns-ttls-cache-stampede-penetration--stringredistemplate)
  - [**Chapter 6: Securing Spring Boot Applications (Spring Security 6, JWT & OAuth2)**](#chapter-6-securing-spring-boot-applications-spring-security-6-jwt--oauth2)
    - [6.1 The Spring Security Mental Model, SecurityFilterChain, CORS, CSRF & RFC 7807 Errors](#61-the-spring-security-mental-model-securityfilterchain-cors-csrf--rfc-7807-errors)
    - [6.2 Password Encoding (BCrypt), UserDetailsService & RBAC (@PreAuthorize)](#62-password-encoding-bcrypt-userdetailsservice--rbac-preauthorize)
    - [6.3 Stateless Authentication with Custom JWTs, Refresh Tokens & Redis Logout](#63-stateless-authentication-with-custom-jwts-refresh-tokens--redis-logout)
    - [6.4 OAuth2 & OpenID Connect (OIDC): Resource Server & Client SSO](#64-oauth2--openid-connect-oidc-resource-server--client-sso)
- [**Part 3: Production Operations, Optimization & Distributed Systems**](#part-3-production-operations-optimization--distributed-systems)
  - [**Chapter 7: Observability, Monitoring & Enterprise Logging**](#chapter-7-observability-monitoring--enterprise-logging)
    - [7.1 Enterprise Logging: SLF4J, Logback XML, MDC Correlation IDs & Log4j2](#71-enterprise-logging-slf4j-logback-xml-mdc-correlation-ids--log4j2)
    - [7.2 Spring Boot Actuator, Kubernetes Probes, Graceful Shutdown & Custom Endpoints](#72-spring-boot-actuator-kubernetes-probes-graceful-shutdown--custom-endpoints)
    - [7.3 Metrics (Micrometer/Prometheus/Grafana), @Observed & Zipkin Distributed Tracing](#73-metrics-micrometerprometheusgrafana-observed--zipkin-distributed-tracing)
  - [**Chapter 8: Performance Optimization, Virtual Threads & Task Scheduling**](#chapter-8-performance-optimization-virtual-threads--task-scheduling)
    - [8.1 The Performance Engineering Mindset & HikariCP Pool Tuning](#81-the-performance-engineering-mindset--hikaricp-pool-tuning)
    - [8.2 Java 21 Virtual Threads (Project Loom) & Avoiding Thread Pinning](#82-java-21-virtual-threads-project-loom--avoiding-thread-pinning)
    - [8.3 JVM Memory Layout, Memory Leaks, Heap Dumps & GC Tuning (G1GC vs ZGC)](#83-jvm-memory-layout-memory-leaks-heap-dumps--gc-tuning-g1gc-vs-zgc)
    - [8.4 Task Scheduling (@Scheduled) & Distributed Locking (ShedLock & Redisson)](#84-task-scheduling-scheduled--distributed-locking-shedlock--redisson)
  - [**Chapter 9: Microservices Architecture with Spring Cloud**](#chapter-9-microservices-architecture-with-spring-cloud)
    - [9.1 Microservices Challenges, Service Discovery (Eureka) & LoadBalancer](#91-microservices-challenges-service-discovery-eureka--loadbalancer)
    - [9.2 API Routing, Edge JWT Security & Redis Rate Limiting with Spring Cloud Gateway](#92-api-routing-edge-jwt-security--redis-rate-limiting-with-spring-cloud-gateway)
    - [9.3 Fault Tolerance (Resilience4j), Centralized Config & W3C Trace Propagation](#93-fault-tolerance-resilience4j-centralized-config--w3c-trace-propagation)
  - [**Chapter 10: Reactive Programming & Event-Driven Streaming**](#chapter-10-reactive-programming--event-driven-streaming)
    - [10.1 Reactive Streams Mental Model (Mono & Flux) & Spring WebFlux](#101-reactive-streams-mental-model-mono--flux--spring-webflux)
    - [10.2 Non-Blocking Relational Persistence with Spring Data R2DBC](#102-non-blocking-relational-persistence-with-spring-data-r2dbc)
    - [10.3 Event-Driven Messaging with Spring Cloud Stream & RabbitMQ](#103-event-driven-messaging-with-spring-cloud-stream--rabbitmq)
    - [10.4 Pub/Sub Event Streaming with Apache Kafka & Reactive Kafka](#104-pubsub-event-streaming-with-apache-kafka--reactive-kafka)
- [**Part 4: Migrations & Mastery**](#part-4-migrations--mastery)
  - [**Chapter 11: Upgrading from Spring Boot 2.x to Spring Boot 3.x**](#chapter-11-upgrading-from-spring-boot-2x-to-spring-boot-3x)
    - [11.1 Spring Boot 3 Milestones, Java 17/21 & javax.* to jakarta.* Migration](#111-spring-boot-3-milestones-java-1721--javax-to-jakarta-migration)
    - [11.2 Spring Security 6, Hibernate 6, Micrometer & Boot 3.1–3.5 Roadmap](#112-spring-security-6-hibernate-6-micrometer--boot-3135-roadmap)
    - [11.3 Automated Migration with OpenRewrite & The 10-Step Upgrade Playbook](#113-automated-migration-with-openrewrite--the-10-step-upgrade-playbook)
  - [**Chapter 12: Mastery Review, Debugging Challenges & Cumulative Capstones**](#chapter-12-mastery-review-debugging-challenges--cumulative-capstones)
    - [12.1 Conceptual & Architectural Review Questions](#121-conceptual--architectural-review-questions)
    - [12.2 Code Pitfall & Debugging Challenges](#122-code-pitfall--debugging-challenges)
    - [12.3 Comprehensive Cumulative Capstone Projects](#123-comprehensive-cumulative-capstone-projects)

---

# Part 0: Zero to Spring Core Foundations

Before touching any framework magic, you need two things:
1. Comfort with the five Java features that Spring Boot relies on in almost every file (Packages, Interfaces, Annotations, Records, and Lambdas/`Optional`).
2. A crystal-clear understanding of the **Spring Core** engine—why Spring was created and what it actually does inside JVM memory when your program starts.

We will build both from scratch using **plain Java** first, and then bring in Spring Core step by step. Every line you see in Part 0 runs right inside IntelliJ IDEA without web servers or databases.

---

## Chapter 0: Core Java Refreshers for Spring Boot

If you already write basic Java (`class`, `int`, `String`, `for`, `if`, `main`), this chapter gives you the exact Java toolkit you need so Spring Boot code never looks like alien syntax.

### 0.1 Packages, Imports & Classpath: How Java Finds Your Code

When a program grows beyond a single `Main.java` file, putting 50 files in one folder creates naming collisions and chaos. Java solves this with **packages**, which are simply namespaces mapped directly to folders on your hard drive.

#### Mental Model: Folders on Disk = Packages in Java

Look at how Java's package declaration matches the folder tree inside IntelliJ IDEA:

```text
my-java-sandbox/
└── src/
    └── main/
        └── java/
            └── com/
                └── example/
                    └── shop/
                        ├── Main.java               <-- package com.example.shop;
                        └── pricing/
                            └── PriceMath.java      <-- package com.example.shop.pricing;
```

Two rules govern packages:
1. **Exact Match Rule:** The `package` statement at line 1 of a `.java` file **must** match its folder path under `src/main/java/`.
2. **Importing Neighbors:** Classes inside the *same* package see each other automatically. To use a class from *another* package (like `PriceMath` from `Main`), you write `import com.example.shop.pricing.PriceMath;`.
3. **Why This Matters Later for Spring Boot:** Spring Boot automatically scans your main package and all *sub-packages* underneath it (for example, putting `Main` in `com.example.shop` lets Spring automatically find classes inside `com.example.shop.pricing`, but *not* inside a sibling folder like `com.other.helper`).

#### What Is the Classpath?

When you click Run in IntelliJ, the compiler turns `.java` files into `.class` bytecode files inside `target/classes/`, and launches the JVM (`java`). The **classpath** is simply the list of folders and `.jar` library archives where the JVM looks to load those `.class` files.

```text
+-------------------------------------------------------------------+
|                        JVM Classpath Search                       |
+-------------------------------------------------------------------+
|  1. Your compiled code:   target/classes/                         |
|  2. Downloaded libraries: ~/.m2/repository/.../*.jar  (via Maven) |
+-------------------------------------------------------------------+
```

#### Hands-On Example: Two Packages Collaborating

Create these two files in a fresh Maven Java project in IntelliJ and run `Main.java`:

```java
// File: src/main/java/com/example/shop/pricing/PriceMath.java
package com.example.shop.pricing;

public class PriceMath {

    public double applyDiscount(double price, double discountPercent) {
        return price - (price * discountPercent / 100.0);
    }
}
```

```java
// File: src/main/java/com/example/shop/Main.java
package com.example.shop;

import com.example.shop.pricing.PriceMath; // Required because PriceMath is in a sub-package

public class Main {
    public static void main(String[] args) {
        PriceMath math = new PriceMath();
        double finalPrice = math.applyDiscount(100.0, 15.0);
        System.out.println("Discounted price: $" + finalPrice);
    }
}
```

**Expected Console Output:**
```text
Discounted price: $85.0
```

#### Section 0.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 0 Exercises:**
> You only need plain Java (no Spring dependencies yet!):
> 1. Open **IntelliJ IDEA** and click **New Project** (or **File -> New -> Project...**).
> 2. Configure the wizard:
>    - **Name:** `java-foundations-lab`
>    - **Language:** `Java`
>    - **Build system:** `Maven`
>    - **JDK:** `21` (or your installed JDK 17–25)
>    - **Advanced Settings -> GroupId:** `com.example`
>    - **ArtifactId:** `java-foundations-lab`
> 3. Click **Create**. Open `pom.xml` and verify `<maven.compiler.source>21</maven.compiler.source>` and `<maven.compiler.target>21</maven.compiler.target>` (if different, set to `21` and click the **Maven Reload** icon `M` with refresh arrows at top-right).
> 4. Right-click `src/main/java` -> **New -> Package** to create packages (e.g., `com.example.lab01`), then right-click the package -> **New -> Java Class**.
> 5. Click the green **Play** icon next to `public static void main(String[] args)` to run!

**Exercise 0.1.1 — Cross-Package Greeter**
Create a class `GreetingHelper` inside package `com.example.lab01.util` with a method `String formatWelcome(String name)` returning `"Welcome, <name>!"`. Create `App` inside `com.example.lab01` that imports `GreetingHelper`, calls it, and prints the greeting.
*Expected output:* `Welcome, Alice!`

**Exercise 0.1.2 — Diagnosing a Package Mismatch**
Without changing the folder path of `GreetingHelper` (`src/main/java/com/example/lab01/util/GreetingHelper.java`), try mentally or in IntelliJ changing line 1 to `package com.example.wrong;`. What compiler error does IntelliJ report, and how does Maven/Java enforce folder-to-package alignment?

##### Answers — Section 0.1

<details>
<summary>Solution: Exercise 0.1.1 — Cross-Package Greeter</summary>

```java
// File: src/main/java/com/example/lab01/util/GreetingHelper.java
package com.example.lab01.util;

public class GreetingHelper {
    public String formatWelcome(String name) {
        return "Welcome, " + name + "!";
    }
}
```

```java
// File: src/main/java/com/example/lab01/App.java
package com.example.lab01;

import com.example.lab01.util.GreetingHelper;

public class App {
    public static void main(String[] args) {
        GreetingHelper helper = new GreetingHelper();
        System.out.println(helper.formatWelcome("Alice"));
    }
}
```

**Expected Output:**
```text
Welcome, Alice!
```
</details>

<details>
<summary>Solution: Exercise 0.1.2 — Diagnosing a Package Mismatch</summary>

IntelliJ immediately underlines the package declaration in red with:
`Package name 'com.example.wrong' does not correspond to the file path 'com.example.lab01.util'` (and `javac` emits a class-loading failure at runtime or build warning because bytecode location `com/example/wrong/GreetingHelper.class` wouldn't match `import com.example.lab01.util.GreetingHelper`). Moving the file into `com/example/wrong/` or fixing the `package` declaration back to `com.example.lab01.util` resolves it.
</details>

---

### 0.2 Interfaces & Loose Coupling: The Secret Behind Swappable Code

Spring Boot relies heavily on **Java Interfaces**. Why? Because an interface separates **what a component does** (the contract) from **how it does it** (the implementation).

#### The Wall Outlet Analogy

Think of a standard electrical wall outlet in your home:
- The **wall outlet specification** is an **Interface** (`230V AC / 3 prongs`).
- A **toaster**, a **laptop charger**, and a **lamp** are different **Implementations** of that outlet plug.
- Because your house wires to the *outlet interface* rather than soldering a toaster permanently into the wall, you can unplug the toaster and plug in a lamp anytime without tearing down the drywall!

```text
Tight Coupling (Hardcoded Concrete Class):
+------------------+         hardcoded         +------------------+
|  AlertManager    | ------------------------> |   EmailSender    |
+------------------+   new EmailSender()       +------------------+
(To switch to SMS, you MUST rewrite AlertManager!)

Loose Coupling (Programming to an Interface):
+------------------+       depends on          +------------------+
|  AlertManager    | ------------------------> | <<interface>>    |
+------------------+                           |  MessageSender   |
                                               +------------------+
                                                    ▲        ▲
                                        implements  │        │ implements
                                      +-------------+        +-------------+
                                      │                                    │
                            +------------------+                 +------------------+
                            |   EmailSender    |                 |    SmsSender     |
                            +------------------+                 +------------------+
```

#### Hands-On Example: Swapping Implementations Without Editing the Caller

Create these files inside `com.example.shop.notify` and run `Main`:

```java
// File: src/main/java/com/example/shop/notify/MessageSender.java
package com.example.shop.notify;

// The contract: ANY sender must know how to send a message
public interface MessageSender {
    void send(String recipient, String text);
}
```

```java
// File: src/main/java/com/example/shop/notify/EmailSender.java
package com.example.shop.notify;

public class EmailSender implements MessageSender {
    @Override
    public void send(String recipient, String text) {
        System.out.println("[EMAIL] To: " + recipient + " | Body: " + text);
    }
}
```

```java
// File: src/main/java/com/example/shop/notify/SmsSender.java
package com.example.shop.notify;

public class SmsSender implements MessageSender {
    @Override
    public void send(String recipient, String text) {
        System.out.println("[SMS]   To: " + recipient + " | Text: " + text);
    }
}
```

```java
// File: src/main/java/com/example/shop/notify/AlertManager.java
package com.example.shop.notify;

public class AlertManager {
    // Depends ONLY on the interface, NOT EmailSender or SmsSender!
    private final MessageSender sender;

    public AlertManager(MessageSender sender) {
        this.sender = sender;
    }

    public void notifyOrderShipped(String customer) {
        sender.send(customer, "Your package has shipped!");
    }
}
```

```java
// File: src/main/java/com/example/shop/notify/Main.java
package com.example.shop.notify;

public class Main {
    public static void main(String[] args) {
        // Plug in EmailSender
        AlertManager emailAlerts = new AlertManager(new EmailSender());
        emailAlerts.notifyOrderShipped("alice@example.com");

        // Swap to SmsSender WITHOUT changing a single line inside AlertManager!
        AlertManager smsAlerts = new AlertManager(new SmsSender());
        smsAlerts.notifyOrderShipped("+1-555-0199");
    }
}
```

**Expected Console Output:**
```text
[EMAIL] To: alice@example.com | Body: Your package has shipped!
[SMS]   To: +1-555-0199 | Text: Your package has shipped!
```

Notice how `AlertManager` didn't change at all! This exact mechanism is what allows Spring Boot to inject a real database saver in production or a fake in-memory saver during tests.

#### Section 0.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.2:**
> Reuse your `java-foundations-lab` Maven project. Right-click `src/main/java` -> **New -> Package** (`com.example.lab02`), then create each interface/class via **New -> Java Class** (choose **Interface** in the popup for interfaces). Click the green **Play** icon in `Main.java`.

**Exercise 0.2.1 — Discount Strategy Interface**
Create an interface `DiscountPolicy` with one method `double apply(double price)`. Create two implementations:
1. `FlatTenOff` (subtracts `10.0`, minimum `0.0`).
2. `HalfPrice` (returns `price * 0.5`).
Create a `ReceiptCalculator` class accepting `DiscountPolicy` in its constructor and a `Main` class that runs both policies on `$50.0`.
*Expected output:* `Flat $10 off: $40.0` and `Half price: $25.0`.

**Exercise 0.2.2 — Anonymous Fake Implementation for Testing**
Using the `MessageSender` interface from the example above, pass a tiny anonymous or lambda implementation into `AlertManager` inside `main()` that counts how many messages were sent (or prints `[FAKE] Captured: ...`) without using `EmailSender` or `SmsSender`.

##### Answers — Section 0.2

<details>
<summary>Solution: Exercise 0.2.1 — Discount Strategy Interface</summary>

```java
// File: src/main/java/com/example/lab02/DiscountPolicy.java
package com.example.lab02;

public interface DiscountPolicy {
    double apply(double price);
}
```

```java
// File: src/main/java/com/example/lab02/FlatTenOff.java
package com.example.lab02;

public class FlatTenOff implements DiscountPolicy {
    @Override
    public double apply(double price) {
        return Math.max(0.0, price - 10.0);
    }
}
```

```java
// File: src/main/java/com/example/lab02/HalfPrice.java
package com.example.lab02;

public class HalfPrice implements DiscountPolicy {
    @Override
    public double apply(double price) {
        return price * 0.5;
    }
}
```

```java
// File: src/main/java/com/example/lab02/ReceiptCalculator.java
package com.example.lab02;

public class ReceiptCalculator {
    private final DiscountPolicy policy;

    public ReceiptCalculator(DiscountPolicy policy) {
        this.policy = policy;
    }

    public double checkoutTotal(double originalPrice) {
        return policy.apply(originalPrice);
    }
}
```

```java
// File: src/main/java/com/example/lab02/Main.java
package com.example.lab02;

public class Main {
    public static void main(String[] args) {
        ReceiptCalculator flatCalc = new ReceiptCalculator(new FlatTenOff());
        ReceiptCalculator halfCalc = new ReceiptCalculator(new HalfPrice());

        System.out.println("Flat $10 off: $" + flatCalc.checkoutTotal(50.0));
        System.out.println("Half price: $" + halfCalc.checkoutTotal(50.0));
    }
}
```

**Expected Output:**
```text
Flat $10 off: $40.0
Half price: $25.0
```
</details>

<details>
<summary>Solution: Exercise 0.2.2 — Fake Implementation</summary>

```java
// File: src/main/java/com/example/lab02/FakeTestMain.java
package com.example.lab02;

import com.example.shop.notify.AlertManager;
import com.example.shop.notify.MessageSender;

public class FakeTestMain {
    public static void main(String[] args) {
        MessageSender fakeSender = new MessageSender() {
            @Override
            public void send(String recipient, String text) {
                System.out.println("[FAKE TEST] Would have sent to " + recipient + ": " + text);
            }
        };

        AlertManager manager = new AlertManager(fakeSender);
        manager.notifyOrderShipped("test-user@local");
    }
}
```

**Expected Output:**
```text
[FAKE TEST] Would have sent to test-user@local: Your package has shipped!
```
</details>

---

### 0.3 Java Annotations & Reflection: Sticky Notes That Frameworks Read

Open any Spring Boot project and you immediately see `@` symbols everywhere (`@Service`, `@Bean`, `@GetMapping`). Beginners often assume annotations magically execute code on their own. **They don't.**

#### What Does an Annotation Actually Do?

Think of a Java annotation as a **colored sticky note** attached to a class, field, or method:
- A sticky note saying `"PRIORITY"` stuck on a cardboard box **does nothing by itself**. The box doesn't sprout legs!
- An **external worker** (the Java compiler, or a framework like Spring) walks into the warehouse, reads the sticky notes using **Java Reflection**, and decides what special action to take.

```text
+------------------------------------------------------------------------+
|  Step 1: You attach metadata in source code (@interface sticky note)   |
|          @RunMe(times = 2)                                             |
|          public void sayHi() { ... }                                   |
+------------------------------------------------------------------------+
                                    │
                                    ▼  (javac preserves RUNTIME annotations)
+------------------------------------------------------------------------+
|  Step 2: External Scanner (Java Reflection) inspects compiled classes  |
|          if (method.isAnnotationPresent(RunMe.class)) {                |
|              // Reads "times = 2" and calls method twice!              |
|          }                                                             |
+------------------------------------------------------------------------+
```

#### Defining Your Own Annotation (`@interface`)

Every custom annotation uses two essential **meta-annotations** (annotations on annotations):
1. **`@Target`**: Where are you allowed to stick this note?
   - `ElementType.TYPE`: Classes, interfaces, enums, or records.
   - `ElementType.METHOD`: Methods.
   - `ElementType.FIELD`: Instance variables.
   - `ElementType.PARAMETER`: Method/constructor parameters.
2. **`@Retention`**: How long does the sticky note survive?
   - `RetentionPolicy.SOURCE`: Compiler checks it and throws it away (e.g., `@Override`). Not in `.class` files.
   - `RetentionPolicy.CLASS`: Saved in `.class` files, ignored by JVM at runtime.
   - `RetentionPolicy.RUNTIME`: Kept inside JVM memory so frameworks (and your own Reflection code!) can inspect it while the program runs. **Almost every Spring annotation uses `RetentionPolicy.RUNTIME`.**

#### Hands-On Example: Building a Mini Annotation Runner in Plain Java

Let's prove how Spring discovers annotations under the hood—using only 30 lines of plain Java!

```java
// File: src/main/java/com/example/shop/meta/RunTask.java
package com.example.shop.meta;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)           // Can ONLY be placed on methods
@Retention(RetentionPolicy.RUNTIME)   // Survives into JVM runtime memory!
public @interface RunTask {
    int times() default 1;            // Optional parameter with a default value
    String label() default "TASK";
}
```

```java
// File: src/main/java/com/example/shop/meta/DailyJobs.java
package com.example.shop.meta;

public class DailyJobs {

    @RunTask(times = 2, label = "CLEANUP")
    public void cleanTempFiles() {
        System.out.println("  -> Cleaning temporary files...");
    }

    // No annotation here: the scanner will ignore this method!
    public void helperMethod() {
        System.out.println("  -> Helper method (should not auto-run)");
    }

    @RunTask(label = "REPORT") // Uses default times = 1
    public void printSummary() {
        System.out.println("  -> Printing daily summary!");
    }
}
```

```java
// File: src/main/java/com/example/shop/meta/AnnotationScannerMain.java
package com.example.shop.meta;

import java.lang.reflect.Method;

public class AnnotationScannerMain {
    public static void main(String[] args) throws Exception {
        DailyJobs jobs = new DailyJobs();

        // Java Reflection: inspect all declared methods of DailyJobs at runtime
        for (Method method : DailyJobs.class.getDeclaredMethods()) {
            if (method.isAnnotationPresent(RunTask.class)) {
                RunTask note = method.getAnnotation(RunTask.class);
                System.out.println("Found @RunTask [" + note.label() + "] -> running " + note.times() + "x");
                for (int i = 0; i < note.times(); i++) {
                    method.invoke(jobs); // Dynamically calls the method!
                }
            }
        }
    }
}
```

**Expected Console Output:**
```text
Found @RunTask [CLEANUP] -> running 2x
  -> Cleaning temporary files...
  -> Cleaning temporary files...
Found @RunTask [REPORT] -> running 1x
  -> Printing daily summary!
```

*Look at what you just built:* A tiny framework engine! Whenever you see `@Component`, `@Bean`, or `@GetMapping` later in Spring Boot, remember there is no magic—Spring simply scans classes via Reflection just like those 10 lines above.

#### Section 0.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.3:**
> Reuse `java-foundations-lab`. Create package `com.example.lab03`. When creating an annotation in IntelliJ, right-click package -> **New -> Java Class** -> select **Annotation** in the dropdown! Run `main()` via the green Play button.

**Exercise 0.3.1 — Custom `@AuthorInfo` Class Annotation**
Create a `RUNTIME` annotation `@AuthorInfo` targeting `ElementType.TYPE` with two elements: `String name()` and `int version() default 1`. Apply `@AuthorInfo(name = "YourName", version = 2)` to a class `InvoiceCalculator` and write a `main()` method that reads and prints the author name and version via Reflection.

**Exercise 0.3.2 — What Happens with `RetentionPolicy.SOURCE`?**
Take your working code from Exercise 0.3.1 and temporarily change `@Retention(RetentionPolicy.RUNTIME)` to `@Retention(RetentionPolicy.SOURCE)`. Run `main()` again. What happens, and why would a Spring annotation break if marked `SOURCE`?

##### Answers — Section 0.3

<details>
<summary>Solution: Exercise 0.3.1 — Custom @AuthorInfo Class Annotation</summary>

```java
// File: src/main/java/com/example/lab03/AuthorInfo.java
package com.example.lab03;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface AuthorInfo {
    String name();
    int version() default 1;
}
```

```java
// File: src/main/java/com/example/lab03/InvoiceCalculator.java
package com.example.lab03;

@AuthorInfo(name = "Pushkar", version = 2)
public class InvoiceCalculator {
}
```

```java
// File: src/main/java/com/example/lab03/MetaReaderMain.java
package com.example.lab03;

public class MetaReaderMain {
    public static void main(String[] args) {
        Class<InvoiceCalculator> clazz = InvoiceCalculator.class;
        if (clazz.isAnnotationPresent(AuthorInfo.class)) {
            AuthorInfo info = clazz.getAnnotation(AuthorInfo.class);
            System.out.println("Author: " + info.name() + ", Version: " + info.version());
        } else {
            System.out.println("No @AuthorInfo found at runtime!");
        }
    }
}
```

**Expected Output:**
```text
Author: Pushkar, Version: 2
```
</details>

<details>
<summary>Solution: Exercise 0.3.2 — RetentionPolicy.SOURCE Effect</summary>

When changed to `RetentionPolicy.SOURCE`, the compiler discards `@AuthorInfo` before creating `.class` files. At runtime, `clazz.isAnnotationPresent(AuthorInfo.class)` returns `false`, printing `"No @AuthorInfo found at runtime!"`. Any Spring annotation marked `SOURCE` would be completely invisible to Spring when your app starts up!
</details>

---

### 0.4 Java 17+ Records & Text Blocks: Clean Data Carriers

Backend apps spend most of their time carrying small bundles of data from one place to another—a user's name and email, a product's title and price, or a configuration block.

#### The Boilerplate Problem vs. Java Records

Before Java 16/17, holding three immutable fields required writing ~45 lines of repetitive ceremony (private final fields, constructor, getters, `equals()`, `hashCode()`, `toString()`):

```text
Traditional JavaBean POJO (45+ lines):        Modern Java Record (1 line!):
+-------------------------------------+       +-----------------------------------------+
| public class BookInfo {             |       | public record BookInfo(                 |
|   private final String title;       |       |     String title,                       |
|   private final double price;       |  ==>  |     double price                        |
|   // Constructor                    |       | ) {}                                    |
|   // getTitle(), getPrice()         |       |                                         |
|   // equals(), hashCode()           |       | Compiler auto-generates EVERYTHING!     |
|   // toString()                     |       +-----------------------------------------+
| }                                   |
+-------------------------------------+
```

#### Five Key Rules of Java Records

1. **Implicitly `final` & Immutable:** Every component (`title`, `price`) is `private final`. You cannot change a record's fields after creating it, and a record cannot extend another class (though it can implement interfaces).
2. **Accessors Have NO `get` Prefix:** Call `book.title()` and `book.price()`, **not** `book.getTitle()`.
3. **Value-Based `equals()`, `hashCode()`, and `toString()`:** Two records with identical values are automatically equal (`b1.equals(b2)` is `true`).
4. **Compact Constructors for Validation & Cleanup:** You can add validation inside a record without repeating the parameter list or field assignments (`this.title = title` happens automatically at the end of the compact constructor!).
5. **Text Blocks (`"""..."""`, Java 15+):** Multi-line strings without ugly `\n` or `+` concatenation—super handy later when we write JSON payloads and SQL queries!

#### Hands-On Example: Records, Compact Constructors & Text Blocks

```java
// File: src/main/java/com/example/shop/model/ProductItem.java
package com.example.shop.model;

// 1-line immutable data carrier with built-in compact constructor validation
public record ProductItem(String sku, String title, double price) {

    // Compact constructor: omits parameter list!
    public ProductItem {
        if (sku == null || sku.isBlank()) {
            throw new IllegalArgumentException("SKU cannot be blank");
        }
        if (price <= 0) {
            throw new IllegalArgumentException("Price must be positive, got: " + price);
        }
        // Normalize data before Java assigns fields automatically
        sku = sku.trim().toUpperCase();
        title = title.trim();
    }
}
```

```java
// File: src/main/java/com/example/shop/model/RecordDemoMain.java
package com.example.shop.model;

public class RecordDemoMain {
    public static void main(String[] args) {
        ProductItem item1 = new ProductItem("  kb-101 ", "  Mechanical Keyboard ", 129.99);
        ProductItem item2 = new ProductItem("KB-101", "Mechanical Keyboard", 129.99);

        System.out.println("SKU accessor: " + item1.sku());
        System.out.println("Auto toString: " + item1);
        System.out.println("Equal by value? " + item1.equals(item2));

        // Java 15+ Text Block (great for clean multi-line output / JSON / SQL later)
        String receiptTemplate = """
                === ITEM RECEIPT ===
                SKU   : %s
                Title : %s
                Price : $%.2f
                """.formatted(item1.sku(), item1.title(), item1.price());

        System.out.println(receiptTemplate);

        // Demonstrating compact constructor validation
        try {
            new ProductItem("KB-999", "Broken Item", -5.0);
        } catch (IllegalArgumentException ex) {
            System.out.println("Caught validation error: " + ex.getMessage());
        }
    }
}
```

**Expected Console Output:**
```text
SKU accessor: KB-101
Auto toString: ProductItem[sku=KB-101, title=Mechanical Keyboard, price=129.99]
Equal by value? true
=== ITEM RECEIPT ===
SKU   : KB-101
Title : Mechanical Keyboard
Price : $129.99

Caught validation error: Price must be positive, got: -5.0
```

#### Section 0.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.4:**
> Reuse `java-foundations-lab`. Create package `com.example.lab04`. Right-click package -> **New -> Java Class** -> select **Record** in the IntelliJ popup! Run `main()` with the green Play button.

**Exercise 0.4.1 — `CustomerContact` Record with Normalization**
Create a record `CustomerContact(String fullName, String email)` with a compact constructor that:
1. Throws `IllegalArgumentException` if `fullName` is null/blank or `email` doesn't contain `"@"`.
2. Automatically trims and lowercases `email`.
Verify in `main()` that two instances created as `("Ada", "  ADA@MAIL.COM ")` and `("Ada", "ada@mail.com")` return `true` for `.equals()`.

**Exercise 0.4.2 — Custom Method Inside a Record + Text Block**
Records can also have helper methods! Add a method `String formattedCard()` inside a `MovieTicket(String movie, String seat, double price)` record that returns a neat multi-line Text Block summary, and print it from `main()`.

##### Answers — Section 0.4

<details>
<summary>Solution: Exercise 0.4.1 — CustomerContact Record</summary>

```java
// File: src/main/java/com/example/lab04/CustomerContact.java
package com.example.lab04;

public record CustomerContact(String fullName, String email) {
    public CustomerContact {
        if (fullName == null || fullName.isBlank()) {
            throw new IllegalArgumentException("fullName is required");
        }
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Valid email containing '@' is required");
        }
        fullName = fullName.trim();
        email = email.trim().toLowerCase();
    }
}
```

```java
// File: src/main/java/com/example/lab04/ContactDemoMain.java
package com.example.lab04;

public class ContactDemoMain {
    public static void main(String[] args) {
        CustomerContact c1 = new CustomerContact("Ada", "  ADA@MAIL.COM ");
        CustomerContact c2 = new CustomerContact("Ada", "ada@mail.com");

        System.out.println("c1: " + c1);
        System.out.println("c1.equals(c2): " + c1.equals(c2));
    }
}
```

**Expected Output:**
```text
c1: CustomerContact[fullName=Ada, email=ada@mail.com]
c1.equals(c2): true
```
</details>

<details>
<summary>Solution: Exercise 0.4.2 — MovieTicket with Text Block Method</summary>

```java
// File: src/main/java/com/example/lab04/MovieTicket.java
package com.example.lab04;

public record MovieTicket(String movie, String seat, double price) {
    public String formattedCard() {
        return """
                +---------------------------+
                | MOVIE : %-17s |
                | SEAT  : %-17s |
                | PRICE : $%-16.2f |
                +---------------------------+
                """.formatted(movie, seat, price);
    }
}
```

```java
// File: src/main/java/com/example/lab04/TicketMain.java
package com.example.lab04;

public class TicketMain {
    public static void main(String[] args) {
        MovieTicket ticket = new MovieTicket("Interstellar", "B-12", 14.50);
        System.out.print(ticket.formattedCard());
    }
}
```

**Expected Output:**
```text
+---------------------------+
| MOVIE : Interstellar      |
| SEAT  : B-12              |
| PRICE : $14.50            |
+---------------------------+
```
</details>

---

### 0.5 Lambdas, Method References & `Optional`: Modern Java Glue

Modern Spring Boot 3 APIs use **Lambda expressions**, **Method References (`::`)**, and **`Optional<T>`** everywhere—from configuring security rules (`http -> http...`) to searching collections and handling missing items without `NullPointerException`.

#### 1. Lambdas: Compact Implementations of Single-Method Interfaces

Whenever an interface has **exactly one abstract method** (called a Functional Interface), you don't need a whole class file or anonymous block—you can pass a **lambda**:

```text
Verbose Anonymous Class:                     Clean Lambda Expression:
new PriceRule() {                            (price) -> price * 0.9
    @Override
    public double apply(double price) {
        return price * 0.9;
    }
}
```

#### 2. Method References (`::`)

If a lambda only forwards its input straight to an existing method, `Class::method` or `instance::method` makes it even shorter:
- `s -> s.toUpperCase()` becomes `String::toUpperCase`
- `x -> System.out.println(x)` becomes `System.out::println`

#### 3. `Optional<T>`: Safe Boxes for "Maybe Missing" Results

Returning `null` when an item isn't found leads to infamous `NullPointerException` crashes. `Optional<T>` is a wrapper box that forces the caller to explicitly handle the "not found" case:

```text
Optional<String> box:
+-------------------+       +-------------------+
|   Optional.of     |       |  Optional.empty() |
|    [ "Alice" ]    |       |    [  empty   ]   |
+-------------------+       +-------------------+
        │                             │
        └───────── .orElse("Guest") ──┴──> returns "Alice" if present, "Guest" if empty!
        └───────── .orElseThrow(...)  ───> returns "Alice" if present, throws exception if empty!
```

#### Hands-On Example: Lambdas, Streams & `Optional` Together

```java
// File: src/main/java/com/example/shop/glue/ModernJavaMain.java
package com.example.shop.glue;

import java.util.List;
import java.util.Map;
import java.util.Optional;

public class ModernJavaMain {

    private static final Map<Long, String> USERS = Map.of(
            1L, "alice",
            2L, "bob"
    );

    public static Optional<String> findUsernameById(Long id) {
        // ofNullable safely returns Optional.empty() when id is missing
        return Optional.ofNullable(USERS.get(id));
    }

    public static void main(String[] args) {
        // 1. Optional safe handling with lambda + method reference
        String user1 = findUsernameById(1L)
                .map(String::toUpperCase)      // Method reference!
                .orElse("UNKNOWN");
        System.out.println("User 1: " + user1);

        String missing = findUsernameById(99L)
                .orElse("GUEST");
        System.out.println("User 99: " + missing);

        // 2. Streams + Lambdas filtering and transforming a list
        List<String> names = List.of("alice", "alex", "bob", "charlie");
        List<String> aNames = names.stream()
                .filter(name -> name.startsWith("a")) // Lambda Predicate
                .map(String::toUpperCase)             // Method reference Function
                .toList();
        System.out.println("Filtered A-names: " + aNames);
    }
}
```

**Expected Console Output:**
```text
User 1: ALICE
User 99: GUEST
Filtered A-names: [ALICE, ALEX]
```

#### Section 0.5 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.5:**
> Reuse `java-foundations-lab`. Create package `com.example.lab05`, create your `.java` file, and run `main()` with IntelliJ's green Play button.

**Exercise 0.5.1 — Safe Lookup with `orElseThrow`**
Write a method `Optional<Double> findPrice(String item)` backed by a `Map.of("laptop", 999.0, "mouse", 29.0)`. In `main()`, look up `"laptop"` (printing its price) and `"tablet"` using `.orElseThrow(() -> new IllegalArgumentException("Item not found"))`, catching the exception and printing its message.

**Exercise 0.5.2 — Stream Pipeline with Lambda & Method Reference**
Given `List<String> rawEmails = List.of("  ALICE@EX.COM ", "bob@ex.com", "invalid-email", " EVE@EX.COM")`, use `.stream()`, `.map(String::trim)`, `.map(String::toLowerCase)`, and `.filter(e -> e.contains("@"))` to collect and print a clean list of valid emails.

##### Answers — Section 0.5

<details>
<summary>Solution: Exercise 0.5.1 — Safe Lookup with orElseThrow</summary>

```java
// File: src/main/java/com/example/lab05/SafePriceLookupMain.java
package com.example.lab05;

import java.util.Map;
import java.util.Optional;

public class SafePriceLookupMain {
    private static final Map<String, Double> PRICES = Map.of(
            "laptop", 999.0,
            "mouse", 29.0
    );

    public static Optional<Double> findPrice(String item) {
        return Optional.ofNullable(PRICES.get(item));
    }

    public static void main(String[] args) {
        double laptopPrice = findPrice("laptop")
                .orElseThrow(() -> new IllegalArgumentException("Item not found"));
        System.out.println("Laptop price: $" + laptopPrice);

        try {
            findPrice("tablet")
                    .orElseThrow(() -> new IllegalArgumentException("Item not found: tablet"));
        } catch (IllegalArgumentException ex) {
            System.out.println("Handled safely: " + ex.getMessage());
        }
    }
}
```

**Expected Output:**
```text
Laptop price: $999.0
Handled safely: Item not found: tablet
```
</details>

<details>
<summary>Solution: Exercise 0.5.2 — Clean Email Stream Pipeline</summary>

```java
// File: src/main/java/com/example/lab05/EmailCleanerMain.java
package com.example.lab05;

import java.util.List;

public class EmailCleanerMain {
    public static void main(String[] args) {
        List<String> rawEmails = List.of("  ALICE@EX.COM ", "bob@ex.com", "invalid-email", " EVE@EX.COM");

        List<String> cleanEmails = rawEmails.stream()
                .map(String::trim)
                .map(String::toLowerCase)
                .filter(e -> e.contains("@"))
                .toList();

        System.out.println("Valid clean emails: " + cleanEmails);
    }
}
```

**Expected Output:**
```text
Valid clean emails: [alice@ex.com, bob@ex.com, eve@ex.com]
```
</details>

---

## Chapter 1: Spring Core Foundations ("Enough Spring to Know")

Every software framework exists to solve painful problems that hurt earlier developers. Before jumping into Spring Boot's annotations and web servers, you need to understand **Spring Core**—the engine underneath Spring Boot. Once you see how Spring creates, wires, and wraps plain Java objects, Spring Boot will never feel like mysterious black magic.

---

### 1.1 The Plain Java Problem: Tight Coupling & Manual Wiring

Imagine we are building a simple checkout system in plain Java (no web server, no database yet—just console business logic).

#### Problem 1: Hardcoding Dependencies with `new`

A beginner naturally creates helper objects directly inside the class that needs them:

```java
// File: src/main/java/com/example/plain/StripeProcessor.java
package com.example.plain;

public class StripeProcessor {
    public void charge(double amount) {
        System.out.println("[STRIPE] Charged $" + amount);
    }
}
```

```java
// File: src/main/java/com/example/plain/TightCheckoutService.java
package com.example.plain;

public class TightCheckoutService {
    // PROBLEM: Tightly glued to StripeProcessor!
    private final StripeProcessor processor = new StripeProcessor();

    public void checkout(String orderId, double amount) {
        System.out.println("Processing order: " + orderId);
        processor.charge(amount);
    }
}
```

Why is this painful in real projects?
1. **Cannot Swap Providers Easily:** If your company adds PayPal or switches payment providers, you must modify `TightCheckoutService` itself.
2. **Cannot Unit Test Safely:** When testing `TightCheckoutService`, you cannot pass in a harmless fake `PaymentProcessor`—every test calls the hardcoded `StripeProcessor`!

#### Problem 2: Manual Wiring Explosion

Suppose we fix Tight Coupling using an **Interface** (from Section 0.2!) and Constructor Injection in plain Java:

```java
// File: src/main/java/com/example/plain/PaymentProcessor.java
package com.example.plain;

public interface PaymentProcessor {
    void charge(double amount);
}
```

```java
// File: src/main/java/com/example/plain/PaypalProcessor.java
package com.example.plain;

public class PaypalProcessor implements PaymentProcessor {
    @Override
    public void charge(double amount) {
        System.out.println("[PAYPAL] Charged $" + amount);
    }
}
```

```java
// File: src/main/java/com/example/plain/ReceiptPrinter.java
package com.example.plain;

public class ReceiptPrinter {
    public void print(String orderId, double amount) {
        System.out.println("[RECEIPT] Order " + orderId + " paid: $" + amount);
    }
}
```

```java
// File: src/main/java/com/example/plain/CleanCheckoutService.java
package com.example.plain;

public class CleanCheckoutService {
    private final PaymentProcessor processor;
    private final ReceiptPrinter printer;

    // Constructor Injection: dependencies are handed in from the outside!
    public CleanCheckoutService(PaymentProcessor processor, ReceiptPrinter printer) {
        this.processor = processor;
        this.printer = printer;
    }

    public void checkout(String orderId, double amount) {
        processor.charge(amount);
        printer.print(orderId, amount);
    }
}
```

```java
// File: src/main/java/com/example/plain/PlainWiringMain.java
package com.example.plain;

public class PlainWiringMain {
    public static void main(String[] args) {
        // Works great for 3 classes...
        PaymentProcessor processor = new PaypalProcessor();
        ReceiptPrinter printer = new ReceiptPrinter();
        CleanCheckoutService service = new CleanCheckoutService(processor, printer);

        service.checkout("ORD-101", 49.99);
    }
}
```

**Expected Console Output:**
```text
[PAYPAL] Charged $49.99
[RECEIPT] Order ORD-101 paid: $49.99
```

For 3 classes, `main()` is clean. Now imagine a real production app with **150 classes**:

```text
What happens to main() in a 150-class plain Java app:
================================================================================
var a = new ConfigLoader();
var b = new MetricsClient(a);
var c = new RetryPolicy(a, b);
var d = new HttpSender(c, b);
var e = new OrderValidator(a);
var f = new OrderService(d, e, new AuditService(b, c), new TaxEngine(a));
... 200 lines of manual "new" spaghetti before the app does ONE useful thing! ...
================================================================================
```

#### Historical Context: Why Classic J2EE Failed Before Spring

In the early 2000s, Java's official enterprise framework (**J2EE / EJBs**) tried to manage dependencies and enterprise plumbing, but forced every business class to split into 3 files, implement heavy framework interfaces, write thousands of lines of XML, and deploy to slow 10-minute commercial servers.

In 2002, **Rod Johnson** demonstrated that regular, lightweight Java classes (**POJOs — Plain Old Java Objects**) could be wired together automatically by a tiny container. That idea became the **Spring Framework**.

#### Section 1.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.1:**
> Still plain Java! Reuse `java-foundations-lab` (or create a package `com.example.lab11`). Create interfaces and classes with **New -> Java Class** and run `main()` with IntelliJ's green Play button.

**Exercise 1.1.1 — Refactoring a Tightly Coupled `OrderNotifier`**
Create a tightly coupled class that creates `new ConsoleLogger()` inside itself. Then refactor it to accept a `Logger` interface via its constructor, and in `main()`, pass two implementations: `ConsoleLogger` (`[CONSOLE] ...`) and `SilentLogger` (prints nothing or `[SILENT] Ignored`).

**Exercise 1.1.2 — Manual Dependency Graph Practice**
Build a 3-class plain Java chain: `InventoryChecker` -> `ShippingCalculator` -> `StorefrontService`. Wire all three inside `main()` using constructor injection and call `storefrontService.placeOrder("Laptop", 1)`.

##### Answers — Section 1.1

<details>
<summary>Solution: Exercise 1.1.1 — Loose Coupling with Logger Interface</summary>

```java
// File: src/main/java/com/example/lab11/SimpleLogger.java
package com.example.lab11;

public interface SimpleLogger {
    void log(String msg);
}
```

```java
// File: src/main/java/com/example/lab11/ConsoleLogger.java
package com.example.lab11;

public class ConsoleLogger implements SimpleLogger {
    @Override
    public void log(String msg) {
        System.out.println("[CONSOLE] " + msg);
    }
}
```

```java
// File: src/main/java/com/example/lab11/SilentLogger.java
package com.example.lab11;

public class SilentLogger implements SimpleLogger {
    @Override
    public void log(String msg) {
        System.out.println("[SILENT] Suppressed message (" + msg.length() + " chars)");
    }
}
```

```java
// File: src/main/java/com/example/lab11/OrderNotifier.java
package com.example.lab11;

public class OrderNotifier {
    private final SimpleLogger logger;

    public OrderNotifier(SimpleLogger logger) {
        this.logger = logger;
    }

    public void notifyPlaced(String orderId) {
        logger.log("Order placed: " + orderId);
    }
}
```

```java
// File: src/main/java/com/example/lab11/Exercise111Main.java
package com.example.lab11;

public class Exercise111Main {
    public static void main(String[] args) {
        new OrderNotifier(new ConsoleLogger()).notifyPlaced("ORD-1");
        new OrderNotifier(new SilentLogger()).notifyPlaced("ORD-2");
    }
}
```

**Expected Output:**
```text
[CONSOLE] Order placed: ORD-1
[SILENT] Suppressed message (19 chars)
```
</details>

<details>
<summary>Solution: Exercise 1.1.2 — 3-Class Manual Wiring</summary>

```java
// File: src/main/java/com/example/lab11/StorefrontMain.java
package com.example.lab11;

class InventoryChecker {
    public boolean inStock(String item) {
        return true;
    }
}

class ShippingCalculator {
    public double calculateFee(int qty) {
        return qty * 5.0;
    }
}

class StorefrontService {
    private final InventoryChecker inventory;
    private final ShippingCalculator shipping;

    public StorefrontService(InventoryChecker inventory, ShippingCalculator shipping) {
        this.inventory = inventory;
        this.shipping = shipping;
    }

    public void placeOrder(String item, int qty) {
        if (inventory.inStock(item)) {
            System.out.println("Ordered " + qty + "x " + item + " (Shipping: $" + shipping.calculateFee(qty) + ")");
        }
    }
}

public class StorefrontMain {
    public static void main(String[] args) {
        InventoryChecker inv = new InventoryChecker();
        ShippingCalculator ship = new ShippingCalculator();
        StorefrontService storefront = new StorefrontService(inv, ship);
        storefront.placeOrder("Laptop", 2);
    }
}
```

**Expected Output:**
```text
Ordered 2x Laptop (Shipping: $10.0)
```
</details>

---

### 1.2 Inversion of Control (IoC), Dependency Injection & `ApplicationContext`

Now let's bring in **Spring Core** itself! No web server, no database—just Spring's object factory running inside a normal `main()` method so you can see every gear turn.

#### Inversion of Control (IoC): The Restaurant Analogy

- **Traditional Control (Cooking at Home):** You buy the stove, chop onions, cook, and wash dishes. Your `main()` method builds every object manually.
- **Inversion of Control (Going to a Restaurant):** You sit down and say what you want. The restaurant owns the kitchen, instantiates the ingredients, cooks, and hands the finished dish to you.

**Dependency Injection (DI)** is *how* Spring delivers those dishes: instead of your class calling `new ReceiptPrinter()`, Spring creates `ReceiptPrinter` and **injects** it into your class's constructor automatically!

```text
Traditional Control (You write all 'new' calls):
  main() ──creates──> ReceiptPrinter ──passed to──> CheckoutService

Inversion of Control (Spring Container owns creation & wiring):
  +------------------------------------------------------------------+
  |             Spring ApplicationContext (IoC Container)            |
  |                                                                  |
  |   1. Scans @Component classes                                    |
  |   2. Instantiates [ ReceiptPrinter ]                             |
  |   3. Instantiates [ PaypalProcessor ]                            |
  |   4. Sees CheckoutService needs (PaymentProcessor, ReceiptPrinter)
  |   5. Automatically calls new CheckoutService(paypal, printer)!   |
  +------------------------------------------------------------------+
                                 │
                                 ▼
                  context.getBean(CheckoutService.class)
```

#### What Is a Spring Bean & `ApplicationContext`?

- **Spring Bean:** Not a special magic keyword! A Spring Bean is simply a **regular Java object** that was created, wired, and managed by Spring instead of by your own `new` keyword.
- **`ApplicationContext`:** The Java interface representing the Spring IoC container—think of it as a smart HashMap + Dependency Graph Builder holding all your beans by name and type.

#### Constructor Injection vs. Field Injection (Why `@Autowired` on Fields Is Discouraged)

Spring supports injecting dependencies into constructors, setter methods, or directly into private fields:

```java
// 1. RECOMMENDED: Constructor Injection (Notice: NO @Autowired needed if there is 1 constructor!)
public class GoodCheckoutService {
    private final PaymentProcessor processor; // 'final' guarantees immutability!

    public GoodCheckoutService(PaymentProcessor processor) {
        this.processor = processor;
    }
}

// 2. ANTI-PATTERN: Field Injection
public class BadCheckoutService {
    @Autowired // Hides dependencies, CANNOT be final, breaks plain 'new BadCheckoutService(fake)' tests!
    private PaymentProcessor processor;
}
```

Why senior Java engineers always prefer **Constructor Injection**:
1. **Immutability:** Fields can be `private final`—once constructed, dependencies never become `null` or change mid-flight.
2. **Zero-Spring Unit Testing:** You can run `new GoodCheckoutService(fakeProcessor)` in a 2ms plain JUnit test without starting Spring!
3. **Fail-Fast Circular Dependency Detection:** If `ClassA` needs `ClassB` and `ClassB` needs `ClassA`, Spring catches the cycle immediately on startup instead of hiding it.

#### Two Ways to Register Beans in Spring

1. **Automatic Component Scanning (`@Component` + `@ComponentScan`):**
   Put `@Component` on classes **you wrote**. Spring scans your package and registers them automatically.
2. **Explicit Factory Methods (`@Configuration` + `@Bean`):**
   When you want Spring to manage a class **you didn't write** (e.g., `java.time.Clock` from the JDK, or a library class from a `.jar` file where you can't edit the source code to add `@Component`), you write a `@Configuration` class with `@Bean` methods!

#### Resolving Multiple Implementations: `@Primary` & `@Qualifier`

What happens if Spring finds **two** classes implementing `PaymentProcessor` (`StripeProcessor` and `PaypalProcessor`)?
Spring throws `NoUniqueBeanDefinitionException` because it doesn't know which one to pick! You solve this cleanly in two ways:
- **`@Primary`**: Marks one bean as the default winner whenever no preference is specified.
- **`@Qualifier("beanName")`**: Placed on a constructor parameter to explicitly request a specific implementation by bean name!

#### Hands-On Example: Running Real Spring Core (`ApplicationContext`) in IntelliJ

Let's run real Spring Core without Spring Boot yet! Add **one single dependency** (`spring-context`) to a Maven `pom.xml`:

```xml
<!-- File: pom.xml (Minimal Spring Core Maven Project) -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>spring-core-lab</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>6.2.7</version>
        </dependency>
    </dependencies>
</project>
```

Now create these files inside `src/main/java/com/example/springcore/`:

```java
// File: src/main/java/com/example/springcore/PaymentProcessor.java
package com.example.springcore;

public interface PaymentProcessor {
    void charge(double amount);
}
```

```java
// File: src/main/java/com/example/springcore/StripeProcessor.java
package com.example.springcore;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component("stripe")
@Primary // Default winner if no @Qualifier is specified!
public class StripeProcessor implements PaymentProcessor {
    @Override
    public void charge(double amount) {
        System.out.println("[STRIPE] Charged $" + amount);
    }
}
```

```java
// File: src/main/java/com/example/springcore/PaypalProcessor.java
package com.example.springcore;

import org.springframework.stereotype.Component;

@Component("paypal") // Explicit bean name = "paypal"
public class PaypalProcessor implements PaymentProcessor {
    @Override
    public void charge(double amount) {
        System.out.println("[PAYPAL] Charged $" + amount);
    }
}
```

```java
// File: src/main/java/com/example/springcore/AppConfig.java
package com.example.springcore;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

import java.time.Clock;

@Configuration
@ComponentScan("com.example.springcore") // Tells Spring which package to scan for @Component classes
public class AppConfig {

    // Register a JDK class we don't own as a Spring Bean!
    @Bean
    public Clock systemClock() {
        return Clock.systemUTC();
    }
}
```

```java
// File: src/main/java/com/example/springcore/CheckoutService.java
package com.example.springcore;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Component;

import java.time.Clock;

@Component
public class CheckoutService {

    private final PaymentProcessor defaultProcessor;
    private final PaymentProcessor backupProcessor;
    private final Clock clock;

    // Constructor Injection:
    // - defaultProcessor gets Stripe (@Primary)
    // - backupProcessor explicitly requests "paypal" via @Qualifier
    // - clock comes from @Bean systemClock() in AppConfig!
    public CheckoutService(
            PaymentProcessor defaultProcessor,
            @Qualifier("paypal") PaymentProcessor backupProcessor,
            Clock clock) {
        this.defaultProcessor = defaultProcessor;
        this.backupProcessor = backupProcessor;
        this.clock = clock;
    }

    public void runCheckout(double amount, boolean useBackup) {
        System.out.println("Timestamp (UTC): " + clock.instant());
        if (useBackup) {
            backupProcessor.charge(amount);
        } else {
            defaultProcessor.charge(amount);
        }
    }
}
```

```java
// File: src/main/java/com/example/springcore/SpringCoreMain.java
package com.example.springcore;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class SpringCoreMain {
    public static void main(String[] args) {
        // Boot the Spring IoC container manually using AppConfig!
        try (var context = new AnnotationConfigApplicationContext(AppConfig.class)) {
            System.out.println("Total beans in container: " + context.getBeanDefinitionCount());

            // Notice: WE NEVER CALLED 'new CheckoutService(...)'!
            CheckoutService service = context.getBean(CheckoutService.class);
            service.runCheckout(49.99, false);
            service.runCheckout(19.99, true);
        }
    }
}
```

**Expected Console Output:**
```text
Total beans in container: 9
Timestamp (UTC): 2026-11-30T12:35:00.123456Z
[STRIPE] Charged $49.99
Timestamp (UTC): 2026-11-30T12:35:00.125102Z
[PAYPAL] Charged $19.99
```

Look at what happened: Spring created `Clock`, `StripeProcessor`, `PaypalProcessor`, and `CheckoutService`, resolved `@Primary` and `@Qualifier`, injected everything into the constructor, and handed us a ready-to-use `CheckoutService`!

#### Section 1.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.2:**
> 1. In IntelliJ IDEA: **File -> New -> Project...** -> Name: `spring-core-lab`, Build system: **Maven**, JDK: `21`.
> 2. Open `pom.xml`, paste the `<dependencies>` block with `org.springframework:spring-context:6.2.7` shown above, and click the **Maven Reload** icon (`M` with refresh arrows at top-right of `pom.xml`) so IntelliJ downloads the Spring JARs.
> 3. Create package `com.example.lab12`, add your classes, and click the green **Play** button on `main()`.

**Exercise 1.2.1 — Resolving `@Primary` vs `@Qualifier` Ambiguity**
Create a `GreetingService` interface with `String greet(String name)` and two `@Component` implementations: `EnglishGreeting` (`"Hello, " + name`) and `SpanishGreeting` (`"Hola, " + name`). Mark `EnglishGreeting` as `@Primary`. Create a `GreeterRunner` `@Component` that injects the default `GreetingService` AND a `@Qualifier("spanishGreeting")` `GreetingService`, then boot `AnnotationConfigApplicationContext` in `main()` and call both.

**Exercise 1.2.2 — Third-Party Bean via `@Configuration` + `@Bean`**
In your `@Configuration` class, declare a `@Bean` method returning `java.text.NumberFormat` configured for US currency (`NumberFormat.getCurrencyInstance(java.util.Locale.US)`). Inject `NumberFormat` into a `@Component` `PriceFormatter` via constructor injection and print `99.5` formatted as `$99.50`.

**Exercise 1.2.3 — Trigger and Observe `NoUniqueBeanDefinitionException`**
Remove `@Primary` from `EnglishGreeting` (keeping both beans without `@Qualifier` on a constructor parameter) and run `main()`. Observe the exact exception Spring prints at startup so you learn to recognize this common error immediately!

##### Answers — Section 1.2

<details>
<summary>Solution: Exercise 1.2.1 & 1.2.2 — @Primary, @Qualifier, and @Bean</summary>

```java
// File: src/main/java/com/example/lab12/GreetingService.java
package com.example.lab12;

public interface GreetingService {
    String greet(String name);
}
```

```java
// File: src/main/java/com/example/lab12/EnglishGreeting.java
package com.example.lab12;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
@Primary
public class EnglishGreeting implements GreetingService {
    @Override
    public String greet(String name) { return "Hello, " + name; }
}
```

```java
// File: src/main/java/com/example/lab12/SpanishGreeting.java
package com.example.lab12;

import org.springframework.stereotype.Component;

@Component("spanishGreeting")
public class SpanishGreeting implements GreetingService {
    @Override
    public String greet(String name) { return "Hola, " + name; }
}
```

```java
// File: src/main/java/com/example/lab12/PriceFormatter.java
package com.example.lab12;

import org.springframework.stereotype.Component;
import java.text.NumberFormat;

@Component
public class PriceFormatter {
    private final NumberFormat currencyFormat;

    public PriceFormatter(NumberFormat currencyFormat) {
        this.currencyFormat = currencyFormat;
    }

    public String format(double amount) {
        return currencyFormat.format(amount);
    }
}
```

```java
// File: src/main/java/com/example/lab12/GreeterRunner.java
package com.example.lab12;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Component;

@Component
public class GreeterRunner {
    private final GreetingService primary;
    private final GreetingService spanish;
    private final PriceFormatter formatter;

    public GreeterRunner(
            GreetingService primary,
            @Qualifier("spanishGreeting") GreetingService spanish,
            PriceFormatter formatter) {
        this.primary = primary;
        this.spanish = spanish;
        this.formatter = formatter;
    }

    public void runDemo() {
        System.out.println(primary.greet("Alice"));
        System.out.println(spanish.greet("Alice"));
        System.out.println("Formatted price: " + formatter.format(99.5));
    }
}
```

```java
// File: src/main/java/com/example/lab12/Lab12ConfigAndMain.java
package com.example.lab12;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

import java.text.NumberFormat;
import java.util.Locale;

@Configuration
@ComponentScan("com.example.lab12")
public class Lab12ConfigAndMain {

    @Bean
    public NumberFormat usCurrencyFormat() {
        return NumberFormat.getCurrencyInstance(Locale.US);
    }

    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(Lab12ConfigAndMain.class)) {
            ctx.getBean(GreeterRunner.class).runDemo();
        }
    }
}
```

**Expected Output:**
```text
Hello, Alice
Hola, Alice
Formatted price: $99.50
```
</details>

<details>
<summary>Solution: Exercise 1.2.3 — Observing NoUniqueBeanDefinitionException</summary>

Without `@Primary` (and without `@Qualifier`), Spring fails fast on startup with:
```text
org.springframework.beans.factory.NoUniqueBeanDefinitionException:
No qualifying bean of type 'com.example.lab12.GreetingService' available:
expected single matching bean but found 2: englishGreeting,spanishGreeting
```
Fix it anytime by adding `@Primary` to the default bean or `@Qualifier("beanName")` at the injection point.
</details>

---

### 1.3 Bean Lifecycle & Scopes (`singleton` vs `prototype`)

Once Spring takes over creating your objects, two natural questions arise:
1. **When** does Spring run setup or cleanup code on a bean? (Bean Lifecycle)
2. **How many** copies of a bean does Spring keep in memory? (Bean Scopes)

#### 1. The Spring Bean Lifecycle

You shouldn't initialize network sockets or load heavy caches inside a constructor because injected dependencies might still be half-assembled or proxies might not yet exist. Instead, Spring gives you two lifecycle hooks:
- **`@PostConstruct`**: Runs **once** right *after* the constructor finishes and all dependencies are injected.
- **`@PreDestroy`**: Runs **once** right before the Spring container shuts down (`context.close()`).

```text
Spring Bean Lifecycle (Simplified Core Path):
+------------------------+     +------------------------+     +------------------------+
| 1. Constructor Runs    | --> | 2. Dependencies        | --> | 3. @PostConstruct Runs |
| (Object allocated)     |     |    Injected            |     | (Safe to warm caches!) |
+------------------------+     +------------------------+     +------------------------+
                                                                           │
                                                                           ▼
+------------------------+     +------------------------+     +------------------------+
| 6. Object Garbage      | <-- | 5. @PreDestroy Runs    | <-- | 4. Bean Serves App     |
|    Collected           |     | (Close files/sockets!) |     |    During Runtime      |
+------------------------+     +------------------------+     +------------------------+
```

> [!NOTE]
> Spring Boot 3 uses `jakarta.annotation.PostConstruct` and `jakarta.annotation.PreDestroy`. In a plain `spring-context` Maven project (before adding Spring Boot starters), add `jakarta.annotation:jakarta.annotation-api:2.1.1` (or `3.0.0`) to `pom.xml` if your JDK doesn't bundle it.

#### 2. Bean Scopes: `singleton` (Default) vs. `prototype`

By default, every Spring bean is a **Singleton**: Spring creates **one single shared object** inside `ApplicationContext` and hands that exact same object reference to every caller.

```text
Singleton Scope (Default — 1 Shared Instance in Heap):
  Caller A ──┐
             ├──> [ UserCounterService @4f2c ]  (Same memory address!)
  Caller B ──┘

Prototype Scope (@Scope("prototype") — Fresh Instance Each Request):
  Caller A ──────> [ TempReportTask @1a9b ]
  Caller B ──────> [ TempReportTask @7e31 ]      (Brand new object!)
```

> [!WARNING]
> **Critical Rule for Singleton Beans — Keep Them Stateless!**
> Because every part of your application shares the *exact same* singleton instance, **never store per-user or per-request variables (like `currentUserName`) in class fields of a singleton bean!** Multiple users running at the same time will overwrite each other's data. Keep singletons stateless (holding only `final` injected collaborators or thread-safe stores).

#### 3. The Prototype Injection Trap & `ObjectProvider<T>`

What if a **singleton** bean (`OrderCoordinator`) injects a **prototype** bean (`AuditTicket`) directly in its constructor?
Because `OrderCoordinator` is created **only once** at startup, its constructor runs **only once**—so it receives ONE `AuditTicket` and holds onto that same ticket forever!

**The Fix:** Inject `ObjectProvider<AuditTicket>`. Calling `ticketProvider.getObject()` asks Spring for a brand-new prototype instance on every call!

#### Hands-On Example: Lifecycle Hooks + Singleton vs Prototype + `ObjectProvider`

Update `pom.xml` in `spring-core-lab` to include `jakarta.annotation-api` alongside `spring-context`:

```xml
<!-- Add inside <dependencies> in pom.xml -->
<dependency>
    <groupId>jakarta.annotation</groupId>
    <artifactId>jakarta.annotation-api</artifactId>
    <version>3.0.0</version>
</dependency>
```

```java
// File: src/main/java/com/example/springcore/lifecycle/CacheManager.java
package com.example.springcore.lifecycle;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.stereotype.Component;

@Component // Default scope = singleton
public class CacheManager {

    public CacheManager() {
        System.out.println("[Phase 1 - Constructor] CacheManager allocated in memory.");
    }

    @PostConstruct
    public void warmUp() {
        System.out.println("[Phase 3 - @PostConstruct] Dependencies ready! Loading lookup table...");
    }

    @PreDestroy
    public void shutdown() {
        System.out.println("[Phase 5 - @PreDestroy] Container closing! Flushing cache safely.");
    }
}
```

```java
// File: src/main/java/com/example/springcore/lifecycle/WorkTicket.java
package com.example.springcore.lifecycle;

import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;
import java.util.UUID;

@Component
@Scope("prototype") // New instance every time requested!
public class WorkTicket {
    private final String ticketId = UUID.randomUUID().toString().substring(0, 8);

    public String getTicketId() {
        return ticketId;
    }
}
```

```java
// File: src/main/java/com/example/springcore/lifecycle/TicketDispatcher.java
package com.example.springcore.lifecycle;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.stereotype.Component;

@Component // Singleton!
public class TicketDispatcher {
    private final ObjectProvider<WorkTicket> ticketProvider;

    public TicketDispatcher(ObjectProvider<WorkTicket> ticketProvider) {
        this.ticketProvider = ticketProvider;
    }

    public void dispatchWork(String jobName) {
        // Asks the Spring container for a brand-new prototype instance right now!
        WorkTicket fresh = ticketProvider.getObject();
        System.out.println("Job '" + jobName + "' assigned fresh ticket #" + fresh.getTicketId());
    }
}
```

```java
// File: src/main/java/com/example/springcore/lifecycle/LifecycleMain.java
package com.example.springcore.lifecycle;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.springcore.lifecycle")
public class LifecycleMain {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(LifecycleMain.class)) {
            CacheManager c1 = ctx.getBean(CacheManager.class);
            CacheManager c2 = ctx.getBean(CacheManager.class);
            System.out.println("c1 == c2 (singleton same object)? " + (c1 == c2));

            TicketDispatcher dispatcher = ctx.getBean(TicketDispatcher.class);
            dispatcher.dispatchWork("Resize Image");
            dispatcher.dispatchWork("Generate PDF");
        } // try-with-resources automatically calls ctx.close(), triggering @PreDestroy!
    }
}
```

**Expected Console Output:**
```text
[Phase 1 - Constructor] CacheManager allocated in memory.
[Phase 3 - @PostConstruct] Dependencies ready! Loading lookup table...
c1 == c2 (singleton same object)? true
Job 'Resize Image' assigned fresh ticket #9f1b4c2a
Job 'Generate PDF' assigned fresh ticket #3d8e71a0
[Phase 5 - @PreDestroy] Container closing! Flushing cache safely.
```

> [!TIP]
> **Notice about `@PreDestroy` and Prototype Beans:** Spring calls `@PreDestroy` automatically on **singleton** beans when the container closes, because Spring owns their entire lifecycle. For **prototype** beans, Spring creates and hands the object to you and lets go—Spring does *not* call `@PreDestroy` on prototypes!

#### Section 1.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.3:**
> Reuse `spring-core-lab` (ensure `jakarta.annotation-api:3.0.0` is in `pom.xml` and click Maven Reload). Create package `com.example.lab13` and run `main()` via IntelliJ's green Play button.

**Exercise 1.3.1 — Demonstrating the Prototype Injection Trap & Fixing It**
Create a `@Component @Scope("prototype")` class `SessionToken` that generates a random number in its constructor. Create a singleton `BrokenService` that injects `SessionToken` directly in its constructor, and a singleton `FixedService` that injects `ObjectProvider<SessionToken>`. Call each twice in `main()` and verify `BrokenService` prints the same token twice while `FixedService` prints two different tokens!

**Exercise 1.3.2 — Observing `@PostConstruct` Order After Injection**
Create a `ConfigHolder` bean whose `@PostConstruct` sets `String status = "LOADED"`, and a `StartupBanner` bean that injects `ConfigHolder` and prints `configHolder.getStatus()` inside `StartupBanner`'s constructor vs inside `StartupBanner`'s `@PostConstruct`. Observe the difference!

##### Answers — Section 1.3

<details>
<summary>Solution: Exercise 1.3.1 — Prototype Trap vs ObjectProvider</summary>

```java
// File: src/main/java/com/example/lab13/ScopeTrapMain.java
package com.example.lab13;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

import java.util.concurrent.ThreadLocalRandom;

@Component
@Scope("prototype")
class SessionToken {
    private final int code = ThreadLocalRandom.current().nextInt(1000, 9999);
    public int getCode() { return code; }
}

@Component
class BrokenService {
    private final SessionToken token;
    public BrokenService(SessionToken token) { this.token = token; }
    public int nextCode() { return token.getCode(); }
}

@Component
class FixedService {
    private final ObjectProvider<SessionToken> provider;
    public FixedService(ObjectProvider<SessionToken> provider) { this.provider = provider; }
    public int nextCode() { return provider.getObject().getCode(); }
}

@Configuration
@ComponentScan("com.example.lab13")
public class ScopeTrapMain {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(ScopeTrapMain.class)) {
            BrokenService broken = ctx.getBean(BrokenService.class);
            FixedService fixed = ctx.getBean(FixedService.class);

            System.out.println("Broken 1: " + broken.nextCode() + " | Broken 2: " + broken.nextCode());
            System.out.println("Fixed  1: " + fixed.nextCode()  + " | Fixed  2: " + fixed.nextCode());
        }
    }
}
```

**Expected Output:**
```text
Broken 1: 4821 | Broken 2: 4821
Fixed  1: 7104 | Fixed  2: 2953
```
</details>

<details>
<summary>Solution: Exercise 1.3.2 — Constructor vs @PostConstruct</summary>

Inside `StartupBanner`'s constructor, Spring might not have completed `@PostConstruct` on dependencies if field/setter injection were used (with constructor injection, `ConfigHolder` is instantiated first so its `@PostConstruct` has usually run, whereas inside `@PostConstruct` Spring **guarantees** all dependencies and their own `@PostConstruct` hooks have finished initializing). Using `@PostConstruct` for startup checks is always safest!
</details>

---

### 1.4 Stereotype Annotations & 3-Layer Architecture (`@Component`, `@Service`, `@Repository`)

Now that you know `@Component` registers a class as a Spring bean, why does Spring also give us `@Service` and `@Repository` (and `@RestController`, which we will use heavily in Chapter 3)?

#### Why Multiple Annotations When `@Component` Already Works?

If you peek inside Spring's source code for `@Service` or `@Repository`, you find `@Component` sitting right on top of them!

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Component // <-- @Service IS a specialized @Component!
public @interface Service {}
```

Spring defines distinct **stereotype annotations** for three practical reasons:
1. **Clear Architectural Roles:** Any engineer opening a folder immediately sees what each class owns:
   - **`@Component`**: A generic helper or utility bean (e.g., `PriceFormatter`, `StartupRunner`).
   - **`@Service`**: **Business Logic Layer**—rules, calculations, workflows (e.g., "reject duplicate email").
   - **`@Repository`**: **Data Access Layer**—reading/writing records from storage (an in-memory map right now, or a real SQL database in Chapter 4!).
   - *(And in Chapter 3, we'll add **`@RestController`** for the **Web Presentation Layer** that speaks HTTP & JSON!)*
2. **Automatic Storage Exception Translation (`@Repository`):** When you connect real databases later, low-level driver exceptions are automatically translated by Spring's `@Repository` support into clean, consistent `DataAccessException` types.
3. **Targeted Interception:** Cross-cutting rules (like logging or transactions later) can target all `@Service` classes at once.

```text
Clean 3-Layer Flow (Running in Plain Spring Core Today):
==============================================================================
  [ Caller / CLI Runner ]          (@Component)
            │
            ▼  registerUser("Alice", "alice@example.com")
  [ UserService ]                  (@Service — Business Rules & Validation)
            │
            ▼  save("Alice", "alice@example.com")
  [ InMemoryUserRepository ]       (@Repository — Storage Access)
            │
            ▼
  [ ConcurrentHashMap<String, String> ]
==============================================================================
```

#### Hands-On Example: Complete 3-Layer Console App Using Stereotypes

```java
// File: src/main/java/com/example/springcore/layers/InMemoryUserRepository.java
package com.example.springcore.layers;

import org.springframework.stereotype.Repository;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Repository // Marks Data Access Layer
public class InMemoryUserRepository {

    private final Map<String, String> store = new ConcurrentHashMap<>();

    public boolean existsByEmail(String email) {
        return store.containsKey(email.toLowerCase());
    }

    public void save(String email, String fullName) {
        store.put(email.toLowerCase(), fullName);
        System.out.println("[REPOSITORY] Saved user: " + fullName + " <" + email + ">");
    }

    public int count() {
        return store.size();
    }
}
```

```java
// File: src/main/java/com/example/springcore/layers/UserService.java
package com.example.springcore.layers;

import org.springframework.stereotype.Service;

@Service // Marks Business Logic Layer
public class UserService {

    private final InMemoryUserRepository repository;

    public UserService(InMemoryUserRepository repository) {
        this.repository = repository;
    }

    public void register(String fullName, String email) {
        // Business rule lives in @Service, NOT in @Repository!
        if (repository.existsByEmail(email)) {
            throw new IllegalArgumentException("Email already registered: " + email);
        }
        repository.save(email, fullName);
    }

    public int totalUsers() {
        return repository.count();
    }
}
```

```java
// File: src/main/java/com/example/springcore/layers/LayersDemoMain.java
package com.example.springcore.layers;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.springcore.layers")
public class LayersDemoMain {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(LayersDemoMain.class)) {
            UserService userService = ctx.getBean(UserService.class);

            userService.register("Alice", "alice@example.com");
            userService.register("Bob", "bob@example.com");
            System.out.println("Total users: " + userService.totalUsers());

            // Test duplicate business rule
            try {
                userService.register("Alice Clone", "ALICE@example.com");
            } catch (IllegalArgumentException ex) {
                System.out.println("Blocked duplicate: " + ex.getMessage());
            }
        }
    }
}
```

**Expected Console Output:**
```text
[REPOSITORY] Saved user: Alice <alice@example.com>
[REPOSITORY] Saved user: Bob <bob@example.com>
Total users: 2
Blocked duplicate: Email already registered: ALICE@example.com
```

#### Section 1.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.4:**
> Reuse `spring-core-lab`. Create package `com.example.lab14`, add the classes below, and run `main()` with IntelliJ's green Play icon.

**Exercise 1.4.1 — Build a Layered Task Tracker**
Create:
- A Java record `TaskItem(int id, String title, boolean completed)`
- A `@Repository` `InMemoryTaskRepository` storing tasks in a `Map<Integer, TaskItem>`
- A `@Service` `TaskService` with `createTask(String title)` (rejecting blank titles) and `listTasks()`
- A `main()` booting `AnnotationConfigApplicationContext` that adds 2 tasks and prints them.

**Exercise 1.4.2 — Refactoring Logic Out of the Repository**
Suppose someone put `"if (title.length() < 3) throw ..."` inside `InMemoryTaskRepository.save()`. Why should validation and business rules live in `@Service` rather than `@Repository`, and what happens if another service wants to insert system tasks differently?

##### Answers — Section 1.4

<details>
<summary>Solution: Exercise 1.4.1 — Layered Task Tracker</summary>

```java
// File: src/main/java/com/example/lab14/TaskTrackerMain.java
package com.example.lab14;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

record TaskItem(int id, String title, boolean completed) {}

@Repository
class InMemoryTaskRepository {
    private final Map<Integer, TaskItem> db = new ConcurrentHashMap<>();
    private final AtomicInteger seq = new AtomicInteger(1);

    public TaskItem save(String title) {
        int id = seq.getAndIncrement();
        TaskItem item = new TaskItem(id, title, false);
        db.put(id, item);
        return item;
    }

    public List<TaskItem> findAll() {
        return List.copyOf(db.values());
    }
}

@Service
class TaskService {
    private final InMemoryTaskRepository repo;

    public TaskService(InMemoryTaskRepository repo) {
        this.repo = repo;
    }

    public TaskItem createTask(String title) {
        if (title == null || title.isBlank()) {
            throw new IllegalArgumentException("Task title cannot be blank");
        }
        return repo.save(title.trim());
    }

    public List<TaskItem> listTasks() {
        return repo.findAll();
    }
}

@Configuration
@ComponentScan("com.example.lab14")
public class TaskTrackerMain {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(TaskTrackerMain.class)) {
            TaskService service = ctx.getBean(TaskService.class);
            service.createTask("Learn Spring IoC");
            service.createTask("Master Stereotypes");
            service.listTasks().forEach(System.out::println);
        }
    }
}
```

**Expected Output:**
```text
TaskItem[id=1, title=Learn Spring IoC, completed=false]
TaskItem[id=2, title=Master Stereotypes, completed=false]
```
</details>

<details>
<summary>Solution: Exercise 1.4.2 — Why Business Logic Belongs in @Service</summary>

A `@Repository`'s sole responsibility is reading and storing data cleanly (like a filing cabinet). Putting business rules inside the repository mixes persistence mechanics with company policy—making the repository hard to reuse across different workflows (for example, an admin import vs a user signup) and breaking the Single Responsibility Principle. Keep business rules in `@Service`!
</details>

---

### 1.5 Spring AOP & Dynamic Proxies: The "Secret Service" Bodyguard

One of the coolest—and most misunderstood—features of Spring is how sticking a single annotation on a method (like `@TrackTime`, or later `@Transactional` in Chapter 4 and `@Cacheable` in Chapter 5) makes Spring automatically execute extra logic before and after your method runs.

Does Spring edit your `.java` source code? **No!**
Spring uses **Aspect-Oriented Programming (AOP)** powered by **Dynamic Proxies**.

#### The Secret Service Bodyguard Analogy

Imagine your `@Service` bean (`ReportService`) is a VIP President. When a caller wants to talk to `ReportService`, Spring does **not** hand the caller the real `ReportService` directly. Instead, Spring puts a **Secret Service Bodyguard (a Proxy Object)** standing in front of the real bean:

```text
What you THINK happens:
  Caller ─────────────────────────────> ReportService.buildReport()

What ACTUALLY happens inside Spring:
  Caller ──> [ Spring AOP Proxy (Bodyguard) ]
                     │
                     ├── 1. BEFORE: Start stopwatch / log entry
                     ├── 2. DELEGATE: Call real ReportService.buildReport()
                     └── 3. AFTER: Stop stopwatch & print elapsed ms!
```

When you call `ctx.getBean(ReportService.class)`, Spring gives you the **Proxy**!

#### Two Kinds of Proxies: JDK Dynamic Proxy vs. CGLIB Subclass

| Proxy Type | How Spring Builds It | Requirement / Limitation | Modern Spring Default |
| :--- | :--- | :--- | :--- |
| **JDK Dynamic Proxy** | Generates a runtime proxy implementing the bean's **Java interface**. | Bean must implement an interface. | Used only when `proxyTargetClass = false`. |
| **CGLIB Proxy** | Generates a dynamic **subclass** extending your concrete class (`ReportService$$SpringCGLIB$$0`). | Class and intercepted methods **cannot be `final`**. | **Default** in Spring Boot (`proxyTargetClass = true`). |

```text
CGLIB Proxy in Memory (Default):
  +-----------------------------+
  |        ReportService        |   <-- Your class (must NOT be 'final'!)
  |   + buildReport()           |
  +-----------------------------+
                 ▲
                 │ extends (generated in RAM at startup)
  +-----------------------------+
  | ReportService$$SpringCGLIB  |   <-- The Bodyguard injected into callers!
  |   + buildReport() {         |
  |       startTimer();         |
  |       super.buildReport();  |
  |       stopTimer();          |
  |     }                       |
  +-----------------------------+
```

#### Hands-On Example: Custom `@TrackTime` AOP Proxy (Plus the Self-Invocation Trap!)

Let's build a real, working AOP timing aspect right in Spring Core! Add **one extra dependency** (`spring-aspects` or `aspectjweaver`) to `pom.xml`:

```xml
<!-- Add inside <dependencies> in spring-core-lab/pom.xml -->
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>1.9.22.1</version>
</dependency>
```

Now create the custom annotation, the `@Aspect` bodyguard, a service demonstrating both normal calls and the **#1 Beginner Trap (Self-Invocation)**, and `AopDemoMain`:

```java
// File: src/main/java/com/example/springcore/aop/TrackTime.java
package com.example.springcore.aop;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface TrackTime {}
```

```java
// File: src/main/java/com/example/springcore/aop/TimingAspect.java
package com.example.springcore.aop;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;

@Aspect    // Marks this class as an AOP Bodyguard definition
@Component // Must also be a Spring Bean!
public class TimingAspect {

    // Intercept EVERY Spring bean method annotated with @TrackTime
    @Around("@annotation(com.example.springcore.aop.TrackTime)")
    public Object measureExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            // Execute the actual target bean method!
            return joinPoint.proceed();
        } finally {
            long elapsed = System.currentTimeMillis() - start;
            System.out.println("[AOP PROXY] " + joinPoint.getSignature().getName()
                    + "() finished in " + elapsed + " ms");
        }
    }
}
```

```java
// File: src/main/java/com/example/springcore/aop/ReportService.java
package com.example.springcore.aop;

import org.springframework.stereotype.Service;

@Service
public class ReportService {

    public void runDailyPipeline() {
        System.out.println("  1. Starting daily pipeline...");
        // TRAP! Calling 'this.generatePdf()' directly on 'this' BYPASSES the AOP proxy!
        this.generatePdf();
    }

    @TrackTime
    public void generatePdf() {
        System.out.println("  2. Rendering PDF report...");
        try { Thread.sleep(80); } catch (InterruptedException ignored) {}
    }
}
```

```java
// File: src/main/java/com/example/springcore/aop/AopDemoMain.java
package com.example.springcore.aop;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.EnableAspectJAutoProxy;

@Configuration
@ComponentScan("com.example.springcore.aop")
@EnableAspectJAutoProxy // Activates Spring AOP Dynamic Proxies! (Auto-enabled later in Spring Boot)
public class AopDemoMain {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(AopDemoMain.class)) {
            ReportService service = ctx.getBean(ReportService.class);
            System.out.println("Actual class received from Spring: " + service.getClass().getSimpleName());

            System.out.println("\n--- Call A: Direct external call to @TrackTime method ---");
            service.generatePdf();

            System.out.println("\n--- Call B: Internal self-invocation via this.generatePdf() ---");
            service.runDailyPipeline();
        }
    }
}
```

**Expected Console Output:**
```text
Actual class received from Spring: ReportService$$SpringCGLIB$$0

--- Call A: Direct external call to @TrackTime method ---
  2. Rendering PDF report...
[AOP PROXY] generatePdf() finished in 82 ms

--- Call B: Internal self-invocation via this.generatePdf() ---
  1. Starting daily pipeline...
  2. Rendering PDF report...
```

WHOA—look carefully at that output!
- In **Call A**, the caller called `service.generatePdf()`, passing through `ReportService$$SpringCGLIB$$0` (the Bodyguard). `[AOP PROXY]` printed `82 ms`!
- In **Call B**, the caller called `runDailyPipeline()`, which has *no* `@TrackTime`. Once execution moved inside the real `ReportService`, `this.generatePdf()` used Java's raw `this` pointer and **bypassed the bodyguard proxy completely**! `[AOP PROXY]` NEVER ran!

```text
Why Call B Bypassed @TrackTime (The Self-Invocation Trap):
  main() ──> [ CGLIB Proxy ] ──> real ReportService.runDailyPipeline()
                                         │
                                  calls this.generatePdf()  <-- skips the Proxy!
                                         │
                                         ▼
                                 real ReportService.generatePdf()  [ NO AOP! ]
```

**How to Fix Self-Invocation:** Move `generatePdf()` to its own separate Spring bean (e.g., `PdfGeneratorService`) and inject it via the constructor into `ReportService`! Then every call goes *across* beans and hits the proxy bodyguard!

> [!IMPORTANT]
> **Remember This Exact Diagram Later!**
> Later in **Chapter 4** (`@Transactional`) and **Chapter 5** (`@Cacheable`) and **Chapter 9** (`@CircuitBreaker`), all of those annotations are powered by this exact same AOP Bodyguard Proxy—and all of them fail silently if you call them via `this.method()` inside the same class!

#### Section 1.5 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.5:**
> Reuse `spring-core-lab`, make sure `org.aspectj:aspectjweaver:1.9.22.1` is added to `pom.xml`, and click the **Maven Reload** button. Create package `com.example.lab15`, put `@EnableAspectJAutoProxy` on your `@Configuration` class, and run `main()`.

**Exercise 1.5.1 — Fixing the Self-Invocation Trap**
Refactor the `ReportService` example above by extracting `generatePdf()` into a separate `@Service` class `PdfExporter` with `@TrackTime`, injecting `PdfExporter` into `ReportService` via constructor injection, and calling `pdfExporter.generatePdf()` inside `runDailyPipeline()`. Verify `[AOP PROXY]` prints for *both* calls!

**Exercise 1.5.2 — Audit Argument Logger Aspect**
Create an `@Aspect` method using `@Before("execution(* com.example.lab15.*Service.*(..))")` (or `@annotation(...)`) that prints `"[AUDIT] Calling method: " + joinPoint.getSignature().getName()` before any service method runs.

##### Answers — Section 1.5

<details>
<summary>Solution: Exercise 1.5.1 — Fixing Self-Invocation with Separate Bean</summary>

```java
// File: src/main/java/com/example/lab15/FixedAopMain.java
package com.example.lab15;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.context.annotation.*;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@interface TrackTime {}

@Aspect
@Component
class SimpleTimingAspect {
    @Around("@annotation(com.example.lab15.TrackTime)")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();
        } finally {
            System.out.println("[AOP] " + pjp.getSignature().getName() + " took " + (System.currentTimeMillis() - start) + " ms");
        }
    }
}

@Service
class PdfExporter {
    @TrackTime
    public void generatePdf() {
        System.out.println("  -> Exporting PDF bytes...");
        try { Thread.sleep(40); } catch (InterruptedException ignored) {}
    }
}

@Service
class FixedReportService {
    private final PdfExporter pdfExporter; // Separate Spring bean -> gets proxied!

    public FixedReportService(PdfExporter pdfExporter) {
        this.pdfExporter = pdfExporter;
    }

    public void runDailyPipeline() {
        System.out.println("  -> Pipeline started...");
        pdfExporter.generatePdf(); // Goes THROUGH PdfExporter's CGLIB proxy!
    }
}

@Configuration
@ComponentScan("com.example.lab15")
@EnableAspectJAutoProxy
public class FixedAopMain {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(FixedAopMain.class)) {
            ctx.getBean(FixedReportService.class).runDailyPipeline();
        }
    }
}
```

**Expected Output:**
```text
  -> Pipeline started...
  -> Exporting PDF bytes...
[AOP] generatePdf took 42 ms
```
</details>

<details>
<summary>Solution: Exercise 1.5.2 — @Before Audit Aspect</summary>

```java
// File: src/main/java/com/example/lab15/AuditAspect.java
package com.example.lab15;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class AuditAspect {

    @Before("execution(* com.example.lab15.*Service.*(..))")
    public void logBeforeServiceCall(JoinPoint joinPoint) {
        System.out.println("[AUDIT] Calling method: " + joinPoint.getSignature().getName());
    }
}
```
</details>

---

# Part 1: Spring Boot Basics & Building RESTful Web APIs

In Part 0, you had to manually create `AnnotationConfigApplicationContext`, hunt down individual library version numbers in `pom.xml`, and wire `@EnableAspectJAutoProxy` yourself. Real projects need way more than just a DI container—they need web servers, JSON serialization, configuration files, logging, and health checks.

**Spring Boot** packages all of that Spring Core machinery into a fast, convention-driven launchpad that runs with a single `main()` method.

---

## Chapter 2: Spring Boot Essentials, IntelliJ Setup & Configuration

### 2.1 From Classic Spring to Spring Boot: The Three Pillars

#### What Was Painful About Classic Spring Framework?

Before Spring Boot debuted in 2014, starting a brand-new Spring web project could eat two full days before you wrote your first business method:
1. **JAR Hell:** Finding 30 compatible library versions (Spring Core + Jackson JSON + Hibernate + Logging + Servlet API) without hitting `NoSuchMethodError` version clashes.
2. **External Application Server Ceremony:** Downloading Apache Tomcat separately, configuring ports, packaging a `.war` archive, and copying it into Tomcat's `webapps/` folder on every test run.
3. **Configuration Boilerplate:** Writing hundreds of lines of XML or Java `@Bean` plumbing just to tell Spring how to convert objects to JSON or boot a web dispatcher.

#### How Spring Boot Solves It: The Three Pillars

```text
+-----------------------------------------------------------------------------+
|                        THE THREE PILLARS OF SPRING BOOT                     |
+-----------------------------------------------------------------------------+
|  1. Curated Starters (BOM)   -> One dependency (e.g. spring-boot-starter-web)|
|                                 pulls 25+ pre-tested compatible JARs!       |
|                                                                             |
|  2. Embedded Web Server      -> Tomcat lives INSIDE your .jar file!         |
|                                 Run anywhere with `java -jar app.jar`.      |
|                                                                             |
|  3. Opinionated Auto-Config  -> Looks at your classpath & auto-creates      |
|                                 default beans unless you override them.     |
+-----------------------------------------------------------------------------+
```

##### Pillar 1: Old `.war` Deployment vs. Modern Fat/Runnable `.jar`

```text
Classic Deployment (WAR):
  [ Linux Server ] ──runs──> [ External Tomcat ] ──deploys──> [ my-app.war ]

Modern Spring Boot (Runnable JAR):
  [ Linux / Mac / Docker ] ──runs──> `java -jar my-app.jar`
                                         └── (Boots Embedded Tomcat inside JVM!)
```

##### Pillar 2: Spring Boot Starters (Curated Bundles)

Instead of guessing compatible versions for every library, you pick one **Starter**:
- `spring-boot-starter`: Core Spring IoC, auto-configuration, YAML parsing, and SLF4J/Logback logging.
- `spring-boot-starter-web`: Adds Embedded Tomcat, Spring MVC web engine, and Jackson JSON.
- `spring-boot-starter-validation`: Adds Jakarta Bean Validation (`@Valid`, `@NotBlank`, etc.).
- `spring-boot-starter-test`: Adds JUnit 5, Mockito, AssertJ, and Spring Test utilities.

Because your `pom.xml` inherits from `spring-boot-starter-parent` (the **Bill of Materials / BOM**), Spring Boot locks down tested versions for hundreds of libraries—you rarely type `<version>` tags on official starters!

##### Pillar 3: `@SpringBootApplication` Unpacked

Every Spring Boot app starts from one main class wearing `@SpringBootApplication`:

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

`@SpringBootApplication` is simply a shorthand combo of **three** annotations:

```text
@SpringBootApplication
  ├── 1. @SpringBootConfiguration   (Marks this class as a @Configuration bean source)
  ├── 2. @EnableAutoConfiguration   (Wires default beans based on classpath JARs)
  └── 3. @ComponentScan             (Scans THIS package and all SUB-PACKAGES!)
```

> [!WARNING]
> **The #1 Beginner ComponentScan Trap (Root Package Rule):**
> `@ComponentScan` scans **downward only** from the package where `@SpringBootApplication` lives!
>
> ```text
> com.example.demo/
> ├── DemoApplication.java         <-- Scanned! Root package = com.example.demo
> └── service/
>     └── HelloService.java        <-- SCANNED! (Sub-package of com.example.demo)
>
> com.other.helper/
> └── OrphanService.java           <-- IGNORED! Sibling package outside com.example.demo!
> ```
> **Always place your `@SpringBootApplication` class at the root package** (e.g., `com.example.demo`), and put all controllers, services, and configs inside sub-packages underneath it!

#### Section 2.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 2.1:**
> Section 2.2 immediately walks through creating your first full Spring Boot project in IntelliJ. For these two quick conceptual/inspection exercises, keep your `spring-core-lab` or sketch the package tree on paper / inside IntelliJ's Project tree!

**Exercise 2.1.1 — Spot the Sibling Package Bug**
Given this package layout:
- `com.acme.shop.main.ShopApplication` (has `@SpringBootApplication`)
- `com.acme.shop.orders.OrderService` (has `@Service`)
- `com.acme.shop.main.StartupHelper` (has `@Component`)
Which bean will Spring fail to discover at startup, and where should you move `ShopApplication` so both beans are found automatically?

**Exercise 2.1.2 — Choosing the Right Starter**
Which Spring Boot starter do you add to `pom.xml` if you want:
1. Only core Spring IoC, YAML properties, and logging (no HTTP web server)?
2. HTTP REST endpoints + Embedded Tomcat + JSON support?
3. Unit testing with JUnit 5 and Mockito?

##### Answers — Section 2.1

<details>
<summary>Solution: Exercise 2.1.1 — Sibling Package Bug</summary>

`com.acme.shop.orders.OrderService` will **NOT** be discovered! Because `ShopApplication` sits inside `com.acme.shop.main`, `@ComponentScan` only scans `com.acme.shop.main.*`. It misses `com.acme.shop.orders`.

**Fix:** Move `ShopApplication` up one level into `com.acme.shop.ShopApplication` so both `.main` and `.orders` are sub-packages!
</details>

<details>
<summary>Solution: Exercise 2.1.2 — Spring Boot Starters</summary>

1. `spring-boot-starter`
2. `spring-boot-starter-web`
3. `spring-boot-starter-test`
</details>

---

### 2.2 Creating & Running Your First Spring Boot Project in IntelliJ IDEA

Let's leave raw `AnnotationConfigApplicationContext` behind and spin up a genuine Spring Boot 3 project in IntelliJ IDEA.

#### Step 1: Generating the Project via Spring Initializr (`start.spring.io`)

You have two equally easy ways to generate a project:
- **Option A — Browser (`https://start.spring.io`) — Works in BOTH IntelliJ Community & Ultimate:**
  1. Open [start.spring.io](https://start.spring.io).
  2. Choose **Project:** `Maven` | **Language:** `Java` | **Spring Boot:** `3.5.x` (latest stable 3.x).
  3. **Project Metadata:**
     - **Group:** `com.example`
     - **Artifact:** `boot-quickstart`
     - **Package name:** `com.example.bootquickstart`
     - **Packaging:** `Jar` | **Java:** `21`
  4. Click **ADD DEPENDENCIES...** (leave empty for a non-web starter, or add **Spring Web** when building web APIs in Chapter 3).
  5. Click **GENERATE** to download `boot-quickstart.zip`, unzip it, and open the folder in IntelliJ via **File -> Open... -> select `pom.xml` -> Open as Project**.
- **Option B — IntelliJ Ultimate Built-In Wizard:**
  **File -> New -> Project... -> Spring Initializr** (same fields!).

#### Step 2: Exploring the Generated Project Layout & `pom.xml`

```text
boot-quickstart/
├── mvnw / mvnw.cmd                  <-- Maven Wrapper (run Maven even if not installed globally!)
├── pom.xml                          <-- Project Object Model (Dependencies + Parent BOM)
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/example/bootquickstart/
    │   │       └── BootQuickstartApplication.java  <-- @SpringBootApplication entry point
    │   └── resources/
    │       └── application.properties              <-- (Or rename to application.yml!)
    └── test/
        └── java/
            └── com/example/bootquickstart/
                └── BootQuickstartApplicationTests.java
```

Inside `pom.xml`:

```xml
<!-- File: pom.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 1. Parent BOM: locks compatible versions for hundreds of Spring/3rd-party libs -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.16</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>boot-quickstart</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <!-- 2. Core Spring Boot starter (no <version> needed — inherited from parent!) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 3. Packages executable Fat JAR (includes dependencies + Main-Class) -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

#### Step 3: Running Code Immediately with `CommandLineRunner`

How do you test Spring services or database logic right when a Spring Boot app starts—without building a REST endpoint yet? Implement **`CommandLineRunner`** (or register a `@Bean` returning a `CommandLineRunner` lambda)!

`SpringApplication.run(...)` automatically executes every `CommandLineRunner` bean immediately after the `ApplicationContext` finishes wiring:

```java
// File: src/main/java/com/example/bootquickstart/GreetingService.java
package com.example.bootquickstart;

import org.springframework.stereotype.Service;

@Service
public class GreetingService {
    public String buildMessage(String name) {
        return "Hello from Spring Boot 3, " + name + "!";
    }
}
```

```java
// File: src/main/java/com/example/bootquickstart/BootQuickstartApplication.java
package com.example.bootquickstart;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class BootQuickstartApplication {

    public static void main(String[] args) {
        SpringApplication.run(BootQuickstartApplication.class, args);
    }

    // Spring Boot injects GreetingService into this @Bean method automatically!
    @Bean
    public CommandLineRunner startupDemo(GreetingService greetingService) {
        return args -> {
            System.out.println("==========================================");
            System.out.println(greetingService.buildMessage("Developer"));
            System.out.println("==========================================");
        };
    }
}
```

Click the green **Play** icon next to `BootQuickstartApplication.main` (or run `./mvnw spring-boot:run` in IntelliJ's Terminal).

**Expected Console Output:**
```text
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::               (v3.5.16)

2026-11-30T18:10:02.104+05:30  INFO 14210 --- [boot-quickstart] [main] c.e.b.BootQuickstartApplication : Starting BootQuickstartApplication using Java 21...
2026-11-30T18:10:02.612+05:30  INFO 14210 --- [boot-quickstart] [main] c.e.b.BootQuickstartApplication : Started BootQuickstartApplication in 0.72 seconds
==========================================
Hello from Spring Boot 3, Developer!
==========================================
```

> [!TIP]
> **Packaging & Running as a Standalone Fat JAR:**
> In IntelliJ's terminal, run `./mvnw clean package` and then `java -jar target/boot-quickstart-0.0.1-SNAPSHOT.jar`. You'll see the exact same output from a single self-contained `.jar`!

#### Section 2.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 2.2:**
> 1. Generate `boot-quickstart` via [start.spring.io](https://start.spring.io) (Maven, Java 21, Spring Boot `3.5.x`, no extra dependencies needed).
> 2. Unzip and open `pom.xml` in IntelliJ (**Open as Project**). Wait for bottom-right Maven indexing to finish.
> 3. Edit `BootQuickstartApplication.java` and click the green **Play** icon in the gutter!

**Exercise 2.2.1 — Bean Inspection Runner**
Add a second `CommandLineRunner` bean (or update the existing one) that injects `ApplicationContext` directly as a parameter and prints how many beans Spring Boot auto-created (`context.getBeanDefinitionCount()`) plus checks `context.containsBean("greetingService")`.

**Exercise 2.2.2 — Passing CLI Arguments to `CommandLineRunner`**
Modify your `CommandLineRunner` lambda (`args -> ...`) to print any command-line arguments passed at startup (or `"No arguments passed"` if `args.length == 0`). In IntelliJ, click the Run menu dropdown near the Play button -> **Edit Configurations...** -> **Program arguments:** type `hello spring boot`, and click Run!

##### Answers — Section 2.2

<details>
<summary>Solution: Exercise 2.2.1 — Inspecting ApplicationContext</summary>

```java
// Add inside BootQuickstartApplication.java
@Bean
public CommandLineRunner inspectContext(org.springframework.context.ApplicationContext ctx) {
    return args -> {
        System.out.println("Total Spring Boot beans registered: " + ctx.getBeanDefinitionCount());
        System.out.println("Contains greetingService? " + ctx.containsBean("greetingService"));
    };
}
```

**Expected Output:**
```text
Total Spring Boot beans registered: 58
Contains greetingService? true
```
*(Exact bean count varies slightly by minor version.)*
</details>

<details>
<summary>Solution: Exercise 2.2.2 — Reading Program Arguments</summary>

```java
@Bean
public CommandLineRunner printArgs() {
    return args -> {
        if (args.length == 0) {
            System.out.println("No arguments passed.");
        } else {
            System.out.println("Received args: " + java.util.Arrays.toString(args));
        }
    };
}
```

**Expected Output (with Program arguments `hello spring boot`):**
```text
Received args: [hello, spring, boot]
```
</details>

---

### 2.3 How Auto-Configuration Actually Works Under the Hood

Wait—in Section 2.2, we saw **~58 beans** created automatically when we didn't write a single `@Bean` for logging, properties, or converters! How does Spring Boot decide *which* beans to create without loading 200 unused libraries into memory?

#### Step 1: The Imports Registry (`AutoConfiguration.imports`)

Inside `spring-boot-autoconfigure.jar`, Spring Boot ships a plain text file:

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

That file lists 140+ pre-written `@AutoConfiguration` classes (for web servers, databases, JSON, security, caching, etc.). When `@EnableAutoConfiguration` runs, Spring reads that list—and passes every candidate through a chain of **Conditional Gatekeepers**.

#### Step 2: The Conditional Gatekeepers (`@ConditionalOn*`)

```text
Spring Boot Startup
       │
       ▼
Reads AutoConfiguration.imports (140+ candidate classes)
       │
       ├──> [@ConditionalOnClass] Is library JAR on the classpath?
       │         ├── NO  ──> SKIP (e.g., no Postgres JAR -> skip Postgres setup!)
       │         └── YES ──> Check next condition
       │
       ├──> [@ConditionalOnMissingBean] Did the user define their own bean?
       │         ├── NO (User created one!) ──> BACK OFF! Respect user's bean!
       │         └── YES (None exists)      ──> Check next condition
       │
       └──> [@ConditionalOnProperty] Is property enabled in application.yml?
                 ├── NO  ──> SKIP
                 └── YES ──> INSTANTIATE default Spring Boot Bean!
```

| Conditional Annotation | What It Checks | Practical Example |
| :--- | :--- | :--- |
| **`@ConditionalOnClass`** | Passes only if given `.class` files exist on the classpath. | Only auto-configure Tomcat/MVC if `spring-boot-starter-web` is in `pom.xml`. |
| **`@ConditionalOnMissingClass`** | Passes only if a class is **absent**. | Provide a fallback component when an optional library isn't installed. |
| **`@ConditionalOnBean`** | Passes only if another specific bean already exists. | Only wire a helper bean if a primary service bean exists. |
| **`@ConditionalOnMissingBean`** | Passes only if **you haven't** defined your own custom bean. **This is why Spring Boot never gets in your way!** | Spring creates a default bean *only* if you didn't write your own `@Bean`. |
| **`@ConditionalOnProperty`** | Passes only if a config key matches in `application.properties` / `application.yml`. | Turn a feature bean on/off via `app.metrics.enabled=true`. |

#### Hands-On Example 1: Peeking Under the Hood with `--debug`

Run your `boot-quickstart` app with `--debug`:
- In IntelliJ: **Edit Configurations... -> Program arguments:** `--debug` (or terminal `./mvnw spring-boot:run -Dspring-boot.run.arguments="--debug"`).

**Expected Console Output (Excerpt — CONDITIONS EVALUATION REPORT):**
```text
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
   PropertyPlaceholderAutoConfiguration matched:
      - @ConditionalOnMissingBean (types: org.springframework.context.support.PropertySourcesPlaceholderConfigurer) matched

Negative matches:
-----------------
   DispatcherServletAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.servlet.DispatcherServlet'
```

Look how crystal clear that report is: `DispatcherServletAutoConfiguration` *did not match* purely because we haven't added `spring-boot-starter-web` yet!

#### Hands-On Example 2: Writing Your Own `@ConditionalOnProperty` & `@ConditionalOnMissingBean`

You can use these exact annotations in your own apps:

```java
// File: src/main/java/com/example/bootquickstart/conditional/NotificationChannel.java
package com.example.bootquickstart.conditional;

public interface NotificationChannel {
    void notifyUser(String msg);
}
```

```java
// File: src/main/java/com/example/bootquickstart/conditional/ConditionalConfig.java
package com.example.bootquickstart.conditional;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ConditionalConfig {

    // Active ONLY when app.slack.enabled=true in application.properties/yml!
    @Bean
    @ConditionalOnProperty(name = "app.slack.enabled", havingValue = "true")
    public NotificationChannel slackChannel() {
        return msg -> System.out.println("[SLACK] " + msg);
    }

    // Fallback bean created ONLY IF no other NotificationChannel bean was created!
    @Bean
    @ConditionalOnMissingBean(NotificationChannel.class)
    public NotificationChannel consoleFallbackChannel() {
        return msg -> System.out.println("[CONSOLE FALLBACK] " + msg);
    }
}
```

Add a `CommandLineRunner` inside `BootQuickstartApplication` (or `ConditionalDemoRunner`):

```java
// File: src/main/java/com/example/bootquickstart/conditional/ConditionalRunner.java
package com.example.bootquickstart.conditional;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class ConditionalRunner implements CommandLineRunner {

    private final NotificationChannel channel;

    public ConditionalRunner(NotificationChannel channel) {
        this.channel = channel;
    }

    @Override
    public void run(String... args) {
        channel.notifyUser("Deployment succeeded!");
    }
}
```

- Run with empty `application.properties`: prints `[CONSOLE FALLBACK] Deployment succeeded!`
- Add `app.slack.enabled=true` to `src/main/resources/application.properties` and re-run: prints `[SLACK] Deployment succeeded!`

#### Section 2.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 2.3:**
> Reuse `boot-quickstart`. Create package `com.example.lab23` inside `src/main/java/com/example/bootquickstart/lab23/` (remember: keep it *under* `com.example.bootquickstart` so `@ComponentScan` finds it!). Edit `src/main/resources/application.properties` and run `BootQuickstartApplication`.

**Exercise 2.3.1 — Feature Flagged Bean with `@ConditionalOnProperty`**
Create a `ReportFormatter` interface with `String format(String title)` and two `@Bean` methods in a `@Configuration` class:
1. `jsonFormatter()` active when `app.format=json` (`@ConditionalOnProperty(name = "app.format", havingValue = "json")`).
2. `plainFormatter()` guarded by `@ConditionalOnMissingBean(ReportFormatter.class)` as the default.
Inject `ReportFormatter` into a `CommandLineRunner` and test both with `app.format=json` and without it.

**Exercise 2.3.2 — Inspecting `--debug` Auto-Configuration**
Run `BootQuickstartApplication` with `--debug` in IntelliJ Program Arguments, search the Run console (`Cmd+F` on Mac / `Ctrl+F`) for `Negative matches:` and find 2 technologies Spring Boot skipped because their libraries aren't in `pom.xml`.

##### Answers — Section 2.3

<details>
<summary>Solution: Exercise 2.3.1 — Feature-Flagged ReportFormatter</summary>

```java
// File: src/main/java/com/example/bootquickstart/lab23/FormatterConfig.java
package com.example.bootquickstart.lab23;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

interface ReportFormatter {
    String format(String title);
}

@Configuration
public class FormatterConfig {

    @Bean
    @ConditionalOnProperty(name = "app.format", havingValue = "json")
    public ReportFormatter jsonFormatter() {
        return title -> "{\"report\": \"" + title + "\"}";
    }

    @Bean
    @ConditionalOnMissingBean(ReportFormatter.class)
    public ReportFormatter plainFormatter() {
        return title -> "REPORT: " + title;
    }

    @Bean
    public CommandLineRunner testFormatter(ReportFormatter formatter) {
        return args -> System.out.println("Formatted -> " + formatter.format("Q4 Sales"));
    }
}
```

**Expected Output (default):** `Formatted -> REPORT: Q4 Sales`
**Expected Output (with `app.format=json` in `application.properties`):** `Formatted -> {"report": "Q4 Sales"}`
</details>

<details>
<summary>Solution: Exercise 2.3.2 — Reading Negative Matches</summary>

In `--debug` output under `Negative matches:`, you'll see classes such as `DataSourceAutoConfiguration` (missing `javax.sql.DataSource` / JDBC drivers or embedded DB), `DispatcherServletAutoConfiguration` (missing Spring MVC), and `SecurityAutoConfiguration` (missing Spring Security).
</details>

---

### 2.4 Configuration Mastery: YAML, `@Value`, `@ConfigurationProperties` & Profiles

Hardcoding server ports, feature flags, or API URLs in Java source code forces you to recompile every time you change an environment. Spring Boot solves this with **Externalized Configuration**.

#### 1. `application.properties` vs. `application.yml`

Spring Boot reads `src/main/resources/application.properties` or `src/main/resources/application.yml` automatically.

```properties
# application.properties (Flat key=value)
app.store.name=TechHub
app.store.tax-rate=0.08
app.store.support-email=help@techhub.dev
```

```yaml
# application.yml (Hierarchical — cleaner for nested config!)
app:
  store:
    name: TechHub
    tax-rate: 0.08
    support-email: help@techhub.dev
```

> [!WARNING]
> **YAML Indentation Rule:** YAML uses **spaces only** (typically 2 spaces per level)—**never TAB characters**! And delete `application.properties` (or keep only one primary file) if you switch to `application.yml`, so you don't accidentally edit the wrong file.

#### 2. Reading Configuration in Java: `@Value` vs. `@ConfigurationProperties`

##### Approach A: Quick Single Value with `@Value`

Use `@Value` when you only need 1 or 2 standalone values:

```java
@Value("${app.store.name:Default Store}") // ':Default Store' is a fallback if missing!
private String storeName;
```

##### Approach B: Type-Safe Config with `@ConfigurationProperties` + Java Records (Recommended!)

When you have a group of related settings, bind the entire YAML prefix directly into an immutable **Java Record**! Spring Boot even validates it at startup if you add `@Validated` later.

#### 3. Spring Profiles (`dev`, `test`, `prod`)

Your laptop (`dev`) uses different settings from a live server (`prod`). **Spring Profiles** solve this cleanly:
- Base settings go in `application.yml`.
- Profile overrides go in `application-dev.yml` and `application-prod.yml`.
- You can also mark beans with `@Profile("dev")` or `@Profile("prod")` so certain beans ONLY load in that environment!

```text
Spring Boot Configuration Precedence (Highest Wins!):
  1. Command-line flags       (--app.store.name=CliOverride)
  2. Environment variables    (APP_STORE_NAME=EnvOverride)
  3. Profile-specific YAML    (application-prod.yml)
  4. Default YAML             (application.yml)
```

#### Hands-On Example: `@ConfigurationProperties` Record + Profiles

Delete `src/main/resources/application.properties` and create `application.yml`, `application-dev.yml`, and `application-prod.yml`:

```yaml
# File: src/main/resources/application.yml
spring:
  application:
    name: boot-quickstart
  profiles:
    active: dev   # Default active profile when none is specified

app:
  store:
    name: TechHub Base
    tax-rate: 0.05
    support-email: support@techhub.local
```

```yaml
# File: src/main/resources/application-dev.yml
app:
  store:
    name: TechHub [LOCAL DEV]
    tax-rate: 0.00
```

```yaml
# File: src/main/resources/application-prod.yml
app:
  store:
    name: TechHub [PRODUCTION]
    tax-rate: 0.18
    support-email: care@techhub.com
```

Now bind `app.store.*` to a clean Java Record:

```java
// File: src/main/java/com/example/bootquickstart/config/StoreProperties.java
package com.example.bootquickstart.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

// Binds app.store.name -> name, app.store.tax-rate -> taxRate, etc. automatically!
@ConfigurationProperties(prefix = "app.store")
public record StoreProperties(
        String name,
        double taxRate,
        String supportEmail
) {}
```

Enable `@ConfigurationPropertiesScan` (or `@EnableConfigurationProperties(StoreProperties.class)`) and print it from a runner:

```java
// File: src/main/java/com/example/bootquickstart/config/ConfigDemoRunner.java
package com.example.bootquickstart.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
public class ConfigDemoRunner implements CommandLineRunner {

    private final StoreProperties storeProps;
    private final String appName;

    public ConfigDemoRunner(
            StoreProperties storeProps,
            @Value("${spring.application.name}") String appName) {
        this.storeProps = storeProps;
        this.appName = appName;
    }

    @Override
    public void run(String... args) {
        System.out.println("App Name      : " + appName);
        System.out.println("Store Name    : " + storeProps.name());
        System.out.println("Tax Rate      : " + storeProps.taxRate());
        System.out.println("Support Email : " + storeProps.supportEmail());
    }
}

// This bean ONLY loads when the 'dev' profile is active!
@Component
@Profile("dev")
class DevStartupBanner implements CommandLineRunner {
    @Override
    public void run(String... args) {
        System.out.println("[DEV PROFILE ACTIVE] Running with local zero-tax test mode.");
    }
}
```

Remember to add `@ConfigurationPropertiesScan` on `BootQuickstartApplication`:

```java
@SpringBootApplication
@ConfigurationPropertiesScan // Automatically discovers @ConfigurationProperties records/classes!
public class BootQuickstartApplication { ... }
```

**Expected Console Output (Default `dev` profile):**
```text
App Name      : boot-quickstart
Store Name    : TechHub [LOCAL DEV]
Tax Rate      : 0.0
Support Email : support@techhub.local
[DEV PROFILE ACTIVE] Running with local zero-tax test mode.
```

Now override the profile on the command line (or in IntelliJ **Edit Configurations -> Program arguments:** `--spring.profiles.active=prod`):

**Expected Console Output (`prod` profile):**
```text
App Name      : boot-quickstart
Store Name    : TechHub [PRODUCTION]
Tax Rate      : 0.18
Support Email : care@techhub.com
```
*(Notice `DevStartupBanner` disappeared because `@Profile("dev")` didn't match `prod`, and `supportEmail` switched from `support@techhub.local` to `care@techhub.com`!)*

#### Section 2.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 2.4:**
> Reuse `boot-quickstart`. Add `@ConfigurationPropertiesScan` to `BootQuickstartApplication`. Switch profiles in IntelliJ via **Run dropdown -> Edit Configurations... -> Active profiles** (Ultimate) or **Program arguments:** `--spring.profiles.active=prod` (Community & Ultimate).

**Exercise 2.4.1 — `@ConfigurationProperties` Record for Pagination Defaults**
Add YAML settings under `app.pagination` (`default-page-size: 20`, `max-page-size: 100`). Bind them to an immutable Java record `PaginationProperties` using `@ConfigurationProperties(prefix = "app.pagination")` and print both values in a `CommandLineRunner`.

**Exercise 2.4.2 — Profile-Swapped Bean (`@Profile`)**
Create an interface `PaymentClient` with `String providerName()` and two `@Component` classes: `MockPaymentClient` (`@Profile("dev")`) and `LivePaymentClient` (`@Profile("prod")`). Inject `PaymentClient` into a `CommandLineRunner`, run with `dev`, then switch to `--spring.profiles.active=prod` and verify the active bean swaps without changing Java code!

**Exercise 2.4.3 — CLI Precedence Override**
Keep `spring.profiles.active: dev` in `application.yml`, and run the app with program argument `--app.store.name=FlashSaleStore`. Verify which value wins (`application-dev.yml` vs CLI flag)!

##### Answers — Section 2.4

<details>
<summary>Solution: Exercise 2.4.1 — PaginationProperties Record</summary>

```yaml
# Add to src/main/resources/application.yml
app:
  pagination:
    default-page-size: 20
    max-page-size: 100
```

```java
// File: src/main/java/com/example/bootquickstart/lab24/PaginationProperties.java
package com.example.bootquickstart.lab24;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.pagination")
public record PaginationProperties(int defaultPageSize, int maxPageSize) {}
```

```java
// File: src/main/java/com/example/bootquickstart/lab24/PaginationRunner.java
package com.example.bootquickstart.lab24;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class PaginationRunner implements CommandLineRunner {
    private final PaginationProperties props;
    public PaginationRunner(PaginationProperties props) { this.props = props; }

    @Override
    public void run(String... args) {
        System.out.println("Default Page Size=" + props.defaultPageSize() + ", Max=" + props.maxPageSize());
    }
}
```
</details>

<details>
<summary>Solution: Exercise 2.4.2 — Profile-Specific PaymentClient</summary>

```java
// File: src/main/java/com/example/bootquickstart/lab24/ProfilePaymentDemo.java
package com.example.bootquickstart.lab24;

import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

interface PaymentClient { String providerName(); }

@Component
@Profile("dev")
class MockPaymentClient implements PaymentClient {
    public String providerName() { return "SANDBOX_FAKE_PAY"; }
}

@Component
@Profile("prod")
class LivePaymentClient implements PaymentClient {
    public String providerName() { return "LIVE_STRIPE_PROD"; }
}

@Component
public class ProfilePaymentDemo implements CommandLineRunner {
    private final PaymentClient client;
    public ProfilePaymentDemo(PaymentClient client) { this.client = client; }

    @Override
    public void run(String... args) {
        System.out.println("Active payment provider: " + client.providerName());
    }
}
```
</details>

<details>
<summary>Solution: Exercise 2.4.3 — CLI Override Wins</summary>

`Store Name : FlashSaleStore`! Command-line arguments (`--app.store.name=...`) sit at the very top of Spring Boot's property precedence hierarchy, overriding `application.yml`, `application-dev.yml`, and environment variables.
</details>

---

### 2.5 Essential Logging from Day 1 (SLF4J & Logback Basics)

Up to now we used `System.out.println(...)` for quick console learning. Before we build real REST APIs in Chapter 3, let's switch to real **Java Logging**!

#### Why Stop Using `System.out.println()`?

1. **Performance Bottleneck:** `System.out` acquires a global synchronization lock—multiple web threads block waiting to print!
2. **No Severity Levels:** You cannot silence debug messages in production without deleting code.
3. **Zero Context:** No timestamp, no thread name, no class name.

Spring Boot includes **SLF4J** (the logging interface) backed by **Logback** (the default logging engine) inside every starter—zero extra dependencies needed!

#### The 5 Log Levels (Lowest to Highest)

```text
TRACE  (most verbose) -> Step-by-step trace details
DEBUG                 -> Developer diagnostics (disabled by default!)
INFO   (default)      -> Startup events, normal business milestones
WARN                  -> Unusual but recoverable events (retries, fallbacks)
ERROR  (most severe)  -> Failures, unhandled exceptions
```

If a package's level is set to `INFO` (the default), `INFO`, `WARN`, and `ERROR` print—while `DEBUG` and `TRACE` are completely suppressed!

#### Always Use `{}` Placeholders (Parameterized Logging)

```java
// BAD: String concatenation builds strings even when DEBUG is turned off!
log.debug("User " + userId + " bought " + itemCount + " items");

// GOOD: Fast parameterized logging — SLF4J skips building the string if DEBUG is off!
log.debug("User {} bought {} items", userId, itemCount);
```

#### Hands-On Example: SLF4J Logging & Dynamic Levels in `application.yml`

```yaml
# Add to src/main/resources/application.yml
logging:
  level:
    root: INFO
    com.example.bootquickstart.logging: DEBUG   # Turn on DEBUG only for this package!
```

```java
// File: src/main/java/com/example/bootquickstart/logging/LoggingDemoRunner.java
package com.example.bootquickstart.logging;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class LoggingDemoRunner implements CommandLineRunner {

    private static final Logger log = LoggerFactory.getLogger(LoggingDemoRunner.class);

    @Override
    public void run(String... args) {
        String orderId = "ORD-42";
        log.trace("This TRACE line stays hidden because package level is DEBUG.");
        log.debug("Inspecting order payload for {}", orderId);
        log.info("Order {} processed successfully.", orderId);
        log.warn("Inventory running low for item SKU-101.");
        log.error("Simulated error log for demonstration on {}", orderId);
    }
}
```

**Expected Console Output:**
```text
2026-11-30T18:15:10.112+05:30 DEBUG 14820 --- [boot-quickstart] [main] c.e.b.logging.LoggingDemoRunner : Inspecting order payload for ORD-42
2026-11-30T18:15:10.113+05:30  INFO 14820 --- [boot-quickstart] [main] c.e.b.logging.LoggingDemoRunner : Order ORD-42 processed successfully.
2026-11-30T18:15:10.113+05:30  WARN 14820 --- [boot-quickstart] [main] c.e.b.logging.LoggingDemoRunner : Inventory running low for item SKU-101.
2026-11-30T18:15:10.113+05:30 ERROR 14820 --- [boot-quickstart] [main] c.e.b.logging.LoggingDemoRunner : Simulated error log for demonstration on ORD-42
```

*(Later in Chapter 7, we will take logging to production scale with rolling compressed log files, `logback-spring.xml`, MDC Request Correlation IDs, and Log4j2!)*

#### Section 2.5 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 2.5:**
> Reuse `boot-quickstart`. Add `logging.level...` in `application.yml`, create package `com.example.bootquickstart.lab25`, and run `BootQuickstartApplication`.

**Exercise 2.5.1 — Filtering by Log Level**
Create a `@Component` `LogFilterDemo` implementing `CommandLineRunner` that logs one `DEBUG`, one `INFO`, and one `WARN` message. First set `logging.level.com.example.bootquickstart.lab25: WARN` in `application.yml` and verify only `WARN` prints. Then change it to `INFO` and re-run.

**Exercise 2.5.2 — Logging Exceptions with Stack Traces**
In SLF4J, passing an `Exception` object as the **last argument** (`log.error("Failed for order {}", id, ex);` — notice NO `{}` placeholder for `ex`!) prints the full stack trace cleanly. Write a try/catch block around `Integer.parseInt("abc")` and log it with `log.error(...)`.

##### Answers — Section 2.5

<details>
<summary>Solution: Exercise 2.5.1 & 2.5.2 — Log Filtering & Exception Logging</summary>

```java
// File: src/main/java/com/example/bootquickstart/lab25/LogFilterDemo.java
package com.example.bootquickstart.lab25;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class LogFilterDemo implements CommandLineRunner {
    private static final Logger log = LoggerFactory.getLogger(LogFilterDemo.class);

    @Override
    public void run(String... args) {
        log.debug("Debug diagnostics");
        log.info("Normal operation info");
        log.warn("Warning alert");

        try {
            Integer.parseInt("abc");
        } catch (NumberFormatException ex) {
            // Note: NO '{}' for 'ex' — SLF4J automatically prints the full stack trace!
            log.error("Could not parse quantity '{}'", "abc", ex);
        }
    }
}
```
</details>

---

## Chapter 3: Building RESTful Web APIs with Spring Web MVC

Now that you understand Spring Core beans, Auto-Configuration, `application.yml`, and SLF4J logging, you are ready to expose your Java code to browsers, mobile apps, and other services over **HTTP**!

In this chapter, we intentionally store data in a fast **in-memory `ConcurrentHashMap`** so you master **everything about Web APIs—HTTP, `DispatcherServlet`, DTOs, Jackson JSON, CRUD, Validation, RFC 7807 Errors, Swagger UI, `MockMvc`, `RestClient`, and SSE**—before connecting real SQL databases in Chapter 4.

---

### 3.1 Web & HTTP Fundamentals + Your First `@RestController` & `DispatcherServlet`

#### Networking Primitives in 60 Seconds

When your browser visits `http://localhost:8080/hello`:
- **IP Address:** Identifies the machine on a network (`127.0.0.1` / `localhost` = your own computer).
- **Port (`0–65535`):** Identifies which program on that machine receives the traffic (`80` for HTTP, `443` for HTTPS, **`8080`** default for Spring Boot).
- **TCP Socket:** The reliable byte pipe connecting client and server.
- **HTTP (HyperText Transfer Protocol):** A plain-text request/response conversation sent over that TCP pipe.

#### Turning `boot-quickstart` into a Web App

Add **one single starter** to `pom.xml` (or check **Spring Web** on `start.spring.io`):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

That single dependency brings in **Embedded Apache Tomcat**, **Spring MVC**, and **Jackson JSON**.

#### Hands-On Example: Your First `@RestController`

```java
// File: src/main/java/com/example/webdemo/api/HelloController.java
package com.example.webdemo.api;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

// @RestController = @Controller + @ResponseBody
// Tells Spring: "Return values from these methods go straight into the HTTP Response Body!"
@RestController
public class HelloController {

    @GetMapping("/hello")
    public String sayHello() {
        return "Hello, Spring Boot Web!";
    }
}
```

Run your main application class in IntelliJ. Notice that the app **stays running** instead of exiting because Embedded Tomcat is now listening on port `8080`!

**Expected Startup Log:**
```text
INFO ... o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
INFO ... c.e.w.WebDemoApplication                 : Started WebDemoApplication in 1.18 seconds
```

Now open IntelliJ's Terminal (or a browser) and test with `curl -i`:

```bash
curl -i http://localhost:8080/hello
```

**Expected HTTP Response:**
```text
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8
Content-Length: 24

Hello, Spring Boot Web!
```

#### URI vs. URL & HTTP Verbs (Safe vs. Idempotent)

- **URI (Uniform Resource Identifier):** Path identifying a resource, e.g., `/api/v1/products/42`.
- **URL (Uniform Resource Locator):** Full network address including scheme & host, e.g., `http://localhost:8080/api/v1/products/42`.

| HTTP Verb | Purpose | Safe (No server state change)? | Idempotent ($N$ calls = 1 call)? | Typical Status |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | Read resource | **Yes** | **Yes** | `200 OK` |
| `POST` | Create new resource | **No** | **No** (creates duplicates!) | `201 Created` |
| `PUT` | Replace entire resource | **No** | **Yes** | `200 OK` |
| `PATCH` | Partially update fields | **No** | Usually No | `200 OK` |
| `DELETE` | Remove resource | **No** | **Yes** | `204 No Content` |

#### Under the Hood: How `DispatcherServlet` Handles Every Request

Spring MVC uses the **Front Controller Design Pattern**: every HTTP request enters one central traffic controller called **`DispatcherServlet`**:

```text
Browser / curl
      │  1. TCP HTTP: GET /hello
      ▼
[ Embedded Tomcat & Servlet Filters ]
      │  2. Hands HttpServletRequest to Spring MVC
      ▼
[ DispatcherServlet (Air Traffic Controller) ]
      │
      ├── 3. Asks HandlerMapping: "Which controller method handles GET /hello?"
      │      └── Returns: HelloController.sayHello()
      │
      ├── 4. Asks HandlerAdapter + ArgumentResolvers:
      │      "Extract any path variables, query params, or JSON body."
      │
      ├── 5. Invokes HelloController.sayHello() ──> returns "Hello, Spring Boot Web!"
      │
      └── 6. HttpMessageConverter writes String (or JSON via Jackson) to HTTP Response!
             └── HTTP/1.1 200 OK
```

#### Section 3.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 3 Exercises:**
> 1. On [start.spring.io](https://start.spring.io), create a new project named `web-api-lab` (`Group: com.example`, `Artifact: web-api-lab`, Java `21`, Spring Boot `3.5.x`) and add **Spring Web** (later in Section 3.5 we'll add **Validation**).
> 2. Open `pom.xml` in IntelliJ as a project.
> 3. Run `WebApiLabApplication` via the green Play button.
> 4. Test endpoints using IntelliJ's built-in Terminal (`curl -i http://localhost:8080/...`) OR right-click project -> **New -> HTTP Request** (`test.http` file) in IntelliJ Ultimate / browser! *(Remember to restart the app after adding new Java files, or stop/rerun with the green circular Rerun button.)*

**Exercise 3.1.1 — Multi-Endpoint Status Controller**
Create a `@RestController` named `StatusController` with two endpoints:
- `GET /ping` returning `"pong"`
- `GET /version` returning `"v1.0.0"`
Verify both with `curl -i http://localhost:8080/ping` and `curl -i http://localhost:8080/version`.

**Exercise 3.1.2 — Observe Automatic Port Collision & Fix It**
While your app is already running on port `8080`, try running a second instance (or read why port binding fails) and practice changing the port in `src/main/resources/application.yml` to `server.port: 8081`. Verify `curl http://localhost:8081/ping` succeeds!

##### Answers — Section 3.1

<details>
<summary>Solution: Exercise 3.1.1 & 3.1.2 — StatusController & Server Port</summary>

```java
// File: src/main/java/com/example/webapilab/api/StatusController.java
package com.example.webapilab.api;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class StatusController {

    @GetMapping("/ping")
    public String ping() {
        return "pong";
    }

    @GetMapping("/version")
    public String version() {
        return "v1.0.0";
    }
}
```

```yaml
# Optional port change in src/main/resources/application.yml
server:
  port: 8081
```

**Expected `curl` Output:**
```bash
$ curl -i http://localhost:8081/ping
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8
Content-Length: 4

pong
```
</details>

---

### 3.2 Accepting Inputs: `@PathVariable`, `@RequestParam` & `@RequestHeader`

Real endpoints must read dynamic data sent by clients in three places of an HTTP request:

```text
GET  /api/v1/users/42/orders?status=SHIPPED&limit=10   HTTP/1.1
                   ▲             ▲            ▲
             @PathVariable  @RequestParam  @RequestParam
Host: localhost:8080
X-Tenant-Id: acme-corp     <── @RequestHeader
```

#### Hands-On Example: All Three Input Types in One Controller

```java
// File: src/main/java/com/example/webdemo/api/InputDemoController.java
package com.example.webdemo.api;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/demo") // Prefix shared by all methods in this controller
public class InputDemoController {

    // 1. @PathVariable: captures dynamic segment from the URL path itself
    // GET /api/v1/demo/greet/alice
    @GetMapping("/greet/{username}")
    public String greet(@PathVariable String username) {
        return "Welcome back, " + username + "!";
    }

    // Automatic type conversion: String "42" -> Long 42L, "7" -> Integer 7
    // GET /api/v1/demo/users/42/badges/7
    @GetMapping("/users/{userId}/badges/{badgeId}")
    public String userBadge(@PathVariable Long userId, @PathVariable Integer badgeId) {
        return "User #" + userId + " owns Badge #" + badgeId;
    }

    // 2. @RequestParam: captures '?key=value' query parameters (great for filters & pagination)
    // GET /api/v1/demo/search?keyword=keyboard&page=1&limit=5
    @GetMapping("/search")
    public String search(
            @RequestParam(required = false) String keyword,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int limit) {
        return "Searching keyword=" + keyword + " | page=" + page + " | limit=" + limit;
    }

    // 3. @RequestHeader: captures HTTP request headers (tenant IDs, locales, API tokens)
    // GET /api/v1/demo/tenant
    @GetMapping("/tenant")
    public String inspectHeaders(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestHeader(value = "Accept-Language", defaultValue = "en-US") String language) {
        return "Tenant=" + tenantId + " | Language=" + language;
    }
}
```

**Test Commands & Expected Outputs:**
```bash
$ curl http://localhost:8080/api/v1/demo/greet/alice
Welcome back, alice!

$ curl "http://localhost:8080/api/v1/demo/search?keyword=mouse"
Searching keyword=mouse | page=0 | limit=20

$ curl -H "X-Tenant-Id: acme-prod" http://localhost:8080/api/v1/demo/tenant
Tenant=acme-prod | Language=en-US

$ curl -i http://localhost:8080/api/v1/demo/tenant
HTTP/1.1 400
... (400 Bad Request because required header 'X-Tenant-Id' was missing!)
```

#### Section 3.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.2:**
> Reuse `web-api-lab` (`server.port` back to default `8080` or keep `8081`). Add new `@RestController` classes inside `com.example.webapilab.api`, restart the app in IntelliJ, and run `curl` in the Terminal.

**Exercise 3.2.1 — Calculator Endpoint Using `@PathVariable` & `@RequestParam`**
Create `CalculatorController` at `/api/v1/calc` with:
- `GET /api/v1/calc/add/{a}/{b}` returning `a + b` (use `int` or `double` path variables).
- `GET /api/v1/calc/multiply?a=4&b=5` where `b` defaults to `"1"` if omitted.

**Exercise 3.2.2 — Client Device Inspector with `@RequestHeader`**
Create `GET /api/v1/device` accepting the standard `"User-Agent"` header (`@RequestHeader(value = "User-Agent", defaultValue = "unknown")`) and an optional `"X-Debug-Mode"` boolean header (`defaultValue = "false"`), returning `"Agent=<ua> | Debug=<flag>"`.

##### Answers — Section 3.2

<details>
<summary>Solution: Exercise 3.2.1 — CalculatorController</summary>

```java
// File: src/main/java/com/example/webapilab/api/CalculatorController.java
package com.example.webapilab.api;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/calc")
public class CalculatorController {

    @GetMapping("/add/{a}/{b}")
    public double add(@PathVariable double a, @PathVariable double b) {
        return a + b;
    }

    @GetMapping("/multiply")
    public double multiply(
            @RequestParam double a,
            @RequestParam(defaultValue = "1") double b) {
        return a * b;
    }
}
```

**Expected Output:**
```bash
$ curl http://localhost:8080/api/v1/calc/add/12/8
20.0
$ curl "http://localhost:8080/api/v1/calc/multiply?a=7"
7.0
```
</details>

<details>
<summary>Solution: Exercise 3.2.2 — Device Header Inspector</summary>

```java
// File: src/main/java/com/example/webapilab/api/DeviceController.java
package com.example.webapilab.api;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DeviceController {

    @GetMapping("/api/v1/device")
    public String inspectDevice(
            @RequestHeader(value = "User-Agent", defaultValue = "unknown") String userAgent,
            @RequestHeader(value = "X-Debug-Mode", defaultValue = "false") boolean debug) {
        return "Agent=" + userAgent + " | Debug=" + debug;
    }
}
```
</details>

---

### 3.3 JSON Serialization, Record DTOs & Jackson Deep Dive

Plain text strings don't take us far—modern APIs exchange structured **JSON**. Spring Boot bundles **Jackson** (`ObjectMapper`) inside `spring-boot-starter-web` to convert automatically between **JSON text on the wire** and **Java objects in memory**:

```text
Deserialization (Incoming HTTP @RequestBody):
  JSON Text: {"title":"Desk","price":199.0}  ──(Jackson)──>  CreateProductRequest Record

Serialization (Outgoing Controller Return):
  ProductResponse Record                     ──(Jackson)──>  JSON Text: {"id":1,"title":"Desk","price":199.0}
```

#### Introducing DTOs (Data Transfer Objects)

A **DTO** is an immutable object whose sole job is defining the **public network contract**—what your API accepts in `@RequestBody` and what your API returns to clients.

**Java 17+ Records are the ideal DTOs** because they are immutable, concise, and Jackson knows how to serialize/deserialize them out of the box!

Why keep dedicated Request/Response DTOs instead of reusing internal domain models?
1. **Input Safety:** `CreateProductRequest(String title, double price)` guarantees clients cannot pass internal fields like `id` or `internalCost`.
2. **Output Privacy:** `ProductResponse(Long id, String title, double price)` hides internal fields (like supplier cost or password hashes).
3. **API Stability:** You can refactor internal classes or database tables later without breaking mobile/web clients! *(In Chapter 4, we'll see even bigger database reasons why Entities must never leak into Controllers!)*

#### Essential Jackson Annotations

| Annotation | Effect | Example |
| :--- | :--- | :--- |
| `@JsonProperty("key")` | Renames the field in JSON. | `@JsonProperty("product_name") String title` |
| `@JsonIgnore` | Completely hides sensitive field from JSON. | `@JsonIgnore String internalCost` |
| `@JsonInclude(NON_NULL)` | Omits fields whose value is `null`. | `@JsonInclude(JsonInclude.Include.NON_NULL)` |
| `@JsonFormat(pattern=...)` | Formats dates/timestamps cleanly. | `@JsonFormat(pattern = "yyyy-MM-dd")` |
| `@JsonNaming(...)` | Auto-converts all camelCase fields to snake_case. | `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` |

#### Hands-On Example: DTOs + `@RequestBody` + Jackson `ObjectMapper`

```java
// File: src/main/java/com/example/webdemo/dto/CreateItemRequest.java
package com.example.webdemo.dto;

public record CreateItemRequest(String title, double price) {}
```

```java
// File: src/main/java/com/example/webdemo/dto/ItemResponse.java
package com.example.webdemo.dto;

import com.fasterxml.jackson.annotation.JsonFormat;
import com.fasterxml.jackson.annotation.JsonIgnore;
import com.fasterxml.jackson.annotation.JsonInclude;
import com.fasterxml.jackson.annotation.JsonProperty;

import java.time.Instant;

@JsonInclude(JsonInclude.Include.NON_NULL)
public record ItemResponse(
        Long id,
        @JsonProperty("product_name") String title,
        double price,
        @JsonIgnore String internalMarginNote,
        @JsonFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss'Z'", timezone = "UTC") Instant createdAt
) {}
```

```java
// File: src/main/java/com/example/webdemo/api/JacksonDemoController.java
package com.example.webdemo.api;

import com.example.webdemo.dto.CreateItemRequest;
import com.example.webdemo.dto.ItemResponse;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.web.bind.annotation.*;

import java.time.Instant;

@RestController
@RequestMapping("/api/v1/jackson-demo")
public class JacksonDemoController {

    private final ObjectMapper objectMapper; // Auto-configured singleton bean by Spring Boot!

    public JacksonDemoController(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    // @RequestBody triggers Jackson to deserialize incoming JSON into CreateItemRequest
    @PostMapping
    public ItemResponse preview(@RequestBody CreateItemRequest request) {
        return new ItemResponse(
                1L,
                request.title(),
                request.price(),
                "SECRET: 40% margin", // Hidden by @JsonIgnore!
                Instant.now()
        );
    }

    // Programmatic ObjectMapper usage: writeValueAsString, readValue, readTree
    @GetMapping("/manual")
    public String manualMapperDemo() throws JsonProcessingException {
        ItemResponse dto = new ItemResponse(99L, "Mouse", 49.50, "hidden", Instant.now());
        String json = objectMapper.writeValueAsString(dto);

        JsonNode tree = objectMapper.readTree(json);
        return "JSON=" + json + " | Extracted product_name=" + tree.path("product_name").asText();
    }
}
```

**Test Command & Expected JSON Response:**
```bash
$ curl -X POST http://localhost:8080/api/v1/jackson-demo \
  -H "Content-Type: application/json" \
  -d '{"title":"Mechanical Keyboard","price":129.99}'
```
```json
{
  "id": 1,
  "product_name": "Mechanical Keyboard",
  "price": 129.99,
  "createdAt": "2026-11-30T12:45:00Z"
}
```
*(Notice `"title"` became `"product_name"` and `"internalMarginNote"` vanished!)*

#### Section 3.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.3:**
> Reuse `web-api-lab`. Create DTO records in `com.example.webapilab.dto` and a controller in `com.example.webapilab.api`. Restart the app and send JSON using `curl -X POST ... -H "Content-Type: application/json" -d '{...}'`.

**Exercise 3.3.1 — Snake-Case User Profile DTO**
Create a record `UserProfileDto(Long userId, String fullName, String secretPin)` annotated with `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` and `@JsonIgnore` on `secretPin`. Expose `GET /api/v1/profile/sample` returning a sample `UserProfileDto` and verify `"user_id"` and `"full_name"` appear in JSON while `secretPin` is hidden.

**Exercise 3.3.2 — Echoing & Parsing Dynamic JSON with `ObjectMapper`**
Write a `POST /api/v1/inspect-json` endpoint that accepts raw JSON as `@RequestBody String rawJson`, parses it with `objectMapper.readTree(rawJson)`, and returns `"Received event: " + root.path("event").asText("NONE")`.

##### Answers — Section 3.3

<details>
<summary>Solution: Exercise 3.3.1 — Snake-Case DTO</summary>

```java
// File: src/main/java/com/example/webapilab/dto/UserProfileDto.java
package com.example.webapilab.dto;

import com.fasterxml.jackson.annotation.JsonIgnore;
import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;

@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public record UserProfileDto(
        Long userId,
        String fullName,
        @JsonIgnore String secretPin
) {}
```

```java
// File: src/main/java/com/example/webapilab/api/ProfileController.java
package com.example.webapilab.api;

import com.example.webapilab.dto.UserProfileDto;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ProfileController {
    @GetMapping("/api/v1/profile/sample")
    public UserProfileDto sample() {
        return new UserProfileDto(10L, "Ada Lovelace", "9999");
    }
}
```

**Expected Output:** `{"user_id":10,"full_name":"Ada Lovelace"}`
</details>

<details>
<summary>Solution: Exercise 3.3.2 — Dynamic JsonNode Parsing</summary>

```java
// Add inside a @RestController injecting ObjectMapper
@PostMapping("/api/v1/inspect-json")
public String inspect(@RequestBody String rawJson) throws com.fasterxml.jackson.core.JsonProcessingException {
    var root = objectMapper.readTree(rawJson);
    return "Received event: " + root.path("event").asText("NONE");
}
```
</details>

---

### 3.4 Complete In-Memory CRUD REST API in Practice

Let's assemble a clean, production-shaped **CRUD** (Create, Read, Update, Delete) REST API using `ResponseEntity` for exact HTTP status codes and headers (`200 OK`, `201 Created` + `Location`, `204 No Content`, `404 Not Found`), backed by a thread-safe `ConcurrentHashMap`.

```text
CRUD HTTP Endpoint Map:
================================================================================
  GET    /api/v1/products              --> 200 OK (Filtered & paginated list)
  GET    /api/v1/products/{id}         --> 200 OK (Found)  |  404 Not Found
  POST   /api/v1/products              --> 201 Created + Header: Location: .../101
  PUT    /api/v1/products/{id}         --> 200 OK (Full replace) | 404 Not Found
  PATCH  /api/v1/products/{id}/price   --> 200 OK (Partial update)| 404 Not Found
  DELETE /api/v1/products/{id}         --> 204 No Content (Idempotent)
================================================================================
```

#### Hands-On Example: Complete Layered In-Memory Product API

```java
// File: src/main/java/com/example/webdemo/dto/ProductResponse.java
package com.example.webdemo.dto;

public record ProductResponse(Long id, String title, double price) {}
```

```java
// File: src/main/java/com/example/webdemo/dto/UpsertProductRequest.java
package com.example.webdemo.dto;

public record UpsertProductRequest(String title, double price) {}
```

```java
// File: src/main/java/com/example/webdemo/service/InMemoryProductService.java
package com.example.webdemo.service;

import com.example.webdemo.dto.ProductResponse;
import com.example.webdemo.dto.UpsertProductRequest;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

@Service
public class InMemoryProductService {

    private final Map<Long, ProductResponse> store = new ConcurrentHashMap<>();
    private final AtomicLong idSeq = new AtomicLong(100);

    public InMemoryProductService() {
        store.put(1L, new ProductResponse(1L, "Mechanical Keyboard", 129.99));
        store.put(2L, new ProductResponse(2L, "Wireless Mouse", 59.95));
    }

    public List<ProductResponse> list(String keyword, int page, int limit) {
        return store.values().stream()
                .filter(p -> keyword == null || p.title().toLowerCase().contains(keyword.toLowerCase()))
                .sorted(Comparator.comparing(ProductResponse::id))
                .skip((long) page * limit)
                .limit(limit)
                .toList();
    }

    public Optional<ProductResponse> findById(Long id) {
        return Optional.ofNullable(store.get(id));
    }

    public ProductResponse create(UpsertProductRequest req) {
        Long id = idSeq.incrementAndGet();
        ProductResponse created = new ProductResponse(id, req.title(), req.price());
        store.put(id, created);
        return created;
    }

    public Optional<ProductResponse> replace(Long id, UpsertProductRequest req) {
        if (!store.containsKey(id)) return Optional.empty();
        ProductResponse replaced = new ProductResponse(id, req.title(), req.price());
        store.put(id, replaced);
        return Optional.of(replaced);
    }

    public Optional<ProductResponse> updatePrice(Long id, double newPrice) {
        ProductResponse existing = store.get(id);
        if (existing == null) return Optional.empty();
        ProductResponse updated = new ProductResponse(existing.id(), existing.title(), newPrice);
        store.put(id, updated);
        return Optional.of(updated);
    }

    public void delete(Long id) {
        store.remove(id);
    }
}
```

```java
// File: src/main/java/com/example/webdemo/api/ProductCrudController.java
package com.example.webdemo.api;

import com.example.webdemo.dto.ProductResponse;
import com.example.webdemo.dto.UpsertProductRequest;
import com.example.webdemo.service.InMemoryProductService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/v1/products")
public class ProductCrudController {

    private final InMemoryProductService service;

    public ProductCrudController(InMemoryProductService service) {
        this.service = service;
    }

    @GetMapping
    public ResponseEntity<List<ProductResponse>> listProducts(
            @RequestParam(required = false) String keyword,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int limit) {
        return ResponseEntity.ok(service.list(keyword, page, limit));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getById(@PathVariable Long id) {
        return service.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @PostMapping
    public ResponseEntity<ProductResponse> create(@RequestBody UpsertProductRequest request) {
        ProductResponse created = service.create(request);
        // Builds http://localhost:8080/api/v1/products/101
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(created.id())
                .toUri();
        return ResponseEntity.created(location).body(created); // 201 Created + Location header
    }

    @PutMapping("/{id}")
    public ResponseEntity<ProductResponse> replace(
            @PathVariable Long id,
            @RequestBody UpsertProductRequest request) {
        return service.replace(id, request)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @PatchMapping("/{id}/price")
    public ResponseEntity<ProductResponse> updatePrice(
            @PathVariable Long id,
            @RequestParam double newPrice) {
        return service.updatePrice(id, newPrice)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

**Try Every Endpoint with `curl`:**
```bash
# 1. Create a product (watch for HTTP/1.1 201 and Location header!)
$ curl -i -X POST http://localhost:8080/api/v1/products \
  -H "Content-Type: application/json" \
  -d '{"title":"USB-C Hub","price":39.99}'
HTTP/1.1 201
Location: http://localhost:8080/api/v1/products/101
Content-Type: application/json

{"id":101,"title":"USB-C Hub","price":39.99}

# 2. Fetch by ID
$ curl http://localhost:8080/api/v1/products/101
{"id":101,"title":"USB-C Hub","price":39.99}

# 3. Partial update price
$ curl -X PATCH "http://localhost:8080/api/v1/products/101/price?newPrice=34.99"
{"id":101,"title":"USB-C Hub","price":34.99}

# 4. Delete & verify 404
$ curl -i -X DELETE http://localhost:8080/api/v1/products/101
HTTP/1.1 204
```

#### Section 3.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.4:**
> Reuse `web-api-lab`. Organize classes into `dto/`, `service/`, and `api/` sub-packages under `com.example.webapilab`. Restart and test via Terminal `curl` or an IntelliJ `.http` scratch file!

**Exercise 3.4.1 — In-Memory Book Catalog CRUD API**
Build a complete CRUD controller at `/api/v1/books` backed by `ConcurrentHashMap<Long, BookResponse>` supporting:
- `GET /api/v1/books` (list all)
- `GET /api/v1/books/{id}` (`200 OK` or `404 Not Found`)
- `POST /api/v1/books` (`201 Created` + `Location` header)
- `DELETE /api/v1/books/{id}` (`204 No Content`)

**Exercise 3.4.2 — Adding a `PATCH /api/v1/products/{id}/title` JSON Body Endpoint**
Extend `ProductCrudController` (or your `BookController`) with a `@PatchMapping("/{id}/title")` endpoint that accepts a tiny `UpdateTitleRequest(String title)` JSON body (instead of `@RequestParam`) and returns `404` if the ID doesn't exist or `200 OK` with the updated record.

##### Answers — Section 3.4

<details>
<summary>Solution: Exercise 3.4.1 — In-Memory Book CRUD API</summary>

```java
// File: src/main/java/com/example/webapilab/api/BookController.java
package com.example.webapilab.api;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

record BookResponse(Long id, String title, String author) {}
record CreateBookRequest(String title, String author) {}

@RestController
@RequestMapping("/api/v1/books")
public class BookController {
    private final Map<Long, BookResponse> books = new ConcurrentHashMap<>();
    private final AtomicLong seq = new AtomicLong(1);

    @GetMapping
    public List<BookResponse> list() {
        return List.copyOf(books.values());
    }

    @GetMapping("/{id}")
    public ResponseEntity<BookResponse> getById(@PathVariable Long id) {
        BookResponse book = books.get(id);
        return book != null ? ResponseEntity.ok(book) : ResponseEntity.notFound().build();
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@RequestBody CreateBookRequest req) {
        Long id = seq.getAndIncrement();
        BookResponse created = new BookResponse(id, req.title(), req.author());
        books.put(id, created);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(id).toUri();
        return ResponseEntity.created(location).body(created);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        books.remove(id);
    }
}
```
</details>

<details>
<summary>Solution: Exercise 3.4.2 — PATCH Endpoint Accepting JSON Body</summary>

```java
public record UpdateTitleRequest(String title) {}

@PatchMapping("/{id}/title")
public ResponseEntity<BookResponse> updateTitle(
        @PathVariable Long id,
        @RequestBody UpdateTitleRequest req) {
    BookResponse existing = books.get(id);
    if (existing == null) return ResponseEntity.notFound().build();
    BookResponse updated = new BookResponse(existing.id(), req.title(), existing.author());
    books.put(id, updated);
    return ResponseEntity.ok(updated);
}
```
</details>

---

### 3.5 Input Validation (`@Valid`), Global Error Handling (RFC 7807) & Package Architecture

Notice a flaw in Section 3.4: someone can send `{"title": "", "price": -50.0}` to `POST /api/v1/products`, and our API happily accepts it! Worse, if a service throws `NoSuchElementException`, Spring Boot returns a generic white-label `500` error instead of a helpful, standard JSON error.

#### Step 1: Add Bean Validation Starter

Add `spring-boot-starter-validation` to `pom.xml` (and click Maven Reload in IntelliJ):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

#### Step 2: Annotate Your Request DTO & Enable `@Valid`

Put constraints like `@NotBlank`, `@Positive`, `@Email`, `@Size` on your Request DTO, AND **never forget `@Valid`** in the controller parameter—without `@Valid`, Spring ignores the annotations completely!

*(Also note: if you put `@Positive` directly on a `@RequestParam` or `@PathVariable`, add `@Validated` at the top of the `@RestController` class!)*

#### Step 3: Standardized JSON Errors with RFC 7807 (`ProblemDetail`) & `@RestControllerAdvice`

Before Spring Boot 3, every team invented its own ad-hoc error JSON format (`{"msg":...}` vs `{"errorCode":...}`). **RFC 7807** defines one universal HTTP JSON error format natively supported in Spring Boot 3 via **`ProblemDetail`**:

```text
Request with invalid JSON {"title": "", "price": -5}
       │
       ▼
[@Valid triggers MethodArgumentNotValidException]
       │
       ▼
[@RestControllerAdvice intercepts exception globally]
       │
       ▼
Returns HTTP 400 Bad Request + RFC 7807 ProblemDetail JSON:
{
  "type": "https://api.example.com/errors/validation",
  "title": "Validation Failure",
  "status": 400,
  "detail": "Request payload failed validation checks",
  "instance": "/api/v1/products",
  "timestamp": "2026-11-30T13:00:00Z",
  "invalidParams": {
    "title": "Title cannot be blank",
    "price": "Price must be positive"
  }
}
```

#### Hands-On Example: Validated DTO + Global RFC 7807 Handler

```java
// File: src/main/java/com/example/webdemo/dto/UpsertProductRequest.java
package com.example.webdemo.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;

public record UpsertProductRequest(
        @NotBlank(message = "Title cannot be blank")
        @Size(min = 2, max = 100, message = "Title must be 2 to 100 characters")
        String title,

        @Positive(message = "Price must be strictly positive")
        double price
) {}
```

Update the controller parameter to `@Valid @RequestBody UpsertProductRequest request` (and throw `NoSuchElementException` for missing IDs so our global handler formats `404` cleanly as RFC 7807 too!):

```java
// File: src/main/java/com/example/webdemo/exception/GlobalApiExceptionHandler.java
package com.example.webdemo.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.net.URI;
import java.time.Instant;
import java.util.HashMap;
import java.util.Map;
import java.util.NoSuchElementException;

@RestControllerAdvice // Intercepts exceptions thrown by ANY @RestController
public class GlobalApiExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST,
                "Request payload failed validation checks"
        );
        problem.setTitle("Validation Failure");
        problem.setType(URI.create("https://api.example.com/errors/validation"));
        problem.setProperty("timestamp", Instant.now());

        Map<String, String> invalidFields = new HashMap<>();
        for (FieldError fe : ex.getBindingResult().getFieldErrors()) {
            invalidFields.put(fe.getField(), fe.getDefaultMessage());
        }
        problem.setProperty("invalidParams", invalidFields);
        return problem;
    }

    @ExceptionHandler(NoSuchElementException.class)
    public ProblemDetail handleNotFound(NoSuchElementException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND,
                ex.getMessage()
        );
        problem.setTitle("Resource Not Found");
        problem.setProperty("timestamp", Instant.now());
        return problem;
    }
}
```

**Test Bad Input with `curl -i`:**
```bash
$ curl -i -X POST http://localhost:8080/api/v1/products \
  -H "Content-Type: application/json" \
  -d '{"title":"","price":-15}'
HTTP/1.1 400
Content-Type: application/problem+json

{"type":"https://api.example.com/errors/validation","title":"Validation Failure","status":400,"detail":"Request payload failed validation checks","instance":"/api/v1/products","invalidParams":{"price":"Price must be strictly positive","title":"Title cannot be blank"},"timestamp":"2026-11-30T13:02:11Z"}
```

#### Package Architecture Best Practices: Package-by-Layer vs. Package-by-Feature

As your API grows past 15 files, how should you organize folders inside `src/main/java`?

```text
1. Package-by-Layer (Fine for small tutorials):
com.example.shop/
├── controller/   (ProductController, OrderController, UserController)
├── service/      (ProductService, OrderService, UserService)
├── repository/   (ProductRepo, OrderRepo, UserRepo)
└── dto/          (...)

2. Package-by-Feature (Recommended for real apps!):
com.example.shop/
├── common/
│   └── exception/GlobalApiExceptionHandler.java
├── product/      <-- Everything about Products lives right together!
│   ├── ProductController.java
│   ├── ProductService.java
│   └── dto/
└── order/        <-- Everything about Orders lives right together!
    ├── OrderController.java
    └── OrderService.java
```

*Why Package-by-Feature wins:* High cohesion! When adding a feature to `product`, you stay in one folder instead of hunting across 4 directories.

#### Section 3.5 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.5:**
> In `web-api-lab/pom.xml`, add `spring-boot-starter-validation` and click **Maven Reload**. Add `@Valid` before `@RequestBody` in `ProductCrudController` / `BookController`, add `GlobalApiExceptionHandler`, restart, and test invalid payloads with `curl -i`.

**Exercise 3.5.1 — Validating User Registration (`@Email`, `@NotBlank`, `@Min`)**
Create `RegisterUserRequest(String fullName, String email, int age)` with Bean Validation rules: `fullName` `@NotBlank`, `email` `@Email` & `@NotBlank`, and `age` `@Min(18)`. Create `POST /api/v1/users/register` with `@Valid @RequestBody`. Send an invalid payload (`age: 14, email: "bad"`) and verify your `GlobalApiExceptionHandler` returns `400` with `invalidParams.age` and `invalidParams.email`!

**Exercise 3.5.2 — Custom Domain Exception -> `409 Conflict` ProblemDetail**
Create `class DuplicateEmailException extends RuntimeException` and add an `@ExceptionHandler(DuplicateEmailException.class)` method inside `GlobalApiExceptionHandler` returning `HttpStatus.CONFLICT` (`409`). Throw it from your endpoint if `"admin@example.com"` is submitted twice.

##### Answers — Section 3.5

<details>
<summary>Solution: Exercise 3.5.1 & 3.5.2 — Registration Validation + 409 Conflict Handler</summary>

```java
// File: src/main/java/com/example/webapilab/dto/RegisterUserRequest.java
package com.example.webapilab.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;

public record RegisterUserRequest(
        @NotBlank(message = "Full name is required") String fullName,
        @NotBlank(message = "Email is required") @Email(message = "Must be a valid email") String email,
        @Min(value = 18, message = "Must be at least 18 years old") int age
) {}
```

```java
// File: src/main/java/com/example/webapilab/exception/DuplicateEmailException.java
package com.example.webapilab.exception;

public class DuplicateEmailException extends RuntimeException {
    public DuplicateEmailException(String email) {
        super("Email already registered: " + email);
    }
}
```

```java
// Add to GlobalApiExceptionHandler.java:
@ExceptionHandler(DuplicateEmailException.class)
public ProblemDetail handleDuplicate(DuplicateEmailException ex) {
    ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
    problem.setTitle("Duplicate Resource");
    problem.setProperty("timestamp", Instant.now());
    return problem;
}
```
</details>

---

### 3.6 Living API Documentation with OpenAPI & Swagger UI

Hand-written API documentation in Google Docs goes stale the moment someone changes a field name. **SpringDoc OpenAPI** inspects your `@RestController` methods, DTO Records, and `@Valid` annotations at runtime and automatically serves an interactive **Swagger UI** webpage!

```text
  [@RestController + DTO Records + @Valid]
                   │
                   ▼  (SpringDoc scans at startup)
        /v3/api-docs (OpenAPI 3.0 JSON Schema)
                   │
                   ▼  (Rendered live in browser)
        /swagger-ui.html (Interactive Try-It-Out Docs!)
```

#### Step 1: Add SpringDoc Dependency (`2.10.1` for Spring Boot 3.5.x)

```xml
<!-- Add inside <dependencies> in pom.xml (compatible with Spring Boot 3.5.x) -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.10.1</version>
</dependency>
```

#### Step 2: Enrich Endpoints with `@Tag` & `@Operation`

```java
// File: src/main/java/com/example/webdemo/api/DocumentedProductController.java
package com.example.webdemo.api;

import com.example.webdemo.dto.ProductResponse;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@Tag(name = "Catalog Products", description = "Browse and manage catalog products")
@RestController
@RequestMapping("/api/v1/docs-products")
public class DocumentedProductController {

    @Operation(summary = "Get product by ID", description = "Returns a single product or 404 if missing.")
    @ApiResponse(responseCode = "200", description = "Found product")
    @ApiResponse(responseCode = "404", description = "Product ID does not exist")
    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getById(@PathVariable Long id) {
        return ResponseEntity.ok(new ProductResponse(id, "Sample Desk", 249.00));
    }
}
```

Restart the app and open your browser to:
- **Interactive UI:** `http://localhost:8080/swagger-ui.html`
- **Machine-Readable OpenAPI JSON:** `http://localhost:8080/v3/api-docs`

**Expected `/v3/api-docs` Output Excerpt (`curl -s http://localhost:8080/v3/api-docs`):**
```json
{
  "openapi": "3.0.1",
  "paths": {
    "/api/v1/docs-products/{id}": {
      "get": {
        "tags": ["Catalog Products"],
        "summary": "Get product by ID"
      }
    }
  }
}
```

#### Section 3.6 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.6:**
> Add `org.springdoc:springdoc-openapi-starter-webmvc-ui:2.10.1` to `web-api-lab/pom.xml` and click **Maven Reload**. Restart the app and open `http://localhost:8080/swagger-ui.html` in your browser!

**Exercise 3.6.1 — Documenting Your Book / Product API**
Add `@Tag`, `@Operation`, and `@ApiResponse` annotations to two endpoints in your CRUD controller from Section 3.4. Open Swagger UI in your browser, expand the endpoint, click **Try it out -> Execute**, and inspect the live JSON response!

**Exercise 3.6.2 — Customizing the Swagger UI Path**
Using `application.yml`, set `springdoc.swagger-ui.path: /api-docs-ui` and verify Swagger UI moves to `http://localhost:8080/api-docs-ui`.

##### Answers — Section 3.6

<details>
<summary>Solution: Exercise 3.6.1 & 3.6.2 — Swagger Annotations & Path Config</summary>

```java
@Tag(name = "Books", description = "In-memory Book Catalog")
// Place on GET /{id}:
@Operation(summary = "Lookup book by ID")
@ApiResponse(responseCode = "200", description = "Book found")
@ApiResponse(responseCode = "404", description = "Book missing")
```

```yaml
# src/main/resources/application.yml
springdoc:
  swagger-ui:
    path: /api-docs-ui
```
</details>

---

### 3.7 Testing the Web Layer with `@WebMvcTest` and `MockMvc`

Clicking buttons in Swagger UI or typing `curl` manually works for 3 endpoints—but breaks down when you have 50 endpoints. Automated tests verify every endpoint in milliseconds right inside IntelliJ!

#### What Is a Test Slice (`@WebMvcTest` vs. `@SpringBootTest`)?

- **`@SpringBootTest`:** Starts your **entire** application (every service, repository, config, etc.). Great for end-to-end verification, but slower.
- **`@WebMvcTest(MyController.class)`:** Starts **ONLY the Web MVC slice** (`DispatcherServlet`, `MyController`, Jackson, `@Valid`, and `@RestControllerAdvice`)! Because `@Service` beans aren't loaded automatically, you supply a fake/mock service with **`@MockitoBean`** (or `@MockBean` in Spring Boot 3.2/3.3).
- **`MockMvc`:** Simulates HTTP `GET`/`POST` calls straight into `DispatcherServlet` in memory—**no real TCP socket or Tomcat startup needed!**

```text
@WebMvcTest Slice in Memory (Runs in ~400ms!):
  [ MockMvc ] ──fake HTTP──> [ DispatcherServlet ] ──> [ ProductCrudController ]
                                                                 │
                                                                 ▼
                                                     [ @MockitoBean Service ]
```

#### Hands-On Example: Running a `MockMvc` Test in IntelliJ

*(Remember: `spring-boot-starter-test` is already in `pom.xml` from `start.spring.io`!)*

```java
// File: src/test/java/com/example/webdemo/api/ProductCrudControllerTest.java
package com.example.webdemo.api;

import com.example.webdemo.dto.ProductResponse;
import com.example.webdemo.service.InMemoryProductService;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean; // Note: @MockBean in Boot 3.2/3.3
import org.springframework.test.web.servlet.MockMvc;

import java.util.Optional;

import static org.mockito.BDDMockito.given;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(ProductCrudController.class) // Loads ONLY ProductCrudController + GlobalApiExceptionHandler
class ProductCrudControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean // Supplies a Mockito mock of InMemoryProductService into the controller!
    private InMemoryProductService productService;

    @Test
    @DisplayName("GET /api/v1/products/1 returns HTTP 200 and JSON payload")
    void shouldReturnProductById() throws Exception {
        given(productService.findById(1L))
                .willReturn(Optional.of(new ProductResponse(1L, "Mechanical Keyboard", 129.99)));

        mockMvc.perform(get("/api/v1/products/1").accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$.id").value(1))
                .andExpect(jsonPath("$.title").value("Mechanical Keyboard"))
                .andExpect(jsonPath("$.price").value(129.99));
    }

    @Test
    @DisplayName("POST /api/v1/products with negative price triggers @Valid -> 400 RFC 7807")
    void shouldRejectNegativePrice() throws Exception {
        String badJson = """
                {
                  "title": "USB Cable",
                  "price": -15.50
                }
                """;

        mockMvc.perform(post("/api/v1/products")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(badJson))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.title").value("Validation Failure"))
                .andExpect(jsonPath("$.invalidParams.price").exists());
    }
}
```

Click the green **Play** icon right next to `class ProductCrudControllerTest` in IntelliJ (or run `./mvnw test`).

**Expected IntelliJ / Maven Test Output:**
```text
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```
*(Want to dive deeper into Unit Testing, Mockito, `@SpringBootTest`, and AssertJ? Check [6-Testing-Spring-Boot-Applications.md](file:///Users/pushkar/Desktop/notes-java/6-Testing-Spring-Boot-Applications.md)!)*

#### Section 3.7 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.7:**
> Reuse `web-api-lab`. Under `src/test/java/com/example/webapilab/api/`, right-click -> **New -> Java Class** to create your test class. Click the green **Play** icon next to the test class name to run JUnit in IntelliJ! *(Using Boot 3.2/3.3? Swap `@MockitoBean` for `@MockBean`.)*

**Exercise 3.7.1 — Testing a `404 Not Found` Response**
Write a `@WebMvcTest` JUnit test verifying that when `productService.findById(999L)` returns `Optional.empty()`, `GET /api/v1/products/999` returns `status().isNotFound()`.

**Exercise 3.7.2 — Testing Validation on Blank Title**
Write a `MockMvc` test posting `{"title": "", "price": 29.99}` to `/api/v1/products` and assert `status().isBadRequest()` and `jsonPath("$.invalidParams.title").exists()`.

##### Answers — Section 3.7

<details>
<summary>Solution: Exercise 3.7.1 & 3.7.2 — MockMvc Tests</summary>

```java
@Test
@DisplayName("GET /api/v1/products/999 returns 404 when missing")
void shouldReturn404WhenMissing() throws Exception {
    given(productService.findById(999L)).willReturn(Optional.empty());

    mockMvc.perform(get("/api/v1/products/999"))
            .andExpect(status().isNotFound());
}

@Test
@DisplayName("POST /api/v1/products with blank title returns 400")
void shouldRejectBlankTitle() throws Exception {
    String payload = """
            { "title": "", "price": 29.99 }
            """;

    mockMvc.perform(post("/api/v1/products")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(payload))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.invalidParams.title").exists());
}
```
</details>

---

### 3.8 Calling Other APIs (`RestClient`, `@HttpExchange`, WireMock) & Real-Time SSE

So far your Spring Boot server has *received* HTTP requests. Often your service also needs to **call another server** (e.g., Stripe, Weather API, or another microservice) OR **push live events** continuously to connected clients.

#### Part A: Modern Synchronous HTTP Calls with `RestClient` (Spring Boot 3.2+)

`RestClient` replaces legacy `RestTemplate` with a clean fluent builder:

```java
// File: src/main/java/com/example/webdemo/client/CurrencyClientService.java
package com.example.webdemo.client;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatusCode;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

record ExchangeRateDto(String currency, double rate) {}

@Service
public class CurrencyClientService {

    private final RestClient restClient;

    // RestClient.Builder is auto-configured by Spring Boot!
    public CurrencyClientService(
            RestClient.Builder builder,
            @Value("${downstream.currency.url:http://localhost:8089}") String baseUrl) {
        this.restClient = builder
                .baseUrl(baseUrl)
                .defaultHeader("Accept", "application/json")
                .build();
    }

    public ExchangeRateDto fetchRate(String symbol) {
        return restClient.get()
                .uri("/latest?base=USD&symbols={symbol}", symbol)
                .retrieve()
                .onStatus(HttpStatusCode::is4xxClientError, (req, res) -> {
                    throw new RuntimeException("Client error from downstream: " + res.getStatusCode());
                })
                .body(ExchangeRateDto.class);
    }
}
```

#### Part B: Declarative HTTP Interfaces with `@HttpExchange`

Just as you define a Java interface for methods, Spring 6 / Boot 3 lets you declare an HTTP client as a **pure interface**—zero implementation code required!

```text
  [ Java Interface @HttpExchange ] ──> [ HttpServiceProxyFactory ] ──> [ Dynamic Proxy ] ──> Remote HTTP API
```

```java
// File: src/main/java/com/example/webdemo/client/UserApiClient.java
package com.example.webdemo.client;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.service.annotation.GetExchange;
import org.springframework.web.service.annotation.HttpExchange;

@HttpExchange("/api/v1/remote-users")
public interface UserApiClient {

    @GetExchange("/{id}")
    RemoteUserDto getUserById(@PathVariable("id") Long id);

    record RemoteUserDto(Long id, String name) {}
}
```

```java
// File: src/main/java/com/example/webdemo/config/HttpInterfaceConfig.java
package com.example.webdemo.config;

import com.example.webdemo.client.UserApiClient;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.support.RestClientAdapter;
import org.springframework.web.service.invoker.HttpServiceProxyFactory;

@Configuration
public class HttpInterfaceConfig {

    @Bean
    public UserApiClient userApiClient(
            RestClient.Builder builder,
            @Value("${downstream.users.url:http://localhost:8089}") String baseUrl) {
        RestClient client = builder.baseUrl(baseUrl).build();
        RestClientAdapter adapter = RestClientAdapter.create(client);
        return HttpServiceProxyFactory.builderFor(adapter).build().createClient(UserApiClient.class);
    }
}
```

#### Part C: Testing HTTP Clients Locally Without Internet Using WireMock

Never make automated tests depend on live internet APIs (rate limits, outages!). **WireMock** boots a local fake HTTP server inside your JUnit test! Add to `pom.xml`:

```xml
<dependency>
    <groupId>org.wiremock</groupId>
    <artifactId>wiremock-standalone</artifactId>
    <version>3.9.1</version>
    <scope>test</scope>
</dependency>
```

```java
// File: src/test/java/com/example/webdemo/client/CurrencyClientServiceTest.java
package com.example.webdemo.client;

import com.github.tomakehurst.wiremock.junit5.WireMockTest;
import org.junit.jupiter.api.Test;
import org.springframework.web.client.RestClient;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static org.junit.jupiter.api.Assertions.*;

@WireMockTest(httpPort = 8089) // Starts local stub HTTP server on port 8089!
class CurrencyClientServiceTest {

    @Test
    void shouldFetchExchangeRateFromWireMock() {
        stubFor(get(urlEqualTo("/latest?base=USD&symbols=EUR"))
                .willReturn(aResponse()
                        .withHeader("Content-Type", "application/json")
                        .withStatus(200)
                        .withBody("""
                                { "currency": "EUR", "rate": 0.92 }
                                """)));

        CurrencyClientService client = new CurrencyClientService(RestClient.builder(), "http://localhost:8089");
        ExchangeRateDto result = client.fetchRate("EUR");

        assertNotNull(result);
        assertEquals("EUR", result.currency());
        assertEquals(0.92, result.rate());
    }
}
```

#### Part D: Real-Time Server Push with Server-Sent Events (`SseEmitter`)

Standard REST closes the connection immediately after one response. **Server-Sent Events (SSE)** keeps one standard HTTP connection open (`Content-Type: text/event-stream`) so the server can push live updates (order tracking, notifications, AI token streams) to browsers whenever events happen!

| Approach | Direction | Overhead / Complexity | Best For |
| :--- | :--- | :--- | :--- |
| Short Polling | Client asks every 2s | Very high (wasteful empty calls) | Simple infrequent updates |
| **SSE (`SseEmitter`)** | **Server -> Client** | **Low (Standard HTTP + browser auto-reconnect)** | **Live notifications, order status, AI streams** |
| WebSockets | Bidirectional | Higher handshake & proxy setup | Chat apps, multiplayer games |

```text
Browser / curl -N                           Spring MVC (SseEmitter)
      │                                              │
      │─── GET /api/v1/notifications/subscribe/u1 ──>│ (Returns SseEmitter & frees Tomcat thread!)
      │<── HTTP 200 (text/event-stream) ─────────────│
      │<── event:INIT  data:Connected ───────────────│
      │                                              │<── POST /send/u1?msg=Shipped!
      │<── event:NOTIFICATION  data:{"msg":"..."} ───│
```

#### Hands-On Example: Live SSE Notification Stream (Testable Locally with 2 Terminals!)

```java
// File: src/main/java/com/example/webdemo/notification/NotificationController.java
package com.example.webdemo.notification;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.time.Instant;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

record NotificationDto(String id, String userId, String message, Instant timestamp) {}

@RestController
@RequestMapping("/api/v1/notifications")
public class NotificationController {

    private final Map<String, CopyOnWriteArrayList<SseEmitter>> userEmitters = new ConcurrentHashMap<>();

    @GetMapping(value = "/subscribe/{userId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribe(@PathVariable String userId) {
        SseEmitter emitter = new SseEmitter(30 * 60 * 1000L); // 30-min timeout
        userEmitters.computeIfAbsent(userId, k -> new CopyOnWriteArrayList<>()).add(emitter);

        // Mandatory cleanup callbacks to prevent memory leaks!
        Runnable cleanup = () -> {
            var list = userEmitters.get(userId);
            if (list != null) list.remove(emitter);
        };
        emitter.onCompletion(cleanup);
        emitter.onTimeout(() -> { emitter.complete(); cleanup.run(); });
        emitter.onError(ex -> cleanup.run());

        try {
            emitter.send(SseEmitter.event().name("INIT").data("Subscribed to stream for " + userId));
        } catch (IOException e) {
            cleanup.run();
        }
        return emitter;
    }

    @PostMapping("/send/{userId}")
    public ResponseEntity<Void> send(@PathVariable String userId, @RequestParam String message) {
        var list = userEmitters.get(userId);
        if (list == null) return ResponseEntity.accepted().build();

        NotificationDto payload = new NotificationDto(UUID.randomUUID().toString(), userId, message, Instant.now());
        for (SseEmitter emitter : list) {
            try {
                emitter.send(SseEmitter.event().name("NOTIFICATION").id(payload.id()).data(payload));
            } catch (IOException e) {
                list.remove(emitter);
            }
        }
        return ResponseEntity.status(HttpStatus.ACCEPTED).build();
    }
}
```

**Try It Live in 2 Terminals:**
```bash
# Terminal 1 (Stay open listening to the stream with -N):
$ curl -N http://localhost:8080/api/v1/notifications/subscribe/alice
event:INIT
data:Subscribed to stream for alice

# Terminal 2 (Push an event!):
$ curl -X POST "http://localhost:8080/api/v1/notifications/send/alice?message=Order+Shipped"

# Instantly appears in Terminal 1:
event:NOTIFICATION
id:8a4b21...
data:{"id":"8a4b21...","userId":"alice","message":"Order Shipped","timestamp":"2026-11-30T13:15:00Z"}
```

#### Section 3.8 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.8:**
> Reuse `web-api-lab`. For Exercise 3.8.1, add `org.wiremock:wiremock-standalone:3.9.1` (`<scope>test</scope>`) to `pom.xml` and click **Maven Reload**. Run WireMock tests using IntelliJ's green Play icon next to the test class, and run SSE using two terminal tabs!

**Exercise 3.8.1 — Testing `@HttpExchange` Against WireMock**
Create a JUnit `@WireMockTest(httpPort = 8089)` test that stubs `GET /api/v1/remote-users/7` returning `{"id":7,"name":"Grace Hopper"}`, constructs `UserApiClient` via `HttpServiceProxyFactory` pointing at `http://localhost:8089`, calls `getUserById(7L)`, and asserts `name()` equals `"Grace Hopper"`.

**Exercise 3.8.2 — Broadcast SSE Endpoint**
Add a `POST /api/v1/notifications/broadcast?message=...` endpoint to `NotificationController` that iterates over all connected users in `userEmitters` and pushes the `NotificationDto` to every subscribed client! Test with two Terminal windows subscribed as `alice` and `bob`.

##### Answers — Section 3.8

<details>
<summary>Solution: Exercise 3.8.1 — @HttpExchange + WireMock Test</summary>

```java
// File: src/test/java/com/example/webapilab/client/UserApiClientTest.java
package com.example.webapilab.client;

import com.github.tomakehurst.wiremock.junit5.WireMockTest;
import org.junit.jupiter.api.Test;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.support.RestClientAdapter;
import org.springframework.web.service.invoker.HttpServiceProxyFactory;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static org.junit.jupiter.api.Assertions.*;

@WireMockTest(httpPort = 8089)
class UserApiClientTest {
    @Test
    void shouldFetchRemoteUser() {
        stubFor(get(urlEqualTo("/api/v1/remote-users/7"))
                .willReturn(aResponse()
                        .withHeader("Content-Type", "application/json")
                        .withStatus(200)
                        .withBody("""
                                { "id": 7, "name": "Grace Hopper" }
                                """)));

        RestClient rc = RestClient.builder().baseUrl("http://localhost:8089").build();
        UserApiClient client = HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(rc))
                .build()
                .createClient(UserApiClient.class);

        var user = client.getUserById(7L);
        assertEquals(7L, user.id());
        assertEquals("Grace Hopper", user.name());
    }
}
```
</details>

<details>
<summary>Solution: Exercise 3.8.2 — SSE Broadcast Endpoint</summary>

```java
// Add inside NotificationController:
@PostMapping("/broadcast")
public ResponseEntity<Void> broadcast(@RequestParam String message) {
    userEmitters.keySet().forEach(userId -> send(userId, message));
    return ResponseEntity.accepted().build();
}
```
</details>

---

# Part 2: Persistence, Caching & Security

In Chapter 3, our REST API worked over HTTP—but every product vanished whenever we clicked Stop in IntelliJ because it lived inside a `ConcurrentHashMap` in RAM. Real applications must persist data safely to disk, cache hot reads in memory, and lock endpoints behind solid authentication.

---

## Chapter 4: Relational Databases with Spring Data (JDBC, JPA, Flyway & Transactions)

Relational databases (PostgreSQL, MySQL) remain the backbone of backend engineering because they guarantee **ACID** transactions, strict schemas, and foreign-key integrity.

---

### 4.1 The Database Abstraction Ladder, HikariCP & Local Database Setup

#### 1. The Four Rungs of Java Database Access

Connecting Java to SQL has evolved over four generations:

```text
+-----------------------------------------------------------------------------+
|                    THE JAVA PERSISTENCE ABSTRACTION LADDER                  |
+-----------------------------------------------------------------------------+
|  Rung 4: Spring Data JPA / Hibernate (ORM)                                  |
|          Maps tables <-> Java classes, tracks edits, generates CRUD SQL.   |
|  Rung 3: JdbcClient (Spring Boot 3.2+)                                      |
|          Modern fluent direct SQL; maps columns straight into Java Records! |
|  Rung 2: JdbcTemplate (Classic Spring)                                      |
|          Removes connection leaks & try-catch boilerplate; manual RowMapper.|
|  Rung 1: Raw JDBC (1997)                                                    |
|          Manual TCP Connections, PreparedStatements, ResultSets, close().   |
+-----------------------------------------------------------------------------+
```

Look at why nobody writes **Rung 1 (Raw JDBC)** in application code anymore—out of ~30 lines, only **1 line** is actual SQL, while 29 lines are ceremonial plumbing that leaks database connections if you make one mistake in `finally`:

```java
// Raw JDBC Boilerplate & Connection Leak Danger (DO NOT write this in Spring Boot!)
Connection conn = null; PreparedStatement stmt = null; ResultSet rs = null;
try {
    conn = DriverManager.getConnection("jdbc:postgresql://localhost:5432/appdb", "user", "pass");
    stmt = conn.prepareStatement("SELECT email FROM users WHERE id = ?");
    stmt.setLong(1, userId);
    rs = stmt.executeQuery();
    return rs.next() ? rs.getString("email") : null;
} catch (SQLException e) {
    throw new RuntimeException(e);
} finally {
    // Forget ONE close() or hit an exception here -> connection leak!
    if (rs != null) try { rs.close(); } catch (SQLException ignored) {}
    if (stmt != null) try { stmt.close(); } catch (SQLException ignored) {}
    if (conn != null) try { conn.close(); } catch (SQLException ignored) {}
}
```

#### 2. Why Opening a DB Connection Per Request Hurts & How HikariCP Solves It

Opening a brand-new database TCP socket requires a 3-way TCP handshake, TLS negotiation, password authentication, and server memory allocation—taking **30–100 ms** every time! Under 1,000 requests/sec, your database server would collapse just doing handshakes.

**HikariCP** (Spring Boot's default connection pool) works like a **fleet of pre-fueled rental cars**:

```text
App Startup:
  HikariCP opens 10 idle DB sockets once and keeps them parked in RAM.

Runtime Web Request:
  Thread ──(borrows idle socket in < 0.1ms!)──> Executes SQL ──(returns socket to pool!)
```

##### Connection Pool Sizing Math

Setting `maximum-pool-size: 500` actually *slows down* your database due to CPU context switching and disk thrashing! PostgreSQL and HikariCP engineers recommend:

$$\text{Pool Size} = (\text{CPU Cores} \times 2) + \text{Effective Spindle Count}$$

For a 4-core SSD database server, $(4 \times 2) + 1 = 9$ connections! A tiny pool of **10 to 20 connections** routinely powers thousands of requests per second.

#### 3. Hands-On Database Setup (Choose Option A: Docker Postgres OR Option B: Zero-Docker H2)

You can run **every SQL & JPA section in this chapter** using **either** real PostgreSQL via Docker (recommended!) **or** an in-memory H2 database in PostgreSQL mode if Docker isn't installed yet!

##### Option A1: Docker Run (One Command)

```bash
docker run -d \
  --name postgres-ecommerce \
  -e POSTGRES_DB=ecommercedb \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  postgres:16-alpine
```

##### Option A2: Zero-Config Docker Compose (`spring-boot-docker-compose` in Boot 3.1+)

Add `spring-boot-docker-compose` to `pom.xml` and drop a `compose.yaml` file in your project root:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-docker-compose</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

```yaml
# File: compose.yaml (in project root next to pom.xml)
services:
  postgres:
    image: 'postgres:16-alpine'
    environment:
      - 'POSTGRES_DB=ecommercedb'
      - 'POSTGRES_USER=postgres'
      - 'POSTGRES_PASSWORD=postgres'
    ports:
      - '5432'
```

When you click **Play** in IntelliJ, Spring Boot automatically runs `docker compose up`, waits for Postgres to become healthy, extracts the port/credentials automatically (no datasource URL needed in `application.yml`!), and stops the container when you click Stop!

##### Option B: Zero-Docker In-Memory H2 (PostgreSQL Compatibility Mode)

Just add `com.h2database:h2` (`<scope>runtime</scope>`) to `pom.xml` and put this in `application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:ecommercedb;MODE=PostgreSQL;DB_CLOSE_DELAY=-1
    username: sa
    password:
  h2:
    console:
      enabled: true   # Open http://localhost:8080/h2-console in your browser!
```

##### Base Dependencies for Spring Data JPA + PostgreSQL (`pom.xml`)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

*(If connecting to Option A1 manual `docker run`, configure `application.yml`:)*

```yaml
# File: src/main/resources/application.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecommercedb
    username: postgres
    password: postgres
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 20000
      pool-name: EcommerceHikariPool
  jpa:
    hibernate:
      ddl-auto: update  # Great for learning; we'll switch to 'validate' + Flyway in Section 4.5!
    show-sql: true
    properties:
      hibernate:
        format_sql: true
```

#### Section 4.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 4:**
> 1. On [start.spring.io](https://start.spring.io), create `data-lab` (`Group: com.example`, `Artifact: data-lab`, Java `21`, Spring Boot `3.5.x`) and add: **Spring Web**, **Validation**, **Spring Data JPA**, **PostgreSQL Driver** (and optionally **Docker Compose Support** OR **H2 Database** if running without Docker).
> 2. Open `pom.xml` in IntelliJ as a project.
> 3. Start PostgreSQL (`docker run ...` or `compose.yaml`), or enable H2 in `application.yml`, then run `DataLabApplication` and watch HikariCP connect!

**Exercise 4.1.1 — Verify HikariCP Connection Pool Startup**
Boot `data-lab` connected to PostgreSQL (or H2) and add a `CommandLineRunner` that injects `javax.sql.DataSource`, opens a connection via `dataSource.getConnection()`, and logs `conn.getMetaData().getDatabaseProductName()` and `dataSource.getClass().getSimpleName()`. Verify `"HikariDataSource"` prints!

**Exercise 4.1.2 — Calculate Optimal Pool Size**
A production database server has 8 CPU cores and fast NVMe SSD storage (spindle count = 1). Using the HikariCP formula, what is the recommended `maximum-pool-size`, and why would raising it to `300` hurt throughput?

##### Answers — Section 4.1

<details>
<summary>Solution: Exercise 4.1.1 — Inspecting HikariDataSource</summary>

```java
// File: src/main/java/com/example/datalab/DbCheckRunner.java
package com.example.datalab;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import javax.sql.DataSource;
import java.sql.Connection;

@Component
public class DbCheckRunner implements CommandLineRunner {
    private static final Logger log = LoggerFactory.getLogger(DbCheckRunner.class);
    private final DataSource dataSource;

    public DbCheckRunner(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public void run(String... args) throws Exception {
        try (Connection conn = dataSource.getConnection()) {
            log.info("Pool Class: {}", dataSource.getClass().getSimpleName());
            log.info("Connected to DB: {} {}", conn.getMetaData().getDatabaseProductName(),
                    conn.getMetaData().getDatabaseProductVersion());
        }
    }
}
```

**Expected Output:**
```text
INFO ... DbCheckRunner : Pool Class: HikariDataSource
INFO ... DbCheckRunner : Connected to DB: PostgreSQL 16.x
```
</details>

<details>
<summary>Solution: Exercise 4.1.2 — Pool Sizing Math</summary>

$\text{Pool Size} = (8 \times 2) + 1 = 17$ connections (roughly 15–20). Setting it to `300` causes heavy OS thread context-switching and disk I/O contention on the database server, making every query slower!
</details>

---

### 4.2 Lightweight High-Speed SQL with `JdbcClient`

Before jumping into full Object-Relational Mapping (JPA), Spring Boot 3.2+ gives us **`JdbcClient`**—a modern, fluent API for writing direct SQL with zero ORM overhead.

#### Why `JdbcClient` Is Awesome

- **SQL Injection Safe:** Uses named parameters (`:id`, `:maxPrice`)—never string concatenation!
- **Automatic Record Mapping:** Maps SQL columns directly into immutable **Java Records** without writing a single `RowMapper`!
- **Fast & Lean:** Great for analytics reports, dashboards, or bulk updates across 50,000 rows where loading full Hibernate entities into memory is slow.

```text
  jdbcClient.sql("SELECT id, title, price FROM catalog_items WHERE price <= :max")
            .param("max", 100.0)
            .query(CatalogItemSummary.class)   <── Auto-matches SQL columns to Record fields!
            .list();
```

#### Hands-On Example: Runnable `JdbcClient` with `schema.sql` Auto-Setup

Create `src/main/resources/schema.sql` and `src/main/resources/data.sql` (set `spring.sql.init.mode: always` in `application.yml` so Spring Boot executes them automatically at startup on Postgres or H2!):

```yaml
# Add to src/main/resources/application.yml
spring:
  sql:
    init:
      mode: always
```

```sql
-- File: src/main/resources/schema.sql
CREATE TABLE IF NOT EXISTS catalog_items (
    id BIGSERIAL PRIMARY KEY,
    prod_title VARCHAR(150) NOT NULL,
    retail_price NUMERIC(10, 2) NOT NULL,
    category_id BIGINT NOT NULL
);
```

```sql
-- File: src/main/resources/data.sql
INSERT INTO catalog_items (prod_title, retail_price, category_id)
SELECT 'Mechanical Keyboard', 129.99, 1
WHERE NOT EXISTS (SELECT 1 FROM catalog_items WHERE prod_title = 'Mechanical Keyboard');

INSERT INTO catalog_items (prod_title, retail_price, category_id)
SELECT 'Wireless Mouse', 49.95, 1
WHERE NOT EXISTS (SELECT 1 FROM catalog_items WHERE prod_title = 'Wireless Mouse');
```

Now query, filter, alias, and bulk-update using `JdbcClient`:

```java
// File: src/main/java/com/example/datalab/jdbc/CatalogItemSummary.java
package com.example.datalab.jdbc;

public record CatalogItemSummary(Long id, String title, double price) {}
```

```java
// File: src/main/java/com/example/datalab/jdbc/CatalogJdbcRepository.java
package com.example.datalab.jdbc;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public class CatalogJdbcRepository {

    private final JdbcClient jdbcClient;

    public CatalogJdbcRepository(JdbcClient jdbcClient) {
        this.jdbcClient = jdbcClient;
    }

    // 1. Single row mapped via SQL aliases (prod_title AS title) straight into Record!
    public Optional<CatalogItemSummary> findById(Long id) {
        return jdbcClient.sql("""
                SELECT id, prod_title AS title, retail_price AS price
                FROM catalog_items
                WHERE id = :id
                """)
                .param("id", id)
                .query(CatalogItemSummary.class)
                .optional();
    }

    // 2. Filtered list
    public List<CatalogItemSummary> findUnderPrice(double maxPrice) {
        return jdbcClient.sql("""
                SELECT id, prod_title AS title, retail_price AS price
                FROM catalog_items
                WHERE retail_price <= :maxPrice
                ORDER BY retail_price ASC
                """)
                .param("maxPrice", maxPrice)
                .query(CatalogItemSummary.class)
                .list();
    }

    // 3. Bulk update directly inside DB engine (returns updated row count)
    public int applyCategoryDiscount(Long categoryId, double discountPercent) {
        return jdbcClient.sql("""
                UPDATE catalog_items
                SET retail_price = retail_price * (1.0 - :discount / 100.0)
                WHERE category_id = :catId
                """)
                .param("discount", discountPercent)
                .param("catId", categoryId)
                .update();
    }
}
```

```java
// File: src/main/java/com/example/datalab/jdbc/JdbcDemoRunner.java
package com.example.datalab.jdbc;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class JdbcDemoRunner implements CommandLineRunner {
    private static final Logger log = LoggerFactory.getLogger(JdbcDemoRunner.class);
    private final CatalogJdbcRepository repo;

    public JdbcDemoRunner(CatalogJdbcRepository repo) {
        this.repo = repo;
    }

    @Override
    public void run(String... args) {
        log.info("Item #1: {}", repo.findById(1L));
        log.info("Under $100: {}", repo.findUnderPrice(100.0));
        int updated = repo.applyCategoryDiscount(1L, 10.0);
        log.info("Discounted {} row(s). Updated item #1: {}", updated, repo.findById(1L));
    }
}
```

**Expected Console Output:**
```text
INFO ... JdbcDemoRunner : Item #1: Optional[CatalogItemSummary[id=1, title=Mechanical Keyboard, price=129.99]]
INFO ... JdbcDemoRunner : Under $100: [CatalogItemSummary[id=2, title=Wireless Mouse, price=49.95]]
INFO ... JdbcDemoRunner : Discounted 2 row(s). Updated item #1: Optional[CatalogItemSummary[id=1, title=Mechanical Keyboard, price=116.99]]
```

#### When Should You Pick `JdbcClient` vs. Spring Data JPA?

- **Use `JdbcClient` (Direct SQL)** for read-only reporting dashboards joining 5+ tables, bulk updates (`UPDATE ... WHERE`), or database-specific SQL features.
- **Use Spring Data JPA (ORM)** when modeling rich business domains with parent-child relationships, validation invariants, dirty tracking, and automatic CRUD repositories.

#### Section 4.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.2:**
> Reuse `data-lab`. Put `schema.sql` and `data.sql` under `src/main/resources/`, set `spring.sql.init.mode: always` in `application.yml`, and run `DataLabApplication`.

**Exercise 4.2.1 — Insert & Count Using `JdbcClient`**
Add two methods to `CatalogJdbcRepository`:
1. `int insertItem(String title, double price, long categoryId)` using `INSERT INTO catalog_items (...) VALUES (:title, :price, :catId)`.
2. `long countAll()` using `SELECT COUNT(*) FROM catalog_items` and `.query(Long.class).single()`.
Test both in a `CommandLineRunner`.

**Exercise 4.2.2 — Expose `JdbcClient` Repository via REST Endpoint**
Create a `@RestController` at `GET /api/v1/catalog/search?maxPrice=100` calling `repo.findUnderPrice(maxPrice)` and verify with `curl "http://localhost:8080/api/v1/catalog/search?maxPrice=100"`.

##### Answers — Section 4.2

<details>
<summary>Solution: Exercise 4.2.1 — Insert & Count with JdbcClient</summary>

```java
// Add inside CatalogJdbcRepository:
public int insertItem(String title, double price, long categoryId) {
    return jdbcClient.sql("""
            INSERT INTO catalog_items (prod_title, retail_price, category_id)
            VALUES (:title, :price, :catId)
            """)
            .param("title", title)
            .param("price", price)
            .param("catId", categoryId)
            .update();
}

public long countAll() {
    return jdbcClient.sql("SELECT COUNT(*) FROM catalog_items")
            .query(Long.class)
            .single();
}
```
</details>

<details>
<summary>Solution: Exercise 4.2.2 — REST Search Controller</summary>

```java
// File: src/main/java/com/example/datalab/jdbc/CatalogSearchController.java
package com.example.datalab.jdbc;

import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/v1/catalog")
public class CatalogSearchController {
    private final CatalogJdbcRepository repo;

    public CatalogSearchController(CatalogJdbcRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/search")
    public List<CatalogItemSummary> search(@RequestParam(defaultValue = "100.0") double maxPrice) {
        return repo.findUnderPrice(maxPrice);
    }
}
```
</details>

---

### 4.3 Entity Modeling with JPA/Hibernate & The Golden DTO/Entity Architecture

Writing SQL strings by hand gets repetitive when your app manages dozens of interconnected tables (`Customer`, `Order`, `OrderItem`, `Category`). **JPA (Jakarta Persistence)** and **Hibernate** (the ORM engine included in `spring-boot-starter-data-jpa`) bridge Java objects and relational database rows automatically.

#### 1. What Is a JPA Entity (`@Entity`) & Why Can't Records Be Entities?

A **JPA Entity** is a regular mutable Java class annotated with `@Entity` whose objects map directly to database table rows.

> [!WARNING]
> **Why Java Records CANNOT Be `@Entity` Classes:**
> 1. **No-Arg Constructor Required:** Hibernate instantiates entities via reflection (`new CustomerEntity()`).
> 2. **Mutability Required:** Hibernate tracks changes to setters (**Dirty Checking**) and auto-writes SQL `UPDATE`s.
> 3. **Dynamic Subclassing Required:** Hibernate creates runtime subclasses (proxies) for lazy loading; Java Records are implicitly `final`!
>
> **Golden Split:** Use **mutable classes** for `@Entity` (DB layer); use **immutable Java Records** for DTOs (Web API layer)!

#### 2. The 4 Entity Lifecycle States & Hibernate Dirty Checking

```text
  new CustomerEntity(...)  ──> [ TRANSIENT ]   (In RAM only; no DB row, not tracked)
                                     │
                           repository.save(e)
                                     ▼
                               [ MANAGED ]     (Tracked inside @Transactional Hibernate Session!
                                     │          Modify e.setFullName(...) -> auto-UPDATE on commit!)
                                     │
                           Transaction closes
                                     ▼
                               [ DETACHED ]    (Has DB ID, but edits are NO LONGER auto-saved)

  repository.delete(e) ──────> [ REMOVED ]     (Scheduled for SQL DELETE on commit)
```

#### 3. Primary Keys, Safe Enums, Embedded Value Objects & Auditing

- **Primary Keys (`@Id` + `@GeneratedValue`):**
  - `GenerationType.IDENTITY`: Uses Postgres `BIGSERIAL` / MySQL `AUTO_INCREMENT`. Simple, great for most apps (disables JDBC insert batching).
  - `GenerationType.SEQUENCE`: Uses a DB `SEQUENCE` with pre-allocation (`allocationSize = 50`), enabling fast batch inserts.
  - `GenerationType.UUID`: 128-bit unique ID generated without DB round-trips.
- **Enums (`@Enumerated(EnumType.STRING)`):** **NEVER** omit `EnumType.STRING`! Default ordinal mode stores integers `0, 1, 2`, which silently corrupts your database if anyone reorders enum constants later!
- **Embedded Value Objects (`@Embeddable` / `@Embedded`):** Groups columns like `street`, `city`, `zipCode` into a reusable object without creating a separate table.
- **Automated Auditing (`@CreatedDate`, `@LastModifiedDate`):** Annotate a `@Configuration` class with `@EnableJpaAuditing` and inherit from a `@MappedSuperclass` with `@EntityListeners(AuditingEntityListener.class)` so timestamps fill automatically!

#### 4. The `ddl-auto` Danger Zone

`spring.jpa.hibernate.ddl-auto` controls what Hibernate does to your DB tables at startup:
- `create` / `create-drop`: **Wipes your tables!** (Only for temporary tests.)
- `update`: Adds missing columns during local learning—**dangerous in production** (never drops/renames safely, can lock live tables!).
- **`validate`** (**Production Standard!**): Checks that entities match existing tables; refuses to boot if anything drifted (paired with Flyway in Section 4.5!).

#### 5. The Golden Architecture: Why Entities MUST NEVER Cross the Web Boundary

Now that you know *both* REST Controllers (Chapter 3) and JPA Entities (this section), look at why professional engineers **NEVER** accept or return an `@Entity` directly in `@RestController`:

```text
1. MASS ASSIGNMENT ATTACK:
   If UserEntity has `private boolean isAdmin;`, and controller accepts `@RequestBody UserEntity u`,
   an attacker sends {"name":"Eve","isAdmin":true} and becomes an admin!
   FIX: Accept CreateCustomerRequest(fullName, email) Record DTO -> only allowed fields exist!

2. INFINITE RECURSION CRASH (StackOverflowError):
   If Category has List<Product> and Product has Category, Jackson serializes:
   Category -> Product -> Category -> Product -> ... JVM CRASH!
   FIX: Map entities to flat Response DTO Records inside @Service!

3. SCHEMA COUPLING:
   Renaming a database column breaks mobile/web clients if entities are exposed directly.
```

```text
The Complete Golden Data Flow:
================================================================================
  HTTP Client ──JSON──> [ @RestController ] ──CreateCustomerRequest DTO──> [ @Service ]
                             ▲                                                  │
                             │ CustomerResponse DTO               maps to CustomerEntity
                             │                                                  ▼
                        NEVER sees Entity!                       [ @Repository (JPA) ]
                                                                                │
                                                                                ▼
                                                                      [ PostgreSQL Table ]
================================================================================
```

#### Hands-On Example: Complete Golden-Architecture Customer API

```java
// File: src/main/java/com/example/datalab/customer/CustomerEntity.java
package com.example.datalab.customer;

import jakarta.persistence.*;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.Instant;

enum CustomerTier { STANDARD, PREMIUM }

@Embeddable
record Address(String street, String city, String zipCode) {
    public Address() { this(null, null, null); }
}

@Entity
@Table(name = "customers")
@EntityListeners(AuditingEntityListener.class)
public class CustomerEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String fullName;

    @Column(nullable = false, unique = true, length = 150)
    private String email;

    @Enumerated(EnumType.STRING) // ALWAYS STRING, never ordinal!
    @Column(nullable = false, length = 20)
    private CustomerTier tier = CustomerTier.STANDARD;

    @Embedded
    private Address address;

    @CreatedDate
    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    @Column(nullable = false)
    private Instant updatedAt;

    protected CustomerEntity() {} // Mandatory JPA no-arg constructor

    public CustomerEntity(String fullName, String email, Address address) {
        this.fullName = fullName;
        this.email = email;
        this.address = address;
    }

    public Long getId() { return id; }
    public String getFullName() { return fullName; }
    public void setFullName(String fullName) { this.fullName = fullName; }
    public String getEmail() { return email; }
    public CustomerTier getTier() { return tier; }
    public Address getAddress() { return address; }
    public Instant getCreatedAt() { return createdAt; }
}
```

```java
// File: src/main/java/com/example/datalab/customer/CustomerRepository.java
package com.example.datalab.customer;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CustomerRepository extends JpaRepository<CustomerEntity, Long> {
    boolean existsByEmail(String email);
}
```

```java
// File: src/main/java/com/example/datalab/customer/CustomerController.java
package com.example.datalab.customer;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.*;

import java.time.Instant;
import java.util.List;

// DTO Records (Web Boundary)
record CreateCustomerRequest(
        @NotBlank String fullName,
        @NotBlank @Email String email,
        String street,
        String city,
        String zipCode
) {}

record CustomerResponse(Long id, String fullName, String email, String tier, String city, Instant createdAt) {}

@Service
class CustomerService {
    private final CustomerRepository repo;

    public CustomerService(CustomerRepository repo) {
        this.repo = repo;
    }

    @Transactional
    public CustomerResponse register(CreateCustomerRequest req) {
        if (repo.existsByEmail(req.email())) {
            throw new IllegalArgumentException("Email already registered: " + req.email());
        }
        CustomerEntity entity = new CustomerEntity(
                req.fullName(),
                req.email(),
                new Address(req.street(), req.city(), req.zipCode())
        );
        CustomerEntity saved = repo.save(entity);
        return toDto(saved);
    }

    @Transactional(readOnly = true)
    public List<CustomerResponse> findAll() {
        return repo.findAll().stream().map(this::toDto).toList();
    }

    private CustomerResponse toDto(CustomerEntity e) {
        return new CustomerResponse(
                e.getId(), e.getFullName(), e.getEmail(),
                e.getTier().name(),
                e.getAddress() != null ? e.getAddress().city() : null,
                e.getCreatedAt()
        );
    }
}

@RestController
@RequestMapping("/api/v1/customers")
public class CustomerController {
    private final CustomerService service;

    public CustomerController(CustomerService service) {
        this.service = service;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public CustomerResponse create(@Valid @RequestBody CreateCustomerRequest req) {
        return service.register(req);
    }

    @GetMapping
    public List<CustomerResponse> list() {
        return service.findAll();
    }
}
```

Remember to enable `@EnableJpaAuditing` on your main class (or a `@Configuration` class):

```java
@SpringBootApplication
@EnableJpaAuditing
public class DataLabApplication { ... }
```

**Test with `curl`:**
```bash
$ curl -X POST http://localhost:8080/api/v1/customers \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Ada Lovelace","email":"ada@example.com","street":"10 Main St","city":"London","zipCode":"SW1"}'
```
```json
{
  "id": 1,
  "fullName": "Ada Lovelace",
  "email": "ada@example.com",
  "tier": "STANDARD",
  "city": "London",
  "createdAt": "2026-11-30T13:20:00.123Z"
}
```
Notice the SQL generated in your IntelliJ console (`show-sql: true`) automatically created `street`, `city`, `zip_code` right inside `customers`, stored `"STANDARD"` (string, not `0`), and filled `created_at` automatically!

#### Section 4.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.3:**
> Reuse `data-lab` (ensure `spring-boot-starter-validation` and `spring-boot-starter-data-jpa` are in `pom.xml`, plus `@EnableJpaAuditing` on your app/config class and `ddl-auto: update` during this learning step).

**Exercise 4.3.1 — Adding an Update Endpoint Using Hibernate Dirty Checking**
Add `PATCH /api/v1/customers/{id}/name?fullName=...` that fetches the `CustomerEntity` inside a `@Transactional` service method, calls `entity.setFullName(newName)` **WITHOUT calling `repo.save(entity)`**, and returns the updated `CustomerResponse`! Watch the Hibernate SQL log execute `UPDATE customers ...` automatically!

**Exercise 4.3.2 — Safe Enum Entity Modeling**
Create a `SupportTicketEntity` with `enum TicketPriority { LOW, MEDIUM, HIGH }` mapped via `@Enumerated(EnumType.STRING)` and a `createdAt` field using `@CreatedDate`. Persist one ticket via a `CommandLineRunner` and verify the string `"HIGH"` is stored in SQL.

##### Answers — Section 4.3

<details>
<summary>Solution: Exercise 4.3.1 — Dirty Checking Without save()</summary>

```java
// Add inside CustomerService:
@Transactional
public CustomerResponse updateName(Long id, String newName) {
    CustomerEntity entity = repo.findById(id)
            .orElseThrow(() -> new java.util.NoSuchElementException("Customer not found: " + id));
    entity.setFullName(newName); // Managed entity -> Hibernate dirty checking emits SQL UPDATE on commit!
    return toDto(entity);
}

// Add inside CustomerController:
@PatchMapping("/{id}/name")
public CustomerResponse updateName(@PathVariable Long id, @RequestParam String fullName) {
    return service.updateName(id, fullName);
}
```
</details>

<details>
<summary>Solution: Exercise 4.3.2 — SupportTicketEntity with EnumType.STRING</summary>

```java
// File: src/main/java/com/example/datalab/lab43/SupportTicketEntity.java
package com.example.datalab.lab43;

import jakarta.persistence.*;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;
import java.time.Instant;

enum TicketPriority { LOW, MEDIUM, HIGH }

@Entity
@Table(name = "support_tickets")
@EntityListeners(AuditingEntityListener.class)
public class SupportTicketEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String subject;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private TicketPriority priority;

    @CreatedDate
    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    protected SupportTicketEntity() {}
    public SupportTicketEntity(String subject, TicketPriority priority) {
        this.subject = subject;
        this.priority = priority;
    }

    public Long getId() { return id; }
    public TicketPriority getPriority() { return priority; }
}
```
</details>

---

### 4.4 Mastering Entity Relationships & Spring Data Repositories

Real domains link tables together via foreign keys (`categories` <-> `products`, `students` <-> `enrollments` <-> `courses`).

#### 1. `@ManyToOne` (Foreign Key Owner — Always Set `LAZY`!)

In SQL, the foreign key column (`category_id`) always lives on the **child** table (`products`).

> [!CRITICAL]
> **`@ManyToOne` Defaults to `FetchType.EAGER`!**
> By default, loading 1 `Product` forces Hibernate to eagerly join/select its `Category` even if you don't need it! **ALWAYS set `@ManyToOne(fetch = FetchType.LAZY)`.**

#### 2. `@OneToMany` with `mappedBy` & Bidirectional Helper Methods

On the parent (`Category`), `mappedBy = "category"` tells Hibernate: *"Don't create a third join table; the foreign key lives on `Product.category`."*
Always provide helper methods (`addProduct`, `removeProduct`) so both sides of the Java object graph stay synchronized!
- `cascade = CascadeType.ALL`: Saving/deleting a `Category` cascades to its `products`.
- `orphanRemoval = true`: Removing a `Product` from `category.getProducts()` automatically emits an SQL `DELETE` for that orphaned child!

#### 3. Why Naive `@ManyToMany` Fails -> Use an Explicit Join Entity

Direct `@ManyToMany` cannot hold extra columns (like `enrolledAt`, `gradeScore`) and deletes/re-inserts join rows inefficiently. Instead, model it as **two `@ManyToOne` links** to a middle Join Entity:

```text
  [ Student ] 1 <──── * [ Enrollment (enrolledAt, grade) ] * ────> 1 [ Course ]
```

#### 4. Spring Data JPA Queries, Projections & Pagination (`Page` vs. `Slice`)

| Method Name / Annotation | Generated SQL / Behavior |
| :--- | :--- |
| `findByTitleContainingIgnoreCase(String kw)` | `WHERE UPPER(title) LIKE UPPER('%kw%')` |
| `findByPriceBetweenOrderByPriceAsc(min, max)` | `WHERE price BETWEEN ? AND ? ORDER BY price ASC` |
| `existsByName(String name)` | `SELECT count(...) > 0` |
| `@Query("SELECT p FROM Product p WHERE p.category.name = :cat")` | Custom **JPQL** (queries Java class/field names!) |
| `@Query(value = "SELECT * FROM products ...", nativeQuery = true)` | Raw **Native SQL** (for Postgres-specific operators!) |
| `Page<Product> findBy...(Pageable p)` | Runs **2 queries**: data query + `COUNT(*)` (for numbered pages `1..10`) |
| `Slice<Product> findBy...(Pageable p)` | Fetches $N+1$ rows, **skips `COUNT(*)`** (fast for infinite scroll!) |

#### Hands-On Example: `Category` <-> `Product` + Pagination + Record Projection

```java
// File: src/main/java/com/example/datalab/catalog/Category.java
package com.example.datalab.catalog;

import jakarta.persistence.*;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "categories")
public class Category {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String name;

    @OneToMany(mappedBy = "category", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<Product> products = new ArrayList<>();

    protected Category() {}
    public Category(String name) { this.name = name; }

    public Product addProduct(String title, double price) {
        Product p = new Product(title, price, this);
        this.products.add(p);
        return p;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public List<Product> getProducts() { return products; }
}
```

```java
// File: src/main/java/com/example/datalab/catalog/Product.java
package com.example.datalab.catalog;

import jakarta.persistence.*;

@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    @Column(nullable = false)
    private double price;

    @ManyToOne(fetch = FetchType.LAZY) // CRITICAL: override EAGER default!
    @JoinColumn(name = "category_id", nullable = false)
    private Category category;

    protected Product() {}
    public Product(String title, double price, Category category) {
        this.title = title;
        this.price = price;
        this.category = category;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public double getPrice() { return price; }
    public Category getCategory() { return category; }
}
```

```java
// File: src/main/java/com/example/datalab/catalog/ProductRepository.java
package com.example.datalab.catalog;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;

// Lightweight projection DTO (only selects id & title columns!)
public record ProductListingView(Long id, String title, double price) {}

public interface ProductRepository extends JpaRepository<Product, Long> {

    // 1. Derived paginated query
    Page<Product> findByCategoryName(String categoryName, Pageable pageable);

    // 2. JPQL Constructor Projection into Java Record!
    @Query("""
           SELECT new com.example.datalab.catalog.ProductListingView(p.id, p.title, p.price)
           FROM Product p
           WHERE p.category.name = :catName AND LOWER(p.title) LIKE LOWER(CONCAT('%', :kw, '%'))
           """)
    List<ProductListingView> searchProjected(@Param("catName") String catName, @Param("kw") String keyword);
}
```

```java
// File: src/main/java/com/example/datalab/catalog/CategoryRepository.java
package com.example.datalab.catalog;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CategoryRepository extends JpaRepository<Category, Long> {}
```

```java
// File: src/main/java/com/example/datalab/catalog/CatalogSeedAndController.java
package com.example.datalab.catalog;

import org.springframework.boot.CommandLineRunner;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@Component
class CatalogSeeder implements CommandLineRunner {
    private final CategoryRepository categoryRepo;

    CatalogSeeder(CategoryRepository categoryRepo) { this.categoryRepo = categoryRepo; }

    @Override
    public void run(String... args) {
        if (categoryRepo.count() == 0) {
            Category elec = new Category("Electronics");
            elec.addProduct("Mechanical Keyboard", 129.99);
            elec.addProduct("Wireless Mouse", 49.95);
            elec.addProduct("USB-C Hub", 39.99);
            categoryRepo.save(elec); // CascadeType.ALL saves all 3 products!
        }
    }
}

@RestController
@RequestMapping("/api/v1/catalog-jpa")
public class CatalogSeedAndController {
    private final ProductRepository productRepo;

    public CatalogSeedAndController(ProductRepository productRepo) {
        this.productRepo = productRepo;
    }

    // GET /api/v1/catalog-jpa/by-category?name=Electronics&page=0&size=2
    @GetMapping("/by-category")
    public Page<ProductListingView> listByCategory(
            @RequestParam(defaultValue = "Electronics") String name,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "2") int size) {
        var pageable = PageRequest.of(page, size, Sort.by("price").ascending());
        return productRepo.findByCategoryName(name, pageable)
                .map(p -> new ProductListingView(p.getId(), p.getTitle(), p.getPrice()));
    }

    // GET /api/v1/catalog-jpa/search?cat=Electronics&kw=key
    @GetMapping("/search")
    public List<ProductListingView> search(@RequestParam String cat, @RequestParam String kw) {
        return productRepo.searchProjected(cat, kw);
    }
}
```

**Test with `curl`:**
```bash
$ curl "http://localhost:8080/api/v1/catalog-jpa/by-category?name=Electronics&page=0&size=2"
```
```json
{
  "content": [
    {"id": 3, "title": "USB-C Hub", "price": 39.99},
    {"id": 2, "title": "Wireless Mouse", "price": 49.95}
  ],
  "totalElements": 3,
  "totalPages": 2,
  "number": 0,
  "size": 2
}
```

#### Section 4.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.4:**
> Reuse `data-lab` with `ddl-auto: update` and `show-sql: true` in `application.yml`. Create packages under `com.example.datalab`, restart the app, and hit endpoints with `curl`!

**Exercise 4.4.1 — Explicit Join Entity (`Student` <-> `Enrollment` <-> `Course`)**
Model `Student`, `Course`, and `Enrollment` (holding `enrolledAt` and `gradeScore`) using two `@ManyToOne(fetch = FetchType.LAZY)` links on `Enrollment`. Persist 1 student, 1 course, and 1 enrollment in a `CommandLineRunner`.

**Exercise 4.4.2 — Multi-Column Sort + `Slice<T>` Infinite Scroll Query**
Add a method `Slice<Product> findByPriceGreaterThan(double minPrice, Pageable pageable)` to `ProductRepository`. Call it from a controller sorted by `price` ascending then `title` ascending (`Sort.by("price").ascending().and(Sort.by("title").ascending())`). Notice in console SQL that Hibernate does **NOT** fire a `SELECT COUNT(*)` query!

##### Answers — Section 4.4

<details>
<summary>Solution: Exercise 4.4.1 — Explicit Join Entity Enrollment</summary>

```java
// File: src/main/java/com/example/datalab/lab44/EnrollmentDemo.java
package com.example.datalab.lab44;

import jakarta.persistence.*;
import org.springframework.boot.CommandLineRunner;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Component;
import java.time.Instant;

@Entity
class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    protected Student() {}
    public Student(String name) { this.name = name; }
    public Long getId() { return id; }
}

@Entity
class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    protected Course() {}
    public Course(String title) { this.title = title; }
    public Long getId() { return id; }
}

@Entity
class Enrollment {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "student_id", nullable = false)
    private Student student;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "course_id", nullable = false)
    private Course course;

    private Instant enrolledAt = Instant.now();
    private Integer gradeScore;

    protected Enrollment() {}
    public Enrollment(Student student, Course course, Integer gradeScore) {
        this.student = student;
        this.course = course;
        this.gradeScore = gradeScore;
    }
    public Long getId() { return id; }
}

interface StudentRepo extends JpaRepository<Student, Long> {}
interface CourseRepo extends JpaRepository<Course, Long> {}
interface EnrollmentRepo extends JpaRepository<Enrollment, Long> {}

@Component
public class EnrollmentDemo implements CommandLineRunner {
    private final StudentRepo students;
    private final CourseRepo courses;
    private final EnrollmentRepo enrollments;

    public EnrollmentDemo(StudentRepo students, CourseRepo courses, EnrollmentRepo enrollments) {
        this.students = students;
        this.courses = courses;
        this.enrollments = enrollments;
    }

    @Override
    public void run(String... args) {
        if (enrollments.count() == 0) {
            Student s = students.save(new Student("Alice"));
            Course c = courses.save(new Course("Spring Boot Mastery"));
            Enrollment e = enrollments.save(new Enrollment(s, c, 98));
            System.out.println("Saved Enrollment ID=" + e.getId());
        }
    }
}
```
</details>

<details>
<summary>Solution: Exercise 4.4.2 — Slice Query Without COUNT(*)</summary>

```java
// In ProductRepository:
org.springframework.data.domain.Slice<Product> findByPriceGreaterThan(
        double minPrice, org.springframework.data.domain.Pageable pageable);

// Calling it:
Pageable pageable = PageRequest.of(0, 2,
        Sort.by("price").ascending().and(Sort.by("title").ascending()));
Slice<Product> slice = productRepo.findByPriceGreaterThan(10.0, pageable);
```
Hibernate executes `SELECT ... LIMIT 3` (fetching `size + 1` to compute `hasNext()`) with **zero** `COUNT(*)` query!
</details>

---

### 4.5 Solving the N+1 Query Problem & Schema Migrations with Flyway

#### Part A: The N+1 Query Storm (The #1 Spring Performance Bug)

Look at this seemingly harmless loop over 5 categories:

```java
List<Category> categories = categoryRepo.findAll(); // Query 1: SELECT * FROM categories
for (Category cat : categories) {
    // Triggers 1 EXTRA SQL query PER category because products are LAZY!
    System.out.println(cat.getName() + ": " + cat.getProducts().size());
}
```

Watch the console SQL log (`show-sql: true`):

```sql
-- Query 1:
SELECT id, name FROM categories;
-- Query 2 (Category 1):
SELECT id, title, price, category_id FROM products WHERE category_id = 1;
-- Query 3 (Category 2):
SELECT id, title, price, category_id FROM products WHERE category_id = 2;
...
-- For 500 categories -> 1 + 500 = 501 separate network round-trips!
```

#### The 3 Battle-Tested Fixes for N+1

1. **JPQL `JOIN FETCH` (1 Single SQL Query!):**
   ```java
   @Query("SELECT DISTINCT c FROM Category c LEFT JOIN FETCH c.products")
   List<Category> findAllWithProductsFetch();
   ```
   *(Caveat: Do NOT combine `JOIN FETCH` on collections with SQL `Pageable`—Hibernate warns `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory!`)*
2. **`@EntityGraph` (Same 1 SQL Join, Zero JPQL Needed):**
   ```java
   @EntityGraph(attributePaths = {"products"})
   List<Category> findByNameStartingWith(String prefix);
   ```
3. **Hibernate Batch Fetching (Safe With Pagination!):**
   Set `spring.jpa.properties.hibernate.default_batch_fetch_size: 25` in `application.yml`. Hibernate batches lazy lookups using `WHERE category_id IN (1, 2, 3, ..., 25)`, cutting 501 queries down to 21 while keeping `Pageable` pagination 100% SQL-safe!

| Strategy | Query Count (for 100 parents) | Works Safely With `Pageable`? |
| :--- | :--- | :--- |
| Naive Lazy Loop | **101** | Yes (terribly slow) |
| `JOIN FETCH` / `@EntityGraph` | **1** | **No** (for collection joins) |
| `default_batch_fetch_size: 25` | **5** (`1 + 100/25`) | **Yes!** |
| Record Projection (`SELECT new ... COUNT(...)`) | **1** | **Yes!** (read-only) |

#### Part B: Database Schema Version Control with **Flyway**

Remember Section 4.3's warning: `ddl-auto: update` should **never** touch a production database! Instead, teams track every table creation and `ALTER TABLE` as versioned SQL scripts in Git using **Flyway**, and switch Hibernate to `ddl-auto: validate`.

```text
Application Boot Sequence with Flyway:
  1. App starts -> Flyway checks table `flyway_schema_history`
  2. Finds unapplied script `V1__init_schema.sql` -> Executes it!
  3. Finds unapplied script `V2__add_product_title_index.sql` -> Executes it!
  4. Hibernate starts with `ddl-auto: validate` -> Verifies Java @Entity matches SQL tables!
```

##### Step 1: Add Flyway Dependencies to `pom.xml`

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<!-- Include if using PostgreSQL (not needed for H2) -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

##### Step 2: Write Versioned Migrations (`V<num>__<description>.sql` — Double Underscore!)

```sql
-- File: src/main/resources/db/migration/V1__init_schema.sql
CREATE TABLE IF NOT EXISTS categories (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS products (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    price DOUBLE PRECISION NOT NULL,
    category_id BIGINT NOT NULL,
    CONSTRAINT fk_products_categories FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

```sql
-- File: src/main/resources/db/migration/V2__add_product_title_index.sql
CREATE INDEX IF NOT EXISTS idx_products_title ON products(title);
```

```yaml
# Production-safe application.yml:
spring:
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        default_batch_fetch_size: 25
```

#### Hands-On Example: Proving N+1 Fix in Console SQL Logs

```java
// File: src/main/java/com/example/datalab/catalog/NPlusOneDemoRunner.java
package com.example.datalab.catalog;

import org.springframework.boot.CommandLineRunner;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

interface CategoryFetchRepo extends JpaRepository<Category, Long> {
    @Query("SELECT DISTINCT c FROM Category c LEFT JOIN FETCH c.products")
    List<Category> findAllWithProducts();

    @EntityGraph(attributePaths = {"products"})
    List<Category> findByNameStartingWith(String prefix);
}

@Component
public class NPlusOneDemoRunner implements CommandLineRunner {
    private final CategoryFetchRepo repo;

    public NPlusOneDemoRunner(CategoryFetchRepo repo) { this.repo = repo; }

    @Override
    @Transactional(readOnly = true)
    public void run(String... args) {
        System.out.println("=== Running Single-Query JOIN FETCH ===");
        repo.findAllWithProducts().forEach(c ->
                System.out.println("Category: " + c.getName() + " | Products: " + c.getProducts().size()));
    }
}
```

Look at the console SQL log—only **ONE** `LEFT JOIN` query executes instead of $N+1$!

#### Section 4.5 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.5:**
> Reuse `data-lab`. For Exercise 4.5.1, keep `show-sql: true` in `application.yml` so you can count SQL `SELECT` statements printed in IntelliJ's Run console. For Exercise 4.5.2, add `flyway-core` (+ `flyway-database-postgresql` for Postgres), create `src/main/resources/db/migration/V1__...sql`, and set `ddl-auto: validate` (note: if testing against an existing DB that already had Hibernate-created tables, start with a fresh Postgres container or add `spring.flyway.baseline-on-migrate: true`).

**Exercise 4.5.1 — Catch & Cure an N+1 Query**
Seed 3 categories each with 2 products. Call `categoryRepository.findAll()` inside a `@Transactional(readOnly = true)` runner and loop over `c.getProducts().size()`. Count the `SELECT` lines printed in console (`1 + 3 = 4`). Now switch to `@EntityGraph(attributePaths = {"products"})` and confirm it drops to `1` SQL query!

**Exercise 4.5.2 — Writing a Flyway `V3` Migration**
Add a new field `private String sku;` to a table via `V3__add_sku_column.sql` (`ALTER TABLE products ADD COLUMN sku VARCHAR(50);`) and add `@Column(length = 50) private String sku;` to `Product.java` with `ddl-auto: validate`. Boot the app and verify Flyway runs `V3` and Hibernate `validate` passes!

##### Answers — Section 4.5

<details>
<summary>Solution: Exercise 4.5.1 — EntityGraph Eliminates N+1</summary>

```java
public interface CategoryGraphRepo extends JpaRepository<Category, Long> {
    @Override
    @EntityGraph(attributePaths = {"products"})
    List<Category> findAll();
}
```
With `@EntityGraph(attributePaths = {"products"})`, Hibernate emits one single `SELECT c1_0.id, c1_0.name, p1_0.category_id, p1_0.id, p1_0.price, p1_0.title FROM categories c1_0 LEFT JOIN products p1_0 ON ...`!
</details>

<details>
<summary>Solution: Exercise 4.5.2 — V3 Flyway Migration</summary>

```sql
-- File: src/main/resources/db/migration/V3__add_sku_column.sql
ALTER TABLE products ADD COLUMN IF NOT EXISTS sku VARCHAR(50);
```
Add `private String sku;` to `Product.java`. On startup with `ddl-auto: validate`, Flyway applies `V3` first, then Hibernate verifies `products.sku` exists and starts cleanly!
</details>

---

### 4.6 Transaction Management (`@Transactional`) & Concurrency Locking

Remember the **Secret Service Bodyguard Proxy** from **Section 1.5**? Here is where that knowledge pays huge dividends!

#### Part A: How `@Transactional` Works Under the Hood

When you put `@Transactional` on a `@Service` method, Spring's AOP Proxy intercepts the call, borrows one connection from HikariCP, executes `BEGIN`, runs your method, and either `COMMIT`s or `ROLLBACK`s:

```text
Controller ──> [ Spring Transaction Proxy ] ──> Real TransferService.transfer()
                       │
                       ├── 1. Borrow HikariCP socket & setAutoCommit(false) (BEGIN)
                       ├── 2. Run method SQL (debit A, credit B)
                       ├── 3a. Normal return  ──> COMMIT & return socket to pool!
                       └── 3b. Exception      ──> ROLLBACK & return socket to pool!
```

##### Essential `@Transactional` Rules & Traps

1. **Propagation:**
   - `Propagation.REQUIRED` (Default): Joins caller's active transaction, or starts a new one if none exists.
   - `Propagation.REQUIRES_NEW`: Suspends caller's transaction and runs in an **independent** transaction (great for audit logs that MUST commit even if the outer order fails!).
2. **Isolation Levels:**
   - `READ_COMMITTED` (PostgreSQL default): Prevents *Dirty Reads* (reading uncommitted writes).
   - `REPEATABLE_READ`: Re-reading a row in the same transaction sees the exact same values.
   - `SERIALIZABLE`: Strictest locking—prevents phantom reads at lower concurrency.
3. **`readOnly = true` Performance Boost:** For query methods, `@Transactional(readOnly = true)` disables Hibernate dirty-checking snapshots and hints read-replicas!
4. **Trap 1 — Checked Exceptions Do NOT Roll Back by Default!**
   Spring only rolls back automatically on **unchecked** exceptions (`RuntimeException` and `Error`). If your method throws a **checked** `IOException` or custom `InsufficientFundsException extends Exception`, **Spring commits the half-finished work!**
   **Fix:** Always write **`@Transactional(rollbackFor = Exception.class)`**!
5. **Trap 2 — Self-Invocation Bypass (Just Like Section 1.5!):**
   Calling `this.saveOrder()` from a non-transactional method in the *same* class bypasses the proxy bodyguard—`@Transactional` is completely ignored! Always place `@Transactional` on the public entry method called from outside, or extract to another Spring bean.

#### Part B: Concurrency Control (Preventing Race Conditions!)

What happens if only **1 keyboard** is left in stock (`stock = 1`), and Alice and Bob click "Buy Now" at the exact same millisecond?

```text
THE LOST UPDATE DISASTER (Without Locking):
  Alice's Thread ──reads stock=1──> checks 1 > 0 ──> writes stock=0 (Order Confirmed!)
  Bob's Thread   ──reads stock=1──> checks 1 > 0 ──> writes stock=0 (Order Confirmed!)
  Result: Sold 2 keyboards when only 1 existed!
```

Spring Data JPA gives us two ways to stop this:

1. **Optimistic Locking (`@Version`) — "Hope for the best, check on write":**
   - Add `@Version private Long version;` to your `@Entity`.
   - Zero DB locks held while reading! On save, Hibernate runs:
     `UPDATE inventory SET stock = 0, version = 2 WHERE id = 1 AND version = 1;`
   - Whoever arrives second matches **0 rows**, and Hibernate throws `ObjectOptimisticLockingFailureException`! (Pair with `@Retryable` from `spring-retry` or return HTTP `409 Conflict`.)
   - **Best for:** Read-heavy workloads (95% reads, rare collisions).

2. **Pessimistic Locking (`@Lock`) — "Lock the row immediately":**
   - Add `@Lock(LockModeType.PESSIMISTIC_WRITE)` on a repository `@Query` method.
   - Hibernate executes `SELECT ... FROM inventory WHERE id = 1 FOR UPDATE`.
   - Bob's thread **blocks and waits** until Alice commits and releases the row lock!
   - **Best for:** Extreme write contention (flash sales, bank balance debits).

#### Hands-On Example: Checked Rollback + `@Version` Optimistic Locking Test

```java
// File: src/main/java/com/example/datalab/tx/InventoryItem.java
package com.example.datalab.tx;

import jakarta.persistence.*;

@Entity
@Table(name = "inventory_items")
public class InventoryItem {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String sku;
    private int stock;

    @Version // Enables Optimistic Locking!
    private Long version;

    protected InventoryItem() {}
    public InventoryItem(String sku, int stock) { this.sku = sku; this.stock = stock; }

    public void deduct(int qty) {
        if (this.stock < qty) throw new IllegalStateException("Out of stock!");
        this.stock -= qty;
    }

    public Long getId() { return id; }
    public int getStock() { return stock; }
    public Long getVersion() { return version; }
}
```

```java
// File: src/main/java/com/example/datalab/tx/InventoryRepository.java
package com.example.datalab.tx;

import jakarta.persistence.LockModeType;
import jakarta.persistence.QueryHint;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.jpa.repository.QueryHints;
import org.springframework.data.repository.query.Param;

import java.util.Optional;

public interface InventoryRepository extends JpaRepository<InventoryItem, Long> {

    // Pessimistic Lock variant: emits SELECT ... FOR UPDATE with 3s lock timeout
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints({@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000")})
    @Query("SELECT i FROM InventoryItem i WHERE i.id = :id")
    Optional<InventoryItem> findByIdForUpdate(@Param("id") Long id);
}
```

```java
// File: src/main/java/com/example/datalab/tx/InventoryService.java
package com.example.datalab.tx;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class InventoryService {
    private final InventoryRepository repo;

    public InventoryService(InventoryRepository repo) { this.repo = repo; }

    public static class PaymentGatewayCheckedException extends Exception {
        public PaymentGatewayCheckedException(String msg) { super(msg); }
    }

    // rollbackFor = Exception.class ensures even checked exceptions trigger ROLLBACK!
    @Transactional(rollbackFor = Exception.class)
    public void purchaseWithSimulatedFailure(Long itemId, boolean failAfterDeduct)
            throws PaymentGatewayCheckedException {
        InventoryItem item = repo.findById(itemId).orElseThrow();
        item.deduct(1);
        if (failAfterDeduct) {
            throw new PaymentGatewayCheckedException("Simulated payment failure!");
        }
    }
}
```

```java
// File: src/main/java/com/example/datalab/tx/TxDemoRunner.java
package com.example.datalab.tx;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class TxDemoRunner implements CommandLineRunner {
    private final InventoryRepository repo;
    private final InventoryService service;

    public TxDemoRunner(InventoryRepository repo, InventoryService service) {
        this.repo = repo;
        this.service = service;
    }

    @Override
    public void run(String... args) {
        InventoryItem saved = repo.save(new InventoryItem("SKU-LOCK-1", 5));
        try {
            service.purchaseWithSimulatedFailure(saved.getId(), true);
        } catch (Exception ex) {
            System.out.println("Caught: " + ex.getMessage());
        }
        int stockAfterRollback = repo.findById(saved.getId()).orElseThrow().getStock();
        System.out.println("Stock after rollback (still 5!): " + stockAfterRollback);
    }
}
```

**Expected Console Output:**
```text
Caught: Simulated payment failure!
Stock after rollback (still 5!): 5
```
*(Try removing `rollbackFor = Exception.class` for a second—you'll see stock drop to `4` even though the exception was thrown!)*

#### Section 4.6 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.6:**
> Reuse `data-lab`. Ensure `ddl-auto: update` is active for quick entity creation (or add the `inventory_items` table to a Flyway script if using `validate`). Run `DataLabApplication` or write a quick JUnit test!

**Exercise 4.6.1 — Observing the Checked Exception Trap**
In `InventoryService`, temporarily remove `rollbackFor = Exception.class` leaving plain `@Transactional`, re-run `TxDemoRunner` on a fresh item, and verify stock drops from `5` to `4` despite the exception. Restore `rollbackFor = Exception.class` and verify it rolls back cleanly to `5`.

**Exercise 4.6.2 — Triggering Optimistic Locking Collision**
In a `CommandLineRunner` (outside a single transaction), load the same `InventoryItem` into two separate variables (`t1` and `t2`) via `repo.findById(id)`—both see `version = 0`. Call `t1.deduct(1); repo.save(t1);` (succeeds, bumps DB `version` to `1`), then call `t2.deduct(1); repo.save(t2);`. Observe Spring throwing `ObjectOptimisticLockingFailureException`!

**Exercise 4.6.3 — Fixing a Self-Invocation Transaction Bug**
Given a service where `public void placeOrder()` calls `this.chargeAndSave()`, explain why `@Transactional` on `chargeAndSave()` is ignored and show the refactor that ensures the transaction runs.

##### Answers — Section 4.6

<details>
<summary>Solution: Exercise 4.6.2 — Optimistic Locking Collision Demo</summary>

```java
InventoryItem item = repo.save(new InventoryItem("SKU-RACE", 10));
InventoryItem t1 = repo.findById(item.getId()).orElseThrow();
InventoryItem t2 = repo.findById(item.getId()).orElseThrow();

t1.deduct(1);
repo.save(t1); // Version 0 -> 1 (Succeeds)

try {
    t2.deduct(1);
    repo.save(t2); // Still holds stale version=0 -> THROWS ObjectOptimisticLockingFailureException!
} catch (org.springframework.orm.ObjectOptimisticLockingFailureException ex) {
    System.out.println("Prevented Lost Update! Exception: " + ex.getClass().getSimpleName());
}
```
</details>

<details>
<summary>Solution: Exercise 4.6.3 — Fixing Self-Invocation</summary>

`this.chargeAndSave()` bypasses the Spring AOP transaction proxy. Move `@Transactional(rollbackFor = Exception.class)` onto the public entry method `placeOrder()` (or move `chargeAndSave()` into a separate `@Service` bean injected via constructor).
</details>

---

### 4.7 Integration Testing Persistence with `@DataJpaTest`, Testcontainers & `@ServiceConnection`

Testing PostgreSQL repositories against H2 can pass locally and crash in production because H2 and PostgreSQL differ in SQL dialects, constraint rules, and locking.

**Testcontainers** spins up a **real Docker PostgreSQL container** automatically for your JUnit test and destroys it cleanly when the test finishes! And **Spring Boot 3.1+ `@ServiceConnection`** auto-wires the container's random port, username, and password in **two annotations**—eliminating old `@DynamicPropertySource` boilerplate!

```text
JUnit 5 Runs Test Class
       │
       ▼
@Testcontainers starts ephemeral postgres:16-alpine container (random port, e.g. 54912)
       │
       ▼
@ServiceConnection automatically configures Spring DataSource URL/credentials!
       │
       ▼
@DataJpaTest loads ONLY Entities + Repositories (Rolls back test rows after each @Test!)
```

#### Hands-On Example: Real PostgreSQL Integration Test with `@ServiceConnection`

*(Requires Docker Desktop running locally!)* Add Testcontainers dependencies to `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

```java
// File: src/test/java/com/example/datalab/catalog/CategoryRepositoryIT.java
package com.example.datalab.catalog;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.junit.jupiter.api.Assertions.*;

@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class CategoryRepositoryIT {

    @Container
    @ServiceConnection // Replaces all @DynamicPropertySource boilerplate!
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired
    private CategoryRepository categoryRepository;

    @Test
    void shouldPersistAndLoadCategoryInRealPostgres() {
        Category cat = new Category("Peripherals");
        cat.addProduct("Webcam", 79.99);

        Category saved = categoryRepository.save(cat);

        assertNotNull(saved.getId());
        assertEquals(1, saved.getProducts().size());
    }
}
```

Click the green **Play** icon on `CategoryRepositoryIT` in IntelliJ (with Docker Desktop running).

**Expected JUnit Output:**
```text
Started container postgres:16-alpine ...
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

#### Section 4.7 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.7:**
> Ensure Docker Desktop is running, add the 3 Testcontainers dependencies (`spring-boot-testcontainers`, `postgresql`, `junit-jupiter`) to `data-lab/pom.xml`, click **Maven Reload**, create the test class under `src/test/java/...`, and click the green Play icon! *(Note: If you don't have Docker installed yet, you can still test `@DataJpaTest` against H2 by omitting `@Testcontainers` and `@AutoConfigureTestDatabase(replace = NONE)`.)*

**Exercise 4.7.1 — Testing Derived Query & Projection in Real Postgres**
Inside a `@DataJpaTest` + `@ServiceConnection` test, save a `Category("Books")` with two products (`"Spring in Action"`, `"Clean Code"`), then invoke `productRepository.searchProjected("Books", "clean")` and assert `1` result matching `"Clean Code"` is returned!

**Exercise 4.7.2 — Why `@DataJpaTest` Automatically Rolls Back**
By default, every `@Test` inside `@DataJpaTest` runs inside a transaction that rolls back after the test completes. Why is automatic rollback useful when running 20 repository tests against one shared container, and how does it prevent tests from polluting each other?

##### Answers — Section 4.7

<details>
<summary>Solution: Exercise 4.7.1 — Projection Integration Test</summary>

```java
@Test
void shouldSearchProjectedProductsCaseInsensitively() {
    Category books = new Category("Books");
    books.addProduct("Spring in Action", 45.0);
    books.addProduct("Clean Code", 40.0);
    categoryRepository.saveAndFlush(books);

    var results = productRepository.searchProjected("Books", "clean");
    assertEquals(1, results.size());
    assertEquals("Clean Code", results.get(0).title());
}
```
</details>

<details>
<summary>Solution: Exercise 4.7.2 — Automatic Test Rollback</summary>

Rolling back after each `@Test` wipes any test rows inserted during that test cleanly in milliseconds without restarting the Postgres container, guaranteeing complete test isolation so Test 2 never sees leftover rows from Test 1!
</details>

---

## Chapter 5: NoSQL Databases & Distributed Caching (MongoDB & Redis)

SQL databases excel at strict relationships and ACID transactions. But sometimes:
1. Every product in a catalog has completely different attributes (a laptop has RAM & CPU; a T-shirt has size & fabric)—forcing awkward sparse SQL columns.
2. Reading the exact same popular product page 5,000 times per second hits the SQL disk unnecessarily.

Enter **MongoDB** (flexible JSON documents) and **Redis** (sub-millisecond in-memory caching)!

---

### 5.1 The NoSQL Mental Model & MongoDB with Spring Data Mongo

#### Choosing SQL vs. MongoDB vs. Redis

```text
+------------------------------------------------------------------------------+
|                       WHICH DATA STORE DO I PICK?                            |
+------------------------------------------------------------------------------+
|  PostgreSQL (SQL)  -> Strict schemas, foreign keys, multi-step ACID          |
|                       (Orders, Payments, Ledger Balances)                    |
|                                                                              |
|  MongoDB (Document)-> Flexible nested JSON documents, zero JOIN needed       |
|                       (Product Catalogs, CMS Pages, Activity Logs)           |
|                                                                              |
|  Redis (In-Memory) -> Sub-millisecond RAM reads, TTL expiry, atomic counters |
|                       (Caching, Rate Limits, Token Blacklists, Sessions)     |
+------------------------------------------------------------------------------+
```

| SQL Concept (PostgreSQL) | MongoDB Document Store Equivalent |
| :--- | :--- |
| Table | **Collection** |
| Row | **Document (BSON / JSON)** |
| Column | **Field** |
| Primary Key (`id`) | **`_id` (ObjectId / String)** |
| Foreign Key Join | **Embedded Document** (nested JSON) or **`@DocumentReference`** |

#### Embedded Documents vs. `@DocumentReference`

- **Embedded Documents (Default 90% Choice):** Store child objects *inside* the parent JSON document (`List<ProductSpec>` right inside `CatalogProduct`). One single disk read fetches everything with zero SQL joins!
- **Document References (`@DocumentReference`):** Store only the ID of another document when child arrays grow huge (e.g., 50,000 reviews) or are shared across parents.

#### Hands-On Example: Running MongoDB + Spring Data Mongo CRUD & `MongoTemplate`

##### Step 1: Launch MongoDB Locally via Docker

```bash
docker run -d --name mongodb-lab -p 27017:27017 mongo:7.0
```

##### Step 2: Add Starter & Connection Config

```xml
<!-- Add to pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

```yaml
# Add to src/main/resources/application.yml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/ecommercedb
```

##### Step 3: Document Model, Repository, Dynamic `MongoTemplate` & Controller

```java
// File: src/main/java/com/example/nosqllab/mongo/CatalogProduct.java
package com.example.nosqllab.mongo;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.mongodb.core.mapping.Field;

import java.util.List;
import java.util.Map;

record ProductSpec(String specName, String specValue) {}

@Document(collection = "catalog_products")
public class CatalogProduct {

    @Id
    private String id; // Auto-assigned Mongo ObjectId string

    @Indexed
    @Field("title")
    private String title;

    private double price;
    private List<ProductSpec> specifications;
    private Map<String, Object> customAttributes;

    public CatalogProduct() {}

    public CatalogProduct(String title, double price, List<ProductSpec> specifications,
                          Map<String, Object> customAttributes) {
        this.title = title;
        this.price = price;
        this.specifications = specifications;
        this.customAttributes = customAttributes;
    }

    public String getId() { return id; }
    public String getTitle() { return title; }
    public double getPrice() { return price; }
    public List<ProductSpec> getSpecifications() { return specifications; }
    public Map<String, Object> getCustomAttributes() { return customAttributes; }
}
```

```java
// File: src/main/java/com/example/nosqllab/mongo/CatalogProductRepository.java
package com.example.nosqllab.mongo;

import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.data.mongodb.repository.Query;
import java.util.List;

public interface CatalogProductRepository extends MongoRepository<CatalogProduct, String> {

    List<CatalogProduct> findByPriceLessThan(double maxPrice);

    // Custom JSON query matching nested array fields!
    @Query("{ 'specifications.specName': ?0, 'specifications.specValue': ?1 }")
    List<CatalogProduct> findBySpec(String specName, String specValue);
}
```

```java
// File: src/main/java/com/example/nosqllab/mongo/MongoCatalogController.java
package com.example.nosqllab.mongo;

import org.springframework.data.mongodb.core.MongoTemplate;
import org.springframework.data.mongodb.core.query.Criteria;
import org.springframework.data.mongodb.core.query.Query;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/api/v1/mongo-products")
public class MongoCatalogController {

    private final CatalogProductRepository repo;
    private final MongoTemplate mongoTemplate;

    public MongoCatalogController(CatalogProductRepository repo, MongoTemplate mongoTemplate) {
        this.repo = repo;
        this.mongoTemplate = mongoTemplate;
    }

    @PostMapping("/seed")
    @ResponseStatus(HttpStatus.CREATED)
    public CatalogProduct seedSample() {
        var laptop = new CatalogProduct(
                "Ultrabook Pro 14",
                1499.0,
                List.of(new ProductSpec("RAM", "32GB"), new ProductSpec("CPU", "M4")),
                Map.of("color", "Space Black", "warrantyMonths", 24)
        );
        return repo.save(laptop);
    }

    // Dynamic optional filters via MongoTemplate Criteria!
    @GetMapping("/search")
    public List<CatalogProduct> dynamicSearch(
            @RequestParam(required = false) String keyword,
            @RequestParam(required = false) Double maxPrice) {
        Query q = new Query();
        if (keyword != null && !keyword.isBlank()) {
            q.addCriteria(Criteria.where("title").regex(keyword, "i"));
        }
        if (maxPrice != null && maxPrice > 0) {
            q.addCriteria(Criteria.where("price").lte(maxPrice));
        }
        return mongoTemplate.find(q, CatalogProduct.class);
    }
}
```

**Test with `curl`:**
```bash
$ curl -X POST http://localhost:8080/api/v1/mongo-products/seed
{"id":"674abc12...","title":"Ultrabook Pro 14","price":1499.0,"specifications":[{"specName":"RAM","specValue":"32GB"},{"specName":"CPU","specValue":"M4"}],"customAttributes":{"color":"Space Black","warrantyMonths":24}}

$ curl "http://localhost:8080/api/v1/mongo-products/search?keyword=ultrabook&maxPrice=2000"
```

#### Section 5.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 5:**
> 1. On [start.spring.io](https://start.spring.io), create `nosql-cache-lab` (`Group: com.example`, `Artifact: nosql-cache-lab`, Java `21`, Spring Boot `3.5.x`) and add **Spring Web**, **Spring Data MongoDB**, and **Spring Data Redis** (plus **Docker Compose Support** if desired).
> 2. Start MongoDB (`docker run -d --name mongodb-lab -p 27017:27017 mongo:7.0`) and Redis (`docker run -d --name redis-lab -p 6379:6379 redis:7.2-alpine`).
> 3. Run `NosqlCacheLabApplication` in IntelliJ and test via `curl`!

**Exercise 5.1.1 — Derived & Nested JSON Query in `MongoRepository`**
Add a method `findBySpec("RAM", "32GB")` endpoint `GET /api/v1/mongo-products/by-spec?name=RAM&value=32GB` to `MongoCatalogController` and verify it returns your seeded Ultrabook document.

**Exercise 5.1.2 — Adding Flexible Custom Attributes With `MongoTemplate`**
Using `MongoTemplate`, write a search method matching `customAttributes.color` equal to a query parameter (`Criteria.where("customAttributes.color").is(color)`).

##### Answers — Section 5.1

<details>
<summary>Solution: Exercise 5.1.1 & 5.1.2 — Mongo Queries</summary>

```java
// 5.1.1 Endpoint in MongoCatalogController:
@GetMapping("/by-spec")
public List<CatalogProduct> bySpec(@RequestParam String name, @RequestParam String value) {
    return repo.findBySpec(name, value);
}

// 5.1.2 Color search via MongoTemplate:
@GetMapping("/by-color")
public List<CatalogProduct> byColor(@RequestParam String color) {
    Query q = new Query(Criteria.where("customAttributes.color").is(color));
    return mongoTemplate.find(q, CatalogProduct.class);
}
```
</details>

---

### 5.2 Distributed Caching with Redis (`@Cacheable` & `RedisCacheManager`)

#### Why Cache? The Hardware Latency Gap

Compare how long data takes to travel from different layers:

```text
  Main Server RAM (Redis)       ──> ~0.5 milliseconds (across local network)
  Relational DB Query (Disk/SQL)──> 10 to 50+ milliseconds
```

Reading hot objects from **Redis** is often **20x to 100x faster** than querying a relational database!

#### How the Cache-Aside Pattern Works

```text
GET /api/v1/cached-products/42
       │
       ▼
[ Spring @Cacheable Proxy ] ──1. Check Redis key "products::42"
       │
       ├── CACHE HIT!  ──> Returns JSON from Redis in < 1ms (Method body NEVER runs!)
       │
       └── CACHE MISS! ──> Runs method body (simulates/queries slow DB)
                           Saves result into Redis key "products::42" (with TTL)
                           Returns result to caller!
```

#### Why You Must Configure JSON Serialization in `RedisCacheManager`

By default, Spring Boot serializes cached Java objects using **Java Binary Serialization** (`Serializable`), which creates unreadable bytes in Redis and throws `ClassCastException` or `InvalidClassException` whenever you edit a field in your Java class! Always configure **`GenericJackson2JsonRedisSerializer`** so Redis stores clean, readable JSON!

#### Declarative Caching Annotations

| Annotation | Behavior | Typical Method |
| :--- | :--- | :--- |
| **`@Cacheable(value="products", key="#id")`** | Checks Redis first; skips method on Hit; saves result on Miss. | `getById(id)` |
| **`@CachePut(value="products", key="#p.id")`** | Always runs method AND refreshes the cache entry. | `update(p)` |
| **`@CacheEvict(value="products", key="#id")`** | Deletes key from Redis after removing/modifying item. | `delete(id)` |
| **`@Caching(evict={...})`** | Combines multiple `@CacheEvict` / `@CachePut` rules at once. | Purge item + list cache |

#### Hands-On Example: Redis Cache-Aside Measuring Real Latency Drop

##### Step 1: Start Redis & Add Dependencies

```bash
docker run -d --name redis-lab -p 6379:6379 redis:7.2-alpine
```

```xml
<!-- Add to pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

```yaml
# Add to src/main/resources/application.yml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

##### Step 2: Configure `RedisCacheManager` (JSON + TTL) & Cached Service + Controller

```java
// File: src/main/java/com/example/nosqllab/cache/RedisCacheConfig.java
package com.example.nosqllab.cache;

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext;

import java.time.Duration;

@Configuration
@EnableCaching // Activates @Cacheable / @CachePut / @CacheEvict AOP proxies!
public class RedisCacheConfig {

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(15))
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(
                        new GenericJackson2JsonRedisSerializer()));

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaults)
                .build();
    }
}
```

```java
// File: src/main/java/com/example/nosqllab/cache/CachedProductService.java
package com.example.nosqllab.cache;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.CachePut;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

// Use a non-final POJO class with GenericJackson2JsonRedisSerializer (default NON_FINAL typing)
// so Jackson embeds "@class" metadata and never falls back to LinkedHashMap on Cache HIT!
class CachedProduct {
    private Long id;
    private String name;
    private double price;

    public CachedProduct() {}
    public CachedProduct(Long id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }
}

@Service
public class CachedProductService {
    private static final Logger log = LoggerFactory.getLogger(CachedProductService.class);
    private final Map<Long, CachedProduct> simulatedDb = new ConcurrentHashMap<>(Map.of(
            1L, new CachedProduct(1L, "Studio Monitor", 399.00)
    ));

    @Cacheable(value = "products", key = "#id")
    public CachedProduct getProduct(Long id) {
        log.info("CACHE MISS -> Querying slow database for product {}", id);
        try { Thread.sleep(400); } catch (InterruptedException ignored) {} // Simulate slow DB
        CachedProduct p = simulatedDb.get(id);
        if (p == null) throw new IllegalArgumentException("Missing product " + id);
        return p;
    }

    @CachePut(value = "products", key = "#product.id")
    public CachedProduct updateProduct(CachedProduct product) {
        simulatedDb.put(product.getId(), product);
        return product;
    }

    @CacheEvict(value = "products", key = "#id")
    public void deleteProduct(Long id) {
        simulatedDb.remove(id);
    }
}
```

> [!WARNING]
> **Java `record` + `GenericJackson2JsonRedisSerializer` Gotcha:**
> Java Records are implicitly `final`. By default, `GenericJackson2JsonRedisSerializer` uses `DefaultTyping.NON_FINAL`, which skips writing `"@class"` on `final` types—causing a `ClassCastException: LinkedHashMap cannot be cast to YourRecord` on a Cache HIT! Either use a non-final class (shown above) or configure a typed `Jackson2JsonRedisSerializer<>(YourRecord.class)` / custom `ObjectMapper` with `DefaultTyping.EVERYTHING`.

```java
// File: src/main/java/com/example/nosqllab/cache/CachedProductController.java
package com.example.nosqllab.cache;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/cached-products")
public class CachedProductController {
    private final CachedProductService service;
    public CachedProductController(CachedProductService service) { this.service = service; }

    @GetMapping("/{id}")
    public CachedProduct get(@PathVariable Long id) { return service.getProduct(id); }

    @PutMapping("/{id}")
    public CachedProduct update(@PathVariable Long id, @RequestParam String name, @RequestParam double price) {
        return service.updateProduct(new CachedProduct(id, name, price));
    }

    @DeleteMapping("/{id}")
    public void delete(@PathVariable Long id) { service.deleteProduct(id); }
}
```

**Try It Live & Time Both Requests:**
```bash
# 1st Call: Cache MISS (~415ms, console logs "CACHE MISS -> Querying slow database...")
$ curl -w "\nTime: %{time_total}s\n" http://localhost:8080/api/v1/cached-products/1
{"id":1,"name":"Studio Monitor","price":399.0}
Time: 0.418s

# 2nd Call: Cache HIT (~3ms! Console logs NOTHING!)
$ curl -w "\nTime: %{time_total}s\n" http://localhost:8080/api/v1/cached-products/1
{"id":1,"name":"Studio Monitor","price":399.0}
Time: 0.004s

# Inspect the clean JSON stored inside Redis:
$ docker exec redis-lab redis-cli GET "products::1"
```

#### Section 5.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 5.2:**
> Reuse `nosql-cache-lab` with Redis running (`docker run -d --name redis-lab -p 6379:6379 redis:7.2-alpine`). Run `NosqlCacheLabApplication` and test timings via `curl -w "\nTime: %{time_total}s\n" ...`.

**Exercise 5.2.1 — Conditional Caching with SpEL (`unless` / `condition`)**
Add a method `getOrderSummary(Long orderId, double amount)` annotated with `@Cacheable(value = "highValueOrders", key = "#orderId", condition = "#amount > 1000.0")`. Test calling it via an endpoint with `amount=50` (always executes) vs `amount=2500` (caches after first call!).

**Exercise 5.2.2 — Multi-Cache Eviction Using `@Caching`**
Add a `purgeAll()` method to `CachedProductService` using `@Caching(evict = { @CacheEvict(value = "products", allEntries = true), @CacheEvict(value = "highValueOrders", allEntries = true) })` and wire it to `POST /api/v1/cached-products/purge`. Verify the next `GET` hits the slow DB again!

##### Answers — Section 5.2

<details>
<summary>Solution: Exercise 5.2.1 & 5.2.2 — SpEL Condition & @Caching Evict</summary>

```java
// 5.2.1 Conditional Caching
@Cacheable(value = "highValueOrders", key = "#orderId", condition = "#amount > 1000.0")
public String getOrderSummary(Long orderId, double amount) {
    log.info("Computing summary for order {} (${})", orderId, amount);
    return "Order#" + orderId + "($" + amount + ")";
}

// 5.2.2 Multi-namespace purge
@org.springframework.cache.annotation.Caching(evict = {
    @CacheEvict(value = "products", allEntries = true),
    @CacheEvict(value = "highValueOrders", allEntries = true)
})
public void purgeAll() {
    log.info("Cleared all product and highValueOrders caches.");
}
```
</details>

---

### 5.3 Production Caching Patterns: TTLs, Cache Stampede, Penetration & `StringRedisTemplate`

When deploying Redis in production, `@Cacheable` alone isn't enough. You must handle custom TTLs, traffic spikes, malicious missing-key attacks, and direct Redis data structures.

#### 1. Per-Cache Time-To-Live (TTL)

Product catalog metadata might stay fresh for **1 hour**, while live stock counts must expire every **30 seconds**. You configure per-cache TTLs inside `RedisCacheManager`:

```java
// Inside RedisCacheConfig:
Map<String, RedisCacheConfiguration> perCacheTtls = Map.of(
        "products", defaults.entryTtl(Duration.ofHours(1)),
        "stockQuantities", defaults.entryTtl(Duration.ofSeconds(30))
);
return RedisCacheManager.builder(connectionFactory)
        .cacheDefaults(defaults)
        .withInitialCacheConfigurations(perCacheTtls)
        .build();
```

#### 2. Cache Stampede (Thundering Herd) & `SETNX` Single-Flight Guard

When a hot homepage key expires at `12:00:00`, 1,000 concurrent users miss Redis at once and slam the database simultaneously!

**Fix:** Use Redis **`setIfAbsent`** (Redis `SETNX` — *Set if Not Exists*) as a lightweight mutex lock so **only 1 thread** refreshes the DB while the others wait briefly:

```text
1,000 Threads miss "hot:banner" simultaneously
       │
       ├── Thread #1 calls redis.setIfAbsent("lock:hot:banner", "1", 5s) -> TRUE! Queries DB & fills cache!
       └── Threads #2..1000 get FALSE -> wait 50ms -> read fresh cache from Redis!
```

#### 3. Cache Penetration (Missing Key DoS)

If an attacker sends 10,000 requests/sec for `product/-99999` (an ID that doesn't exist), `@Cacheable` with `disableCachingNullValues()` misses Redis every time and hammers the database!
**Fixes:**
1. Cache empty/not-found markers briefly (e.g., 60 seconds TTL).
2. Place a fast **Bloom Filter** in front to reject impossible IDs in RAM before hitting Redis or SQL.

#### 4. Direct Redis Data Structures with `StringRedisTemplate`

Need real-time page-view counters, session hashes, or API rate limits? Inject `StringRedisTemplate`!

#### Hands-On Example: Atomic IP Rate Limiter + Stampede Guard

```java
// File: src/main/java/com/example/nosqllab/cache/RateLimitController.java
package com.example.nosqllab.cache;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.Duration;

@RestController
@RequestMapping("/api/v1/redis-ops")
public class RateLimitController {

    private final StringRedisTemplate redis;

    public RateLimitController(StringRedisTemplate redis) {
        this.redis = redis;
    }

    // Allows max 5 requests per 30 seconds per user key!
    @GetMapping("/limited/{clientId}")
    public ResponseEntity<String> rateLimitedEndpoint(@PathVariable String clientId) {
        String key = "ratelimit:" + clientId;
        Long count = redis.opsForValue().increment(key); // Atomic INCR inside Redis!

        if (count != null && count == 1L) {
            redis.expire(key, Duration.ofSeconds(30));   // Start 30s sliding window on 1st hit
        }
        if (count != null && count > 5) {
            return ResponseEntity.status(HttpStatus.TOO_MANY_REQUESTS)
                    .body("Rate limit exceeded! Count=" + count + " (Wait up to 30s)");
        }
        return ResponseEntity.ok("Allowed! Request #" + count + " of 5 in window.");
    }
}
```

**Try Hitting It 6 Times in Terminal:**
```bash
$ for i in {1..6}; do curl -s -w " [HTTP %{http_code}]\n" http://localhost:8080/api/v1/redis-ops/limited/alice; done
Allowed! Request #1 of 5 in window. [HTTP 200]
Allowed! Request #2 of 5 in window. [HTTP 200]
Allowed! Request #3 of 5 in window. [HTTP 200]
Allowed! Request #4 of 5 in window. [HTTP 200]
Allowed! Request #5 of 5 in window. [HTTP 200]
Rate limit exceeded! Count=6 (Wait up to 30s) [HTTP 429]
```

#### Section 5.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 5.3:**
> Reuse `nosql-cache-lab` with Redis running. Add endpoints using `StringRedisTemplate`, restart, and test via `curl` or `docker exec redis-lab redis-cli`.

**Exercise 5.3.1 — Single-Flight Stampede Mutex Method**
Write a `@GetMapping("/hot/{id}")` endpoint using `StringRedisTemplate.opsForValue().setIfAbsent("lock:hot:" + id, "LOCKED", Duration.ofSeconds(5))` so that only the winning thread calls a slow `simulateDbFetch()` method (sleeping 300ms) and stores the value in Redis for 60s.

**Exercise 5.3.2 — Redis Hash User Session Store**
Using `redis.opsForHash().put("session:" + sessionId, field, value)` and `.entries(...)`, create `POST /api/v1/redis-ops/sessions/{id}?user=alice&role=ADMIN` and `GET /api/v1/redis-ops/sessions/{id}` returning the hash map!

##### Answers — Section 5.3

<details>
<summary>Solution: Exercise 5.3.1 — SETNX Stampede Guard</summary>

```java
@GetMapping("/hot/{id}")
public String getHotData(@PathVariable String id) {
    String key = "hot:" + id;
    String val = redis.opsForValue().get(key);
    if (val != null) return "CACHE HIT: " + val;

    String lockKey = "lock:" + key;
    Boolean locked = redis.opsForValue().setIfAbsent(lockKey, "1", Duration.ofSeconds(5));
    if (Boolean.TRUE.equals(locked)) {
        try {
            try { Thread.sleep(300); } catch (InterruptedException ignored) {}
            String fresh = "DB-PAYLOAD-" + id;
            redis.opsForValue().set(key, fresh, Duration.ofSeconds(60));
            return "CACHE MISS (LOCK WINNER): " + fresh;
        } finally {
            redis.delete(lockKey);
        }
    } else {
        try { Thread.sleep(80); } catch (InterruptedException ignored) {}
        return "AFTER WAIT: " + redis.opsForValue().get(key);
    }
}
```
</details>

<details>
<summary>Solution: Exercise 5.3.2 — Redis Hash Session Endpoints</summary>

```java
@PostMapping("/sessions/{id}")
public String saveSession(@PathVariable String id, @RequestParam String user, @RequestParam String role) {
    String key = "session:" + id;
    redis.opsForHash().put(key, "user", user);
    redis.opsForHash().put(key, "role", role);
    redis.expire(key, Duration.ofMinutes(30));
    return "Saved session " + id;
}

@GetMapping("/sessions/{id}")
public java.util.Map<Object, Object> getSession(@PathVariable String id) {
    return redis.opsForHash().entries("session:" + id);
}
```
</details>

---

## Chapter 6: Securing Spring Boot Applications (Spring Security 6, JWT & OAuth2)

Up to now, anyone on the internet could hit our `DELETE` and `POST` endpoints without proving who they are! In this chapter, we lock down our API step by step—starting from Spring Security's core Filter Chain, moving to `BCrypt` & database users, building our own stateless JWT + Redis logout system, and finishing with OAuth2/OIDC!

---

### 6.1 The Spring Security Mental Model, `SecurityFilterChain`, CORS, CSRF & RFC 7807 Errors

#### 1. Why Spring Security Runs *Before* `DispatcherServlet`

Spring Security is built entirely on **Servlet Filters** (`FilterChainProxy`) sitting *in front* of Spring MVC's `DispatcherServlet`. That means unauthenticated attackers are blocked at the door before Spring ever deserializes JSON or touches controllers:

```text
HTTP Request
     │
     ▼
[ FilterChainProxy (Spring Security Gatekeepers) ]
     ├── 1. CorsFilter                (Handles browser preflight OPTIONS!)
     ├── 2. CsrfFilter                (Disabled for stateless Bearer token APIs)
     ├── 3. Authentication Filters    (Reads Basic Auth / Bearer JWT / Login)
     └── 4. AuthorizationFilter       (Checks permitAll / hasRole / authenticated)
             │
             ├── Fail: Not logged in? ──> AuthenticationEntryPoint (HTTP 401)
             ├── Fail: Wrong role?    ──> AccessDeniedHandler      (HTTP 403)
             └── Pass! ─────────────────> [ DispatcherServlet ] -> @RestController
```

Three terms you must know:
- **Authentication ("Who are you?"):** Proving identity (username/password or valid JWT). Missing/invalid identity = **HTTP 401 Unauthorized**.
- **Authorization ("Are you allowed to do this?"):** Checking permissions/roles. Logged in, wrong role = **HTTP 403 Forbidden**.
- **`SecurityContextHolder`:** A `ThreadLocal` container holding the authenticated user (`Authentication`) for the duration of the current request.

#### 2. Modern `SecurityFilterChain` Bean (Lambda DSL)

In Spring Security 6 (Spring Boot 3), the old `WebSecurityConfigurerAdapter` class was **deleted**. Instead, you declare a `@Bean SecurityFilterChain` using the clean **Lambda DSL**!

#### 3. CORS & CSRF Demystified (Avoid Two Classic Pitfalls!)

##### Why Do Stateless REST APIs Disable CSRF?
**CSRF** tricks a victim's browser into sending an unintended request (like a hidden `<form>`) to a bank website because browsers **automatically attach session cookies (`JSESSIONID`)** on cross-site requests!
Stateless REST APIs don't rely on session cookies—clients explicitly send `Authorization: Bearer <token>` in a header, which browsers **never** attach automatically across origins. So `.csrf(AbstractHttpConfigurer::disable)` is safe and mandatory for stateless token APIs (otherwise every `POST`/`PUT`/`DELETE` gets rejected with `403`!).

##### Why `@CrossOrigin` on a Controller Fails Under Spring Security!
Browsers send an unauthenticated **`OPTIONS` preflight** check before making cross-origin `POST` calls from React/Vue (`http://localhost:3000` -> `http://localhost:8080`). Because Spring Security filters run *before* your controller, Spring Security rejects the credential-less `OPTIONS` request with `401` before `@CrossOrigin` is ever reached!
**Fix:** Register a `CorsConfigurationSource` `@Bean` and call `.cors(Customizer.withDefaults())` inside `SecurityFilterChain`.

#### 4. Returning RFC 7807 `ProblemDetail` JSON on `401` & `403`

Instead of redirecting REST API callers to an HTML login page or returning an empty `401` body, implement `AuthenticationEntryPoint` (`401`) and `AccessDeniedHandler` (`403`) writing `ProblemDetail` JSON!

#### Hands-On Example: Stateless `SecurityFilterChain` + CORS + RFC 7807 Security Errors

Add `spring-boot-starter-security` to `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

```java
// File: src/main/java/com/example/securitylab/config/SecurityProblemHandler.java
package com.example.securitylab.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ProblemDetail;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.net.URI;
import java.time.Instant;

@Component
public class SecurityProblemHandler implements AuthenticationEntryPoint, AccessDeniedHandler {

    private final ObjectMapper objectMapper;
    public SecurityProblemHandler(ObjectMapper objectMapper) { this.objectMapper = objectMapper; }

    @Override
    public void commence(HttpServletRequest req, HttpServletResponse res, AuthenticationException ex)
            throws IOException {
        writeProblem(req, res, HttpStatus.UNAUTHORIZED, "Unauthorized",
                "Authentication required: " + ex.getMessage(), "https://api.example.com/errors/unauthorized");
    }

    @Override
    public void handle(HttpServletRequest req, HttpServletResponse res, AccessDeniedException ex)
            throws IOException {
        writeProblem(req, res, HttpStatus.FORBIDDEN, "Forbidden",
                "You do not have permission for this operation.", "https://api.example.com/errors/forbidden");
    }

    private void writeProblem(HttpServletRequest req, HttpServletResponse res, HttpStatus status,
                              String title, String detail, String type) throws IOException {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(status, detail);
        problem.setTitle(title);
        problem.setType(URI.create(type));
        problem.setProperty("timestamp", Instant.now());
        problem.setProperty("path", req.getRequestURI());

        res.setStatus(status.value());
        res.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);
        objectMapper.writeValue(res.getOutputStream(), problem);
    }
}
```

```java
// File: src/main/java/com/example/securitylab/config/SecurityConfig.java
package com.example.securitylab.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http, SecurityProblemHandler problemHandler)
            throws Exception {
        return http
                .cors(Customizer.withDefaults())
                .csrf(AbstractHttpConfigurer::disable) // Safe for stateless token APIs
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint(problemHandler)
                        .accessDeniedHandler(problemHandler))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/v1/public/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/v1/items/**").permitAll()
                        .anyRequest().authenticated())
                .httpBasic(Customizer.withDefaults())
                .build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration cfg = new CorsConfiguration();
        cfg.setAllowedOrigins(List.of("http://localhost:3000"));
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"));
        cfg.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        cfg.setAllowCredentials(true);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", cfg);
        return source;
    }
}
```

```java
// File: src/main/java/com/example/securitylab/api/DemoSecurityController.java
package com.example.securitylab.api;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1")
public class DemoSecurityController {

    @GetMapping("/public/ping")
    public String publicPing() { return "Public OK"; }

    @GetMapping("/private/secret")
    public String privateSecret() { return "Top Secret Data!"; }
}
```

**Test Public vs. Protected Endpoint:**
```bash
$ curl -i http://localhost:8080/api/v1/public/ping
HTTP/1.1 200
Public OK

$ curl -i http://localhost:8080/api/v1/private/secret
HTTP/1.1 401
Content-Type: application/problem+json
{"type":"https://api.example.com/errors/unauthorized","title":"Unauthorized","status":401,"detail":"Authentication required: Full authentication is required...","path":"/api/v1/private/secret",...}
```

#### Section 6.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 6:**
> 1. On [start.spring.io](https://start.spring.io), create `security-lab` (`Group: com.example`, `Artifact: security-lab`, Java `21`, Spring Boot `3.5.x`) and add **Spring Web**, **Spring Security**, **Spring Data JPA**, **H2 Database** (or **PostgreSQL**), and **Spring Data Redis** (for Section 6.3 JWT logout).
> 2. Open `pom.xml` in IntelliJ, run `SecurityLabApplication`, and verify `curl` commands!

**Exercise 6.1.1 — Testing CORS Preflight `OPTIONS` Request**
With `SecurityConfig` running, simulate a React browser preflight request from `http://localhost:3000` using `curl`:
`curl -i -X OPTIONS http://localhost:8080/api/v1/private/secret -H "Origin: http://localhost:3000" -H "Access-Control-Request-Method: POST"`
Verify it returns `200 OK` with `Access-Control-Allow-Origin: http://localhost:3000` instead of `401`!

**Exercise 6.1.2 — Opening Specific HTTP Methods Only**
Update `SecurityConfig` so `GET /api/v1/announcements/**` is `permitAll()`, while `POST /api/v1/announcements/**` requires authentication. Verify `GET` returns `200` and `POST` returns `401 ProblemDetail`!

##### Answers — Section 6.1

<details>
<summary>Solution: Exercise 6.1.1 — Expected CORS Output</summary>

Running that `curl -i -X OPTIONS ...` returns:
```text
HTTP/1.1 200
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET,POST,PUT,DELETE,PATCH,OPTIONS
Access-Control-Allow-Credentials: true
```
Because `CorsFilter` sits at the front of `SecurityFilterChain`, preflight passes cleanly!
</details>

<details>
<summary>Solution: Exercise 6.1.2 — Method-Level Matcher</summary>

```java
// Inside .authorizeHttpRequests(auth -> ...):
.requestMatchers(HttpMethod.GET, "/api/v1/announcements/**").permitAll()
.requestMatchers(HttpMethod.POST, "/api/v1/announcements/**").authenticated()
```
</details>

---

### 6.2 Password Encoding (`BCrypt`), `UserDetailsService` & RBAC (`@PreAuthorize`)

#### 1. Never Store Plaintext Passwords -> `BCryptPasswordEncoder`

If your database leaks and passwords are plaintext, attackers compromise every user instantly. **`BCryptPasswordEncoder`** generates a unique random salt per password and runs $2^{10}$ (1,024) hashing rounds—even two users with `"secret123"` get completely different hashes (`$2a$10$...`), defeating rainbow tables and slowing brute force!

#### 2. How Spring Security Loads & Verifies Users

```text
Login / Basic Auth (username, rawPassword)
       │
       ▼
[ DaoAuthenticationProvider ]
       ├── 1. Calls UserDetailsService.loadUserByUsername(username) -> returns stored UserDetails
       └── 2. Calls PasswordEncoder.matches(rawPassword, storedHash) -> true/false!
```

You can start with `InMemoryUserDetailsManager` while prototyping, then upgrade cleanly to a **Database-Backed `UserDetailsService`** using Chapter 4's Spring Data JPA!

#### 3. RBAC: `hasRole` vs. `hasAuthority` + `@PreAuthorize`

- **`hasRole("ADMIN")`**: Automatically prepends `ROLE_` behind the scenes (checks for `"ROLE_ADMIN"`).
- **`hasAuthority("ADMIN")`**: Checks the **exact literal string** `"ADMIN"` (no prefix added!).
- **Method Security (`@EnableMethodSecurity`):** Put `@PreAuthorize("hasRole('ADMIN') or #username == authentication.name")` directly on `@Service` or `@RestController` methods for fine-grained checks!

#### Hands-On Example: DB-Backed `UserDetailsService` + `BCrypt` + `@PreAuthorize` + `MockMvc` Test

*(In `security-lab`, add `spring.datasource.url: jdbc:h2:mem:secddb;MODE=PostgreSQL` if not running Postgres, and enable `@EnableMethodSecurity` on `SecurityConfig`!)*

```java
// File: src/main/java/com/example/securitylab/user/AppUserEntity.java
package com.example.securitylab.user;

import jakarta.persistence.*;

@Entity
@Table(name = "app_users")
public class AppUserEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    @Column(nullable = false)
    private String passwordHash;

    @Column(nullable = false)
    private String role; // e.g., "ROLE_USER" or "ROLE_ADMIN"

    protected AppUserEntity() {}
    public AppUserEntity(String username, String passwordHash, String role) {
        this.username = username;
        this.passwordHash = passwordHash;
        this.role = role;
    }

    public String getUsername() { return username; }
    public String getPasswordHash() { return passwordHash; }
    public String getRole() { return role; }
}
```

```java
// File: src/main/java/com/example/securitylab/user/AppUserRepository.java
package com.example.securitylab.user;

import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface AppUserRepository extends JpaRepository<AppUserEntity, Long> {
    Optional<AppUserEntity> findByUsername(String username);
}
```

```java
// File: src/main/java/com/example/securitylab/config/UserAuthConfig.java
package com.example.securitylab.config;

import com.example.securitylab.user.AppUserEntity;
import com.example.securitylab.user.AppUserRepository;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

import java.util.List;

@Configuration
public class UserAuthConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // Loads users directly from SQL database!
    @Bean
    public UserDetailsService userDetailsService(AppUserRepository userRepo) {
        return username -> userRepo.findByUsername(username)
                .map(u -> new User(
                        u.getUsername(),
                        u.getPasswordHash(),
                        List.of(new SimpleGrantedAuthority(u.getRole()))
                ))
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
    }

    @Bean
    CommandLineRunner seedUsers(AppUserRepository userRepo, PasswordEncoder encoder) {
        return args -> {
            if (userRepo.count() == 0) {
                userRepo.save(new AppUserEntity("alice", encoder.encode("alice123"), "ROLE_USER"));
                userRepo.save(new AppUserEntity("admin", encoder.encode("admin123"), "ROLE_ADMIN"));
            }
        };
    }
}
```

Add `@EnableMethodSecurity` to `SecurityConfig` and test `@PreAuthorize` in a controller:

```java
// File: src/main/java/com/example/securitylab/api/OrderAccessController.java
package com.example.securitylab.api;

import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/orders")
public class OrderAccessController {

    // Regular user can read ONLY their own orders; ADMIN can read anyone's!
    @PreAuthorize("hasRole('ADMIN') or #username == authentication.name")
    @GetMapping("/user/{username}")
    public String getUserOrders(@PathVariable String username) {
        return "Sensitive orders for: " + username;
    }

    @PreAuthorize("hasRole('ADMIN')")
    @DeleteMapping("/purge")
    public String adminPurge() {
        return "Purged cancelled orders!";
    }
}
```

**Test Live With `curl -u`:**
```bash
# Alice reads her own orders -> 200 OK
$ curl -u alice:alice123 http://localhost:8080/api/v1/orders/user/alice
Sensitive orders for: alice

# Alice tries to purge (requires ADMIN) -> 403 Forbidden ProblemDetail JSON!
$ curl -i -u alice:alice123 -X DELETE http://localhost:8080/api/v1/orders/purge
HTTP/1.1 403
Content-Type: application/problem+json
{"type":"https://api.example.com/errors/forbidden","title":"Forbidden","status":403,...}

# Admin purges -> 200 OK
$ curl -u admin:admin123 -X DELETE http://localhost:8080/api/v1/orders/purge
Purged cancelled orders!
```

##### Automated Security Testing (`@WithMockUser` + `MockMvc`)

Add `spring-security-test` (`<scope>test</scope>`) to `pom.xml`, then test role rules in milliseconds without starting HTTP sockets:

```java
// File: src/test/java/com/example/securitylab/api/OrderAccessControllerTest.java
package com.example.securitylab.api;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest
@AutoConfigureMockMvc
class OrderAccessControllerTest {

    @Autowired private MockMvc mockMvc;

    @Test
    void unauthenticatedDeleteReturns401() throws Exception {
        mockMvc.perform(delete("/api/v1/orders/purge")).andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(username = "alice", roles = "USER")
    void regularUserGets403OnAdminPurge() throws Exception {
        mockMvc.perform(delete("/api/v1/orders/purge")).andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(username = "admin", roles = "ADMIN")
    void adminGets200OnAdminPurge() throws Exception {
        mockMvc.perform(delete("/api/v1/orders/purge")).andExpect(status().isOk());
    }
}
```

#### Section 6.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 6.2:**
> Reuse `security-lab` (with `spring-boot-starter-data-jpa`, `h2` or `postgresql`, `spring-boot-starter-security`, and `spring-security-test` for tests). Remember `@EnableMethodSecurity` on `SecurityConfig`!

**Exercise 6.2.1 — Dual-Role `@PreAuthorize`**
Write a `@PostMapping("/api/v1/orders/archive/{id}")` endpoint annotated so **either** `ROLE_SUPERVISOR` **or** `ROLE_ADMIN` can call it (`hasAnyRole('SUPERVISOR', 'ADMIN')`). Seed a `"supervisor"` user and test via `curl -u supervisor:...`!

**Exercise 6.2.2 — `MockMvc` Ownership Check Test**
Write a `@WithMockUser(username = "bob", roles = "USER")` JUnit test verifying `GET /api/v1/orders/user/alice` returns `403 Forbidden`, while `GET /api/v1/orders/user/bob` returns `200 OK`.

##### Answers — Section 6.2

<details>
<summary>Solution: Exercise 6.2.1 & 6.2.2 — Dual-Role & Ownership Tests</summary>

```java
@PreAuthorize("hasAnyRole('SUPERVISOR', 'ADMIN')")
@PostMapping("/archive/{id}")
public String archive(@PathVariable Long id) {
    return "Archived order #" + id;
}

// In OrderAccessControllerTest:
@Test
@WithMockUser(username = "bob", roles = "USER")
void bobCannotReadAlicesOrders() throws Exception {
    mockMvc.perform(org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get("/api/v1/orders/user/alice"))
            .andExpect(status().isForbidden());
}
```
</details>

---

### 6.3 Stateless Authentication with Custom JWTs, Refresh Tokens & Redis Logout

Sending username + password on every HTTP Basic request isn't practical for mobile or React frontends. Instead, clients log in **once** and receive a signed **JWT (JSON Web Token)**.

#### 1. Anatomy of a JWT (Signed, NOT Encrypted!)

A JWT is 3 Base64Url strings separated by dots (`.`):

```text
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiJhbGljZSIsImV4cCI6MTc2MTkwMDAwMH0 . dBjftJeZ4CVP...
└──── HEADER ───────┘   └─────────────── PAYLOAD ───────────────────┘   └── SIGNATURE ─┘
Algorithm (HS256)       Claims: sub="alice", roles, exp timestamp       HMAC-SHA256(H+P, SecretKey)
```

> [!IMPORTANT]
> **Critical JWT Rule:** Standard JWTs are **signed, NOT encrypted**! Anyone can Base64-decode the payload and read `sub` or `roles`. **Never put passwords, secrets, or SSNs inside JWT claims!** The signature guarantees nobody can *forge* or *modify* the token without knowing your secret key.

#### 2. Access Token (Short: 15m) + Refresh Token (Long: 7d) + Redis Logout Blacklist

```text
  1. POST /api/v1/auth/login (alice/alice123) ──> Returns { accessToken (15m), refreshToken (7d) }
  2. GET  /api/v1/orders/user/alice (Header: Authorization: Bearer <accessToken>)
          └──> JwtAuthenticationFilter checks Redis blacklist + verifies HMAC signature
          └──> Populates SecurityContextHolder -> Controller returns 200 OK!
  3. POST /api/v1/auth/logout (Header: Authorization: Bearer <accessToken>)
          └──> Writes token into Redis (`blacklist:<token>`) with TTL = remaining expiration!
  4. Re-using logged-out token ──> Filter sees key in Redis -> Rejected with 401!
```

*Frontend storage rule:* Store the **Refresh Token** in an **`HttpOnly, Secure, SameSite=Strict` cookie** (immune to JavaScript XSS theft), and keep the short-lived Access Token in client memory—not `localStorage`!

#### Hands-On Example: Complete JWT Login + Filter + Refresh + Redis Blacklist

Add JJWT (`0.12.6`) + Redis (`spring-boot-starter-data-redis`) to `pom.xml`:

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

Configure secret & expiration in `application.yml`:

```yaml
application:
  security:
    jwt:
      secret-key: 404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
      access-token-expiration-ms: 900000     # 15 mins
      refresh-token-expiration-ms: 604800000 # 7 days
```

```java
// File: src/main/java/com/example/securitylab/jwt/JwtService.java
package com.example.securitylab.jwt;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.util.Date;
import java.util.Map;

@Service
public class JwtService {

    @Value("${application.security.jwt.secret-key}")
    private String secretKey;

    @Value("${application.security.jwt.access-token-expiration-ms}")
    private long accessExpMs;

    @Value("${application.security.jwt.refresh-token-expiration-ms}")
    private long refreshExpMs;

    public String generateAccessToken(UserDetails user) {
        return buildToken(Map.of("roles", user.getAuthorities().stream().map(Object::toString).toList()),
                user.getUsername(), accessExpMs);
    }

    public String generateRefreshToken(UserDetails user) {
        return buildToken(Map.of("type", "refresh"), user.getUsername(), refreshExpMs);
    }

    private String buildToken(Map<String, Object> claims, String subject, long expMs) {
        long now = System.currentTimeMillis();
        return Jwts.builder()
                .claims(claims)
                .subject(subject)
                .issuedAt(new Date(now))
                .expiration(new Date(now + expMs))
                .signWith(signingKey(), Jwts.SIG.HS256)
                .compact();
    }

    public String extractUsername(String token) {
        return parseClaims(token).getSubject();
    }

    public long remainingMillis(String token) {
        return Math.max(0, parseClaims(token).getExpiration().getTime() - System.currentTimeMillis());
    }

    public boolean isTokenValid(String token, UserDetails user) {
        Claims claims = parseClaims(token);
        return claims.getSubject().equals(user.getUsername()) && claims.getExpiration().after(new Date());
    }

    private Claims parseClaims(String token) {
        return Jwts.parser().verifyWith(signingKey()).build().parseSignedClaims(token).getPayload();
    }

    private SecretKey signingKey() {
        return Keys.hmacShaKeyFor(Decoders.BASE64.decode(secretKey));
    }
}
```

```java
// File: src/main/java/com/example/securitylab/jwt/JwtAuthenticationFilter.java
package com.example.securitylab.jwt;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;
    private final StringRedisTemplate redisTemplate;

    public JwtAuthenticationFilter(
            JwtService jwtService,
            UserDetailsService userDetailsService,
            StringRedisTemplate redisTemplate) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
        this.redisTemplate = redisTemplate;
    }

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain chain) throws ServletException, IOException {

        String header = request.getHeader("Authorization");
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }

        String token = header.substring(7);
        // Check Redis blacklist (revoked on /logout!)
        if (Boolean.TRUE.equals(redisTemplate.hasKey("jwt:blacklist:" + token))) {
            chain.doFilter(request, response);
            return;
        }

        try {
            String username = jwtService.extractUsername(token);
            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                UserDetails user = userDetailsService.loadUserByUsername(username);
                if (jwtService.isTokenValid(token, user)) {
                    var auth = new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
                    auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                    SecurityContextHolder.getContext().setAuthentication(auth);
                }
            }
        } catch (Exception ignored) {
            // Invalid/expired JWT -> leave SecurityContext empty -> EntryPoint returns 401
        }
        chain.doFilter(request, response);
    }
}
```

Expose `AuthenticationManager` & wire `JwtAuthenticationFilter` in `SecurityConfig`:

```java
// Add inside SecurityConfig:
@Bean
public AuthenticationManager authenticationManager(AuthenticationConfiguration cfg) throws Exception {
    return cfg.getAuthenticationManager();
}
// And inside securityFilterChain(...):
//   .authorizeHttpRequests(... .requestMatchers("/api/v1/auth/**").permitAll() ...)
//   .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
```

Create `/api/v1/auth/login`, `/refresh`, and `/logout`:

```java
// File: src/main/java/com/example/securitylab/jwt/AuthController.java
package com.example.securitylab.jwt;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.web.bind.annotation.*;

import java.time.Duration;

record LoginRequest(String username, String password) {}
record RefreshRequest(String refreshToken) {}
record TokenPairResponse(String accessToken, String refreshToken) {}

@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    private final AuthenticationManager authManager;
    private final UserDetailsService userDetailsService;
    private final JwtService jwtService;
    private final StringRedisTemplate redis;

    public AuthController(AuthenticationManager authManager, UserDetailsService uds,
                          JwtService jwtService, StringRedisTemplate redis) {
        this.authManager = authManager;
        this.userDetailsService = uds;
        this.jwtService = jwtService;
        this.redis = redis;
    }

    @PostMapping("/login")
    public TokenPairResponse login(@RequestBody LoginRequest req) {
        authManager.authenticate(new UsernamePasswordAuthenticationToken(req.username(), req.password()));
        UserDetails user = userDetailsService.loadUserByUsername(req.username());
        return new TokenPairResponse(jwtService.generateAccessToken(user), jwtService.generateRefreshToken(user));
    }

    @PostMapping("/refresh")
    public TokenPairResponse refresh(@RequestBody RefreshRequest req) {
        String username = jwtService.extractUsername(req.refreshToken());
        UserDetails user = userDetailsService.loadUserByUsername(username);
        if (!jwtService.isTokenValid(req.refreshToken(), user)) {
            throw new IllegalArgumentException("Invalid refresh token");
        }
        return new TokenPairResponse(jwtService.generateAccessToken(user), req.refreshToken());
    }

    @PostMapping("/logout")
    public String logout(@RequestHeader("Authorization") String authHeader) {
        String token = authHeader.substring(7);
        long ttlMs = jwtService.remainingMillis(token);
        if (ttlMs > 0) {
            redis.opsForValue().set("jwt:blacklist:" + token, "revoked", Duration.ofMillis(ttlMs));
        }
        return "Logged out; access token blacklisted in Redis.";
    }
}
```

**Test End-to-End With `curl` (with Redis running!):**
```bash
# 1. Login and grab Access Token
$ curl -s -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"alice123"}'
{"accessToken":"eyJhbGci...","refreshToken":"eyJhbGci..."}

# 2. Call protected endpoint using Bearer token
$ TOKEN="eyJhbGci..."
$ curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/orders/user/alice
Sensitive orders for: alice

# 3. Logout (blacklists token in Redis), then retry -> 401!
$ curl -X POST -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/auth/logout
Logged out; access token blacklisted in Redis.

$ curl -i -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/orders/user/alice
HTTP/1.1 401
```

#### Section 6.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 6.3:**
> Reuse `security-lab`, ensure JJWT `0.12.6` + `spring-boot-starter-data-redis` are in `pom.xml`, start Redis via Docker (`docker run -d --name redis-lab -p 6379:6379 redis:7.2-alpine`), and click Play!

**Exercise 6.3.1 — Refresh Token Flow Verification**
Log in via `POST /api/v1/auth/login` as `"admin"`, pass the returned `refreshToken` to `POST /api/v1/auth/refresh`, and verify you receive a brand-new `accessToken` that unlocks `DELETE /api/v1/orders/purge`.

**Exercise 6.3.2 — Decoding Your JWT Payload Locally**
Copy your `accessToken`, split it at the `.` characters in any terminal (`echo "<MIDDLE_PART>" | base64 -d`), and inspect the JSON claims (`sub`, `roles`, `iat`, `exp`) to prove to yourself that JWT payloads are Base64-encoded, NOT encrypted!

##### Answers — Section 6.3

<details>
<summary>Solution: Exercise 6.3.1 & 6.3.2 — Verification</summary>

1. `POST /api/v1/auth/refresh` returns a fresh `accessToken` signed with `"sub": "admin"` and `"roles": ["ROLE_ADMIN"]`, which passes `JwtAuthenticationFilter` and `@PreAuthorize("hasRole('ADMIN')")` on `DELETE /api/v1/orders/purge` (`200 OK`).
2. Decoding the middle JWT segment reveals readable JSON: `{"roles":["ROLE_ADMIN"],"sub":"admin","iat":...,"exp":...}`—confirming why secrets never belong in JWT payloads!
</details>

---

### 6.4 OAuth2 & OpenID Connect (OIDC): Resource Server & Client SSO

In enterprise systems, microservices rarely manage passwords and issue custom JWTs themselves. Instead, they delegate login to a dedicated **Authorization Server** (Keycloak, Auth0, Okta, Google, GitHub):

- **Resource Owner:** The human user.
- **Client:** The frontend/app requesting access.
- **Authorization Server:** Verifies credentials and signs RS256 asymmetric JWTs with its private key.
- **Resource Server (Your Spring Boot API):** Downloads public keys once from the Authorization Server's **JWKS** URL and verifies incoming Bearer JWTs locally in `< 1 ms`!

```text
  User ──logs in──> [ Auth Server (Keycloak / Auth0) ] ──issues RS256 JWT──> Client
                                  │                                             │
                        Downloads Public Keys (JWKS)                            │
                                  ▼                                             ▼
                    [ Your Spring Boot Resource Server ] <─── Authorization: Bearer JWT
                      Verifies signature locally -> Maps roles -> Controller!
```

#### Part A: Spring Boot as an OAuth2 Resource Server

Add `spring-boot-starter-oauth2-resource-server` to `pom.xml` and configure `application.yml`:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          # In real prod, point to Keycloak / Auth0 / Cognito JWKS URL:
          jwk-set-uri: https://auth.example.com/realms/shop/protocol/openid-connect/certs
```

And map custom `"roles": ["ADMIN"]` claims into Spring `ROLE_*` authorities:

```java
// File: src/main/java/com/example/securitylab/oauth2/OAuth2ResourceServerConfig.java
package com.example.securitylab.oauth2;

import org.springframework.context.annotation.Bean;
import org.springframework.core.convert.converter.Converter;
import org.springframework.security.authentication.AbstractAuthenticationToken;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationToken;
import org.springframework.security.web.SecurityFilterChain;

import java.util.Collection;
import java.util.List;

// Example standalone configuration for an OAuth2 Resource Server microservice
public class OAuth2ResourceServerConfig {

    @Bean
    public SecurityFilterChain resourceServerChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2
                        .jwt(jwt -> jwt.jwtAuthenticationConverter(customJwtConverter())))
                .build();
    }

    @Bean
    public Converter<Jwt, AbstractAuthenticationToken> customJwtConverter() {
        return jwt -> {
            List<String> roles = jwt.getClaimAsStringList("roles");
            Collection<GrantedAuthority> authorities = roles == null ? List.of() :
                    roles.stream().map(r -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + r)).toList();
            return new JwtAuthenticationToken(jwt, authorities, jwt.getClaimAsString("preferred_username"));
        };
    }
}
```

#### Part B: OAuth2 Client Single Sign-On ("Log in with GitHub / Google")

For browser web apps needing "Sign in with GitHub", add `spring-boot-starter-oauth2-client` and configure:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: YOUR_GITHUB_CLIENT_ID
            client-secret: YOUR_GITHUB_CLIENT_SECRET
            scope: read:user,user:email
```

Spring Boot automatically handles `/oauth2/authorization/github` redirects and callback token exchange!

#### Hands-On Testing Resource Server Locally Without External Keycloak!

Using `spring-security-test`'s **`SecurityMockMvcRequestPostProcessors.jwt()`**, you can unit-test your `JwtAuthenticationConverter` and Resource Server security rules right inside IntelliJ with zero external servers!

```java
// File: src/test/java/com/example/securitylab/oauth2/ResourceServerJwtTest.java
package com.example.securitylab.oauth2;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest
@AutoConfigureMockMvc
class ResourceServerJwtTest {

    @Autowired private MockMvc mockMvc;

    @Test
    void mockJwtWithAdminAuthorityPasses() throws Exception {
        mockMvc.perform(delete("/api/v1/orders/purge")
                        .with(jwt().authorities(new SimpleGrantedAuthority("ROLE_ADMIN"))))
                .andExpect(status().isOk());
    }
}
```

#### Section 6.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 6.4:**
> Reuse `security-lab`. Add `spring-boot-starter-oauth2-resource-server` to `pom.xml` if testing `JwtAuthenticationToken` / `.with(jwt())` in `src/test/java/...`, and click the green Play button on your test class!

**Exercise 6.4.1 — Testing Insufficient Scope/Role With `jwt()`**
Write a `MockMvc` test sending `DELETE /api/v1/orders/purge` using `.with(jwt().authorities(new SimpleGrantedAuthority("ROLE_USER")))` and assert `status().isForbidden()` (`403`).

**Exercise 6.4.2 — Mapping Custom `"permissions"` Claim**
Explain how you would modify `customJwtConverter()` if an Identity Provider stores permissions in a claim named `"permissions"` (e.g., `["READ_REPORTS", "EXPORT_CSV"]`) used with `@PreAuthorize("hasAuthority('EXPORT_CSV')")` (no `ROLE_` prefix!).

##### Answers — Section 6.4

<details>
<summary>Solution: Exercise 6.4.1 & 6.4.2 — Mock JWT 403 & Custom Authority Converter</summary>

```java
// 6.4.1 Test
@Test
void mockJwtWithUserRoleGets403() throws Exception {
    mockMvc.perform(delete("/api/v1/orders/purge")
                    .with(jwt().authorities(new SimpleGrantedAuthority("ROLE_USER"))))
            .andExpect(status().isForbidden());
}

// 6.4.2 Converter mapping "permissions" literally (no ROLE_ prefix)
List<String> perms = jwt.getClaimAsStringList("permissions");
Collection<GrantedAuthority> auths = perms == null ? List.of() :
        perms.stream().map(p -> (GrantedAuthority) new SimpleGrantedAuthority(p)).toList();
```
</details>

---

# Part 3: Production Operations, Optimization & Distributed Systems

Building features that work on your laptop is only half the job. Running them in production means keeping track of logs, health probes, and latency spikes, scaling to thousands of concurrent requests without running out of threads or database connections, and connecting services safely across networks.

---

## Chapter 7: Observability, Monitoring & Enterprise Logging

Observability means understanding what is happening *inside* your running application from the outside, using four telemetry pillars: **Logs**, **Health Probes**, **Metrics**, and **Distributed Traces**.

```text
+-----------------------------------------------------------------------------+
|                        THE FOUR PILLARS OF OBSERVABILITY                    |
+-----------------------------------------------------------------------------+
|  1. Logs    (SLF4J / Logback / MDC)   -> What happened & for which request? |
|  2. Health  (Actuator / K8s Probes)   -> Is the app alive & ready for load? |
|  3. Metrics (Micrometer / Prometheus) -> How fast & how often (p95, RPS)?   |
|  4. Traces  (Micrometer Tracing/Zipkin)-> Where did those 140ms go?         |
+-----------------------------------------------------------------------------+
```

---

### 7.1 Enterprise Logging: SLF4J, Logback XML, MDC Correlation IDs & Log4j2

In Section 2.5 you learned basic SLF4J logging (`log.info("...", arg)`). In production, thousands of concurrent users interleave log lines in the same file, log files fill up disks, and debugging requires tracing one user's request cleanly from entry to exit.

#### 1. Facade vs. Engine

- **SLF4J (`org.slf4j.Logger`):** The standardized Java interface your business code imports.
- **Logback:** Spring Boot's default logging engine (`logback-spring.xml`).
- **Apache Log4j2:** An optional ultra-high-throughput asynchronous engine using the LMAX Disruptor ring buffer.

#### 2. MDC (Mapped Diagnostic Context): Stamping Every Log Line With a Correlation ID

When 50 users hit your server simultaneously, how do you filter logs for **just Alice's request**?
**MDC** stores key-value pairs (`correlationId=req-abc-123`) in a per-thread `ThreadLocal` map so Logback automatically prints it on *every* log line from Controller to Service to Repository!

```text
Client Request (Header: X-Correlation-ID: req-99)
       │
       ▼
[ LoggingMdcFilter (OncePerRequestFilter) ]
       ├── 1. Reads or generates ID ("req-99") -> MDC.put("correlationId", "req-99")
       ├── 2. Adds "X-Correlation-ID: req-99" to response header
       ├── 3. Runs Controller -> Service (ALL logs automatically print [req-99]!)
       └── 4. finally { MDC.clear(); }  <-- CRITICAL! Tomcat reuses threads!
```

> [!CAUTION]
> **Always Call `MDC.clear()` in a `finally` Block!**
> Tomcat reuses worker threads across different users! If you forget `MDC.clear()`, the *next* user's request on that thread will accidentally inherit the previous user's `correlationId`!

#### 3. Production `logback-spring.xml` (Color Console + Rolling `.gz` Archive + Profiles)

Drop `logback-spring.xml` into `src/main/resources/` to enable daily/size-capped log rotation and profile-aware log rules:

```xml
<!-- File: src/main/resources/logback-spring.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="30 seconds">

    <property name="LOG_DIR" value="./logs" />
    <property name="APP_NAME" value="observability-lab" />

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %highlight(%-5level) [%blue(%thread)] %cyan([%X{correlationId}]) %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="ROLLING_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_DIR}/${APP_NAME}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_DIR}/archived/${APP_NAME}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>50MB</maxFileSize>
            <maxHistory>30</maxHistory>
            <totalSizeCap>5GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] [%X{correlationId}] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <springProfile name="default,dev">
        <root level="INFO">
            <appender-ref ref="CONSOLE" />
        </root>
    </springProfile>

    <springProfile name="prod">
        <root level="INFO">
            <appender-ref ref="CONSOLE" />
            <appender-ref ref="ROLLING_FILE" />
        </root>
        <logger name="org.hibernate.SQL" level="WARN" />
    </springProfile>
</configuration>
```

*(Need millions of async log lines/sec? Exclude `spring-boot-starter-logging` from `spring-boot-starter` in `pom.xml`, add `spring-boot-starter-log4j2` + `com.lmax:disruptor:3.4.4`, and set `-Dlog4j2.contextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector`.)*

#### Hands-On Example: MDC Correlation ID Filter + Test Endpoint

```java
// File: src/main/java/com/example/obs/logging/LoggingMdcFilter.java
package com.example.obs.logging;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.UUID;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class LoggingMdcFilter extends OncePerRequestFilter {

    private static final String HEADER = "X-Correlation-ID";
    private static final String MDC_KEY = "correlationId";

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain chain) throws ServletException, IOException {
        String id = request.getHeader(HEADER);
        if (id == null || id.isBlank()) {
            id = UUID.randomUUID().toString().substring(0, 8);
        }

        MDC.put(MDC_KEY, id);
        response.setHeader(HEADER, id);

        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear(); // Prevent thread-pool memory/identity leaks!
        }
    }
}
```

```java
// File: src/main/java/com/example/obs/logging/OrderLogController.java
package com.example.obs.logging;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderLogController {
    private static final Logger log = LoggerFactory.getLogger(OrderLogController.class);

    @GetMapping("/api/v1/log-demo")
    public String logDemo() {
        log.info("Validating order payload...");
        log.info("Order processed cleanly.");
        return "Check IntelliJ Run console for correlationId!";
    }
}
```

**Test with `curl -i`:**
```bash
$ curl -i -H "X-Correlation-ID: trace-demo-77" http://localhost:8080/api/v1/log-demo
HTTP/1.1 200
X-Correlation-ID: trace-demo-77

Check IntelliJ Run console for correlationId!
```

**Expected IntelliJ Console Output:**
```text
2026-11-30 18:30:12.411 INFO  [http-nio-8080-exec-1] [trace-demo-77] c.e.o.l.OrderLogController - Validating order payload...
2026-11-30 18:30:12.412 INFO  [http-nio-8080-exec-1] [trace-demo-77] c.e.o.l.OrderLogController - Order processed cleanly.
```

#### Section 7.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 7:**
> 1. On [start.spring.io](https://start.spring.io), create `observability-lab` (`Group: com.example`, `Artifact: observability-lab`, Java `21`, Spring Boot `3.5.x`) and add **Spring Web**, **Spring Boot Actuator**, and **Spring Boot AOP** (needed for `@Observed` in Section 7.3).
> 2. Open `pom.xml` in IntelliJ, run `ObservabilityLabApplication`, and verify logs and `/actuator` endpoints in Terminal!

**Exercise 7.1.1 — Multi-Key MDC (`clientIp` + `correlationId`)**
Extend `LoggingMdcFilter` to also put `"clientIp"` (`request.getRemoteAddr()`) into MDC, update `%X{correlationId}` in `logback-spring.xml` to `[%X{correlationId} ip=%X{clientIp}]`, and verify both appear on every log line!

**Exercise 7.1.2 — Auto-Generated Correlation ID Check**
Call `curl -i http://localhost:8080/api/v1/log-demo` *without* sending an `X-Correlation-ID` header. Confirm the response still includes a newly generated `X-Correlation-ID` header matching the IntelliJ log output!

##### Answers — Section 7.1

<details>
<summary>Solution: Exercise 7.1.1 — Multi-Key MDC</summary>

```java
// Inside LoggingMdcFilter.doFilterInternal:
MDC.put("correlationId", id);
MDC.put("clientIp", request.getRemoteAddr());
```
And in `logback-spring.xml`:
```xml
<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %highlight(%-5level) [%blue(%thread)] %cyan([%X{correlationId} ip=%X{clientIp}]) %logger{36} - %msg%n</pattern>
```
</details>

<details>
<summary>Solution: Exercise 7.1.2 — Auto-Generated Correlation ID</summary>

When no header is provided, `UUID.randomUUID().toString().substring(0, 8)` generates an 8-char ID like `a4f912c0`, adds `X-Correlation-ID: a4f912c0` to the HTTP response headers, and stamps `[a4f912c0]` in the console logs—making client support tickets instantly searchable in log files!
</details>

---

### 7.2 Spring Boot Actuator, Kubernetes Probes, Graceful Shutdown & Custom Endpoints

How do load balancers, Kubernetes, and DevOps dashboards know if your app is healthy, shutting down cleanly, or has a dead external dependency? **Spring Boot Actuator** provides production-grade HTTP management endpoints out of the box!

#### 1. Kubernetes Liveness vs. Readiness Probes & Graceful Shutdown

```text
+------------------------------------------------------------------------------+
|                  KUBERNETES HEALTH PROBE MENTAL MODEL                        |
+------------------------------------------------------------------------------+
|  1. LIVENESS  (/actuator/health/liveness)                                    |
|     "Is the JVM stuck in a deadlock or broken beyond repair?"                |
|     If DOWN -> Kubernetes KILLS & RESTARTS the container!                    |
|                                                                              |
|  2. READINESS (/actuator/health/readiness)                                   |
|     "Is the app ready to receive user traffic right now?"                    |
|     If DOWN -> Kubernetes removes pod from Load Balancer (does NOT kill it!) |
+------------------------------------------------------------------------------+
```

Pair probes with **Graceful Shutdown** (`server.shutdown: graceful`) so when a deploy stops a container, Tomcat stops accepting *new* connections while letting in-flight HTTP requests finish cleanly for up to 30 seconds!

#### 2. Custom `HealthIndicator` & Custom `@Endpoint`

- **`HealthIndicator`**: Adds your own external dependency check (e.g., Stripe reachability or disk threshold) directly into `/actuator/health`.
- **`@Endpoint(id = "features")`**: Exposes custom runtime operational endpoints (`@ReadOperation` = `GET`, `@WriteOperation` = `POST`, `@DeleteOperation` = `DELETE`).

#### Hands-On Example: Actuator + Probes + Custom HealthIndicator + Custom Feature Flag Endpoint

Ensure `spring-boot-starter-actuator` is in `pom.xml`, and configure `application.yml`:

```yaml
# File: src/main/resources/application.yml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus, features
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true
```

```java
// File: src/main/java/com/example/obs/actuator/ExternalApiHealthIndicator.java
package com.example.obs.actuator;

import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

import java.net.InetSocketAddress;
import java.net.Socket;

@Component("paymentGateway") // Appears under components.paymentGateway in /actuator/health
public class ExternalApiHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        try (Socket socket = new Socket()) {
            socket.connect(new InetSocketAddress("example.com", 80), 1000);
            return Health.up().withDetail("target", "example.com:80").build();
        } catch (Exception ex) {
            return Health.down().withDetail("target", "example.com:80")
                    .withDetail("error", ex.getMessage()).build();
        }
    }
}
```

```java
// File: src/main/java/com/example/obs/actuator/FeatureFlagsEndpoint.java
package com.example.obs.actuator;

import org.springframework.boot.actuate.endpoint.annotation.*;
import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Component
@Endpoint(id = "features") // Exposes /actuator/features
public class FeatureFlagsEndpoint {

    private final Map<String, Boolean> flags = new ConcurrentHashMap<>(Map.of(
            "darkMode", true,
            "betaCheckout", false
    ));

    @ReadOperation // GET /actuator/features
    public Map<String, Boolean> allFlags() {
        return flags;
    }

    @WriteOperation // POST /actuator/features with JSON {"name":"betaCheckout","enabled":true}
    public Map<String, Object> toggleFlag(String name, boolean enabled) {
        flags.put(name, enabled);
        return Map.of("updated", name, "enabled", enabled);
    }
}
```

Also see how an app can programmatically pause/resume Kubernetes traffic using `AvailabilityChangeEvent`:

```java
// File: src/main/java/com/example/obs/actuator/TrafficSwitchController.java
package com.example.obs.actuator;

import org.springframework.boot.availability.AvailabilityChangeEvent;
import org.springframework.boot.availability.ReadinessState;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/traffic")
public class TrafficSwitchController {
    private final ApplicationEventPublisher publisher;
    public TrafficSwitchController(ApplicationEventPublisher publisher) { this.publisher = publisher; }

    @PostMapping("/pause")
    public String pause() {
        AvailabilityChangeEvent.publish(publisher, this, ReadinessState.REFUSING_TRAFFIC);
        return "Readiness probe now OUT_OF_SERVICE!";
    }

    @PostMapping("/resume")
    public String resume() {
        AvailabilityChangeEvent.publish(publisher, this, ReadinessState.ACCEPTING_TRAFFIC);
        return "Readiness probe now UP!";
    }
}
```

**Test Live With `curl`:**
```bash
$ curl -s http://localhost:8080/actuator/health/readiness
{"status":"UP"}

$ curl -s -X POST http://localhost:8080/api/v1/traffic/pause
Readiness probe now OUT_OF_SERVICE!

$ curl -i http://localhost:8080/actuator/health/readiness
HTTP/1.1 503
{"status":"OUT_OF_SERVICE"}

$ curl -s http://localhost:8080/actuator/features
{"betaCheckout":false,"darkMode":true}
```

#### Section 7.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 7.2:**
> Reuse `observability-lab` with `spring-boot-starter-actuator`. Restart and test `/actuator/*` endpoints in browser or `curl`.

**Exercise 7.2.1 — Dynamic Runtime Feature Toggle**
Use `curl -X POST http://localhost:8080/actuator/features -H "Content-Type: application/json" -d '{"name":"betaCheckout","enabled":true}'`, then `GET /actuator/features` and verify `"betaCheckout"` flipped to `true` without restarting the JVM!

**Exercise 7.2.2 — Custom Disk-Quota `HealthIndicator`**
Write a `HealthIndicator` named `diskQuota` that checks `new java.io.File(".").getFreeSpace()`. Return `Health.up()` with `"freeMB"` if free space is above `100 MB`, otherwise `Health.down()`. Inspect `GET /actuator/health`!

##### Answers — Section 7.2

<details>
<summary>Solution: Exercise 7.2.2 — DiskQuotaHealthIndicator</summary>

```java
// File: src/main/java/com/example/obs/actuator/DiskQuotaHealthIndicator.java
package com.example.obs.actuator;

import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;
import java.io.File;

@Component("diskQuota")
public class DiskQuotaHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        long freeMb = new File(".").getFreeSpace() / (1024 * 1024);
        if (freeMb > 100) {
            return Health.up().withDetail("freeMB", freeMb).build();
        }
        return Health.down().withDetail("freeMB", freeMb).build();
    }
}
```
</details>

---

### 7.3 Metrics (Micrometer/Prometheus/Grafana), `@Observed` & Zipkin Distributed Tracing

#### 1. Micrometer Metrics & Prometheus Scraping

**Micrometer** is the "SLF4J for metrics"—your code records Counters and Timers once, and Micrometer exports them to Prometheus, Datadog, or Grafana.

```text
  [ Spring Boot App ] ──exposes──> /actuator/prometheus
                                           ▲
                                           │ HTTP Pull every 15s
                                  [ Prometheus Server ] ──queries PromQL──> [ Grafana Dashboards ]
```

#### 2. Unified Telemetry With `@Observed` (Spring Boot 3+)

Before Spring Boot 3, you had to write *separate* code for Micrometer timers and distributed tracing spans. Now, **`@Observed`** records **both** a Prometheus Timer metric **and** a Distributed Tracing Span (plus injects Trace/Span IDs into MDC logs!) from a single annotation!

#### 3. Distributed Tracing: Trace ID vs. Span ID

When a single click travels across Gateway -> Order -> Payment -> DB:
- **Trace ID:** One global ID shared across the *entire* user journey (`4bf92f3577b34da6...`).
- **Span ID:** A unique ID for each individual step/hop in the waterfall tree (`GW=S1` -> `Order=S2` -> `DB=S3`).

#### Hands-On Example: Prometheus Metrics + `@Observed` + Zipkin Tracing

Add these dependencies to `pom.xml`:

```xml
<!-- Prometheus metrics format at /actuator/prometheus -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
<!-- Distributed Tracing Bridge + Zipkin Exporter -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
<!-- Needed for @Observed AOP interception -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

Optionally launch **Zipkin** in Docker to view visual latency waterfalls at `http://localhost:9411`:
```bash
docker run -d --name zipkin-lab -p 9411:9411 openzipkin/zipkin
```

Configure `application.yml`:
```yaml
management:
  tracing:
    sampling:
      probability: 1.0  # 100% in dev; use 0.1 (10%) in busy production!
  zipkin:
    tracing:
      endpoint: http://localhost:9411/api/v2/spans
```

```java
// File: src/main/java/com/example/obs/metrics/TelemetryConfigAndService.java
package com.example.obs.metrics;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.observation.ObservationRegistry;
import io.micrometer.observation.annotation.Observed;
import io.micrometer.observation.aop.ObservedAspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.*;

@Configuration
class ObservationConfig {
    @Bean
    public ObservedAspect observedAspect(ObservationRegistry registry) {
        return new ObservedAspect(registry);
    }
}

@Service
class PaymentTelemetryService {
    private static final Logger log = LoggerFactory.getLogger(PaymentTelemetryService.class);
    private final Counter successCounter;

    PaymentTelemetryService(MeterRegistry registry) {
        this.successCounter = Counter.builder("shop.payments.success")
                .description("Successful payment count")
                .tag("gateway", "stripe")
                .register(registry);
    }

    // Automatically creates Prometheus timer 'payment.charge' AND Zipkin child span!
    @Observed(name = "payment.charge", contextualName = "charge-credit-card")
    public String charge(double amount) {
        log.info("Charging ${} via payment gateway...", amount);
        try { Thread.sleep(60); } catch (InterruptedException ignored) {}
        successCounter.increment();
        return "CHARGED-$" + amount;
    }
}

@RestController
@RequestMapping("/api/v1/pay")
public class TelemetryConfigAndService {
    private final PaymentTelemetryService service;
    public TelemetryConfigAndService(PaymentTelemetryService service) { this.service = service; }

    @PostMapping
    public String pay(@RequestParam(defaultValue = "49.99") double amount) {
        return service.charge(amount);
    }
}
```

**Test & Inspect Metrics:**
```bash
$ curl -X POST "http://localhost:8080/api/v1/pay?amount=75.0"
CHARGED-$75.0

$ curl -s http://localhost:8080/actuator/prometheus | grep -E "shop_payments_success|payment_charge"
# HELP shop_payments_success_total Successful payment count
# TYPE shop_payments_success_total counter
shop_payments_success_total{gateway="stripe"} 1.0
payment_charge_seconds_count{...} 1
payment_charge_seconds_sum{...} 0.06214
```

##### Essential PromQL Queries for Production Grafana Dashboards

```promql
# 1. HTTP Throughput (Requests Per Second)
sum(rate(http_server_requests_seconds_count{status="200"}[1m]))

# 2. HTTP p95 Latency by Endpoint
histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket[1m])) by (le, uri))

# 3. HikariCP Connection Pool Saturation (0.0 to 1.0)
hikaricp_connections_active / hikaricp_connections_max
```

*(To spin up Prometheus + Grafana locally, drop a `prometheus.yml` targeting `host.docker.internal:8080` at `/actuator/prometheus` alongside `prom/prometheus` and `grafana/grafana` in `compose.yaml`!)*

#### Section 7.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 7.3:**
> Reuse `observability-lab` with `micrometer-registry-prometheus`, `spring-boot-starter-aop`, `micrometer-tracing-bridge-brave`, and `zipkin-reporter-brave` in `pom.xml`. Run `ObservabilityLabApplication` (Zipkin container optional for `/actuator/prometheus` check, required to view UI at `http://localhost:9411`).

**Exercise 7.3.1 — Adding a Tagged Failure Counter**
Add a helper method `recordFailure(String reason)` using `registry.counter("shop.payments.failed", "reason", reason).increment()`. Expose `POST /api/v1/pay/fail?reason=TIMEOUT`, call it twice, and inspect `/actuator/prometheus` to see `shop_payments_failed_total{reason="TIMEOUT"} 2.0`.

**Exercise 7.3.2 — Observing Trace & Span IDs in Console Logs**
Notice what `micrometer-tracing-bridge-brave` automatically prints inside the brackets `[app-name,traceId,spanId]` in your console logs when calling `POST /api/v1/pay`. Explain how `traceId` differs from `spanId`.

##### Answers — Section 7.3

<details>
<summary>Solution: Exercise 7.3.1 — Tagged Failure Counter</summary>

```java
// Inject MeterRegistry into controller or service:
public void recordFailure(MeterRegistry registry, String reason) {
    registry.counter("shop.payments.failed", "reason", reason).increment();
}
```
</details>

<details>
<summary>Solution: Exercise 7.3.2 — Trace ID vs Span ID</summary>

`traceId` stays identical across every service involved in one user request so you can correlate the full journey. `spanId` identifies each individual sub-operation (e.g., the HTTP handler span vs the `@Observed` child span inside `charge()`).
</details>

---

## Chapter 8: Performance Optimization, Virtual Threads & Task Scheduling

Before tuning code, **measure**—never guess! This chapter shows how to find real bottlenecks, tune HikariCP, unlock **Java 21 Virtual Threads** in 1 line of YAML, diagnose JVM memory/GC issues, and prevent duplicate `@Scheduled` jobs across clustered servers.

---

### 8.1 The Performance Engineering Mindset & HikariCP Pool Tuning

#### Core Performance Metrics & Laws

- **Latency Percentiles:**
  - **p50 (Median):** Half of users wait less than this.
  - **p95 / p99:** The slow "tail" experienced by your busiest 1–5% of requests (often caused by GC pauses, DB locks, or N+1 queries!).
- **Throughput:** Requests Per Second (RPS).
- **Little's Law ($L = \lambda W$):** Concurrent active requests ($L$) = Arrival Rate ($\lambda$) $\times$ Average Latency ($W$). If latency doubles while traffic stays constant, you need **twice as many threads/connections** just to avoid queuing!
- **Amdahl's Law:** Optimizing Java loops gives near-zero speedup if 90% of request time is spent waiting on a slow SQL query or external HTTP call.

#### Systematic Bottleneck Diagnostic Decision Tree

```text
Application Slowdown Detected
       │
       ├── High CPU (> 85%)?
       │     ├── Hot Java loops / Regex?  ──> Optimize algorithm or cache results (Redis)
       │     └── High Garbage Collection? ──> Tune heap size / switch to Generational ZGC
       │
       └── Low CPU (< 30%) but High Latency? (Threads are WAITING on I/O!)
             ├── Blocked waiting for DB pool?     ──> Fix @Transactional slow HTTP calls + size HikariCP
             ├── Flooding 100s of SQL queries?    ──> Fix JPA N+1 (Section 4.5!)
             └── 200/200 Tomcat threads blocked?  ──> Enable Java 21 Virtual Threads (Section 8.2!)
```

#### HikariCP Production Configuration & Connection Leak Detection

The #1 HikariCP production mistake is holding a database connection open while calling a slow external API inside `@Transactional`:

```java
// ANTI-PATTERN: Holds HikariCP DB connection hostage during 8-second external HTTP call!
@Transactional
public void processOrder(Long orderId) {
    Order o = orderRepo.findById(orderId).orElseThrow();
    paymentGatewayClient.charge(o.getAmount()); // Takes 8s -> connection pool starves!
    o.setStatus("PAID");
}
```

Enable **`leak-detection-threshold`** in `application.yml` so HikariCP logs the exact Java line whenever any thread holds a DB socket too long:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 20
      connection-timeout: 5000
      idle-timeout: 300000
      max-lifetime: 1800000
      leak-detection-threshold: 4000 # Warns with exact stack trace if held > 4s!
```

**Expected Console Leak Warning:**
```text
WARN ... ProxyLeakTask : Connection leak detection triggered for connection ..., stack trace follows:
    at com.example.shop.OrderService.processOrder(OrderService.java:42)
```

#### Section 8.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 8:**
> Reuse `data-lab` (for Exercise 8.1.1) or create `perf-lab` on [start.spring.io](https://start.spring.io) (`Java 21`, `Spring Boot 3.5.x`, **Spring Web**, **Spring Data JPA**, **H2 Database**).

**Exercise 8.1.1 — Triggering HikariCP `leak-detection-threshold`**
Set `spring.datasource.hikari.leak-detection-threshold: 2000` in `application.yml`. Write a `@Transactional` endpoint that executes a fast repository read and then calls `Thread.sleep(3000)` inside the transaction. Hit it via `curl` and observe HikariCP's `ProxyLeakTask` stack trace warning in IntelliJ!

**Exercise 8.1.2 — Applying Little's Law ($L = \lambda W$)**
Your endpoint handles $\lambda = 200$ requests/second, and average response latency is $W = 0.25$ seconds. Using Little's Law, how many concurrent requests ($L$) are active in your server on average? What happens if a slow downstream API increases $W$ to $1.5$ seconds while Tomcat only has `200` threads?

##### Answers — Section 8.1

<details>
<summary>Solution: Exercise 8.1.2 — Little's Law Calculation</summary>

At $W = 0.25\text{s}$: $L = 200 \times 0.25 = \mathbf{50}$ concurrent threads—easily fits in Tomcat's 200-thread pool.
If $W$ jumps to $1.5\text{s}$: $L = 200 \times 1.5 = \mathbf{300}$ concurrent requests! Since Tomcat only has 200 platform threads by default, 100 requests immediately queue up and time out! *(Section 8.2 Virtual Threads solves this I/O thread starvation!)*
</details>

---

### 8.2 Java 21 Virtual Threads (Project Loom) & Avoiding Thread Pinning

For decades, every `java.lang.Thread` mapped 1:1 to a heavy OS kernel thread (~1 MB stack memory). Tomcat defaulted to 200 threads—if 250 users simultaneously waited on slow external APIs or DB queries, requests queued even when CPU usage was only 5%!

**Java 21 Virtual Threads** are lightweight user-space threads managed by the JVM (hundreds of bytes each). Whenever a virtual thread hits blocking I/O (`Thread.sleep`, `RestClient`, JDBC), the JVM **unmounts** it from its OS carrier thread so that carrier thread immediately runs another request!

```text
Traditional Platform Thread (1:1 OS Thread):
  [ Request 1 ] ──> [ OS Thread #1 (1MB) ] ===> BLOCKED 100ms on HTTP/DB (OS Thread wasted!)

Java 21 Virtual Threads (M:N Cooperative Unmounting):
  [ Request 1 ] ──> [ Virtual Thread #1 ]
                          │ (mounted)
                    [ Carrier OS Thread A ] ──> hits blocking I/O ──> UNMOUNTS Virtual Thread #1!
                          │
                    [ Carrier OS Thread A ] ──> immediately serves Virtual Thread #2!
```

#### Enabling Virtual Threads in Spring Boot 3.2+ (Literally 1 Setting!)

```yaml
# File: src/main/resources/application.yml
spring:
  threads:
    virtual:
      enabled: true
```

Enabling this single flag switches **Embedded Tomcat**, `@Async`, `@Scheduled`, and Kafka/Rabbit listeners to Java 21 Virtual Threads automatically!

#### The Virtual Thread Pinning Trap (`synchronized` vs. `ReentrantLock`)

When a virtual thread blocks on I/O *inside* a Java `synchronized` block or method, **it gets pinned** to its OS carrier thread and cannot unmount!
**Fix:** Replace `synchronized` around I/O calls with `java.util.concurrent.locks.ReentrantLock` (and test with `-Djdk.tracePinnedThreads=full` on Java 21–23; note Java 24+ JEP 491 resolves most `synchronized` pinning automatically!).

```java
// BEFORE (Pins carrier thread on Java 21):
public synchronized String callApiBad() { ... }

// AFTER (Unmounts cleanly during I/O!):
private final ReentrantLock lock = new ReentrantLock();
public String callApiClean() {
    lock.lock();
    try { return "OK"; }
    finally { lock.unlock(); }
}
```

#### Hands-On Example: Proving Tomcat Runs on Virtual Threads

```java
// File: src/main/java/com/example/perflab/ThreadInfoController.java
package com.example.perflab;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
public class ThreadInfoController {
    private static final Logger log = LoggerFactory.getLogger(ThreadInfoController.class);

    @GetMapping("/api/v1/threads/current")
    public Map<String, Object> currentThread() throws InterruptedException {
        Thread.sleep(50); // Virtual thread unmounts cleanly during sleep!
        Thread t = Thread.currentThread();
        log.info("Serviced by: {} | isVirtual={}", t, t.isVirtual());
        return Map.of(
                "name", t.getName(),
                "isVirtual", t.isVirtual(),
                "details", t.toString()
        );
    }
}
```

**Test With `curl`:**
```bash
$ curl -s http://localhost:8080/api/v1/threads/current
{"name":"tomcat-handler-0","isVirtual":true,"details":"VirtualThread[#42,tomcat-handler-0]/runnable@ForkJoinPool-1-worker-1"}
```

#### Section 8.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 8.2:**
> Create or reuse `perf-lab` (`Spring Web`, Java 21, Spring Boot `3.5.x`). Toggle `spring.threads.virtual.enabled` between `false` and `true` in `application.yml`, restart, and hit `GET /api/v1/threads/current`!

**Exercise 8.2.1 — Comparing Platform vs. Virtual Thread Output**
Run `GET /api/v1/threads/current` first with `spring.threads.virtual.enabled: false` (observe `"isVirtual": false` and `http-nio-8080-exec-1`), then set it to `true` and observe `VirtualThread[...]`.

**Exercise 8.2.2 — Eliminating Thread Pinning**
Refactor a `public synchronized String fetchWithDelay()` method that sleeps 100ms to use `ReentrantLock` with `try / finally { lock.unlock(); }`. Why is `finally` mandatory?

##### Answers — Section 8.2

<details>
<summary>Solution: Exercise 8.2.2 — ReentrantLock Refactor</summary>

```java
private final java.util.concurrent.locks.ReentrantLock lock = new java.util.concurrent.locks.ReentrantLock();

public String fetchWithDelay() throws InterruptedException {
    lock.lock();
    try {
        Thread.sleep(100);
        return "Done safely on virtual thread!";
    } finally {
        lock.unlock(); // Mandatory so an exception never leaves the lock permanently stuck!
    }
}
```
</details>

---

### 8.3 JVM Memory Layout, Memory Leaks, Heap Dumps & GC Tuning (`G1GC` vs. `ZGC`)

Even fast code crashes with `OutOfMemoryError` if unused objects pile up in RAM or Garbage Collection (GC) pauses freeze your server for seconds.

#### 1. JVM Memory Layout

```text
+------------------------------------------------------------------------------+
|                              JVM TOTAL MEMORY                                |
+---------------------------------------------+--------------------------------+
|                HEAP MEMORY (-Xmx)           |         NON-HEAP MEMORY        |
|  +--------------------+------------------+  |  +--------------------------+  |
|  |  YOUNG GENERATION  |  OLD GENERATION  |  |  | Metaspace (Classes)      |  |
|  | [ Eden ][ S0 ][S1] | (Long-lived objs)|  |  | Thread Stacks & JIT Code |  |
|  +--------------------+------------------+  |  +--------------------------+  |
+---------------------------------------------+--------------------------------+
```

#### 2. The Top 3 Spring Memory Leaks

1. **Unbounded Static Maps/Lists:** Appending request payloads to `static final List<byte[]> CACHE = new ArrayList<>();` without eviction (`Cache` TTL or max size).
2. **Un-cleared `ThreadLocal` Variables:** Setting a `ThreadLocal` (like `MDC.put(...)`) without `.remove()` / `.clear()` in `finally`—because Tomcat pools and reuses worker threads forever!
3. **Unclosed I/O Streams / `SseEmitter` Leaks:** Forgetting `try-with-resources` or `emitter.onCompletion(...)`.

#### 3. Capturing Live Heap Dumps & Profiling with JFR

Run your JAR with safety flags so a crash leaves forensic evidence:
```bash
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=./oom-dump.hprof \
     -XX:StartFlightRecording=duration=60s,filename=profile.jfr,settings=profile \
     -jar target/app.jar
```
Or expose Actuator's `heapdump` endpoint locally (`management.endpoints.web.exposure.include: health,heapdump`) and pull a snapshot live via:
```bash
curl -o live-heap.hprof http://localhost:8080/actuator/heapdump
```
Open `.hprof` in **Eclipse Memory Analyzer (MAT)** or **VisualVM** -> inspect the **Dominator Tree** to immediately spot which class retains gigabytes of heap!

#### 4. Choosing a Modern Garbage Collector (`G1GC` vs. `Generational ZGC`)

- **G1GC (Default):** Balanced throughput and ~10–200ms pause goals (`-XX:MaxGCPauseMillis=200`). Great default for most microservices up to ~16 GB heap.
- **Generational ZGC (`-XX:+UseZGC -XX:+ZGenerational` on Java 21+):** Sub-millisecond (`< 1 ms`) GC pauses even on multi-gigabyte heaps—ideal for ultra-latency-sensitive APIs!

#### Section 8.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 8.3:**
> Reuse `observability-lab` (which already has `spring-boot-starter-actuator`). Add `heapdump` and `metrics` to `management.endpoints.web.exposure.include` in `application.yml`.

**Exercise 8.3.1 — Inspecting Live JVM Memory via Actuator**
Hit `GET http://localhost:8080/actuator/metrics/jvm.memory.used` via `curl` and observe how much heap/non-heap memory your running Spring Boot app is currently consuming!

**Exercise 8.3.2 — Spotting a `ThreadLocal` Leak**
Suppose a filter sets `USER_CTX.set(heavyUserProfile)` on Tomcat threads without `try / finally { USER_CTX.remove(); }`. Why does memory climb steadily over days even when traffic drops to zero at night?

##### Answers — Section 8.3

<details>
<summary>Solution: Exercise 8.3.1 & 8.3.2 — Actuator Memory Check & ThreadLocal Leak</summary>

1. `curl -s http://localhost:8080/actuator/metrics/jvm.memory.used` returns JSON showing `"measurements":[{"statistic":"VALUE","value":...}]` in bytes!
2. Tomcat's worker thread pool keeps threads alive indefinitely as GC roots. Any object referenced inside a thread's `ThreadLocalMap` stays reachable and **cannot be garbage-collected** until overwritten or explicitly removed via `ThreadLocal.remove()` in `finally`!
</details>

---

### 8.4 Task Scheduling (`@Scheduled`) & Distributed Locking (`ShedLock` & `Redisson`)

Apps frequently run background jobs: sending nightly summary emails, purging expired tokens, or syncing inventory. Spring Boot makes this easy with `@Scheduled`—but deploying to 2+ servers introduces a dangerous trap!

#### Part A: `@Scheduled` Flavors (`fixedRate` vs. `fixedDelay` vs. `cron`)

```text
Task takes 3 seconds to run:
  fixedRate  = 5000ms:  [0s..3s]  (next starts at 5s!)  [5s..8s]  (Fixed start-to-start!)
  fixedDelay = 5000ms:  [0s..3s] === wait full 5s ===> [8s..11s] (Fixed end-to-start!)
```

**6-Field Spring Cron Syntax:**
```text
 ┌─────────── second (0-59)
 │ ┌───────── minute (0-59)
 │ │ ┌─────── hour (0-23)
 │ │ │ ┌───── day of month (1-31)
 │ │ │ │ ┌─── month (1-12)
 │ │ │ │ │ ┌─ day of week (MON-SUN / 0-7)
 * * * * * *    (Example: "0 */15 * * * ?" = every 15 minutes)
```

> [!WARNING]
> **The Single-Threaded Scheduler Trap:**
> By default, Spring runs **all** `@Scheduled` jobs on **one single thread** (`scheduling-1`)! If Job A stalls for 10 minutes, Job B misses every tick!
> **Fix:** Define a `ThreadPoolTaskScheduler` `@Bean` with `scheduler.setPoolSize(5)` (or enable Virtual Threads!).

#### Part B: The Multi-Instance Disaster -> Distributed Locking With **ShedLock**

`@Scheduled` is local to each JVM. If you run **3 Kubernetes pods** behind a load balancer, at midnight **all 3 pods execute your billing cron job simultaneously—charging customers 3 times!**

**ShedLock** coordinates scheduled jobs across all pods using a tiny shared table (`shedlock`) in PostgreSQL or Redis so **exactly 1 pod wins the lock**:

```text
Midnight 00:00:00 Cron Fires on 3 Pods:
  Pod 1 ──> INSERT/UPDATE shedlock WHERE name='billing' ──> LOCK ACQUIRED! Runs job!
  Pod 2 ──> Lock already held by Pod 1                  ──> Skips cleanly!
  Pod 3 ──> Lock already held by Pod 1                  ──> Skips cleanly!
```

- **`lockAtMostFor = "15m"`**: Safety expiration if Pod 1 crashes mid-job without unlocking.
- **`lockAtLeastFor = "30s"`**: Prevents super-fast jobs (50ms) from running twice due to tiny clock drift across servers.

*(For ad-hoc distributed locking inside REST requests—like claiming a one-time promo code—use **Redisson**'s `RLock`: `lock.tryLock(5, 10, TimeUnit.SECONDS)` with `lock.unlock()` in `finally`!)*

#### Hands-On Example: Multi-Threaded `@Scheduled` + ShedLock Configuration

```java
// File: src/main/java/com/example/perflab/scheduler/ScheduledDemoConfig.java
package com.example.perflab.scheduler;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler;
import org.springframework.stereotype.Service;

@Configuration
@EnableScheduling
public class ScheduledDemoConfig {

    @Bean
    public ThreadPoolTaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(5); // Prevent one slow job from blocking others!
        scheduler.setThreadNamePrefix("job-worker-");
        scheduler.initialize();
        return scheduler;
    }
}

@Service
class HeartbeatJob {
    private static final Logger log = LoggerFactory.getLogger(HeartbeatJob.class);

    @Scheduled(initialDelay = 1000, fixedRate = 5000)
    public void reportStatus() {
        log.info("Heartbeat check executed on thread {}", Thread.currentThread().getName());
    }
}
```

**Expected Console Output:**
```text
INFO ... HeartbeatJob : Heartbeat check executed on thread job-worker-1
INFO ... HeartbeatJob : Heartbeat check executed on thread job-worker-2
```

##### Adding ShedLock in Production (`pom.xml` + SQL + Annotation)

```xml
<dependency>
    <groupId>net.javacrumbs.shedlock</groupId>
    <artifactId>shedlock-spring</artifactId>
    <version>6.3.0</version>
</dependency>
<dependency>
    <groupId>net.javacrumbs.shedlock</groupId>
    <artifactId>shedlock-provider-jdbc-template</artifactId>
    <version>6.3.0</version>
</dependency>
```

```sql
CREATE TABLE IF NOT EXISTS shedlock (
    name VARCHAR(64) NOT NULL PRIMARY KEY,
    lock_until TIMESTAMP NOT NULL,
    locked_at TIMESTAMP NOT NULL,
    locked_by VARCHAR(255) NOT NULL
);
```

```java
@Configuration
@EnableSchedulerLock(defaultLockAtMostFor = "10m")
class ShedLockConfig {
    @Bean
    LockProvider lockProvider(DataSource ds) {
        return new JdbcTemplateLockProvider(
                JdbcTemplateLockProvider.Configuration.builder()
                        .withJdbcTemplate(new JdbcTemplate(ds))
                        .usingDbTime() // Uses DB clock so server clock skew cannot break locks!
                        .build()
        );
    }
}

// On your scheduled method:
@Scheduled(cron = "0 0 2 * * ?")
@SchedulerLock(name = "nightlyBillingJob", lockAtMostFor = "30m", lockAtLeastFor = "1m")
public void runBilling() { ... }
```

#### Section 8.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 8.4:**
> Reuse `perf-lab`. Add `@EnableScheduling`, run `PerfLabApplication`, and watch the console log ticks every 5 seconds!

**Exercise 8.4.1 — Proving `ThreadPoolTaskScheduler` Parallel Execution**
Create two `@Scheduled(fixedRate = 3000)` jobs: `slowJob()` (sleeps 4s) and `fastJob()` (logs immediately). Test *without* `ThreadPoolTaskScheduler` first (`fastJob` gets delayed!), then add `ThreadPoolTaskScheduler` with `poolSize(3)` and observe `fastJob` running right on schedule on `job-worker-2`!

**Exercise 8.4.2 — Explaining `lockAtLeastFor` in ShedLock**
Suppose a nightly job takes only `40ms` to finish, and Server B's system clock lags `500ms` behind Server A's clock. Why does setting `lockAtLeastFor = "30s"` prevent Server B from running the job a second time right after Server A unlocks?

##### Answers — Section 8.4

<details>
<summary>Solution: Exercise 8.4.1 & 8.4.2 — Parallel Scheduler & ShedLock Clock Drift</summary>

1. With `ThreadPoolTaskScheduler.setPoolSize(3)`, `slowJob` occupies `job-worker-1` while `fastJob` keeps ticking every 3s on `job-worker-2` / `job-worker-3`.
2. Even after `runBilling()` finishes in `40ms`, ShedLock keeps `lock_until` set at least 30 seconds into the future (`lockAtLeastFor = "30s"`), ensuring Server B (whose cron fired 500ms later) sees the lock is still held and skips execution!
</details>

---

## Chapter 9: Microservices Architecture with Spring Cloud

So far, every feature has lived inside **one** Spring Boot application (a monolith). When large teams split domains into independently deployed microservices (`order-service`, `product-service`, `payment-service`), three immediate challenges appear:
1. **Dynamic IP Addresses:** Containers autoscale and restart on new IPs/ports—you cannot hardcode `http://10.0.1.5:8081`!
2. **Edge Routing & Perimeter Security:** Mobile/web clients shouldn't talk to 15 different backend ports.
3. **Cascading Failures:** If `payment-service` hangs for 30s, `order-service` runs out of threads waiting for it and crashes too.

**Spring Cloud** (`2025.0.1` BOM for Spring Boot `3.5.x`) solves all three!

```xml
<!-- Add this <dependencyManagement> BOM to every Spring Cloud microservice's pom.xml -->
<properties>
    <spring-cloud.version>2025.0.1</spring-cloud.version>
</properties>
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

### 9.1 Microservices Challenges, Service Discovery (Eureka) & LoadBalancer

#### 1. Netflix Eureka: The Dynamic Service Phonebook

Every microservice registers its virtual name (`PRODUCT-SERVICE`) and live `IP:port` with a central **Eureka Server**. Callers look up `http://PRODUCT-SERVICE/...` instead of physical IPs!

```text
  [ Product Service #1 (:8081) ] ──registers──┐
  [ Product Service #2 (:8082) ] ──registers──┼──> [ Eureka Server (:8761) ]
                                                         ▲
                                      caches registry    │
                                                         │
  [ Order Service ] ──> [ @LoadBalanced RestClient ] ────┘
        │  calls http://PRODUCT-SERVICE/api/v1/products
        └── Round-Robin picks :8081, then :8082, then :8081!
```

##### Two Crucial Production Eureka Mechanics

- **Client-Side Registry Caching:** `order-service` caches the phonebook in RAM and refreshes every 30s—it does *not* hit Eureka on every HTTP call! Even if Eureka restarts, services keep communicating.
- **Self-Preservation Mode:** If a network blip drops heartbeats from 40% of instances suddenly, Eureka pauses deleting instances instead of wiping out healthy pods during a brief network partition!

#### Hands-On Example: Mini 3-App Local Discovery Demo

##### App 1: Eureka Server (`port 8761`)

```xml
<!-- pom.xml dependency -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
// File: eureka-server/.../EurekaServerApplication.java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
# eureka-server/src/main/resources/application.yml
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

##### App 2: `product-service` (`port 8081`)

```xml
<!-- pom.xml dependencies: spring-boot-starter-web + eureka-client -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
# product-service/src/main/resources/application.yml
server:
  port: 8081
spring:
  application:
    name: product-service
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

```java
// Expose a port-reporting test endpoint in product-service:
@RestController
public class ProductInfoController {
    @Value("${server.port}") private String port;
    @GetMapping("/api/v1/products/ping")
    public String ping() { return "Hello from PRODUCT-SERVICE on port " + port; }
}
```

##### App 3: `order-service` (`port 8082`) Using `@LoadBalanced RestClient.Builder`

Add `spring-cloud-starter-netflix-eureka-client` and `spring-cloud-starter-loadbalancer` (`spring-cloud-starter-loadbalancer` is also pulled automatically by Eureka Client!).

```java
// File: order-service/.../OrderCallerConfig.java
@Configuration
public class OrderCallerConfig {

    @Bean
    @LoadBalanced // Rewrites "http://PRODUCT-SERVICE" to real physical IP:port via Round-Robin!
    public RestClient.Builder loadBalancedRestClientBuilder() {
        return RestClient.builder();
    }
}

@RestController
class OrderController {
    private final RestClient productClient;

    OrderController(@LoadBalanced RestClient.Builder builder) {
        this.productClient = builder.baseUrl("http://PRODUCT-SERVICE").build();
    }

    @GetMapping("/api/v1/orders/check-product")
    public String checkProduct() {
        return productClient.get().uri("/api/v1/products/ping").retrieve().body(String.class);
    }
}
```

Start Eureka first (`8761`), then `product-service` (`8081`), then `order-service` (`8082`). Open `http://localhost:8761` in your browser to see both services registered `UP`, and test:
```bash
$ curl http://localhost:8082/api/v1/orders/check-product
Hello from PRODUCT-SERVICE on port 8081
```

#### Section 9.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 9.1:**
> Create 2 or 3 small projects on [start.spring.io](https://start.spring.io) (`Java 21`, `Spring Boot 3.5.x`) and open them in separate IntelliJ windows (or as Maven modules in one parent folder). Run each `Application` class via its Play icon—Eureka first on `8761`!

**Exercise 9.1.1 — Proving Client-Side Round-Robin Load Balancing**
Start a **second** instance of `product-service` on port `8085` (in IntelliJ: duplicate Run Configuration -> **Program arguments:** `--server.port=8085`). Wait ~30s for `order-service`'s Eureka cache to refresh, then call `curl http://localhost:8082/api/v1/orders/check-product` four times and observe responses alternating between port `8081` and port `8085`!

**Exercise 9.1.2 — Why Ribbon Is Gone**
Briefly explain what replaced Netflix Ribbon in modern Spring Cloud and why client-side registry caching protects microservices if Eureka restarts temporarily.

##### Answers — Section 9.1

<details>
<summary>Solution: Exercise 9.1.1 & 9.1.2 — Alternating Ports & LoadBalancer</summary>

1. Calling `curl http://localhost:8082/api/v1/orders/check-product` alternates:
   `Hello from PRODUCT-SERVICE on port 8081` -> `Hello from PRODUCT-SERVICE on port 8085` -> `8081` -> `8085`.
2. **Spring Cloud LoadBalancer** (`@LoadBalanced`) replaced deprecated Netflix Ribbon. Because clients cache the Eureka service list in memory, temporary Eureka outages do not stop existing services from resolving and calling each other!
</details>

---

### 9.2 API Routing, Edge JWT Security & Redis Rate Limiting with Spring Cloud Gateway

Instead of exposing `product-service` (`8081`) and `order-service` (`8082`) directly to browsers, put **Spring Cloud Gateway** on port `8080` as your single front door!

```text
Public Client / Mobile App
       │  GET /api/v1/products/ping (Authorization: Bearer <JWT>)
       ▼
[ Spring Cloud Gateway (:8080, Netty WebFlux) ]
       ├── 1. RequestRateLimiter  (Redis Token Bucket: max 10 req/s!)
       ├── 2. JwtEdgeAuthFilter   (Validates JWT -> injects X-User-Id header!)
       └── 3. Route Predicate     (Path=/api/v1/products/** -> lb://PRODUCT-SERVICE)
                                         │
                                         ▼
                           [ Product Service (:8081) ]
```

#### Hands-On Example: Gateway Routes + Custom Edge JWT Filter + Redis Rate Limiter

> [!IMPORTANT]
> **Spring Cloud `2025.0.x` Starter & YAML Prefix:**
> Use **`spring-cloud-starter-gateway-server-webflux`** (and **do NOT** include `spring-boot-starter-web`—Gateway runs on non-blocking Netty!). Its YAML key prefix is **`spring.cloud.gateway.server.webflux.routes`** (on Spring Cloud `2024.0.x` / Boot `3.4.x`, the starter was `spring-cloud-starter-gateway` and YAML prefix was `spring.cloud.gateway.routes`).

```xml
<!-- Gateway pom.xml dependencies (with Spring Cloud 2025.0.1 BOM) -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis-reactive</artifactId>
</dependency>
<!-- JJWT for Edge JWT Validation Filter -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

```yaml
# gateway-service/src/main/resources/application.yml
server:
  port: 8080

spring:
  application:
    name: api-gateway
  data:
    redis:
      host: localhost
      port: 6379
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: product-service-route
              uri: lb://PRODUCT-SERVICE
              predicates:
                - Path=/api/v1/products/**
              filters:
                - AddRequestHeader=X-Gateway-Origin, EdgeGateway
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 5     # 5 tokens refilled/sec
                    redis-rate-limiter.burstCapacity: 10    # Max burst 10
                    redis-rate-limiter.requestedTokens: 1
                    key-resolver: "#{@ipKeyResolver}"

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

```java
// File: gateway-service/src/main/java/com/example/gateway/RateLimiterAndAuthConfig.java
package com.example.gateway;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.cloud.gateway.filter.GatewayFilter;
import org.springframework.cloud.gateway.filter.factory.AbstractGatewayFilterFactory;
import org.springframework.cloud.gateway.filter.ratelimit.KeyResolver;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import reactor.core.publisher.Mono;

import javax.crypto.SecretKey;

@Configuration
public class RateLimiterAndAuthConfig {

    @Bean
    public KeyResolver ipKeyResolver() {
        return exchange -> Mono.just(
                exchange.getRequest().getRemoteAddress() != null
                        ? exchange.getRequest().getRemoteAddress().getAddress().getHostAddress()
                        : "anonymous");
    }
}

// Optional custom route filter name: "JwtEdgeAuth" usable under route filters!
@Component
class JwtEdgeAuthGatewayFilterFactory
        extends AbstractGatewayFilterFactory<JwtEdgeAuthGatewayFilterFactory.Config> {

    private final SecretKey key = Keys.hmacShaKeyFor(Decoders.BASE64.decode(
            "404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970"));

    public JwtEdgeAuthGatewayFilterFactory() { super(Config.class); }
    public static class Config {}

    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            String auth = exchange.getRequest().getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
            if (auth == null || !auth.startsWith("Bearer ")) {
                exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
                return exchange.getResponse().setComplete();
            }
            try {
                Claims claims = Jwts.parser().verifyWith(key).build()
                        .parseSignedClaims(auth.substring(7)).getPayload();
                var mutated = exchange.getRequest().mutate()
                        .header("X-User-Id", claims.getSubject())
                        .build();
                return chain.filter(exchange.mutate().request(mutated).build());
            } catch (Exception ex) {
                exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
                return exchange.getResponse().setComplete();
            }
        };
    }
}
```

**Test Routing & Rate Limiting Through Gateway (`port 8080` -> `product-service :8081`):**
```bash
$ curl -i http://localhost:8080/api/v1/products/ping
HTTP/1.1 200 OK
X-RateLimit-Remaining: 9
Hello from PRODUCT-SERVICE on port 8081
```
*(Fire 12 fast requests in a loop and watch requests #11–#12 return `429 Too Many Requests` straight from Redis!)*

#### Section 9.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 9.2:**
> Create `api-gateway` (`spring-cloud-starter-gateway-server-webflux`, `eureka-client`, `spring-boot-starter-data-redis-reactive`), start Redis + Eureka + `product-service`, run `ApiGatewayApplication` on port `8080`, and test via `curl`! *(Note: for a pure routing test without Redis, omit the `RequestRateLimiter` filter block.)*

**Exercise 9.2.1 — Adding an Edge Billing Route with Custom Header**
Add a route `billing-route` matching `/api/v1/billing/**` forwarding to `lb://BILLING-SERVICE` (or `http://localhost:8081` for local test) with `AddRequestHeader=X-Billing-Origin, EdgeGateway` and `StripPrefix=0`.

**Exercise 9.2.2 — Applying `JwtEdgeAuth` to a Route**
Attach `- JwtEdgeAuth` under `filters:` on a route in `application.yml` and test `curl -i http://localhost:8080/...` without a Bearer token. Confirm the Gateway immediately rejects it with `401 Unauthorized` before forwarding to any backend microservice!

##### Answers — Section 9.2

<details>
<summary>Solution: Exercise 9.2.1 & 9.2.2 — Gateway Route & Edge Auth</summary>

```yaml
# Under spring.cloud.gateway.server.webflux.routes:
- id: billing-route
  uri: lb://BILLING-SERVICE
  predicates:
    - Path=/api/v1/billing/**
  filters:
    - AddRequestHeader=X-Billing-Origin, EdgeGateway
    - JwtEdgeAuth
```
</details>

---

### 9.3 Fault Tolerance (Resilience4j), Centralized Config & W3C Trace Propagation

#### 1. Preventing Cascading Collapse With a Circuit Breaker

If `payment-service` hangs for 30s, every Tomcat thread in `order-service` gets stuck waiting—and soon `order-service` dies too! Even a 5-second timeout leaves 1,000 hanging threads at 200 req/sec!

**Resilience4j `@CircuitBreaker`** acts like an electrical breaker in your home:

```text
                  Failure rate > 50% (in sliding window)
   [ CLOSED ] ───────────────────────────────────────────> [ OPEN ]
   (Normal flow)                                      (Fails FAST in < 1ms -> calls Fallback!)
       ▲                                                       │
       │                                           wait-duration expires (e.g. 10s)
       │  Trial calls succeed                                  ▼
       └──────────────────────── [ HALF-OPEN ] ──────────> (Re-opens if trial fails!)
```

##### The 5 Resilience4j Annotations + Self-Invocation Warning

- **`@CircuitBreaker`:** Trips open when failure/slow-call % crosses threshold, routing straight to `fallbackMethod`.
- **`@Retry`:** Automatically retries transient network blips with exponential backoff (`500ms -> 1s -> 2s`).
- **`@RateLimiter` / `@Bulkhead` / `@TimeLimiter`:** Caps requests/sec, caps concurrent calls, and enforces async timeouts.
- **Fallback Method Rules:** Must have the **same parameters + a trailing `Throwable`**, and return the **exact same return type**!
- **AOP Self-Invocation Trap (Ch 1.5!):** Calling `@CircuitBreaker` via `this.method()` in the *same* class bypasses the proxy! Call across separate Spring beans!

#### 2. Centralized Config (`Spring Cloud Config`) & W3C `traceparent` Propagation

- **Spring Cloud Config Server (`port 8888`):** Pulls `application.yml` files from one central Git repo instead of bundling properties inside 20 JARs! Microservices annotated with `@RefreshScope` pick up updated values via `POST /actuator/refresh` without restarting.
- **W3C `traceparent` Propagation:** When you use Spring Boot's injected **`RestClient.Builder`**, Micrometer Tracing automatically attaches `traceparent: 00-<TraceId>-<SpanId>-01` on outgoing HTTP calls so downstream microservices inherit the same `Trace ID`!

#### Hands-On Example: Runnable `@CircuitBreaker` + `@Retry` Fallback Demo

Add to `pom.xml` (alongside Spring Boot `3.5.x` + Spring Cloud `2025.0.1` BOM):

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
# src/main/resources/application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 6
        minimum-number-of-calls: 4
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10000ms
        register-health-indicator: true
  retry:
    instances:
      paymentService:
        max-attempts: 3
        wait-duration: 200ms

management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      show-details: always
```

```java
// File: src/main/java/com/example/resiliencelab/PaymentClientController.java
package com.example.resiliencelab;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.*;

record PaymentResult(String orderId, String status, String message) {}

@Service
class PaymentGatewayClient {
    private static final Logger log = LoggerFactory.getLogger(PaymentGatewayClient.class);

    @CircuitBreaker(name = "paymentService", fallbackMethod = "paymentFallback")
    @Retry(name = "paymentService")
    public PaymentResult charge(String orderId, boolean simulateOutage) {
        log.info("Attempting downstream payment call for {}", orderId);
        if (simulateOutage) {
            throw new RuntimeException("Payment Gateway 503 Unavailable");
        }
        return new PaymentResult(orderId, "APPROVED", "Charged via live gateway");
    }

    // Must match parameters + trailing Throwable + same return type!
    public PaymentResult paymentFallback(String orderId, boolean simulateOutage, Throwable ex) {
        log.warn("Fallback triggered for {} -> {}", orderId, ex.getMessage());
        return new PaymentResult(orderId, "QUEUED_OFFLINE", "Breaker fallback: " + ex.getMessage());
    }
}

@RestController
@RequestMapping("/api/v1/resilience")
public class PaymentClientController {
    private final PaymentGatewayClient client;
    public PaymentClientController(PaymentGatewayClient client) { this.client = client; }

    @GetMapping("/charge/{orderId}")
    public PaymentResult charge(@PathVariable String orderId, @RequestParam(defaultValue = "false") boolean fail) {
        return client.charge(orderId, fail);
    }
}
```

**Test Circuit Breaker Tripping Live:**
```bash
# Call with fail=true 4 times (check logs: retries 3x per call until breaker trips OPEN!):
$ for i in {1..5}; do curl -s "http://localhost:8080/api/v1/resilience/charge/ORD-$i?fail=true"; echo ""; done
{"orderId":"ORD-1","status":"QUEUED_OFFLINE","message":"Breaker fallback: Payment Gateway 503 Unavailable"}
...
# By call 5, circuit is OPEN -> doesn't even retry or call charge() -> instant CallNotPermittedException fallback!
{"orderId":"ORD-5","status":"QUEUED_OFFLINE","message":"Breaker fallback: CircuitBreaker 'paymentService' is OPEN..."}

# Inspect Actuator health to see state: "OPEN":
$ curl -s http://localhost:8080/actuator/health | grep -A6 circuitBreakers
```

#### Section 9.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 9.3:**
> Create `resilience-lab` on [start.spring.io](https://start.spring.io) (`Spring Web`, `Resilience4J`, `Spring Boot Actuator`, plus `spring-boot-starter-aop` in `pom.xml`). Run `ResilienceLabApplication` and trigger failures via `curl`!

**Exercise 9.3.1 — Watching `OPEN` -> `HALF_OPEN` -> `CLOSED` Recovery**
After tripping the `paymentService` circuit breaker `OPEN` with `fail=true`, wait 10 seconds (`wait-duration-in-open-state`), then hit `curl "http://localhost:8080/api/v1/resilience/charge/ORD-99?fail=false"` and inspect `/actuator/health` to confirm it recovers back to `CLOSED`!

**Exercise 9.3.2 — Fallback Signature Rule**
Why does Resilience4j throw `NoSuchMethodException` if your fallback method omits the trailing `Throwable` parameter or returns `String` instead of `PaymentResult`?

##### Answers — Section 9.3

<details>
<summary>Solution: Exercise 9.3.2 — Fallback Signature Matching</summary>

Resilience4j uses Java Reflection at runtime to look up a fallback method whose parameter types match `(originalArgs..., Throwable)` and whose return type matches the original method's return type (`PaymentResult`). Any mismatch prevents the proxy from dispatching the fallback!
</details>

---

## Chapter 10: Reactive Programming & Event-Driven Streaming

Traditional Spring MVC assigns one thread per request (great with Java 21 Virtual Threads for normal REST APIs!). **Reactive & Event-Driven architectures** shine in two specific worlds:
1. High-concurrency non-blocking streaming pipelines (`WebFlux` + `R2DBC`) with **backpressure**.
2. Asynchronous decoupled messaging across microservices (**RabbitMQ** & **Apache Kafka**).

---

### 10.1 Reactive Streams Mental Model (`Mono` & `Flux`) & Spring WebFlux

#### 1. Backpressure & Project Reactor (`Mono` vs. `Flux`)

In Reactive Streams, a slow consumer protects itself from `OutOfMemoryError` by telling the fast producer exactly how many items it can accept (`subscription.request(N)`):

```text
Mono<T> (0 or 1 item):
  ─────[ item ]──────|────────>   (Emits 1 item & completes, or completes empty)

Flux<T> (0 to N items):
  ──[ #1 ]──[ #2 ]──[ #3 ]──|─>   (Stream of items, finite or infinite!)
```

| Imperative Java | Reactive (Project Reactor) |
| :--- | :--- |
| `T` / `Optional<T>` | **`Mono<T>`** (0 or 1 value) |
| `List<T>` / `Stream<T>` | **`Flux<T>`** (0 to $N$ values) |
| Runs immediately | **Lazy — NOTHING happens until `.subscribe()`!** |

*(In Spring WebFlux, returning `Mono` or `Flux` from a `@RestController` lets Netty subscribe for you automatically!)*

#### Hands-On Example: Reactive WebFlux SSE Stream + Non-Blocking `WebClient`

Create a WebFlux project (`spring-boot-starter-webflux` — **do NOT** combine with `spring-boot-starter-web`!):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

```java
// File: src/main/java/com/example/reactivelab/ReactiveSensorController.java
package com.example.reactivelab;

import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import java.time.Duration;
import java.util.concurrent.ThreadLocalRandom;

record SensorReading(String sensorId, double celsius, long timestamp) {}

@RestController
@RequestMapping("/api/v1/sensors")
public class ReactiveSensorController {

    @GetMapping("/{id}")
    public Mono<SensorReading> getOne(@PathVariable String id) {
        return Mono.just(new SensorReading(id, 23.4, System.currentTimeMillis()));
    }

    // Streams 5 live telemetry ticks (1 per second) over SSE without blocking ANY threads!
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<SensorReading> streamTelemetry() {
        return Flux.interval(Duration.ofSeconds(1))
                .take(5)
                .map(tick -> new SensorReading(
                        "SN-LIVE-" + tick,
                        20.0 + ThreadLocalRandom.current().nextDouble(0, 8),
                        System.currentTimeMillis()
                ));
    }
}
```

```java
// Non-blocking HTTP client example using WebClient:
@RestController
class WeatherBridgeController {
    private final org.springframework.web.reactive.function.client.WebClient webClient;

    WeatherBridgeController(org.springframework.web.reactive.function.client.WebClient.Builder builder) {
        this.webClient = builder.baseUrl("http://localhost:8080").build();
    }

    @GetMapping("/api/v1/sensors/self-check/{id}")
    public Mono<SensorReading> fetchViaWebClient(@PathVariable String id) {
        return webClient.get().uri("/api/v1/sensors/{id}", id)
                .retrieve()
                .bodyToMono(SensorReading.class)
                .timeout(Duration.ofSeconds(2))
                .onErrorResume(ex -> Mono.just(new SensorReading(id, 0.0, 0L)));
    }
}
```

**Test With `curl`:**
```bash
$ curl -N http://localhost:8080/api/v1/sensors/stream
data:{"sensorId":"SN-LIVE-0","celsius":24.18,"timestamp":1764500000100}
data:{"sensorId":"SN-LIVE-1","celsius":21.95,"timestamp":1764500001102}
...
```

#### Section 10.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 10:**
> On [start.spring.io](https://start.spring.io), create `reactive-lab` (`Java 21`, `Spring Boot 3.5.x`) and select **Spring Reactive Web** (`spring-boot-starter-webflux`). Run `ReactiveLabApplication` and test with `curl -N`!

**Exercise 10.1.1 — Combining Two `Mono`s Concurrently With `Mono.zip`**
Write a method `Mono<String> combineProfile(String userId)` that creates `Mono<String> nameMono = Mono.just("Alice").delayElement(Duration.ofMillis(100))` and `Mono<Integer> scoreMono = Mono.just(780).delayElement(Duration.ofMillis(100))`, combines them using `Mono.zip(nameMono, scoreMono)` into `"Alice (Score: 780)"`, and expose it at `GET /api/v1/reactive/profile/{id}`.

**Exercise 10.1.2 — Graceful Stream Fallback With `.onErrorResume`**
Create `GET /api/v1/reactive/safe-stream` starting from `Flux.just(10.0, 20.0).concatWith(Flux.error(new RuntimeException("Sensor disconnected")))`, attach `.onErrorResume(ex -> Flux.just(0.0, 0.0))`, and verify the client receives `[10.0, 20.0, 0.0, 0.0]` instead of an HTTP 500 error!

##### Answers — Section 10.1

<details>
<summary>Solution: Exercise 10.1.1 & 10.1.2 — Mono.zip & onErrorResume</summary>

```java
@GetMapping("/api/v1/reactive/profile/{id}")
public Mono<String> combineProfile(@PathVariable String id) {
    Mono<String> nameMono = Mono.just("Alice").delayElement(Duration.ofMillis(100));
    Mono<Integer> scoreMono = Mono.just(780).delayElement(Duration.ofMillis(100));
    return Mono.zip(nameMono, scoreMono)
            .map(tuple -> tuple.getT1() + " (Score: " + tuple.getT2() + ")");
}

@GetMapping("/api/v1/reactive/safe-stream")
public Flux<Double> safeStream() {
    return Flux.just(10.0, 20.0)
            .<Double>concatWith(Flux.error(new RuntimeException("Sensor disconnected")))
            .onErrorResume(ex -> Flux.just(0.0, 0.0));
}
```
</details>

---

### 10.2 Non-Blocking Relational Persistence with Spring Data R2DBC

Traditional JDBC and JPA/Hibernate **block** the thread waiting for database bytes. If you call blocking JPA inside a WebFlux Netty event-loop thread, you stall thousands of other connections! **R2DBC** provides fully non-blocking SQL drivers!

```text
Blocking JPA:  [ Thread ] ───> [ Hibernate ] ───> [ JDBC Socket (Thread BLOCKS!) ]
Async R2DBC:   [ Netty Event Loop ] ───> [ ReactiveCrudRepository ] ───> [ Non-Blocking R2DBC Socket ]
```

**Important R2DBC Differences from JPA:** No lazy loading (`@ManyToOne` proxies), no dirty checking—every `save()` is explicit!

#### Hands-On Example: Runnable R2DBC Account Transfer With `r2dbc-h2` (Zero Docker!)

Add to `reactive-lab/pom.xml` (or swap `r2dbc-h2` for `org.postgresql:r2dbc-postgresql` with Postgres!):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-r2dbc</artifactId>
</dependency>
<dependency>
    <groupId>io.r2dbc</groupId>
    <artifactId>r2dbc-h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

```yaml
# src/main/resources/application.yml
spring:
  r2dbc:
    url: r2dbc:h2:mem:///reactivedb;DB_CLOSE_DELAY=-1
  sql:
    init:
      mode: always
```

```sql
-- File: src/main/resources/schema.sql
CREATE TABLE IF NOT EXISTS customer_accounts (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    account_number VARCHAR(50) NOT NULL UNIQUE,
    balance DOUBLE PRECISION NOT NULL
);
```

```java
// File: src/main/java/com/example/reactivelab/r2dbc/R2dbcAccountDemo.java
package com.example.reactivelab.r2dbc;

import org.springframework.boot.CommandLineRunner;
import org.springframework.data.annotation.Id;
import org.springframework.data.relational.core.mapping.Table;
import org.springframework.data.repository.reactive.ReactiveCrudRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Table("customer_accounts")
class CustomerAccount {
    @Id private Long id;
    private String accountNumber;
    private double balance;

    public CustomerAccount() {}
    public CustomerAccount(String accountNumber, double balance) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    public Long getId() { return id; }
    public String getAccountNumber() { return accountNumber; }
    public double getBalance() { return balance; }
    public void setBalance(double balance) { this.balance = balance; }
}

interface CustomerAccountRepo extends ReactiveCrudRepository<CustomerAccount, Long> {
    Mono<CustomerAccount> findByAccountNumber(String accountNumber);
}

@Service
class ReactiveTransferService {
    private final CustomerAccountRepo repo;
    ReactiveTransferService(CustomerAccountRepo repo) { this.repo = repo; }

    @Transactional // Reactive transaction across Mono chain!
    public Mono<String> transfer(String fromAcc, String toAcc, double amount) {
        return repo.findByAccountNumber(fromAcc)
                .switchIfEmpty(Mono.error(new IllegalArgumentException("Missing source account")))
                .flatMap(src -> {
                    if (src.getBalance() < amount) return Mono.error(new IllegalStateException("Insufficient funds"));
                    src.setBalance(src.getBalance() - amount);
                    return repo.save(src);
                })
                .then(repo.findByAccountNumber(toAcc))
                .switchIfEmpty(Mono.error(new IllegalArgumentException("Missing target account")))
                .flatMap(dst -> {
                    dst.setBalance(dst.getBalance() + amount);
                    return repo.save(dst);
                })
                .thenReturn("Transferred $" + amount + " from " + fromAcc + " to " + toAcc);
    }
}

@RestController
@RequestMapping("/api/v1/r2dbc-accounts")
public class R2dbcAccountDemo implements CommandLineRunner {
    private final CustomerAccountRepo repo;
    private final ReactiveTransferService transferService;

    public R2dbcAccountDemo(CustomerAccountRepo repo, ReactiveTransferService transferService) {
        this.repo = repo;
        this.transferService = transferService;
    }

    @Override
    public void run(String... args) {
        repo.findByAccountNumber("ACC-1")
                .switchIfEmpty(repo.save(new CustomerAccount("ACC-1", 500.0)))
                .then(repo.findByAccountNumber("ACC-2")
                        .switchIfEmpty(repo.save(new CustomerAccount("ACC-2", 100.0))))
                .block(); // OK only inside startup CommandLineRunner!
    }

    @GetMapping
    public Flux<CustomerAccount> list() { return repo.findAll(); }

    @PostMapping("/transfer")
    public Mono<String> transfer(@RequestParam String from, @RequestParam String to, @RequestParam double amount) {
        return transferService.transfer(from, to, amount);
    }
}
```

**Test With `curl`:**
```bash
$ curl -X POST "http://localhost:8080/api/v1/r2dbc-accounts/transfer?from=ACC-1&to=ACC-2&amount=150"
Transferred $150.0 from ACC-1 to ACC-2

$ curl -s http://localhost:8080/api/v1/r2dbc-accounts
[{"id":1,"accountNumber":"ACC-1","balance":350.0},{"id":2,"accountNumber":"ACC-2","balance":250.0}]
```

#### Section 10.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 10.2:**
> Reuse `reactive-lab`. Add `spring-boot-starter-data-r2dbc` + `r2dbc-h2` (`<scope>runtime</scope>`) to `pom.xml`, add `schema.sql`, and click Play!

**Exercise 10.2.1 — Verifying Reactive Rollback on Error**
Attempt `curl -X POST "http://localhost:8080/api/v1/r2dbc-accounts/transfer?from=ACC-1&to=UNKNOWN&amount=100"` (target missing!). Then `GET /api/v1/r2dbc-accounts` and verify `ACC-1`'s balance rolled back cleanly without losing `$100`!

**Exercise 10.2.2 — Why R2DBC Disallows Lazy Getters**
Why doesn't R2DBC let you call `order.getCustomer().getName()` lazily like JPA/Hibernate?

##### Answers — Section 10.2

<details>
<summary>Solution: Exercise 10.2.2 — No Lazy Proxies in R2DBC</summary>

Calling `order.getCustomer()` is a synchronous Java getter returning an object immediately—which would force the Netty event-loop thread to **block** on a SQL `SELECT` query! R2DBC keeps all I/O explicit and non-blocking via `Mono`/`Flux` repository methods.
</details>

---

### 10.3 Event-Driven Messaging with Spring Cloud Stream & RabbitMQ

When `order-service` places an order, it shouldn't stall waiting for `email-service` and `analytics-service` over HTTP. Instead, it drops an event into a **Message Broker (RabbitMQ)** and returns `202 Accepted` immediately!

**Spring Cloud Stream** lets you write plain Java **`Function<I, O>`** and **`Consumer<I>`** `@Bean`s while handling exchanges, queues, **Consumer Groups** (so scaled pods split work instead of duplicating!), and **Dead Letter Queues (DLQ)** for failed messages via `application.yml`!

```text
OrderController ──StreamBridge.send()──> [ Exchange: orders.exchange ]
                                                  │
                                         [ Queue (group: audit-group) ]
                                                  │
                         ┌────────────────────────┴───────────────────────┐
                         ▼                                                ▼ (after 3 retries fail)
             Consumer<OrderEvent>                             [ DLQ: orders.dlq ]
```

#### Hands-On Example: Functional Stream Processor + `StreamBridge` + RabbitMQ

##### Step 1: Launch RabbitMQ via Docker & Add Dependencies

```bash
docker run -d --name rabbitmq-lab -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management-alpine
# Management UI available at http://localhost:15672 (guest / guest)
```

```xml
<!-- Add to pom.xml (with Spring Cloud 2025.0.1 BOM + spring-boot-starter-web) -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-stream-rabbit</artifactId>
</dependency>
```

##### Step 2: Functional Consumers & `StreamBridge` Publisher

```yaml
# src/main/resources/application.yml
spring:
  cloud:
    function:
      definition: processOrder;auditOrder
    stream:
      bindings:
        orderOutput-out-0:
          destination: orders.exchange
        processOrder-in-0:
          destination: orders.exchange
          group: order-processing-group
        processOrder-out-0:
          destination: approved-orders.exchange
        auditOrder-in-0:
          destination: approved-orders.exchange
          group: audit-logging-group
      rabbit:
        bindings:
          processOrder-in-0:
            consumer:
              auto-bind-dlq: true
              max-attempts: 3
              requeue-rejected: false
              dlq-name: orders.dlq
```

```java
// File: src/main/java/com/example/streamlab/RabbitStreamDemo.java
package com.example.streamlab;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.cloud.stream.function.StreamBridge;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

import java.util.function.Consumer;
import java.util.function.Function;

record OrderEvent(String orderId, double amount, String status) {}

@Configuration
public class RabbitStreamDemo {
    private static final Logger log = LoggerFactory.getLogger(RabbitStreamDemo.class);

    @Bean
    public Function<OrderEvent, OrderEvent> processOrder() {
        return in -> {
            log.info("Processing order {}", in.orderId());
            if (in.amount() < 0) throw new IllegalArgumentException("Negative amount routed to DLQ!");
            return new OrderEvent(in.orderId(), in.amount(), "APPROVED");
        };
    }

    @Bean
    public Consumer<OrderEvent> auditOrder() {
        return event -> log.info("AUDIT LOG: {} -> {}", event.orderId(), event.status());
    }
}

@RestController
class StreamOrderController {
    private final StreamBridge streamBridge;
    StreamOrderController(StreamBridge streamBridge) { this.streamBridge = streamBridge; }

    @PostMapping("/api/v1/stream-orders")
    @ResponseStatus(HttpStatus.ACCEPTED)
    public String publish(@RequestBody OrderEvent order) {
        streamBridge.send("orderOutput-out-0", order);
        return "Queued event for order " + order.orderId();
    }
}
```

**Test With `curl`:**
```bash
$ curl -X POST http://localhost:8080/api/v1/stream-orders \
  -H "Content-Type: application/json" \
  -d '{"orderId":"ORD-501","amount":89.0,"status":"NEW"}'
```
**Expected Console Output:**
```text
INFO ... RabbitStreamDemo : Processing order ORD-501
INFO ... RabbitStreamDemo : AUDIT LOG: ORD-501 -> APPROVED
```

#### Section 10.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 10.3:**
> Start RabbitMQ (`docker run -d --name rabbitmq-lab -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management-alpine`). Create `stream-lab` on [start.spring.io](https://start.spring.io) (`Spring Web`, `Cloud Stream`, `Spring for RabbitMQ`), paste the config above, and click Play!

**Exercise 10.3.1 — Triggering Dead Letter Queue (`orders.dlq`)**
Send a "poison pill" order with `"amount": -10.0` via `POST /api/v1/stream-orders`. Watch Spring retry 3 times in your console and then open RabbitMQ UI (`http://localhost:15672`, login `guest`/`guest`) -> **Queues** to see the failed message sitting safely in **`orders.dlq`**!

**Exercise 10.3.2 — Consumer Group Role**
Why must `group: order-processing-group` be specified when scaling `stream-lab` to 3 running instances?

##### Answers — Section 10.3

<details>
<summary>Solution: Exercise 10.3.2 — Why Consumer Groups Matter</summary>

Without a shared `group`, RabbitMQ treats every instance as an anonymous independent subscriber and sends a duplicate copy of the message to *all 3 pods*. With `group: order-processing-group`, all 3 pods share one durable queue and process each order **exactly once** in competing-consumer Round-Robin fashion!
</details>

---

### 10.4 Pub/Sub Event Streaming with Apache Kafka & Reactive Kafka

While RabbitMQ removes messages after delivery, **Apache Kafka** is an **immutable, append-only distributed commit log**! Events remain stored for days or months so multiple independent systems (`Inventory`, `Analytics`, `Audit`) can read at their own speed using **Offsets**.

#### Core Kafka Concepts: Topics, Partitions, Keys & Offsets

```text
Topic: 'orders-topic' (3 Partitions)
  Partition 0: [ msg0 | msg1 | msg2 ] ──> Consumer Instance 1 (Offset = 3)
  Partition 1: [ msg0 | msg1 ]        ──> Consumer Instance 2 (Offset = 2)
  Partition 2: [ msg0 | msg1 | msg2 ] ──> Consumer Instance 3 (Offset = 3)
```

- **Partition Key (`orderId`):** Kafka hashes the key so all events for `ORD-101` always land in the **same partition** in exact chronological order!
- **4 Golden Production Rules:**
  1. Always set a meaningful Partition Key when ordering matters.
  2. Set `enable-auto-commit: false` + `ack-mode: MANUAL_IMMEDIATE`—never acknowledge an offset before DB work succeeds!
  3. Consumer count $\le$ Partition count (10 pods on 6 partitions leaves 4 pods idle!).
  4. Use `@RetryableTopic` + `@DltHandler` (Dead Letter Topic) for poison pills!

#### Hands-On Example: Complete `spring-kafka` Producer, Manual-Ack Consumer & DLT

##### Step 1: Launch Single-Node Kafka (KRaft Mode, No Zookeeper!) via Docker

```bash
docker run -d --name kafka-lab -p 9092:9092 \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1 \
  apache/kafka:3.9.0
```

##### Step 2: Add Dependency & `application.yml`

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
# src/main/resources/application.yml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
    consumer:
      group-id: order-fulfillment-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      enable-auto-commit: false
      properties:
        spring.json.trusted.packages: "*"
    listener:
      ack-mode: MANUAL_IMMEDIATE
```

##### Step 3: Producer + Consumer with Manual Ack & `@RetryableTopic` DLT

```java
// File: src/main/java/com/example/kafkalab/KafkaOrderPipeline.java
package com.example.kafkalab;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.annotation.DltHandler;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.annotation.RetryableTopic;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.support.Acknowledgment;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.messaging.handler.annotation.Payload;
import org.springframework.retry.annotation.Backoff;
import org.springframework.web.bind.annotation.*;

record OrderPlacedEvent(String orderId, double amount) {}

@RestController
@RequestMapping("/api/v1/kafka-orders")
public class KafkaOrderPipeline {
    private static final Logger log = LoggerFactory.getLogger(KafkaOrderPipeline.class);
    private static final String TOPIC = "orders-topic";

    private final KafkaTemplate<String, OrderPlacedEvent> kafkaTemplate;

    public KafkaOrderPipeline(KafkaTemplate<String, OrderPlacedEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    @PostMapping
    public String publish(@RequestBody OrderPlacedEvent event) {
        // Key = event.orderId() guarantees strict per-order partition ordering!
        kafkaTemplate.send(TOPIC, event.orderId(), event)
                .whenComplete((res, ex) -> {
                    if (ex == null) {
                        log.info("Published {} to partition={} offset={}",
                                event.orderId(),
                                res.getRecordMetadata().partition(),
                                res.getRecordMetadata().offset());
                    } else {
                        log.error("Publish failed", ex);
                    }
                });
        return "Sent to Kafka: " + event.orderId();
    }

    @RetryableTopic(attempts = "3", backoff = @Backoff(delay = 500, multiplier = 2.0))
    @KafkaListener(topics = TOPIC, groupId = "order-fulfillment-group")
    public void consume(
            @Payload OrderPlacedEvent event,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            @Header(KafkaHeaders.OFFSET) long offset,
            Acknowledgment ack) {
        log.info("Consuming order={} (partition={}, offset={})", event.orderId(), partition, offset);
        if (event.amount() < 0) {
            throw new IllegalArgumentException("Negative amount -> poison pill!");
        }
        ack.acknowledge(); // Commit offset ONLY after business logic succeeds!
    }

    @DltHandler
    public void handlePoisonPill(OrderPlacedEvent event,
                                 @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
        log.error("MOVED TO DLT: order={} reason={}", event.orderId(), error);
    }
}
```

*(Need backpressure over Kafka in a WebFlux app? `reactor-kafka`'s `KafkaReceiver.receive().limitRate(50)` bounds in-flight records so slow downstream DB writes never cause `OutOfMemoryError`!)*

**Test With `curl`:**
```bash
$ curl -X POST http://localhost:8080/api/v1/kafka-orders \
  -H "Content-Type: application/json" \
  -d '{"orderId":"ORD-900","amount":125.50}'
```
**Expected Console Output:**
```text
INFO ... KafkaOrderPipeline : Published ORD-900 to partition=0 offset=0
INFO ... KafkaOrderPipeline : Consuming order=ORD-900 (partition=0, offset=0)
```

#### Section 10.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 10.4:**
> Start Kafka (`docker run -d --name kafka-lab ... apache/kafka:3.9.0`). Create `kafka-lab` on [start.spring.io](https://start.spring.io) (`Spring Web`, `Spring for Apache Kafka`), run `KafkaLabApplication`, and publish JSON events via `curl`!

**Exercise 10.4.1 — Triggering `@RetryableTopic` & `@DltHandler`**
Send `{"orderId":"BAD-1","amount":-50}` to `POST /api/v1/kafka-orders` and watch your console logs execute 3 backoff retries before printing `MOVED TO DLT: order=BAD-1`!

**Exercise 10.4.2 — Second Independent Consumer Group**
Add a second `@KafkaListener(topics = "orders-topic", groupId = "analytics-group")` method inside `KafkaOrderPipeline`. Publish one valid order and confirm **both** `order-fulfillment-group` AND `analytics-group` independently receive the exact same event!

##### Answers — Section 10.4

<details>
<summary>Solution: Exercise 10.4.2 — Independent Pub/Sub Analytics Group</summary>

```java
@KafkaListener(topics = "orders-topic", groupId = "analytics-group")
public void consumeForAnalytics(@Payload OrderPlacedEvent event, Acknowledgment ack) {
    log.info("[ANALYTICS GROUP] Counted order={} amount=${}", event.orderId(), event.amount());
    ack.acknowledge();
}
```
Because `analytics-group` has its own independent Kafka offset tracker, both consumer groups receive every message!
</details>

---

# Part 4: Migrations & Mastery

When joining an established engineering team, you will often maintain or upgrade legacy Spring Boot 2.x services—and debug subtle production pitfalls across all layers.

---

## Chapter 11: Upgrading from Spring Boot 2.x to Spring Boot 3.x

Spring Boot 3 represents the biggest ecosystem shift since Spring Boot 1.0. Knowing how to migrate legacy codebases cleanly without breaking production is a hallmark of senior Java engineers.

---

### 11.1 Spring Boot 3 Milestones, Java 17/21 & `javax.*` to `jakarta.*` Migration

#### What Changed at the Foundation?

```text
+-----------------------------------------------------------------------------+
|                        SPRING BOOT 2.x  ===>  SPRING BOOT 3.x               |
+-----------------------------------------------------------------------------+
|  Java 8 / 11           ===>  Java 17+ Baseline (Java 21/25 fully supported) |
|  javax.* Enterprise    ===>  jakarta.* (Servlet, JPA, Validation, Annots)   |
|  Security 5 Adapter    ===>  Security 6 Bean + Lambda DSL                   |
|  Spring Cloud Sleuth   ===>  Micrometer Tracing (Zipkin / OpenTelemetry)    |
|  Springfox Swagger     ===>  SpringDoc OpenAPI v2 (2.x)                     |
+-----------------------------------------------------------------------------+
```

#### Why `javax.*` Became `jakarta.*`

When Oracle transferred Java EE to the Eclipse Foundation, Oracle kept the `javax.*` trademark. Every enterprise Java EE specification was legally renamed to **`jakarta.*`**.

| Specification | Spring Boot 2.x (Legacy) | Spring Boot 3.x (Modern Jakarta EE 10) |
| :--- | :--- | :--- |
| **Servlet API** | `javax.servlet.http.HttpServletRequest` | **`jakarta.servlet.http.HttpServletRequest`** |
| **JPA / ORM** | `javax.persistence.Entity`, `Table`, `Id` | **`jakarta.persistence.Entity`**, `Table`, `Id` |
| **Bean Validation** | `javax.validation.Valid`, `constraints.*` | **`jakarta.validation.Valid`**, `constraints.*` |
| **Lifecycle Annots** | `javax.annotation.PostConstruct` | **`jakarta.annotation.PostConstruct`** |
| **Transactions** | `javax.transaction.Transactional` | **`jakarta.transaction.Transactional`** |

> [!WARNING]
> **CRITICAL: Do NOT Replace Standard JDK `javax.*` Packages!**
> Only Java EE packages moved to `jakarta.*`. Core JDK packages like **`javax.sql.DataSource`**, **`javax.crypto.SecretKey`**, and **`javax.net.ssl.*`** stay **`javax.*`**! Running blind global Find-and-Replace `javax.` -> `jakarta.` will break your build!

#### The Third-Party Library Graveyard

- **Springfox Swagger 2 (`springfox-boot-starter`)** is dead and incompatible with Spring Boot 3. Replace it with `org.springdoc:springdoc-openapi-starter-webmvc-ui:2.10.1` (for Boot 3.5.x).
- **H2 Database:** Must be 2.1+ (Boot 3 manages the version automatically when you remove manual `<version>` overrides).

#### Section 11.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 11:**
> Open any of your Spring Boot 3 projects (`web-api-lab` or `data-lab`) in IntelliJ to practice inspections (`Cmd+Shift+F` Find in Files, `pom.xml` dependency checks).

**Exercise 11.1.1 — Spot the Illegal `jakarta.*` Migration**
A teammate ran global Find-and-Replace `javax.` -> `jakarta.` across a Spring Boot 3 project. Look at these four imports and identify the **two** that will fail to compile and must stay `javax.*`:
1. `import jakarta.persistence.Entity;`
2. `import jakarta.sql.DataSource;`
3. `import jakarta.validation.Valid;`
4. `import jakarta.crypto.SecretKey;`

**Exercise 11.1.2 — Replacing Springfox Dependency**
In a legacy `pom.xml`, you find `io.springfox:springfox-boot-starter:3.0.0`. What exact Maven dependency replaces it for Spring Boot 3.5.x?

##### Answers — Section 11.1

<details>
<summary>Solution: Exercise 11.1.1 & 11.1.2 — Namespace Triage & SpringDoc</summary>

1. **`jakarta.sql.DataSource`** and **`jakarta.crypto.SecretKey`** are **WRONG**—they belong to the core Java SE standard library (`javax.sql.DataSource` and `javax.crypto.SecretKey`) and never moved to `jakarta.*`!
2. Replace Springfox with:
   ```xml
   <dependency>
       <groupId>org.springdoc</groupId>
       <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
       <version>2.10.1</version>
   </dependency>
   ```
</details>

---

### 11.2 Spring Security 6, Hibernate 6, Micrometer & Boot 3.1–3.5 Roadmap

#### 1. Migrating Spring Security 5 -> Security 6

| Spring Boot 2.x (Deleted!) | Spring Boot 3.x (Modern Replacement) |
| :--- | :--- |
| `extends WebSecurityConfigurerAdapter` | `@Bean SecurityFilterChain securityFilterChain(HttpSecurity http)` |
| `.authorizeRequests()` | **`.authorizeHttpRequests()`** |
| `.antMatchers(...)`, `.mvcMatchers(...)` | **`.requestMatchers(...)`** |
| Chained `.and()` calls | **Lambda DSL** (`auth -> auth...`) |
| `@EnableGlobalMethodSecurity` | **`@EnableMethodSecurity`** |

```java
// BEFORE (Spring Boot 2.x — fails to compile in Boot 3):
// http.csrf().disable().authorizeRequests().antMatchers("/public/**").permitAll().anyRequest().authenticated();

// AFTER (Spring Boot 3.x Lambda DSL):
http
    .csrf(AbstractHttpConfigurer::disable)
    .authorizeHttpRequests(auth -> auth
        .requestMatchers("/public/**").permitAll()
        .anyRequest().authenticated()
    );
```

#### 2. Hibernate 6 & Tracing Breaking Changes

- **Hibernate 6 Strict Types:** `SELECT COUNT(u) ...` strictly returns `Long` (not `Integer` or `BigInteger`). If migrating legacy auto-sequences, set `spring.jpa.properties.hibernate.id.db_structure_naming_strategy: legacy`.
- **Spring Cloud Sleuth Removed:** `spring-cloud-starter-sleuth` does not exist for Boot 3! Replace it with `io.micrometer:micrometer-tracing-bridge-brave` and rename `spring.sleuth.sampler.probability` -> `management.tracing.sampling.probability`.

#### 3. Spring Boot 3.x Feature Roadmap

```text
  Boot 3.0 (Nov 2022) -> Java 17+, jakarta.*, Security 6, ProblemDetail RFC 7807, Native AOT
  Boot 3.1 (May 2023) -> @ServiceConnection (Testcontainers), spring-boot-docker-compose
  Boot 3.2 (Nov 2023) -> RestClient, JdbcClient, Java 21 Virtual Threads
  Boot 3.3–3.5 (2024–25)-> Class Data Sharing (CDS), Structured JSON Logging, @MockitoBean, Java 25 support
```

#### Section 11.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 11.2:**
> Reuse `security-lab` in IntelliJ to verify your refactored Lambda DSL compiles cleanly.

**Exercise 11.2.1 — Refactoring Legacy Security 5 Config**
Convert this Spring Boot 2.x snippet into valid Spring Boot 3.x code:
```java
http.csrf().disable()
    .authorizeRequests()
    .antMatchers(HttpMethod.GET, "/api/**").hasRole("USER")
    .anyRequest().authenticated();
```

**Exercise 11.2.2 — Diagnosing Missing Sleuth Dependency**
A developer bumps `<parent>` to Spring Boot `3.5.16` and Maven fails with `Could not find artifact org.springframework.cloud:spring-cloud-starter-sleuth`. What should they replace it with in `pom.xml` and `application.yml`?

##### Answers — Section 11.2

<details>
<summary>Solution: Exercise 11.2.1 & 11.2.2 — Security 6 Refactor & Micrometer Tracing</summary>

```java
// 11.2.1
http
    .csrf(AbstractHttpConfigurer::disable)
    .authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.GET, "/api/**").hasRole("USER")
        .anyRequest().authenticated()
    );
```

**11.2.2:** Remove `spring-cloud-starter-sleuth`, add `io.micrometer:micrometer-tracing-bridge-brave` (+ `io.zipkin.reporter2:zipkin-reporter-brave`), and update `spring.sleuth.sampler.probability` to `management.tracing.sampling.probability: 1.0`.
</details>

---

### 11.3 Automated Migration with OpenRewrite & The 10-Step Upgrade Playbook

Why edit 400 `javax.*` imports by hand when **OpenRewrite** parses your Java AST (Abstract Syntax Tree) and rewrites imports, POMs, and deprecated patterns automatically?

#### Running OpenRewrite in Maven

Add the plugin temporarily to `pom.xml` (or run via Maven CLI):

```xml
<plugin>
    <groupId>org.openrewrite.maven</groupId>
    <artifactId>rewrite-maven-plugin</artifactId>
    <version>5.43.0</version>
    <configuration>
        <activeRecipes>
            <recipe>org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_3</recipe>
        </activeRecipes>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>org.openrewrite.recipe</groupId>
            <artifactId>rewrite-spring</artifactId>
            <version>5.22.0</version>
        </dependency>
    </dependencies>
</plugin>
```

Preview changes safely without editing files (`mvn rewrite:dryRun` -> inspect `target/rewrite/patch.diff`), then apply (`mvn rewrite:run`).

#### The 10-Step Production Upgrade Playbook

```text
[ ] 1. Upgrade to the latest Spring Boot 2.7.x patch first (fix deprecation warnings).
[ ] 2. Upgrade JDK to Java 17 LTS or 21 LTS and verify all tests pass on Boot 2.7.
[ ] 3. Add temporary `spring-boot-properties-migrator` to flag removed config keys.
[ ] 4. Audit 3rd-party dependencies for Jakarta EE 10 compatibility (replace Springfox!).
[ ] 5. Run OpenRewrite (`mvn rewrite:dryRun`, review diff, then `mvn rewrite:run`).
[ ] 6. Migrate Sleuth -> Micrometer Tracing (`management.tracing.*`).
[ ] 7. Refactor Spring Security -> `@Bean SecurityFilterChain` Lambda DSL.
[ ] 8. Verify Hibernate 6 JPQL queries and strict return types (`COUNT` -> `Long`).
[ ] 9. Remove temporary `spring-boot-properties-migrator` & OpenRewrite plugin.
[ ] 10. Run full Testcontainers integration test suite (`./mvnw verify`)!
```

#### Section 11.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 11.3:**
> Review the OpenRewrite commands and IntelliJ Maven Tool Window (**Plugins -> rewrite -> rewrite:dryRun**) in any Maven project.

**Exercise 11.3.1 — Safe Preview Before Rewriting**
Why should you always run `mvn rewrite:dryRun` and inspect `target/rewrite/patch.diff` (on a clean Git branch!) before running `mvn rewrite:run`?

**Exercise 11.3.2 — Why `spring-boot-properties-migrator` Is Temporary**
What does `spring-boot-properties-migrator` do at startup, and why does Step 9 of the playbook tell you to delete it from `pom.xml` before shipping to production?

##### Answers — Section 11.3

<details>
<summary>Solution: Exercise 11.3.1 & 11.3.2 — OpenRewrite & Properties Migrator</summary>

1. `dryRun` produces a reviewable Git-style `patch.diff` without modifying files, letting you catch any unintended recipe edits before committing changes.
2. `spring-boot-properties-migrator` scans your `application.yml` on boot, logs `[WARN]`/`[ERROR]` pointing out old Boot 2.x keys and auto-maps them temporarily. Keeping it in production adds startup overhead and masks broken keys instead of letting you clean up `application.yml` permanently!
</details>

---

## Chapter 12: Mastery Review, Debugging Challenges & Cumulative Capstones

Congratulations on reaching the final chapter! Test your end-to-end engineering judgment across architectural concept checks, real-world production debugging traps, and four complete cumulative Capstone projects you can build and run in IntelliJ IDEA.

---

### 12.1 Conceptual & Architectural Review Questions

Attempt each question before opening `<details>`!

**Q1. Inversion of Control vs. Dependency Injection**
What is the fundamental distinction between IoC and DI?
<details>
<summary>Answer Q1</summary>
**IoC** is the overarching principle where an external container controls creating and wiring objects instead of your code calling `new`. **DI** is the specific mechanism (passing dependencies into constructors/setters) used to implement IoC.
</details>

**Q2. Constructor Injection vs. Field Injection**
Why does the Spring team discourage `@Autowired` on private fields?
<details>
<summary>Answer Q2</summary>
Constructor injection enables `final` immutable fields, plain zero-Spring unit testing (`new OrderService(mockRepo)`), explicit dependency contracts, and fail-fast circular dependency detection on startup.
</details>

**Q3. Singleton Beans Injecting Prototype Beans**
What happens when a singleton bean injects a prototype bean via its constructor, and how do you fix it?
<details>
<summary>Answer Q3</summary>
The singleton's constructor runs only once at startup, trapping that single prototype instance forever! Fix it by injecting `ObjectProvider<MyPrototype>` and calling `provider.getObject()` whenever you need a fresh instance.
</details>

**Q4. Safe vs. Idempotent HTTP Verbs**
What is the difference between a Safe HTTP method and an Idempotent HTTP method?
<details>
<summary>Answer Q4</summary>
**Safe** (`GET`, `HEAD`) does not mutate server state. **Idempotent** (`GET`, `PUT`, `DELETE`) means calling the same request $N$ times produces the exact same end state as calling it once (`PUT`/`DELETE` mutate state, so they are idempotent *not* safe; `POST` is neither).
</details>

**Q5. Why Entities Must Never Cross the `@RestController` Boundary**
Name the three major dangers of using JPA `@Entity` classes as `@RequestBody` or return types.
<details>
<summary>Answer Q5</summary>
1. **Mass Assignment** security attacks (`isAdmin: true`). 2. **Infinite Recursion `StackOverflowError`** when Jackson serializes bidirectional `@OneToMany`/`@ManyToOne` graphs. 3. **Database Schema Coupling** breaking frontend clients whenever columns change.
</details>

**Q6. Spring Security Filter Chain vs. MVC Interceptors**
Why does Spring Security run inside Servlet Filters instead of Spring MVC `HandlerInterceptor`s?
<details>
<summary>Answer Q6</summary>
Servlet Filters execute *before* `DispatcherServlet`, rejecting unauthenticated traffic before Spring MVC parses request bodies or resolves handlers, and protecting non-MVC routes (static files, Actuator, custom servlets) uniformly.
</details>

**Q7. Disabling CSRF in Stateless JWT APIs**
Why is `.csrf(AbstractHttpConfigurer::disable)` safe for stateless Bearer-token REST APIs?
<details>
<summary>Answer Q7</summary>
CSRF relies on browsers automatically attaching session cookies (`JSESSIONID`) across sites. Browsers never attach custom `Authorization: Bearer ...` headers automatically to cross-origin requests.
</details>

**Q8. The JPA N+1 Problem**
What causes N+1 queries and what are the three primary fixes?
<details>
<summary>Answer Q8</summary>
Loading $N$ parents in 1 query and then lazily accessing a child collection inside a loop fires $N$ extra SQL queries. Fix with `JOIN FETCH`, `@EntityGraph`, or `hibernate.default_batch_fetch_size` (which also works cleanly with `Pageable`!).
</details>

**Q9. `@Transactional` Checked Exception & Self-Invocation Traps**
What are the two most common reasons `@Transactional` silently fails to roll back?
<details>
<summary>Answer Q9</summary>
1. Throwing a **checked exception** without `@Transactional(rollbackFor = Exception.class)`. 2. Calling a `@Transactional` method via `this.method()` inside the **same class**, bypassing Spring's AOP proxy.
</details>

**Q10. Cache Stampede Mitigation**
What is a Cache Stampede (Thundering Herd) and how do you mitigate it?
<details>
<summary>Answer Q10</summary>
When a hot Redis key expires, hundreds of concurrent requests miss the cache simultaneously and slam the DB. Mitigate with single-flight distributed locking (`setIfAbsent` / `SETNX`), jittered TTLs, or background pre-warming.
</details>

---

### 12.2 Code Pitfall & Debugging Challenges

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 12.2:**
> Inspect each buggy snippet below, diagnose what fails in production before opening the solution, and verify inside your `web-api-lab` / `data-lab` / `security-lab` IntelliJ project!

#### Challenge 12.2.1 — The Ignored Validation Rules

```java
@PostMapping("/api/v1/orders")
public ResponseEntity<OrderDto> placeOrder(@RequestBody CreateOrderRequest req) {
    return ResponseEntity.ok(orderService.createOrder(req));
}
public record CreateOrderRequest(@NotBlank String email, @Positive int quantity) {}
```
*Bug:* Posting `{"email":"","quantity":-5}` still executes `orderService.createOrder(req)` with `200 OK`! Why, and what's the 1-word fix?

<details>
<summary>Solution: Challenge 12.2.1</summary>

Missing **`@Valid`** before `@RequestBody`! Fix: `placeOrder(@Valid @RequestBody CreateOrderRequest req)`.
</details>

#### Challenge 12.2.2 — The Ignored Transaction Rollback

```java
@Service
public class UserRegService {
    public void register(UserDto dto) {
        this.saveWithAudit(dto);
    }
    @Transactional(rollbackFor = Exception.class)
    public void saveWithAudit(UserDto dto) {
        userRepo.save(new User(dto.email()));
        throw new IllegalStateException("Blocked domain!");
    }
}
```
*Bug:* Even though `IllegalStateException` is thrown, the `User` remains saved in PostgreSQL! Why?

<details>
<summary>Solution: Challenge 12.2.2</summary>

**AOP Self-Invocation Bypass!** Calling `this.saveWithAudit(dto)` from `register()` skips Spring's transaction proxy. Put `@Transactional(rollbackFor = Exception.class)` directly on `register()` (or extract `saveWithAudit` into another Spring bean).
</details>

#### Challenge 12.2.3 — The Collection `EAGER` Explosion

```java
@Entity
public class Customer {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @OneToMany(mappedBy = "customer", fetch = FetchType.EAGER)
    private List<Order> orders = new ArrayList<>();
}
```
*Bug:* Fetching 500 customers just to list their names stalls the server for 8 seconds! Fix it!

<details>
<summary>Solution: Challenge 12.2.3</summary>

Never put `FetchType.EAGER` on collections (`@OneToMany`)! Change to **`fetch = FetchType.LAZY`**, and when you explicitly need orders, load them via `JOIN FETCH`, `@EntityGraph`, or DTO projections.
</details>

#### Challenge 12.2.4 — The `403` on Every `POST` in Stateless Security

```java
@Bean
SecurityFilterChain chain(HttpSecurity http) throws Exception {
    return http
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
        .build();
}
```
*Bug:* `GET` with a valid Bearer JWT returns `200 OK`, while `POST` with the exact same valid JWT returns `403 Forbidden`! Why?

<details>
<summary>Solution: Challenge 12.2.4</summary>

Spring Security enables **CSRF protection by default**! Because this API is stateless with Bearer tokens (no CSRF token submitted), add **`.csrf(AbstractHttpConfigurer::disable)`**!
</details>

---

### 12.3 Comprehensive Cumulative Capstone Projects

Put everything together in IntelliJ IDEA with these four self-contained mini-applications!

#### Capstone 1: Order Processing API (JPA + Validation + RFC 7807 + Security)

> **IntelliJ Setup:** Create `capstone-orders` on [start.spring.io](https://start.spring.io) (`Java 21`, `Spring Boot 3.5.x`) with **Spring Web**, **Validation**, **Spring Data JPA**, **H2 Database** (or **PostgreSQL Driver**), and **Spring Security**.

```java
// File: src/main/java/com/example/capstone1/CapstoneOrdersApplication.java
package com.example.capstone1;

import jakarta.persistence.*;
import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.http.*;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.*;

@SpringBootApplication
public class CapstoneOrdersApplication {
    public static void main(String[] args) {
        SpringApplication.run(CapstoneOrdersApplication.class, args);
    }
}

@Entity @Table(name = "capstone_orders")
class CustomerOrder {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String orderNumber;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<OrderLine> items = new ArrayList<>();

    protected CustomerOrder() {}
    public CustomerOrder(String orderNumber) { this.orderNumber = orderNumber; }
    public void addItem(String sku, int qty, double price) { items.add(new OrderLine(sku, qty, price, this)); }
    public Long getId() { return id; }
    public String getOrderNumber() { return orderNumber; }
    public List<OrderLine> getItems() { return items; }
}

@Entity @Table(name = "capstone_order_lines")
class OrderLine {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String sku;
    private int quantity;
    private double price;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "order_id", nullable = false)
    private CustomerOrder order;

    protected OrderLine() {}
    public OrderLine(String sku, int quantity, double price, CustomerOrder order) {
        this.sku = sku; this.quantity = quantity; this.price = price; this.order = order;
    }
}

record OrderItemReq(@NotBlank String sku, @Min(1) int quantity, @Positive double price) {}
record CreateOrderReq(@NotBlank String orderNumber, @NotEmpty @Valid List<OrderItemReq> items) {}
record OrderResp(Long id, String orderNumber, int itemCount, double totalAmount) {}

interface CustomerOrderRepo extends JpaRepository<CustomerOrder, Long> {}

@Service
class CustomerOrderService {
    private final CustomerOrderRepo repo;
    CustomerOrderService(CustomerOrderRepo repo) { this.repo = repo; }

    @Transactional(rollbackFor = Exception.class)
    public OrderResp create(CreateOrderReq req) {
        CustomerOrder order = new CustomerOrder(req.orderNumber());
        req.items().forEach(i -> order.addItem(i.sku(), i.quantity(), i.price()));
        CustomerOrder saved = repo.save(order);
        double total = req.items().stream().mapToDouble(i -> i.price() * i.quantity()).sum();
        return new OrderResp(saved.getId(), saved.getOrderNumber(), saved.getItems().size(), total);
    }
}

@RestController
@RequestMapping("/api/v1/orders")
class CustomerOrderController {
    private final CustomerOrderService service;
    CustomerOrderController(CustomerOrderService service) { this.service = service; }

    @PostMapping
    public ResponseEntity<OrderResp> create(@Valid @RequestBody CreateOrderReq req) {
        OrderResp resp = service.create(req);
        URI loc = ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(resp.id()).toUri();
        return ResponseEntity.created(loc).body(resp);
    }
}

@RestControllerAdvice
class OrderErrorHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail onValidation(MethodArgumentNotValidException ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        Map<String, String> errs = new HashMap<>();
        for (FieldError fe : ex.getBindingResult().getFieldErrors()) errs.put(fe.getField(), fe.getDefaultMessage());
        p.setProperty("invalidParams", errs);
        return p;
    }
}

@Configuration
class CapstoneSecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http.csrf(AbstractHttpConfigurer::disable)
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(a -> a.anyRequest().permitAll())
                .build();
    }
}
```

**Verify with `curl`:**
```bash
$ curl -i -X POST http://localhost:8080/api/v1/orders \
  -H "Content-Type: application/json" \
  -d '{"orderNumber":"ORD-1","items":[{"sku":"KB-1","quantity":2,"price":50.0}]}'
```

---

#### Capstone 2: Cached Product Catalog with Redis Stampede Guard

> **IntelliJ Setup:** Start Redis (`docker run -d --name redis-lab -p 6379:6379 redis:7.2-alpine`). Reuse `nosql-cache-lab` or create a new project with **Spring Web**, **Spring Data Redis**, and **Cache Abstraction**.

```java
// File: src/main/java/com/example/capstone2/CachedCatalogService.java
package com.example.capstone2;

import org.springframework.cache.annotation.*;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.*;

import java.time.Duration;

class CatalogItem {
    private Long id;
    private String name;
    private double price;

    public CatalogItem() {}
    public CatalogItem(Long id, String name, double price) {
        this.id = id; this.name = name; this.price = price;
    }
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }
}

@Service
public class CachedCatalogService {
    private final StringRedisTemplate redis;
    public CachedCatalogService(StringRedisTemplate redis) { this.redis = redis; }

    @Cacheable(value = "products", key = "#id", unless = "#result == null")
    public CatalogItem getById(Long id) {
        try { Thread.sleep(250); } catch (InterruptedException ignored) {}
        return new CatalogItem(id, "Mechanical Keyboard Pro", 149.99);
    }

    @CacheEvict(value = "products", allEntries = true)
    public void purgeAll() {}

    public String getHotBannerWithStampedeGuard(String id) {
        String key = "banner:" + id;
        String cached = redis.opsForValue().get(key);
        if (cached != null) return cached;

        String lockKey = "lock:" + key;
        if (Boolean.TRUE.equals(redis.opsForValue().setIfAbsent(lockKey, "1", Duration.ofSeconds(5)))) {
            try {
                String fresh = "Banner Content #" + id;
                redis.opsForValue().set(key, fresh, Duration.ofMinutes(15));
                return fresh;
            } finally {
                redis.delete(lockKey);
            }
        }
        try { Thread.sleep(60); } catch (InterruptedException ignored) {}
        return redis.opsForValue().get(key);
    }
}
```

---

#### Capstone 3: Resilient Payment Client With `@CircuitBreaker` & WireMock Test

> **IntelliJ Setup:** Reuse `resilience-lab` (`Spring Web`, `Resilience4j`, `spring-boot-starter-aop`), add `org.wiremock:wiremock-standalone:3.9.1` (`<scope>test</scope>`), and run the WireMock test with IntelliJ's Play button!

```java
// File: src/main/java/com/example/capstone3/ResilientPaymentClient.java
package com.example.capstone3;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

record PaymentAuthResp(String transactionId, String status) {}
record PaymentAuthReq(String accountId, double amount) {}

@Service
public class ResilientPaymentClient {
    private final RestClient restClient;

    public ResilientPaymentClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("http://localhost:8089").build();
    }

    @CircuitBreaker(name = "paymentGateway", fallbackMethod = "fallbackAuth")
    public PaymentAuthResp authorize(String accountId, double amount) {
        return restClient.post()
                .uri("/api/v1/payments/authorize")
                .body(new PaymentAuthReq(accountId, amount))
                .retrieve()
                .body(PaymentAuthResp.class);
    }

    public PaymentAuthResp fallbackAuth(String accountId, double amount, Throwable t) {
        return new PaymentAuthResp("PENDING-REVIEW", "QUEUED_DUE_TO_GATEWAY_OUTAGE");
    }
}
```

```java
// File: src/test/java/com/example/capstone3/ResilientPaymentClientTest.java
package com.example.capstone3;

import com.github.tomakehurst.wiremock.junit5.WireMockTest;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
@WireMockTest(httpPort = 8089)
class ResilientPaymentClientTest {

    @Autowired private ResilientPaymentClient client;

    @Test
    void returnsApprovedWhenGatewayHealthy() {
        stubFor(post(urlEqualTo("/api/v1/payments/authorize"))
                .willReturn(aResponse().withHeader("Content-Type", "application/json")
                        .withStatus(200)
                        .withBody("""
                                {"transactionId":"TXN-987","status":"APPROVED"}
                                """)));

        var resp = client.authorize("ACC-1", 99.0);
        assertEquals("APPROVED", resp.status());
    }

    @Test
    void triggersFallbackWhenGatewayReturns500() {
        stubFor(post(urlEqualTo("/api/v1/payments/authorize"))
                .willReturn(aResponse().withStatus(500)));

        var resp = client.authorize("ACC-1", 99.0);
        assertEquals("QUEUED_DUE_TO_GATEWAY_OUTAGE", resp.status());
    }
}
```

---

#### Capstone 4: Reactive IoT Telemetry SSE Pipeline With WebFlux

> **IntelliJ Setup:** Reuse `reactive-lab` (`Spring Reactive Web`), run it in IntelliJ, and stream live readings via `curl -N http://localhost:8080/api/v1/telemetry/stream/DEV-1`.

```java
// File: src/main/java/com/example/capstone4/DeviceTelemetryController.java
package com.example.capstone4;

import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Flux;

import java.time.Duration;
import java.time.Instant;
import java.util.concurrent.ThreadLocalRandom;

record DeviceTelemetry(String deviceId, double voltage, double temperature, Instant timestamp) {}

@RestController
@RequestMapping("/api/v1/telemetry")
public class DeviceTelemetryController {

    @GetMapping(value = "/stream/{deviceId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<DeviceTelemetry> stream(@PathVariable String deviceId) {
        return Flux.interval(Duration.ofSeconds(1))
                .map(tick -> new DeviceTelemetry(
                        deviceId,
                        12.0 + (ThreadLocalRandom.current().nextDouble() * 0.4 - 0.2),
                        45.0 + (ThreadLocalRandom.current().nextDouble() * 2.0 - 1.0),
                        Instant.now()
                ))
                .onBackpressureDrop();
    }
}
```
