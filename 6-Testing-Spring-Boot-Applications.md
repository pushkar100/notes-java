# Testing Spring Boot Applications: From Unit to Integration and End-to-End (E2E)

> **A complete, beginner-to-hero, hands-on testing guide for Java 21+ and Spring Boot `3.5.x`. Start with zero-Spring JUnit 5 + AssertJ fundamentals, master Mockito unit isolation, slice-test Web/JSON/JPA layers cleanly, and finish with real-PostgreSQL Testcontainers E2E suites and fast Maven CI pipelines.**

### Target Environment & How to Use This Guide

* **Target Stack:** Java 21 LTS (compatible with Java 17–25), Spring Boot `3.5.x`, JUnit 5, AssertJ, Mockito, Spring Test (`MockMvc`, `TestRestTemplate`), Testcontainers, WireMock, Maven `3.9+`, and IntelliJ IDEA.
* **Progressive Flow:** Concepts build strictly one on top of another—you learn JUnit 5 and AssertJ *before* using them in Mockito tests, Mockito *before* Spring test slices, and test slices *before* full Docker E2E tests.
* **Hands-On Promise:** Every section includes complete runnable code, exact file paths, ASCII visual diagrams, expected JUnit/Maven console outputs, and **2 to 3 exercises** with **IntelliJ IDEA minimal setup steps** and hidden answers at the end of the section.

```text
Your Zero-to-Hero Testing Journey:
================================================================================
[ Ch 0: JUnit 5 & AssertJ ]         Zero-Spring tests, AAA rhythm, fluent assertions
              │
              ▼
[ Ch 1: Mockito Unit Tests ]        @Mock, @InjectMocks, Stubbing, Verify, ~5ms speed
              │
              ▼
[ Ch 2: Sample App (Product Store) ] Runnable Spring Boot 3 app we'll test thoroughly
              │
              ▼
[ Ch 3: Test Slices ]               @JsonTest, @WebMvcTest (MockMvc), Security, @DataJpaTest
              │
              ▼
[ Ch 4: Full E2E & Real Systems ]   RANDOM_PORT, Testcontainers (@ServiceConnection), WireMock
              │
              ▼
[ Ch 5: Pro Mastery & Maven CI ]    Context Caching Trap, Surefire (*Test) vs Failsafe (*IT)
================================================================================
```

---

## Master Table of Contents

- [**Chapter 0: Testing Foundations, JUnit 5 & AssertJ (Zero Spring Needed)**](#chapter-0-testing-foundations-junit-5--assertj-zero-spring-needed)
  - [0.1 Why Automated Testing Matters & The Testing Pyramid](#01-why-automated-testing-matters--the-testing-pyramid)
  - [0.2 IntelliJ Test Project Setup, `spring-boot-starter-test` & The AAA Rhythm](#02-intellij-test-project-setup-spring-boot-starter-test--the-aaa-rhythm)
  - [0.3 Fluent Assertions with AssertJ & Testing Exceptions](#03-fluent-assertions-with-assertj--testing-exceptions)
  - [0.4 Parameterized Tests with JUnit 5 (`@ParameterizedTest`)](#04-parameterized-tests-with-junit-5-parameterizedtest)
- [**Chapter 1: Pure Unit Testing with Mockito (Fast, Isolated, ~5ms)**](#chapter-1-pure-unit-testing-with-mockito-fast-isolated-5ms)
  - [1.1 Isolating Dependencies: Fakes, Stubs, Mocks & How Mockito Works](#11-isolating-dependencies-fakes-stubs-mocks--how-mockito-works)
  - [1.2 Mockito in Practice: `@Mock`, `@InjectMocks`, `verify()` & `ArgumentCaptor`](#12-mockito-in-practice-mock-injectmocks-verify--argumentcaptor)
- [**Chapter 2: Building Our Test Subject (`Product Store` App)**](#chapter-2-building-our-test-subject-product-store-app)
  - [2.1 Project Setup, Entity, DTO Records & Custom Exception](#21-project-setup-entity-dto-records--custom-exception)
  - [2.2 Repository, Service, Controller & Global Error Handler](#22-repository-service-controller--global-error-handler)
- [**Chapter 3: Integration Testing & Spring Boot Test Slices**](#chapter-3-integration-testing--spring-boot-test-slices)
  - [3.1 What Is an Integration Test? Test Slices vs. Full Context](#31-what-is-an-integration-test-test-slices-vs-full-context)
  - [3.2 Testing JSON Contracts with `@JsonTest` & `JacksonTester`](#32-testing-json-contracts-with-jsontest--jacksontester)
  - [3.3 Testing Controllers with `@WebMvcTest`, `MockMvc` & `@MockitoBean`](#33-testing-controllers-with-webmvctest-mockmvc--mockitobean)
  - [3.4 Testing Security Rules in `MockMvc` (`@WithMockUser` & JWT)](#34-testing-security-rules-in-mockmvc-withmockuser--jwt)
  - [3.5 Testing JPA Queries with `@DataJpaTest` & `TestEntityManager`](#35-testing-jpa-queries-with-datajpatest--testentitymanager)
  - [3.6 Multi-Layer Service + Database Integration Testing (`@SpringBootTest`)](#36-multi-layer-service--database-integration-testing-springboottest)
- [**Chapter 4: End-to-End (E2E) Testing & Real External Systems**](#chapter-4-end-to-end-e2e-testing--real-external-systems)
  - [4.1 Full HTTP Stack Testing: `RANDOM_PORT` & `TestRestTemplate`](#41-full-http-stack-testing-random_port--testresttemplate)
  - [4.2 Real Databases in Tests: Testcontainers & `@ServiceConnection`](#42-real-databases-in-tests-testcontainers--serviceconnection)
  - [4.3 Stubbing Downstream HTTP APIs Locally with WireMock](#43-stubbing-downstream-http-apis-locally-with-wiremock)
- [**Chapter 5: Mastery, Context Caching & Maven CI Workflows**](#chapter-5-mastery-context-caching--maven-ci-workflows)
  - [5.1 Comparison Matrix & Decision Guide](#51-comparison-matrix--decision-guide)
  - [5.2 The Spring Context Caching Gotcha (Why Test Suites Slow Down)](#52-the-spring-context-caching-gotcha-why-test-suites-slow-down)
  - [5.3 Separating Fast & Slow Tests in Maven (`mvn test` vs. `mvn verify`)](#53-separating-fast--slow-tests-in-maven-mvn-test-vs-mvn-verify)

---

## Chapter 0: Testing Foundations, JUnit 5 & AssertJ (Zero Spring Needed)

Before we load Spring Boot contexts or spin up databases in tests, let's master the foundation: why we test, how to structure any test cleanly, and how to write expressive JUnit 5 + AssertJ assertions that run in milliseconds.

---

### 0.1 Why Automated Testing Matters & The Testing Pyramid

#### Manual Testing vs. Automated Testing

When developing a Spring Boot backend, you have two ways to check if your code works:
1. **Manual Testing:** Click Run, open Postman or `curl`, type JSON payloads, inspect database rows, fix a typo, restart, and repeat everything by hand. As soon as your app hits 15 endpoints, you start skipping checks—and bugs sneak into production.
2. **Automated Testing:** Write repeatable Java test methods that execute your code, assert expected outcomes, and verify everything in seconds with one click in IntelliJ (or automatically in GitHub Actions before merging code).

#### The Testing Pyramid

Not all tests cost the same time or resources. The **Testing Pyramid** shows how to balance speed against confidence:

```text
                       /\
                      /  \
                     / E2E\         Fewest (~10%): Slowest (~5–15s), Full Tomcat + Real DB
                    /------\
                   / Sliced \       Moderate (~20%): Medium (~0.5–2s), Web/JPA Integration Slices
                  /----------\
                 / Unit Tests \     Most (~70%): Blazing Fast (~5ms), Pure JUnit + Mockito
                /--------------\
```

| Level | What It Verifies | Spring Context Booted? | Typical Speed |
| :--- | :--- | :--- | :--- |
| **Unit Test** | Single class (math, rules, `if`/`else`) with fake dependencies | **No** | `~5 ms` |
| **Sliced Integration Test** | One framework boundary (Web JSON/validation OR SQL queries) | **Partial Slice** | `~500 ms – 1.5 s` |
| **End-to-End (E2E) Test** | Full HTTP socket -> Tomcat -> Controller -> Service -> Real DB | **Full App** | `~5 s – 15 s` |

> [!TIP]
> **The Golden Rule:** Push logic tests as far down the pyramid as possible. If a discount calculation rule takes `3 ms` to verify in a plain Unit Test, never wait `10 seconds` for a Docker + Tomcat E2E test just to check `20%` off `$100`!

#### Hands-On Example: Your First `3 ms` JUnit 5 Smoke Test

Even without Spring, JUnit 5 runs right inside `src/test/java/`! Look at how tiny a complete test class is:

```java
// File: src/test/java/com/example/testinglab/SmokeMathTest.java
package com.example.testinglab;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class SmokeMathTest {

    @Test
    @DisplayName("Adding two integers returns their exact sum")
    void shouldAddTwoNumbers() {
        int result = 2 + 3;
        assertEquals(5, result);
    }
}
```

**Expected IntelliJ Test Runner Output:**
```text
✓ SmokeMathTest
  ✓ Adding two integers returns their exact sum (4 ms)

1 test passed in 4 ms
```

#### Section 0.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 0:**
> 1. On [start.spring.io](https://start.spring.io), create a project named `testing-lab`:
>    - **Project:** `Maven` | **Language:** `Java` | **Spring Boot:** `3.5.x` | **Java:** `21`
>    - **Group:** `com.example` | **Artifact:** `testing-lab`
>    - **Dependencies:** Leave empty for Chapter 0 (`spring-boot-starter-test` is included automatically in EVERY Spring Initializr project!).
> 2. Unzip and open `pom.xml` in IntelliJ IDEA (**Open as Project**).
> 3. Right-click `src/test/java/com/example/testinglab` -> **New -> Java Class** -> create `SmokeMathTest`.
> 4. Click the green **Play** icon in the left gutter next to `class SmokeMathTest`!

**Exercise 0.1.1 — Identify the Right Pyramid Layer**
For each scenario below, decide whether it belongs at the **Unit**, **Sliced Integration**, or **E2E** layer of the pyramid:
1. Checking that `applyDiscount(100.0, 20.0)` returns `80.0`.
2. Checking that `POST /api/products` rejects `"price": -5` with HTTP `400 Bad Request`.
3. Checking that a full `POST /api/products` followed by `GET /api/products/{id}` persists to PostgreSQL and survives over HTTP.

**Exercise 0.1.2 — Run a Deliberately Failing Test to Read JUnit Diagnostics**
In `SmokeMathTest`, add a second `@Test` asserting `assertEquals(10, 2 + 2)` and run it in IntelliJ. Observe the clear `expected: <10> but was: <4>` failure message, then fix it to `4` so the suite turns green!

##### Answers — Section 0.1

<details>
<summary>Solution: Exercise 0.1.1 — Testing Pyramid Classification</summary>

1. **Unit Test** (pure math/business calculation—zero HTTP or DB needed).
2. **Sliced Integration Test (Web Layer)** (verifies HTTP routing, JSON deserialization, and input validation—covered in Chapter 3).
3. **End-to-End (E2E) Test** (verifies the full HTTP socket + Tomcat + JPA + real database pipeline—covered in Chapter 4).
</details>

<details>
<summary>Solution: Exercise 0.1.2 — Observing JUnit Failure Output</summary>

IntelliJ's Run window displays a red `X` and:
```text
org.opentest4j.AssertionFailedError: 
Expected :10
Actual   :4
```
Seeing this immediately teaches you why tests act as a precise safety net whenever future code edits accidentally break behavior!
</details>

---

### 0.2 IntelliJ Test Project Setup, `spring-boot-starter-test` & The AAA Rhythm

#### What Is Inside `spring-boot-starter-test`?

When Spring Initializr builds your `pom.xml`, it automatically adds one single test starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

That single dependency quietly bundles every major Java testing tool—**none of it ships in your production JAR** because `<scope>test</scope>` keeps it strictly inside `src/test/java/`:

```text
spring-boot-starter-test
  ├── JUnit 5 (Jupiter)    -> @Test, @BeforeEach, @ParameterizedTest, test runner
  ├── Mockito              -> @Mock, @InjectMocks, stubbing & verifying dependencies
  ├── AssertJ              -> Fluent assertThat(...) assertions
  ├── Spring Test & Boot   -> @WebMvcTest, @DataJpaTest, @SpringBootTest, MockMvc
  └── JsonPath / JSONassert-> Inspecting JSON fields like $.price
```

#### Maven Folder Mirroring (`src/main` vs. `src/test`)

Notice how test classes mirror production classes in the **exact same package**:

```text
testing-lab/
├── pom.xml
└── src/
    ├── main/java/com/example/testinglab/
    │   └── DiscountMath.java           <-- Production code
    └── test/java/com/example/testinglab/
        └── DiscountMathTest.java       <-- Same package! Can even test package-private helpers!
```

#### The 3-Step Rhythm: **AAA (Arrange–Act–Assert)** / **Given–When–Then**

Every readable test follows three crystal-clear blocks separated by blank lines:

```text
+-----------------------+     +-----------------------+     +-----------------------+
|  1. GIVEN (Arrange)   | --> |   2. WHEN (Act)       | --> |   3. THEN (Assert)    |
|  Build inputs / state |     |   Call ONE method     |     |   Check exact outcome |
+-----------------------+     +-----------------------+     +-----------------------+
```

#### Hands-On Example: Testing a Standalone Class Using `@BeforeEach` & AAA

Create `DiscountMath.java` under `src/main/java/...` and `DiscountMathTest.java` under `src/test/java/...`:

```java
// File: src/main/java/com/example/testinglab/DiscountMath.java
package com.example.testinglab;

public class DiscountMath {

    public double applyPercentage(double price, double discountPercent) {
        if (price < 0) {
            throw new IllegalArgumentException("Price cannot be negative");
        }
        if (discountPercent < 0 || discountPercent > 100) {
            throw new IllegalArgumentException("Discount must be between 0 and 100");
        }
        return price - (price * (discountPercent / 100.0));
    }
}
```

```java
// File: src/test/java/com/example/testinglab/DiscountMathTest.java
package com.example.testinglab;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class DiscountMathTest {

    private DiscountMath math;

    @BeforeEach // Runs freshly BEFORE EVERY single @Test method so tests stay isolated!
    void setUp() {
        math = new DiscountMath();
    }

    @Test
    @DisplayName("20% off $100 returns $80")
    void shouldApplyTwentyPercentDiscount() {
        // GIVEN (Arrange)
        double originalPrice = 100.0;
        double discount = 20.0;

        // WHEN (Act)
        double finalPrice = math.applyPercentage(originalPrice, discount);

        // THEN (Assert)
        assertEquals(80.0, finalPrice, 0.001);
    }

    @Test
    @DisplayName("0% discount leaves original price untouched")
    void shouldKeepOriginalPriceForZeroDiscount() {
        // GIVEN
        double originalPrice = 59.95;

        // WHEN
        double finalPrice = math.applyPercentage(originalPrice, 0.0);

        // THEN
        assertEquals(59.95, finalPrice, 0.001);
    }
}
```

**Expected IntelliJ / `./mvnw test` Console Output:**
```text
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0 - in com.example.testinglab.DiscountMathTest
[INFO] BUILD SUCCESS
```

#### Section 0.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.2:**
> Reuse `testing-lab`. Create `StringSlugger.java` in `src/main/java/com/example/testinglab/` and right-click the class name in the editor -> **Go To -> Test (`Cmd+Shift+T` on Mac / `Ctrl+Shift+T` on Win)** -> **Create New Test...** -> choose **JUnit 5** -> IntelliJ automatically puts `StringSluggerTest.java` in the matching `src/test/java/...` package!

**Exercise 0.2.1 — Using IntelliJ's `Cmd+Shift+T` Shortcut & `@BeforeEach`**
Create `StringSlugger` with a method `String toSlug(String input)` that trims, lowercases, and replaces spaces with `"-"` (`"Mechanical Keyboard "` -> `"mechanical-keyboard"`). Use IntelliJ's **Go To -> Test** shortcut to generate `StringSluggerTest`, initialize `StringSlugger` in `@BeforeEach`, and write 2 AAA tests!

**Exercise 0.2.2 — Proving `@BeforeEach` Isolation**
Add a counter field `int testCounter = 0;` initialized in `setUp() { testCounter = 0; }` and incremented in two separate `@Test` methods (`testCounter++`). Verify both tests see `testCounter == 1` regardless of run order—proving `@BeforeEach` guarantees clean state!

##### Answers — Section 0.2

<details>
<summary>Solution: Exercise 0.2.1 — StringSlugger & Test</summary>

```java
// File: src/main/java/com/example/testinglab/StringSlugger.java
package com.example.testinglab;

public class StringSlugger {
    public String toSlug(String input) {
        if (input == null || input.isBlank()) return "";
        return input.trim().toLowerCase().replaceAll("\\s+", "-");
    }
}
```

```java
// File: src/test/java/com/example/testinglab/StringSluggerTest.java
package com.example.testinglab;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class StringSluggerTest {
    private StringSlugger slugger;

    @BeforeEach
    void setUp() {
        slugger = new StringSlugger();
    }

    @Test
    void convertsSpacesAndUppercaseToHyphenatedSlug() {
        // GIVEN
        String raw = "  Mechanical Keyboard Pro ";
        // WHEN
        String slug = slugger.toSlug(raw);
        // THEN
        assertEquals("mechanical-keyboard-pro", slug);
    }

    @Test
    void blankInputReturnsEmptySlug() {
        assertEquals("", slugger.toSlug("   "));
    }
}
```
</details>

<details>
<summary>Solution: Exercise 0.2.2 — Independent State via @BeforeEach</summary>

Because JUnit creates a fresh test-class instance per `@Test` (default `PER_METHOD` lifecycle) AND runs `@BeforeEach` before every test, mutating fields inside Test A never leaks into Test B!
</details>

---

### 0.3 Fluent Assertions with AssertJ & Testing Exceptions

Notice in Section 0.2 we had to remember the argument order in JUnit's `assertEquals(expected, actual)`—which is super easy to mix up! **AssertJ** (bundled inside `spring-boot-starter-test`) replaces clunky JUnit assertions with readable English prose and rich IDE autocomplete!

#### JUnit `assertEquals` vs. AssertJ `assertThat`

```java
// OLD JUnit style (easy to swap expected/actual; clunky list/exception checks):
assertEquals(80.0, finalPrice);
assertTrue(items.size() == 2 && items.contains("Mouse"));

// MODERN AssertJ style (import static org.assertj.core.api.Assertions.*;):
assertThat(finalPrice).isEqualTo(80.0);
assertThat(items).hasSize(2).contains("Mouse");
```

#### Testing Exceptions Cleanly with `assertThatThrownBy`

With AssertJ, verifying that bad inputs throw the exact right exception + message takes 3 readable lines:

```java
assertThatThrownBy(() -> math.applyPercentage(100.0, 150.0))
        .isInstanceOf(IllegalArgumentException.class)
        .hasMessageContaining("between 0 and 100");
```

#### Hands-On Example: AssertJ Strings, Numbers, Collections, Records & Exceptions

```java
// File: src/test/java/com/example/testinglab/AssertJShowcaseTest.java
package com.example.testinglab;

import org.junit.jupiter.api.Test;
import java.util.List;

import static org.assertj.core.api.Assertions.*;

class AssertJShowcaseTest {

    record Item(String name, double price) {}

    @Test
    void fluentAssertionsShowcase() {
        String title = "Spring Boot Testing";
        assertThat(title)
                .isNotBlank()
                .startsWith("Spring")
                .containsIgnoringCase("testing");

        List<Item> cart = List.of(
                new Item("Keyboard", 120.0),
                new Item("Mouse", 40.0)
        );

        assertThat(cart)
                .hasSize(2)
                .extracting(Item::name)
                .containsExactlyInAnyOrder("Mouse", "Keyboard");
    }

    @Test
    void exceptionAssertionShowcase() {
        DiscountMath math = new DiscountMath();

        assertThatThrownBy(() -> math.applyPercentage(100.0, -5.0))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessage("Discount must be between 0 and 100");
    }
}
```

**Expected IntelliJ Test Runner Output:**
```text
✓ AssertJShowcaseTest
  ✓ fluentAssertionsShowcase (18 ms)
  ✓ exceptionAssertionShowcase (3 ms)

2 tests passed
```

#### Section 0.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.3:**
> Reuse `testing-lab`. Add `import static org.assertj.core.api.Assertions.*;` at the top of your test file in `src/test/java/com/example/testinglab/` and click the green Play button!

**Exercise 0.3.1 — Exception Verification on `DiscountMath`**
Write two AssertJ tests in `DiscountMathTest`:
1. Assert `math.applyPercentage(-10.0, 10.0)` throws `IllegalArgumentException` with message containing `"negative"`.
2. Assert `math.applyPercentage(50.0, 20.0)` does NOT throw (`assertThatCode(() -> ...).doesNotThrowAnyException()`) and returns `40.0`.

**Exercise 0.3.2 — Extracting Fields from a List of Records**
Given `List<OrderRecord> orders = List.of(new OrderRecord("ORD-1", 50.0), new OrderRecord("ORD-2", 120.0))`, use AssertJ's `.hasSize(2)`, `.extracting(OrderRecord::id)`, and `.containsExactly("ORD-1", "ORD-2")` in one chained assertion!

##### Answers — Section 0.3

<details>
<summary>Solution: Exercise 0.3.1 & 0.3.2 — AssertJ Exceptions & Collections</summary>

```java
// File: src/test/java/com/example/testinglab/Exercise03Test.java
package com.example.testinglab;

import org.junit.jupiter.api.Test;
import java.util.List;
import static org.assertj.core.api.Assertions.*;

class Exercise03Test {

    record OrderRecord(String id, double total) {}

    @Test
    void negativePriceThrowsException() {
        DiscountMath math = new DiscountMath();
        assertThatThrownBy(() -> math.applyPercentage(-10.0, 10.0))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("negative");

        assertThatCode(() -> math.applyPercentage(50.0, 20.0))
                .doesNotThrowAnyException();
    }

    @Test
    void listExtractionAssertion() {
        List<OrderRecord> orders = List.of(
                new OrderRecord("ORD-1", 50.0),
                new OrderRecord("ORD-2", 120.0)
        );

        assertThat(orders)
                .hasSize(2)
                .extracting(OrderRecord::id)
                .containsExactly("ORD-1", "ORD-2");
    }
}
```
</details>

---

### 0.4 Parameterized Tests with JUnit 5 (`@ParameterizedTest`)

Copy-pasting 6 identical `@Test` methods that only differ by numbers creates messy test suites. JUnit 5's **`@ParameterizedTest`** runs one single test method across a table of inputs—and reports each row individually in IntelliJ!

```text
@ParameterizedTest + @CsvSource:
  Row 1: (100.0, 10.0, 90.0)  ──> ✓ Run #1 Passed
  Row 2: (100.0, 50.0, 50.0)  ──> ✓ Run #2 Passed
  Row 3: (200.0, 25.0, 150.0) ──> ✓ Run #3 Passed
```

#### Hands-On Example: Data-Driven Tests (`@CsvSource` & `@ValueSource`)

```java
// File: src/test/java/com/example/testinglab/ParameterizedDiscountTest.java
package com.example.testinglab;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.assertj.core.api.Assertions.*;

class ParameterizedDiscountTest {

    private final DiscountMath math = new DiscountMath();

    @ParameterizedTest(name = "Run {index}: ${0} with {1}% off => ${2}")
    @CsvSource({
            "100.0,  10.0,  90.0",
            "100.0,  50.0,  50.0",
            "200.0,  25.0, 150.0",
            " 50.0,   0.0,  50.0",
            " 50.0, 100.0,   0.0"
    })
    void calculatesExpectedDiscountedPrices(double price, double percent, double expected) {
        assertThat(math.applyPercentage(price, percent)).isCloseTo(expected, within(0.001));
    }

    @ParameterizedTest(name = "Invalid discount {0}% throws IllegalArgumentException")
    @ValueSource(doubles = {-1.0, -50.0, 100.1, 150.0})
    void rejectsOutOfBoundsPercentages(double invalidPercent) {
        assertThatThrownBy(() -> math.applyPercentage(100.0, invalidPercent))
                .isInstanceOf(IllegalArgumentException.class);
    }
}
```

**Expected IntelliJ Test Runner Output:**
```text
✓ ParameterizedDiscountTest
  ✓ calculatesExpectedDiscountedPrices
    ✓ Run 1: $100.0 with 10.0% off => $90.0
    ✓ Run 2: $100.0 with 50.0% off => $50.0
    ✓ Run 3: $200.0 with 25.0% off => $150.0
    ✓ Run 4: $50.0 with 0.0% off => $50.0
    ✓ Run 5: $50.0 with 100.0% off => $0.0
  ✓ rejectsOutOfBoundsPercentages
    ✓ Invalid discount -1.0% throws IllegalArgumentException
    ✓ ...
```

#### Section 0.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 0.4:**
> Reuse `testing-lab`. Note that `spring-boot-starter-test` already includes `junit-jupiter-params` (needed for `@ParameterizedTest`). Create your test class in `src/test/java/com/example/testinglab/` and click Play!

**Exercise 0.4.1 — Parameterized `StringSlugger` Test**
Using `@CsvSource`, write one `@ParameterizedTest` on `StringSlugger.toSlug()` verifying at least 4 cases (`"Hello World" -> "hello-world"`, `"  Java 21  " -> "java-21"`, `"SPRING" -> "spring"`, `"a  b" -> "a-b"`).

**Exercise 0.4.2 — Testing Null & Blank Inputs with `@NullAndEmptySource`**
JUnit 5 provides `@NullAndEmptySource` + `@ValueSource(strings = {"   ", "\t"})`. Write a `@ParameterizedTest` verifying `StringSlugger.toSlug(input)` returns `""` for `null`, `""`, `"   "`, and `"\t"`.

##### Answers — Section 0.4

<details>
<summary>Solution: Exercise 0.4.1 & 0.4.2 — Parameterized Slug Tests</summary>

```java
// File: src/test/java/com/example/testinglab/StringSluggerParamTest.java
package com.example.testinglab;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.assertj.core.api.Assertions.assertThat;

class StringSluggerParamTest {

    private final StringSlugger slugger = new StringSlugger();

    @ParameterizedTest(name = "''{0}'' -> ''{1}''")
    @CsvSource({
            "Hello World, hello-world",
            "'  Java 21  ', java-21",
            "SPRING, spring",
            "a  b, a-b"
    })
    void slugifiesValidStrings(String input, String expected) {
        assertThat(slugger.toSlug(input)).isEqualTo(expected);
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {"   ", "\t"})
    void returnsEmptyForNullOrBlank(String input) {
        assertThat(slugger.toSlug(input)).isEmpty();
    }
}
```
</details>

---

## Chapter 1: Pure Unit Testing with Mockito (Fast, Isolated, ~5ms)

Real services don't exist in a vacuum—an `OrderPricingService` collaborates with a `TaxRateClient` or a `DiscountRepository`. How do we test `OrderPricingService`'s logic in `5 ms` without calling external APIs or real databases? **Mockito.**

---

### 1.1 Isolating Dependencies: Fakes, Stubs, Mocks & How Mockito Works

#### Why True Unit Tests Never Boot Spring

A **Unit Test** verifies **one class** completely isolated from databases, networks, and Spring's container:
- No `@SpringBootTest`!
- No real PostgreSQL or HTTP sockets!
- Runs in **2–10 milliseconds**!

#### Test Double Vocabulary (Simple Definitions)

- **Fake:** A lightweight working implementation you wrote yourself (e.g., an in-memory `HashMap` repo).
- **Stub:** An object pre-programmed to return canned answers (`when(repo.findTax("US")).thenReturn(0.08)`).
- **Mock (Mockito):** A smart proxy object generated at runtime that can **both** return stubbed answers **and** record every method call so you can verify interactions (`verify(emailSender, times(1)).send(...)` or `never()`).

#### How Mockito Intercepts Calls Under the Hood

```text
  [ Unit Test ]
       │  1. when(mockTaxClient.rateFor("NY")).thenReturn(0.08)
       │     (Programs Mockito's fake proxy!)
       ▼
  [ OrderPricingService ]  (Real code under test!)
       │  2. Calls taxClient.rateFor("NY")
       ▼
  [ Mockito Proxy ]  ──3. Immediately returns 0.08 (ZERO network call!)
       │
       ▼
  [ Unit Test ]  ──4. AssertJ checks final total + verify(mockTaxClient).rateFor("NY")!
```

> [!TIP]
> **Why Constructor Injection Makes Unit Testing Effortless:**
> When `OrderPricingService` receives `TaxRateClient` through its constructor, you can pass a `@Mock` (or manual fake) directly without reflection hacks or starting Spring!

#### Hands-On Example: Pure Plain-Java Stub vs. Mockito `@Mock`

```java
// File: src/main/java/com/example/testinglab/pricing/TaxRateClient.java
package com.example.testinglab.pricing;

public interface TaxRateClient {
    double getTaxRate(String stateCode);
}
```

```java
// File: src/main/java/com/example/testinglab/pricing/OrderPricingService.java
package com.example.testinglab.pricing;

public class OrderPricingService {
    private final TaxRateClient taxClient;

    public OrderPricingService(TaxRateClient taxClient) {
        this.taxClient = taxClient;
    }

    public double calculateTotal(double subtotal, String stateCode) {
        if (subtotal <= 0) {
            throw new IllegalArgumentException("Subtotal must be positive");
        }
        double rate = taxClient.getTaxRate(stateCode);
        return subtotal + (subtotal * rate);
    }
}
```

```java
// File: src/test/java/com/example/testinglab/pricing/OrderPricingBasicTest.java
package com.example.testinglab.pricing;

import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.*;

class OrderPricingBasicTest {

    @Test
    void calculatesTotalUsingLambdaStub() {
        // Plain Java lambda stub (zero libraries needed for simple interfaces!)
        TaxRateClient stubTax = state -> state.equals("NY") ? 0.08 : 0.0;
        OrderPricingService service = new OrderPricingService(stubTax);

        double total = service.calculateTotal(100.0, "NY");

        assertThat(total).isCloseTo(108.0, within(0.001));
    }
}
```

**Expected IntelliJ Test Output:**
```text
✓ calculatesTotalUsingLambdaStub (5 ms)
```

#### Section 1.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.1:**
> Reuse `testing-lab`. Create package `com.example.testinglab.pricing` under `src/main/java` and `src/test/java`, and run `OrderPricingBasicTest` with IntelliJ's Play button.

**Exercise 1.1.1 — Testing Exception Short-Circuit with a Failing Stub**
In `OrderPricingBasicTest`, pass a stub `state -> { throw new AssertionError("Should not be called!"); }` when calling `service.calculateTotal(-10.0, "NY")`, and assert `IllegalArgumentException` is thrown! This proves `OrderPricingService` validates `subtotal` *before* calling the external tax client.

**Exercise 1.1.2 — Why `new TaxRateClientImpl()` Inside Service Breaks Isolation**
Suppose `OrderPricingService` created `private final TaxRateClient client = new LiveHttpTaxClient();` directly inside the class instead of taking `TaxRateClient` via its constructor. Explain the two reasons unit testing immediately fails.

##### Answers — Section 1.1

<details>
<summary>Solution: Exercise 1.1.1 & 1.1.2 — Failing Stub & Tight Coupling</summary>

```java
// 1.1.1
@Test
void rejectsNegativeSubtotalWithoutCallingTaxClient() {
    TaxRateClient failIfCalled = state -> { throw new AssertionError("TaxClient must NOT be called!"); };
    OrderPricingService service = new OrderPricingService(failIfCalled);

    assertThatThrownBy(() -> service.calculateTotal(-10.0, "NY"))
            .isInstanceOf(IllegalArgumentException.class)
            .hasMessageContaining("positive");
}
```
**1.1.2:** Hardcoding `new LiveHttpTaxClient()` forces every unit test to hit real external HTTP endpoints (slow, flaky, requires internet/API keys) and makes it impossible to pass controlled test rates or simulate errors!
</details>

---

### 1.2 Mockito in Practice: `@Mock`, `@InjectMocks`, `verify()` & `ArgumentCaptor`

Manual lambda stubs work for 1-method interfaces, but break down for 10-method repositories (like `JpaRepository`) or when you need to assert **whether** and **with what exact argument** a dependency was called!

#### Essential Mockito Toolkit

| Annotation / Method | Purpose |
| :--- | :--- |
| **`@ExtendWith(MockitoExtension.class)`** | Activates Mockito inside JUnit 5 (Zero Spring Context!) |
| **`@Mock`** | Creates a mock proxy of a dependency |
| **`@InjectMocks`** | Instantiates your real service and passes all `@Mock` fields into its constructor |
| **`when(mock.call()).thenReturn(val)`** | Programs stubbed return data |
| **`verify(mock, times(1)).call()`** | Asserts method was called exact number of times (`never()`, `verifyNoInteractions(mock)`) |
| **`@Captor ArgumentCaptor<T>`** | Captures the exact object created *inside* your service and passed to the mock! |

#### Hands-On Example: Complete Service Unit Test With `@Mock`, `verify()`, & `ArgumentCaptor`

```java
// File: src/main/java/com/example/testinglab/pricing/AuditTrailRepository.java
package com.example.testinglab.pricing;

public interface AuditTrailRepository {
    record AuditEntry(String stateCode, double finalTotal) {}
    void save(AuditEntry entry);
}
```

```java
// File: src/main/java/com/example/testinglab/pricing/AuditedPricingService.java
package com.example.testinglab.pricing;

public class AuditedPricingService {
    private final TaxRateClient taxClient;
    private final AuditTrailRepository auditRepo;

    public AuditedPricingService(TaxRateClient taxClient, AuditTrailRepository auditRepo) {
        this.taxClient = taxClient;
        this.auditRepo = auditRepo;
    }

    public double checkout(double subtotal, String stateCode) {
        if (subtotal <= 0) {
            throw new IllegalArgumentException("Subtotal must be positive");
        }
        double rate = taxClient.getTaxRate(stateCode);
        double total = subtotal + (subtotal * rate);
        auditRepo.save(new AuditTrailRepository.AuditEntry(stateCode.toUpperCase(), total));
        return total;
    }
}
```

```java
// File: src/test/java/com/example/testinglab/pricing/AuditedPricingServiceTest.java
package com.example.testinglab.pricing;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.Captor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class) // Pure Mockito — NO Spring Boot booted!
class AuditedPricingServiceTest {

    @Mock
    private TaxRateClient taxClient;

    @Mock
    private AuditTrailRepository auditRepo;

    @InjectMocks // Calls new AuditedPricingService(taxClient, auditRepo) automatically!
    private AuditedPricingService service;

    @Captor
    private ArgumentCaptor<AuditTrailRepository.AuditEntry> auditCaptor;

    @Test
    @DisplayName("Valid checkout calculates tax and saves uppercase state audit entry")
    void shouldCalculateAndAuditCheckout() {
        // GIVEN
        when(taxClient.getTaxRate("ca")).thenReturn(0.0825);

        // WHEN
        double total = service.checkout(100.0, "ca");

        // THEN
        assertThat(total).isCloseTo(108.25, within(0.001));

        // Capture exact AuditEntry object constructed inside service!
        verify(auditRepo, times(1)).save(auditCaptor.capture());
        AuditTrailRepository.AuditEntry saved = auditCaptor.getValue();
        assertThat(saved.stateCode()).isEqualTo("CA");
        assertThat(saved.finalTotal()).isCloseTo(108.25, within(0.001));
    }

    @Test
    @DisplayName("Negative subtotal throws exception and never touches tax or audit")
    void shouldAbortOnNegativeSubtotal() {
        // WHEN & THEN
        assertThatThrownBy(() -> service.checkout(-5.0, "ca"))
                .isInstanceOf(IllegalArgumentException.class);

        verifyNoInteractions(taxClient, auditRepo);
    }
}
```

**Expected IntelliJ Test Runner Output:**
```text
✓ AuditedPricingServiceTest
  ✓ Valid checkout calculates tax and saves uppercase state audit entry (35 ms)
  ✓ Negative subtotal throws exception and never touches tax or audit (2 ms)
```

#### Section 1.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 1.2:**
> Reuse `testing-lab`. Note that `@ExtendWith(MockitoExtension.class)` is already available via `spring-boot-starter-test`. Add `AuditedPricingServiceTest` and click Play!

**Exercise 1.2.1 — Stubbing an Exception from a Mock (`when(...).thenThrow(...)`)**
In `AuditedPricingServiceTest`, write a test where `when(taxClient.getTaxRate("ZZ")).thenThrow(new IllegalStateException("Unknown state"))`. Call `service.checkout(100.0, "ZZ")`, assert `IllegalStateException` propagates, and verify `verify(auditRepo, never()).save(any())`!

**Exercise 1.2.2 — `verify(mock, times(N))` vs. `verifyNoMoreInteractions`**
Write a test verifying that calling `service.checkout(200.0, "ny")` invokes `taxClient.getTaxRate("ny")` **exactly once** and then `verifyNoMoreInteractions(taxClient)`.

##### Answers — Section 1.2

<details>
<summary>Solution: Exercise 1.2.1 & 1.2.2 — Mock Exceptions & Strict Verification</summary>

```java
@Test
void taxClientFailurePreventsAuditSave() {
    when(taxClient.getTaxRate("ZZ")).thenThrow(new IllegalStateException("Unknown state"));

    assertThatThrownBy(() -> service.checkout(100.0, "ZZ"))
            .isInstanceOf(IllegalStateException.class)
            .hasMessage("Unknown state");

    verify(auditRepo, never()).save(any());
}

@Test
void callsTaxClientExactlyOnce() {
    when(taxClient.getTaxRate("ny")).thenReturn(0.08);
    service.checkout(200.0, "ny");

    verify(taxClient, times(1)).getTaxRate("ny");
    verifyNoMoreInteractions(taxClient);
}
```
</details>

---

## Chapter 2: Building Our Test Subject (`Product Store` App)

Now that you've mastered JUnit 5, AssertJ, and Mockito in isolation, let's build **one realistic Spring Boot 3 application (`Product Store`)** that we will test at every layer across Chapters 3, 4, and 5!

---

### 2.1 Project Setup, Entity, DTO Records & Custom Exception

#### Step 1: Dependencies (`pom.xml`)

Update your `testing-lab/pom.xml` (or generate a fresh `product-store` project on [start.spring.io](https://start.spring.io)) with **Spring Web**, **Validation**, **Spring Data JPA**, and **H2 Database** (`<scope>runtime</scope>`—fast zero-Docker default for slices, and we'll add PostgreSQL Testcontainers in Chapter 4!):

```xml
<!-- Add inside <dependencies> in pom.xml (alongside spring-boot-starter-test) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

#### Step 2: Architecture Flow of `Product Store`

```text
HTTP Client ──POST /api/products──> [ ProductController (@RestController, @Valid) ]
                                                 │  CreateProductRequest DTO
                                                 ▼
                                    [ ProductService (@Service, @Transactional) ]
                                                 │  Maps DTO <-> Product (@Entity)
                                                 ▼
                                    [ ProductRepository (JpaRepository) ]
                                                 │  SQL INSERT / SELECT
                                                 ▼
                                    [ Database (H2 in dev / Postgres in E2E) ]
```

#### Step 3: Entity, DTO Records & Exception

```java
// File: src/main/java/com/example/store/ProductStoreApplication.java
package com.example.store;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductStoreApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductStoreApplication.class, args);
    }
}
```

```java
// File: src/main/java/com/example/store/product/Product.java
package com.example.store.product;

import jakarta.persistence.*;

@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String name;

    @Column(nullable = false)
    private Double price;

    @Column(nullable = false)
    private Integer stockQuantity;

    protected Product() {}

    public Product(Long id, String name, Double price, Integer stockQuantity) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.stockQuantity = stockQuantity;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public Double getPrice() { return price; }
    public void setPrice(Double price) { this.price = price; }
    public Integer getStockQuantity() { return stockQuantity; }
    public void setStockQuantity(Integer stockQuantity) { this.stockQuantity = stockQuantity; }
}
```

```java
// File: src/main/java/com/example/store/product/CreateProductRequest.java
package com.example.store.product;

import jakarta.validation.constraints.*;

public record CreateProductRequest(
        @NotBlank(message = "Product name must not be blank")
        String name,

        @NotNull(message = "Price is required")
        @Positive(message = "Price must be strictly positive")
        Double price,

        @NotNull(message = "Stock is required")
        @PositiveOrZero(message = "Stock cannot be negative")
        Integer stockQuantity
) {}
```

```java
// File: src/main/java/com/example/store/product/ProductResponse.java
package com.example.store.product;

public record ProductResponse(Long id, String name, Double price, Integer stockQuantity) {
    public static ProductResponse fromEntity(Product p) {
        return new ProductResponse(p.getId(), p.getName(), p.getPrice(), p.getStockQuantity());
    }
}
```

```java
// File: src/main/java/com/example/store/product/ResourceNotFoundException.java
package com.example.store.product;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.NOT_FOUND)
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

#### Section 2.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 2:**
> Create a clean Spring Boot project named `product-store` (`Group: com.example`, `Artifact: product-store`, Java `21`, Spring Boot `3.5.x`) via [start.spring.io](https://start.spring.io) selecting **Spring Web**, **Validation**, **Spring Data JPA**, and **H2 Database**. Open `pom.xml` in IntelliJ and create package `com.example.store.product`.

**Exercise 2.1.1 — Unit Testing `ProductResponse.fromEntity()`**
Write a plain JUnit 5 + AssertJ test verifying `ProductResponse.fromEntity(new Product(10L, "Webcam", 89.0, 4))` maps all four fields accurately!

**Exercise 2.1.2 — Why Keep `Product` Entity Separate From `CreateProductRequest`?**
Briefly name two problems avoided by validating `CreateProductRequest` instead of putting `@RequestBody Product` directly in our controller.

##### Answers — Section 2.1

<details>
<summary>Solution: Exercise 2.1.1 & 2.1.2 — Mapper Test & DTO Separation</summary>

```java
// File: src/test/java/com/example/store/product/ProductResponseTest.java
package com.example.store.product;

import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.assertThat;

class ProductResponseTest {
    @Test
    void mapsEntityFieldsToResponseRecord() {
        Product entity = new Product(10L, "Webcam", 89.0, 4);
        ProductResponse dto = ProductResponse.fromEntity(entity);

        assertThat(dto.id()).isEqualTo(10L);
        assertThat(dto.name()).isEqualTo("Webcam");
        assertThat(dto.price()).isEqualTo(89.0);
        assertThat(dto.stockQuantity()).isEqualTo(4);
    }
}
```
**2.1.2:** Prevents mass assignment attacks (attackers injecting `id` or internal columns) and decouples external JSON contracts from database schema changes.
</details>

---

### 2.2 Repository, Service, Controller & Global Error Handler

Let's add the remaining three layers plus `application.yml`, boot the app once to confirm it runs cleanly, and write our Mockito unit test for `ProductService` using everything we learned in Chapters 0–1!

```yaml
# File: src/main/resources/application.yml
spring:
  application:
    name: product-store
  datasource:
    url: jdbc:h2:mem:storedb;MODE=PostgreSQL;DB_CLOSE_DELAY=-1
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
```

```java
// File: src/main/java/com/example/store/product/ProductRepository.java
package com.example.store.product;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;
import java.util.Optional;

public interface ProductRepository extends JpaRepository<Product, Long> {
    Optional<Product> findByNameIgnoreCase(String name);

    @Query("SELECT p FROM Product p WHERE p.stockQuantity < :threshold")
    List<Product> findLowStockProducts(@Param("threshold") int threshold);
}
```

```java
// File: src/main/java/com/example/store/product/ProductService.java
package com.example.store.product;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ProductService {

    private final ProductRepository productRepository;

    public ProductService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    @Transactional
    public ProductResponse createProduct(CreateProductRequest request) {
        productRepository.findByNameIgnoreCase(request.name())
                .ifPresent(existing -> {
                    throw new IllegalArgumentException("Product already exists with name: " + request.name());
                });

        Product saved = productRepository.save(
                new Product(null, request.name(), request.price(), request.stockQuantity()));
        return ProductResponse.fromEntity(saved);
    }

    @Transactional(readOnly = true)
    public ProductResponse getProductById(Long id) {
        Product product = productRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Product not found with id: " + id));
        return ProductResponse.fromEntity(product);
    }

    public double applyDiscount(Long id, double discountPercentage) {
        if (discountPercentage < 0 || discountPercentage > 100) {
            throw new IllegalArgumentException("Discount percentage must be between 0 and 100");
        }
        Product product = productRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Product not found with id: " + id));
        return product.getPrice() - (product.getPrice() * (discountPercentage / 100.0));
    }
}
```

```java
// File: src/main/java/com/example/store/product/ProductController.java
package com.example.store.product;

import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @PostMapping
    public ResponseEntity<ProductResponse> createProduct(@Valid @RequestBody CreateProductRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(productService.createProduct(request));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getProductById(@PathVariable Long id) {
        return ResponseEntity.ok(productService.getProductById(id));
    }

    @GetMapping("/{id}/discount")
    public ResponseEntity<Double> getDiscountedPrice(@PathVariable Long id, @RequestParam double percentage) {
        return ResponseEntity.ok(productService.applyDiscount(id, percentage));
    }
}
```

#### Smoke-Test the Running App With `curl`

Click Play on `ProductStoreApplication` in IntelliJ and verify:
```bash
$ curl -i -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Headphones","price":150.0,"stockQuantity":5}'
HTTP/1.1 201
{"id":1,"name":"Headphones","price":150.0,"stockQuantity":5}

$ curl -s "http://localhost:8080/api/products/1/discount?percentage=20"
120.0
```

#### Applying Chapter 1: Complete `ProductServiceTest` (Pure Mockito Unit Test)

```text
  ProductServiceTest ──(@Mock)──> Fake ProductRepository (Instant RAM return)
         │
         └── tests real ProductService rules in ~20ms (NO H2 or Tomcat started!)
```

```java
// File: src/test/java/com/example/store/product/ProductServiceTest.java
package com.example.store.product;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock
    private ProductRepository productRepository;

    @InjectMocks
    private ProductService productService;

    @Test
    @DisplayName("Creates product when name is unique")
    void createProduct_WhenNameUnique_SavesAndReturnsDto() {
        var req = new CreateProductRequest("Headphones", 150.0, 5);
        when(productRepository.findByNameIgnoreCase("Headphones")).thenReturn(Optional.empty());
        when(productRepository.save(any(Product.class)))
                .thenReturn(new Product(101L, "Headphones", 150.0, 5));

        ProductResponse resp = productService.createProduct(req);

        assertThat(resp.id()).isEqualTo(101L);
        assertThat(resp.name()).isEqualTo("Headphones");
        verify(productRepository).save(any(Product.class));
    }

    @Test
    @DisplayName("Rejects duplicate product name without saving")
    void createProduct_WhenDuplicateName_ThrowsAndNeverSaves() {
        var req = new CreateProductRequest("Keyboard", 100.0, 5);
        when(productRepository.findByNameIgnoreCase("Keyboard"))
                .thenReturn(Optional.of(new Product(1L, "Keyboard", 100.0, 5)));

        assertThatThrownBy(() -> productService.createProduct(req))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("already exists");

        verify(productRepository, never()).save(any());
    }

    @Test
    @DisplayName("Throws ResourceNotFoundException when ID is missing")
    void getProductById_WhenMissing_Throws404Exception() {
        when(productRepository.findById(999L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> productService.getProductById(999L))
                .isInstanceOf(ResourceNotFoundException.class);
    }
}
```

#### Section 2.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 2.2:**
> Reuse `product-store`. Run `ProductStoreApplication` to test `curl`, then stop it and run `ProductServiceTest` via IntelliJ's Play icon—notice `ProductServiceTest` finishes in milliseconds without starting H2 or Tomcat!

**Exercise 2.2.1 — Parameterized Discount Test on `ProductService`**
Add a `@ParameterizedTest` + `@CsvSource` to `ProductServiceTest` verifying `applyDiscount(1L, pct)` returns expected prices (`100.0, 10.0 -> 90.0` and `200.0, 25.0 -> 150.0`), and a test verifying invalid `120.0` triggers `verifyNoInteractions(productRepository)`.

**Exercise 2.2.2 — Adding & Unit-Testing `restockProduct(Long id, int delta)`**
Add `@Transactional public ProductResponse restock(Long id, int delta)` to `ProductService` (throwing `IllegalArgumentException` if `delta <= 0`, otherwise incrementing `stockQuantity`) and write 2 Mockito unit tests covering happy path and negative `delta`.

##### Answers — Section 2.2

<details>
<summary>Solution: Exercise 2.2.1 & 2.2.2 — Discount & Restock Unit Tests</summary>

```java
// 2.2.1 Add inside ProductServiceTest:
@org.junit.jupiter.params.ParameterizedTest
@org.junit.jupiter.params.provider.CsvSource({"100.0, 10.0, 90.0", "200.0, 25.0, 150.0"})
void applyDiscountParameterized(double price, double pct, double expected) {
    when(productRepository.findById(1L)).thenReturn(Optional.of(new Product(1L, "Item", price, 5)));
    assertThat(productService.applyDiscount(1L, pct)).isCloseTo(expected, within(0.001));
}

@Test
void applyDiscountInvalidPctSkipsRepo() {
    assertThatThrownBy(() -> productService.applyDiscount(1L, 120.0))
            .isInstanceOf(IllegalArgumentException.class);
    verifyNoInteractions(productRepository);
}
```

```java
// 2.2.2 Add to ProductService:
@Transactional
public ProductResponse restock(Long id, int delta) {
    if (delta <= 0) throw new IllegalArgumentException("Restock amount must be positive");
    Product p = productRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found with id: " + id));
    p.setStockQuantity(p.getStockQuantity() + delta);
    return ProductResponse.fromEntity(p);
}
```
</details>

---

## Chapter 3: Integration Testing & Spring Boot Test Slices

Unit tests proved our `ProductService` math and conditionals work in isolation. **But unit tests never prove:**
- Does `@PostMapping` deserialize JSON properly and trigger `@Valid`?
- Does `@Query("SELECT p FROM Product p ...")` actually compile into valid SQL?
- Does `@Transactional` save and roll back against a real database?

That is what **Integration Tests** and **Spring Boot Test Slices** answer!

---

### 3.1 What Is an Integration Test? Test Slices vs. Full Context

Instead of booting *every* bean in your whole app for every test, Spring Boot gives you **Test Slices**—mini Spring contexts that load **only the single layer** you want to verify:

```text
+-----------------------------------------------------------------------------+
|  1. @JsonTest              (~300ms) -> ONLY Jackson ObjectMapper            |
|  2. @WebMvcTest            (~600ms) -> Controller + Jackson + @Valid        |
|                                        (Services mocked via @MockitoBean)   |
|  3. @DataJpaTest           (~800ms) -> Entities + Repositories + Test DB    |
|                                        (Auto-rolls back after each @Test!)  |
|  4. @SpringBootTest        (~3-5s)  -> ALL layers wired together!           |
+-----------------------------------------------------------------------------+
```

#### Hands-On Concept Check: Viewing Loaded Beans in a Slice

Because a slice skips unrelated beans, `@WebMvcTest(ProductController.class)` will fail to start if you forget to supply `@MockitoBean ProductService`—precisely proving that `@Service` beans were intentionally excluded to keep the slice fast!

#### Section 3.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Chapter 3:**
> Reuse `product-store` (`src/test/java/com/example/store/product/`). All slice annotations (`@JsonTest`, `@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`) come pre-installed inside `spring-boot-starter-test`!

**Exercise 3.1.1 — Picking the Right Test Slice**
Match each bug to the **cheapest** test slice that catches it:
1. A typo in `@Query("SELECT p FROM Product p WHERE p.stok < :t")` (`stok` misspelled).
2. Missing `@Valid` before `@RequestBody` on a controller endpoint.
3. Wrong `@JsonProperty` field name in a Response DTO.

**Exercise 3.1.2 — Why `@WebMvcTest` Refuses to Boot Without `@MockitoBean`**
When you put `@WebMvcTest(ProductController.class)` on a test class without declaring `@MockitoBean private ProductService productService;`, Spring throws `NoSuchBeanDefinitionException: No qualifying bean of type 'ProductService' available`. Explain why!

##### Answers — Section 3.1

<details>
<summary>Solution: Exercise 3.1.1 & 3.1.2 — Slice Selection & Missing Bean</summary>

1. **Bug 1:** `@DataJpaTest` (validates JPA entities & JPQL queries against SQL immediately!).
2. **Bug 2:** `@WebMvcTest` + `MockMvc` (verifies HTTP status `400` when `@Valid` rejects bad JSON).
3. **Bug 3:** `@JsonTest` (or `@WebMvcTest`).
4. **3.1.2:** `@WebMvcTest` deliberately scans *only* web components (`@RestController`, `@ControllerAdvice`, Jackson, filters) and ignores `@Service` / `@Repository` beans. Since `ProductController`'s constructor requires `ProductService`, you must supply a mock via `@MockitoBean`!
</details>

---

### 3.2 Testing JSON Contracts with `@JsonTest` & `JacksonTester`

Before testing full controllers, **`@JsonTest`** lets you test how Jackson serializes and deserializes your DTO Records (e.g., `@JsonProperty`, `@JsonFormat`, custom date formats) in ~300ms—without loading MVC controllers or databases!

```text
  Java DTO Record  <══(JacksonTester)══>  Expected JSON String
```

#### Hands-On Example: Verifying `ProductResponse` & `CreateProductRequest` JSON Mapping

```java
// File: src/test/java/com/example/store/product/ProductJsonTest.java
package com.example.store.product;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.json.JsonTest;
import org.springframework.boot.test.json.JacksonTester;

import static org.assertj.core.api.Assertions.assertThat;

@JsonTest // Boots ONLY Jackson ObjectMapper & JacksonTester helpers!
class ProductJsonTest {

    @Autowired
    private JacksonTester<ProductResponse> responseJson;

    @Autowired
    private JacksonTester<CreateProductRequest> requestJson;

    @Test
    void serializesProductResponseCleanly() throws Exception {
        var dto = new ProductResponse(1L, "Mechanical Keyboard", 129.99, 10);

        var written = responseJson.write(dto);

        assertThat(written).extractingJsonPathNumberValue("$.id").isEqualTo(1);
        assertThat(written).extractingJsonPathStringValue("$.name").isEqualTo("Mechanical Keyboard");
        assertThat(written).extractingJsonPathNumberValue("$.price").isEqualTo(129.99);
    }

    @Test
    void deserializesCreateRequestFromJsonString() throws Exception {
        String raw = """
                {
                  "name": "USB-C Hub",
                  "price": 39.99,
                  "stockQuantity": 25
                }
                """;

        CreateProductRequest parsed = requestJson.parseObject(raw);

        assertThat(parsed.name()).isEqualTo("USB-C Hub");
        assertThat(parsed.price()).isEqualTo(39.99);
        assertThat(parsed.stockQuantity()).isEqualTo(25);
    }
}
```

**Expected IntelliJ Test Output:**
```text
✓ ProductJsonTest
  ✓ serializesProductResponseCleanly (120 ms)
  ✓ deserializesCreateRequestFromJsonString (18 ms)
```

#### Section 3.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.2:**
> Reuse `product-store`. Create `ProductJsonTest.java` under `src/test/java/com/example/store/product/` and run with IntelliJ's Play button!

**Exercise 3.2.1 — Testing `@JsonFormat` & `@JsonIgnore` in `@JsonTest`**
Create a small record `AuditEventDto(String action, @JsonIgnore String internalToken, @JsonFormat(pattern="yyyy-MM-dd", timezone="UTC") Instant occurredAt)` and write a `@JsonTest` asserting `assertThat(json.write(dto)).doesNotHaveJsonPath("$.internalToken")` and matches the formatted date string!

**Exercise 3.2.2 — Testing Snake-Case Deserialization**
Verify with `JacksonTester` that a record annotated with `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` parses `"first_name"` into `firstName()`.

##### Answers — Section 3.2

<details>
<summary>Solution: Exercise 3.2.1 & 3.2.2 — @JsonTest Assertions</summary>

```java
// File: src/test/java/com/example/store/product/AuditJsonTest.java
package com.example.store.product;

import com.fasterxml.jackson.annotation.*;
import com.fasterxml.jackson.databind.PropertyNamingStrategies;
import com.fasterxml.jackson.databind.annotation.JsonNaming;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.json.JsonTest;
import org.springframework.boot.test.json.JacksonTester;

import java.time.Instant;
import static org.assertj.core.api.Assertions.assertThat;

@JsonTest
class AuditJsonTest {

    record AuditEventDto(
            String action,
            @JsonIgnore String internalToken,
            @JsonFormat(pattern = "yyyy-MM-dd", timezone = "UTC") Instant occurredAt) {}

    @JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
    record PersonDto(String firstName) {}

    @Autowired private JacksonTester<AuditEventDto> auditJson;
    @Autowired private JacksonTester<PersonDto> personJson;

    @Test
    void omitsIgnoredFieldAndFormatsDate() throws Exception {
        var dto = new AuditEventDto("LOGIN", "secret-xyz", Instant.parse("2026-11-30T10:00:00Z"));
        var result = auditJson.write(dto);

        assertThat(result).doesNotHaveJsonPath("$.internalToken");
        assertThat(result).extractingJsonPathStringValue("$.occurredAt").isEqualTo("2026-11-30");
    }

    @Test
    void parsesSnakeCaseField() throws Exception {
        PersonDto parsed = personJson.parseObject("""
                { "first_name": "Ada" }
                """);
        assertThat(parsed.firstName()).isEqualTo("Ada");
    }
}
```
</details>

---

### 3.3 Testing Controllers with `@WebMvcTest`, `MockMvc` & `@MockitoBean`

Now let's test the real HTTP web boundary (`ProductController`) without starting Tomcat or a database!

#### How `MockMvc` Works & Quick `JsonPath` Guide

`MockMvc` feeds simulated HTTP requests directly into Spring MVC's `DispatcherServlet`. It verifies routes, `@PathVariable`/`@RequestParam` parsing, `@Valid` rejection (`400`), status codes, and JSON payloads!

```text
  mockMvc.perform(post("/api/products")...)
         │
         ▼
  [ DispatcherServlet ] ──> [ @Valid Check ] ──> [ ProductController ] ──> [ @MockitoBean Service ]
         │
         ▼
  .andExpect(status().isCreated())
  .andExpect(jsonPath("$.name").value("Bluetooth Speaker"))
```

**`JsonPath` Cheat Sheet:**
- `$`: Root JSON object/array (`$[0].id` = first item's `id` in a JSON array).
- `$.name`: Value of `"name"` field at root.
- `$.length()`: Size of JSON array.

> [!NOTE]
> **Spring Boot `3.4 / 3.5` vs. `3.2 / 3.3` Annotation Name:**
> In Spring Boot `3.4+`, **`@MockitoBean`** (`org.springframework.test.context.bean.override.mockito.MockitoBean`) replaces `@MockBean` (`org.springframework.boot.test.mock.mockito.MockBean` in 3.2/3.3). Both work identically to inject a Mockito mock into the Spring test context!

#### Hands-On Example: Full `ProductControllerTest`

```java
// File: src/test/java/com/example/store/product/ProductControllerTest.java
package com.example.store.product;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean; // Use @MockBean on Boot 3.2/3.3
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(ProductController.class) // Boots ONLY Web MVC layer!
class ProductControllerTest {

    @Autowired private MockMvc mockMvc;
    @Autowired private ObjectMapper objectMapper;

    @MockitoBean
    private ProductService productService;

    @Test
    @DisplayName("POST /api/products -> 201 Created when JSON is valid")
    void createProduct_Valid_Returns201() throws Exception {
        var req = new CreateProductRequest("Bluetooth Speaker", 79.99, 20);
        var resp = new ProductResponse(1L, "Bluetooth Speaker", 79.99, 20);
        when(productService.createProduct(any())).thenReturn(resp);

        mockMvc.perform(post("/api/products")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(req)))
                .andExpect(status().isCreated())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$.id").value(1L))
                .andExpect(jsonPath("$.name").value("Bluetooth Speaker"))
                .andExpect(jsonPath("$.price").value(79.99));
    }

    @Test
    @DisplayName("POST /api/products -> 400 Bad Request when @Valid rejects blank name/negative price")
    void createProduct_Invalid_Returns400() throws Exception {
        var badReq = new CreateProductRequest("", -10.0, 5);

        mockMvc.perform(post("/api/products")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(badReq)))
                .andExpect(status().isBadRequest());
    }

    @Test
    @DisplayName("GET /api/products/{id} -> 404 Not Found when ResourceNotFoundException thrown")
    void getProduct_Missing_Returns404() throws Exception {
        when(productService.getProductById(99L))
                .thenThrow(new ResourceNotFoundException("Product not found with id: 99"));

        mockMvc.perform(get("/api/products/99"))
                .andExpect(status().isNotFound());
    }

    @Test
    @DisplayName("GET /api/products/{id}/discount -> 200 OK with computed query param")
    void getDiscountedPrice_Returns200() throws Exception {
        when(productService.applyDiscount(eq(1L), eq(15.0))).thenReturn(85.0);

        mockMvc.perform(get("/api/products/1/discount").param("percentage", "15.0"))
                .andExpect(status().isOk())
                .andExpect(content().string("85.0"));
    }
}
```

**Expected IntelliJ Test Output:**
```text
✓ ProductControllerTest
  ✓ POST /api/products -> 201 Created when JSON is valid (210 ms)
  ✓ POST /api/products -> 400 Bad Request when @Valid rejects blank name/negative price (18 ms)
  ✓ GET /api/products/{id} -> 404 Not Found when ResourceNotFoundException thrown (11 ms)
  ✓ GET /api/products/{id}/discount -> 200 OK with computed query param (9 ms)
```

#### Section 3.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.3:**
> Reuse `product-store`. Run `ProductControllerTest` via IntelliJ's green Play icon!

**Exercise 3.3.1 — Verifying Service Is Never Called on `400 Bad Request`**
Inside `createProduct_Invalid_Returns400()`, add `verifyNoInteractions(productService);` after `mockMvc.perform(...)` to prove Spring's `@Valid` barrier stopped the bad JSON before the controller ever touched `ProductService`!

**Exercise 3.3.2 — Testing `GET /api/products/{id}` Happy Path**
Add a test stubbing `productService.getProductById(5L)` to return `new ProductResponse(5L, "Wireless Mouse", 29.99, 50)`, call `GET /api/products/5`, and assert `status().isOk()` and `jsonPath("$.stockQuantity").value(50)`.

##### Answers — Section 3.3

<details>
<summary>Solution: Exercise 3.3.1 & 3.3.2 — MockMvc Happy Path & Verify No Interactions</summary>

```java
// 3.3.1: Add at end of createProduct_Invalid_Returns400():
org.mockito.Mockito.verifyNoInteractions(productService);

// 3.3.2:
@Test
void getProduct_WhenExists_Returns200() throws Exception {
    when(productService.getProductById(5L))
            .thenReturn(new ProductResponse(5L, "Wireless Mouse", 29.99, 50));

    mockMvc.perform(get("/api/products/5"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("Wireless Mouse"))
            .andExpect(jsonPath("$.stockQuantity").value(50));
}
```
</details>

---

### 3.4 Testing Security Rules in `MockMvc` (`@WithMockUser` & JWT)

When you add `spring-boot-starter-security` to a real app, your old `@WebMvcTest` tests suddenly fail with **`401 Unauthorized`**! Why? Because Spring Security locks down every route by default!

**`spring-security-test`** solves this cleanly without booting Keycloak or hitting a login endpoint:
- **`@WithMockUser(username = "admin", roles = "ADMIN")`**: Injects a simulated authenticated user into `SecurityContextHolder` for that test!
- **`SecurityMockMvcRequestPostProcessors.jwt()`**: Simulates a validated OAuth2 JWT token inside `MockMvc`!

```text
MockMvc + @WithMockUser / .with(jwt()):
  mockMvc.perform(delete(...)) ──> [ SecurityFilterChain ] ──> Sees mock ADMIN! ──> 200 OK
  mockMvc.perform(delete(...)) ──> [ SecurityFilterChain ] ──> No user!         ──> 401 Unauthorized
```

#### Hands-On Example: Testing Secured Routes (When Security Starter Is Present)

If you add `spring-boot-starter-security` and `spring-security-test` (`<scope>test</scope>`):

```java
// File: src/test/java/com/example/store/security/SecuredEndpointTest.java
// (Requires spring-boot-starter-security + spring-security-test + SecurityConfig in project)
package com.example.store.security;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

// @Import(SecurityConfig.class) ensures @WebMvcTest loads your custom SecurityFilterChain rules!
@WebMvcTest(AdminStatsController.class)
@Import(SecurityConfig.class)
class SecuredEndpointTest {

    @Autowired private MockMvc mockMvc;

    @Test
    void anonymousUserGets401() throws Exception {
        mockMvc.perform(get("/api/admin/stats")).andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "USER")
    void regularUserGets403() throws Exception {
        mockMvc.perform(get("/api/admin/stats")).andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminGets200() throws Exception {
        mockMvc.perform(get("/api/admin/stats")).andExpect(status().isOk());
    }
}
```

> [!IMPORTANT]
> **Remember `@Import(SecurityConfig.class)` in `@WebMvcTest`!**
> `@WebMvcTest` doesn't always pick up separate `@Configuration` classes if you rely on custom beans inside them—explicitly `@Import`ing your `SecurityConfig` guarantees your exact authorization rules run during the slice test!

#### Section 3.4 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.4:**
> Add `spring-boot-starter-security` and `spring-security-test` (`<scope>test</scope>`) to a small security sandbox (or reuse `security-lab` from Chapter 6 of `5-Spring-Boot-Master-Notes.md`), create `AdminStatsController` (`GET /api/admin/stats` requiring `ROLE_ADMIN`), and run `SecuredEndpointTest`!

**Exercise 3.4.1 — Testing `@PostMapping` With CSRF Enabled vs. Disabled**
In a default Spring Security session test (CSRF enabled), calling `mockMvc.perform(post("/api/items").with(user("alice")))` fails with `403` unless `.with(csrf())` is supplied (or CSRF is disabled in `SecurityConfig` for stateless APIs). Explain why `403` happens and write the `MockMvc` call with `.with(csrf())`!

**Exercise 3.4.2 — Testing OAuth2 JWT Claims With `.with(jwt())`**
Write the `MockMvc` line using `SecurityMockMvcRequestPostProcessors.jwt()` that simulates an incoming Bearer JWT carrying authority `"ROLE_ADMIN"`.

##### Answers — Section 3.4

<details>
<summary>Solution: Exercise 3.4.1 & 3.4.2 — CSRF & Mock JWT PostProcessors</summary>

```java
// 3.4.1: For session-based apps with CSRF enabled:
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.csrf;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.user;

mockMvc.perform(post("/api/items").with(user("alice")).with(csrf()))
        .andExpect(status().isCreated());

// 3.4.2: For OAuth2 Resource Server JWT tests:
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;

mockMvc.perform(get("/api/admin/stats")
        .with(jwt().authorities(new org.springframework.security.core.authority.SimpleGrantedAuthority("ROLE_ADMIN"))))
        .andExpect(status().isOk());
```
</details>

---

### 3.5 Testing JPA Queries with `@DataJpaTest` & `TestEntityManager`

Mocking `ProductRepository` in a unit test proves your service calls `findLowStockProducts(5)`—it does **NOT** prove your `@Query("SELECT p FROM Product p WHERE p.stockQuantity < :threshold")` actually returns the right SQL rows!

**`@DataJpaTest`** boots **ONLY** the JPA layer (`@Entity`, `JpaRepository`, Hibernate, and an in-memory H2 DB by default) and **automatically rolls back** after each test so tests never pollute each other!

#### Why Use `TestEntityManager.persistAndFlush()` + `.clear()` Instead of `repo.save()`?

```text
TRAP (Using repo.save() alone in tests):
  repo.save(product) ──> Hibernate keeps object in RAM (L1 Persistence Context Cache)!
  repo.findById(id)  ──> Returns cached object from RAM WITHOUT running SQL SELECT!

SAFE (`TestEntityManager` persistAndFlush + clear):
  entityManager.persistAndFlush(p) ──> Forces REAL SQL INSERT into database!
  entityManager.clear()            ──> Wipes RAM cache so next query runs REAL SQL SELECT!
```

#### Hands-On Example: Testing Derived & Custom JPQL Queries in `ProductRepositoryTest`

```java
// File: src/test/java/com/example/store/product/ProductRepositoryTest.java
package com.example.store.product;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;

import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest // Boots JPA + H2, rolls back automatically after every @Test!
class ProductRepositoryTest {

    @Autowired private ProductRepository productRepository;
    @Autowired private TestEntityManager entityManager;

    @Test
    @DisplayName("findByNameIgnoreCase finds product regardless of capitalization")
    void findByNameIgnoreCase_FindsMatch() {
        entityManager.persistAndFlush(new Product(null, "Logitech MX Master", 99.0, 15));
        entityManager.clear(); // Force real SQL SELECT instead of L1 cache hit!

        Optional<Product> found = productRepository.findByNameIgnoreCase("logitech mx master");

        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("Logitech MX Master");
    }

    @Test
    @DisplayName("findLowStockProducts returns strictly stock < threshold")
    void findLowStockProducts_ReturnsOnlyBelowThreshold() {
        entityManager.persist(new Product(null, "USB-C Cable", 12.0, 2));
        entityManager.persist(new Product(null, "HDMI Adapter", 15.0, 4));
        entityManager.persist(new Product(null, "Webcam 4K", 120.0, 5)); // Edge boundary: 5 is NOT < 5!
        entityManager.flush();
        entityManager.clear();

        List<Product> lowStock = productRepository.findLowStockProducts(5);

        assertThat(lowStock)
                .hasSize(2)
                .extracting(Product::getName)
                .containsExactlyInAnyOrder("USB-C Cable", "HDMI Adapter");
    }
}
```

**Expected IntelliJ Test Output:**
```text
✓ ProductRepositoryTest
  ✓ findByNameIgnoreCase finds product regardless of capitalization (410 ms)
  ✓ findLowStockProducts returns strictly stock < threshold (22 ms)
```

#### Section 3.5 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.5:**
> Reuse `product-store`. Create `ProductRepositoryTest.java` under `src/test/java/com/example/store/product/` and click Play! Watch the SQL `INSERT` and `SELECT` statements appear in the console.

**Exercise 3.5.1 — Verifying `unique = true` Database Constraint**
In `Product.java`, `name` has `@Column(nullable = false, unique = true)`. Write a `@DataJpaTest` that persists `"Desk Lamp"` via `entityManager.persistAndFlush(...)`, then attempts to persist a second `Product` with the exact same name `"Desk Lamp"` and asserts `PersistenceException` (or `DataIntegrityViolationException` via `productRepository.saveAndFlush`) is thrown!

**Exercise 3.5.2 — Adding & Testing `findByPriceBetween` Derived Query**
Add `List<Product> findByPriceBetween(double min, double max);` to `ProductRepository`, seed 3 products (`$10`, `$50`, `$200`), flush & clear `entityManager`, and assert `findByPriceBetween(20.0, 100.0)` returns only the `$50` item!

##### Answers — Section 3.5

<details>
<summary>Solution: Exercise 3.5.1 & 3.5.2 — Constraint & Range Query Tests</summary>

```java
@Test
void duplicateNameViolatesUniqueConstraint() {
    entityManager.persistAndFlush(new Product(null, "Desk Lamp", 30.0, 5));

    org.assertj.core.api.Assertions.assertThatThrownBy(() -> {
        productRepository.saveAndFlush(new Product(null, "Desk Lamp", 35.0, 2));
    }).isInstanceOf(org.springframework.dao.DataIntegrityViolationException.class);
}

// Add to ProductRepository:
// List<Product> findByPriceBetween(double min, double max);

@Test
void findByPriceBetweenFiltersInclusiveRange() {
    entityManager.persist(new Product(null, "Cheap", 10.0, 5));
    entityManager.persist(new Product(null, "Mid", 50.0, 5));
    entityManager.persist(new Product(null, "Pricey", 200.0, 5));
    entityManager.flush();
    entityManager.clear();

    var results = productRepository.findByPriceBetween(20.0, 100.0);
    assertThat(results).hasSize(1).extracting(Product::getName).containsExactly("Mid");
}
```
</details>

---

### 3.6 Multi-Layer Service + Database Integration Testing (`@SpringBootTest`)

Sometimes you want to verify **Service + Repository + Database Transactions** working together (for example, proving `@Transactional` rolls back a checked/unchecked failure or creates a real DB row end-to-end without mocks).

```text
  ProductServiceIntegrationTest (@SpringBootTest + @Transactional)
         │
         ├── Uses REAL ProductService
         ├── Uses REAL ProductRepository
         └── Uses REAL H2 Database ──(Auto-ROLLBACK after @Test finishes!)
```

#### Hands-On Example: `ProductServiceIntegrationTest`

```java
// File: src/test/java/com/example/store/product/ProductServiceIntegrationTest.java
package com.example.store.product;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.transaction.annotation.Transactional;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest // Loads full Spring context (Service + Repository + H2 DB)
@Transactional  // Auto-rolls back test DB changes after each @Test!
class ProductServiceIntegrationTest {

    @Autowired private ProductService productService;
    @Autowired private ProductRepository productRepository;

    @Test
    void createProductPersistsAndRejectsDuplicatesAcrossRealDb() {
        var req = new CreateProductRequest("Standing Desk", 450.0, 7);

        ProductResponse created = productService.createProduct(req);

        assertThat(created.id()).isNotNull();
        assertThat(productRepository.findById(created.id())).isPresent();

        // Real DB check for duplicate business rule!
        assertThatThrownBy(() -> productService.createProduct(req))
                .isInstanceOf(IllegalArgumentException.class);
    }
}
```

**Expected IntelliJ Test Output:**
```text
✓ ProductServiceIntegrationTest
  ✓ createProductPersistsAndRejectsDuplicatesAcrossRealDb (1.42 s)
```

#### Section 3.6 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 3.6:**
> Reuse `product-store`. Create `ProductServiceIntegrationTest.java` and run with IntelliJ's Play button! Notice how `@Transactional` keeps your H2 database clean between tests without needing `deleteAll()`.

**Exercise 3.6.1 — Using Test Profiles (`@ActiveProfiles("test")`)**
Create `src/test/resources/application-test.yml` setting `spring.jpa.show-sql: false` and `spring.datasource.url: jdbc:h2:mem:isolatedtestdb;MODE=PostgreSQL`. Annotate `ProductServiceIntegrationTest` with `@ActiveProfiles("test")` and run it to verify Spring loads the test profile overrides!

**Exercise 3.6.2 — Testing `restock()` Dirty Checking Against Real JPA**
Using your `restock(id, delta)` method from Exercise 2.2.2 inside `ProductServiceIntegrationTest`, create a product with `stockQuantity = 5`, call `restock(id, 10)`, flush or query `productRepository.findById(id)`, and assert `stockQuantity == 15`!

##### Answers — Section 3.6

<details>
<summary>Solution: Exercise 3.6.1 & 3.6.2 — @ActiveProfiles & Real JPA Dirty Checking</summary>

```yaml
# File: src/test/resources/application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:isolatedtestdb;MODE=PostgreSQL;DB_CLOSE_DELAY=-1
  jpa:
    show-sql: false
```

```java
// Add @ActiveProfiles("test") on ProductServiceIntegrationTest
@Test
void restockUpdatesStockInRealDatabase() {
    ProductResponse created = productService.createProduct(new CreateProductRequest("Lamp", 25.0, 5));
    productService.restock(created.id(), 10);

    Product updated = productRepository.findById(created.id()).orElseThrow();
    assertThat(updated.getStockQuantity()).isEqualTo(15);
}
```
</details>

---

## Chapter 4: End-to-End (E2E) Testing & Real External Systems

Even if your Controller slice passes (with mocked Service) and your JPA slice passes (against H2), bugs can still hide in the **glue**:
- Port / Tomcat filter chain issues
- SQL features that H2 fakes differently from real **PostgreSQL**
- Outgoing HTTP calls to third-party APIs

In this chapter, we verify the **entire running application** over real sockets, real Docker PostgreSQL, and local WireMock servers!

---

### 4.1 Full HTTP Stack Testing: `RANDOM_PORT` & `TestRestTemplate`

When you write **`@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)`**, Spring Boot boots **real Embedded Tomcat** listening on an ephemeral open TCP port (e.g. `54321`) so tests never collide with port `8080`, and auto-wires **`TestRestTemplate`** pointing straight to that port!

```text
E2E Test (TestRestTemplate)
       │  Real HTTP POST http://localhost:54321/api/products
       ▼
[ Real Embedded Tomcat & FilterChain ] ──> [ ProductController ] ──> [ ProductService ] ──> [ DB ]
```

> [!CAUTION]
> **Watch Out for `@Transactional` Rollback Trap with `RANDOM_PORT`!**
> Because `TestRestTemplate` sends HTTP over a real TCP socket, Tomcat handles the request on a **separate worker thread**—outside the JUnit test thread's transaction! Therefore, putting `@Transactional` on a `RANDOM_PORT` test does **NOT** roll back HTTP changes! Instead, clean tables explicitly in `@BeforeEach` (`productRepository.deleteAll()`).

#### Hands-On Example: Complete `RANDOM_PORT` E2E Test (Works Even Without Docker!)

```java
// File: src/test/java/com/example/store/product/ProductHttpE2ETest.java
package com.example.store.product;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.within;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ProductHttpE2ETest {

    @Autowired private TestRestTemplate restTemplate;
    @Autowired private ProductRepository productRepository;

    @BeforeEach
    void cleanDb() {
        productRepository.deleteAll(); // Mandatory because HTTP runs on a separate Tomcat thread!
    }

    @Test
    void fullCreateFetchAndDiscountLifecycle() {
        // 1. POST /api/products
        var req = new CreateProductRequest("Ergonomic Chair", 349.99, 12);
        ResponseEntity<ProductResponse> created = restTemplate.postForEntity("/api/products", req, ProductResponse.class);

        assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        Long id = created.getBody().id();

        // 2. GET /api/products/{id}
        ResponseEntity<ProductResponse> fetched = restTemplate.getForEntity("/api/products/" + id, ProductResponse.class);
        assertThat(fetched.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(fetched.getBody().name()).isEqualTo("Ergonomic Chair");

        // 3. GET /api/products/{id}/discount?percentage=10
        ResponseEntity<Double> discounted = restTemplate.getForEntity(
                "/api/products/" + id + "/discount?percentage=10.0", Double.class);
        assertThat(discounted.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(discounted.getBody()).isCloseTo(314.991, within(0.01));
    }

    @Test
    void invalidPayloadReturns400OverRealHttp() {
        var bad = new CreateProductRequest("", 50.0, 5);
        ResponseEntity<String> resp = restTemplate.postForEntity("/api/products", bad, String.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.BAD_REQUEST);
    }
}
```

#### Section 4.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.1:**
> Reuse `product-store`. Create `ProductHttpE2ETest.java` and click Play! Watch Tomcat start on a random port in the test log (`Tomcat started on port 5xxxx`).

**Exercise 4.1.1 — Testing `404 Not Found` Over Real HTTP**
Add a test to `ProductHttpE2ETest` calling `restTemplate.getForEntity("/api/products/99999", String.class)` and asserting `getStatusCode()` equals `HttpStatus.NOT_FOUND`.

**Exercise 4.1.2 — Injecting `@LocalServerPort`**
In a `RANDOM_PORT` test, you can inject `@org.springframework.boot.test.web.server.LocalServerPort private int port;` to inspect the actual port Tomcat bound to. Log or assert `port > 0` inside a test!

##### Answers — Section 4.1

<details>
<summary>Solution: Exercise 4.1.1 & 4.1.2 — 404 & @LocalServerPort</summary>

```java
@org.springframework.boot.test.web.server.LocalServerPort
private int port;

@Test
void missingProductReturns404AndBindsRandomPort() {
    assertThat(port).isGreaterThan(0).isNotEqualTo(8080);

    ResponseEntity<String> resp = restTemplate.getForEntity("/api/products/99999", String.class);
    assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.NOT_FOUND);
}
```
</details>

---

### 4.2 Real Databases in Tests: Testcontainers & `@ServiceConnection`

#### Why H2 Alone Can Trick You

In-memory H2 is great for fast slices, but it uses different SQL dialect rules from PostgreSQL (case sensitivity, `JSONB`, sequences, window functions, `FOR UPDATE` locking). Tests can pass on H2 and crash in production!

**Testcontainers** spins up a **real disposable Docker PostgreSQL container** when your test runs, and **Spring Boot 3.1+ `@ServiceConnection`** auto-wires the random container port, username, and password with **zero `@DynamicPropertySource` boilerplate**!

```text
JUnit Starts ProductE2EIT
       │
       ├── @Container + @ServiceConnection boots postgres:16-alpine in Docker
       ├── Auto-wires DataSource to random Docker port
       ├── @SpringBootTest(RANDOM_PORT) boots Tomcat + JPA against REAL Postgres!
       └── Container automatically deleted when test finishes!
```

#### Hands-On Example: Complete `ProductE2EIT` Against Real PostgreSQL

*(Requires Docker Desktop running locally!)* Add these dependencies to `pom.xml`:

```xml
<!-- Required for @ServiceConnection -->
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
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

*(Note: Because `ProductE2EIT` tests real Postgres, ensure `src/test/resources/application-pgtest.yml` or default config doesn't force an H2 `spring.datasource.url` so `@ServiceConnection` supplies the Postgres URL!)*

```java
// File: src/test/java/com/example/store/product/ProductE2EIT.java
package com.example.store.product;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import javax.sql.DataSource;
import java.sql.Connection;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
@SpringBootTest(
        webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT,
        properties = {"spring.datasource.url=", "spring.jpa.hibernate.ddl-auto=create-drop"}
)
class ProductE2EIT {

    @Container
    @ServiceConnection // Automatically configures Postgres URL, username & password!
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired private TestRestTemplate restTemplate;
    @Autowired private ProductRepository productRepository;
    @Autowired private DataSource dataSource;

    @BeforeEach
    void cleanDb() {
        productRepository.deleteAll();
    }

    @Test
    void runsEndToEndAgainstRealPostgres() throws Exception {
        try (Connection conn = dataSource.getConnection()) {
            assertThat(conn.getMetaData().getDatabaseProductName()).isEqualTo("PostgreSQL");
        }

        var req = new CreateProductRequest("Postgres Standing Desk", 499.0, 8);
        ResponseEntity<ProductResponse> resp = restTemplate.postForEntity("/api/products", req, ProductResponse.class);

        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(productRepository.findByNameIgnoreCase("postgres standing desk")).isPresent();
    }
}
```

#### Section 4.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.2:**
> Make sure Docker Desktop is running, add `spring-boot-testcontainers`, `testcontainers:postgresql`, `testcontainers:junit-jupiter`, and `postgresql` to `product-store/pom.xml`, click **Maven Reload**, and run `ProductE2EIT` via IntelliJ's Play button!

**Exercise 4.2.1 — Reusing `@ServiceConnection` Inside `@DataJpaTest`**
Combine `@DataJpaTest`, `@Testcontainers`, `@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)`, and `@Container @ServiceConnection static PostgreSQLContainer<?> postgres` to verify `ProductRepository.findLowStockProducts(5)` directly against PostgreSQL!

**Exercise 4.2.2 — Why `static` Matters on `@Container`**
What happens if you remove the `static` keyword from `static PostgreSQLContainer<?> postgres = ...` in a class with 5 `@Test` methods?

##### Answers — Section 4.2

<details>
<summary>Solution: Exercise 4.2.1 & 4.2.2 — Postgres @DataJpaTest & Static Container</summary>

```java
// 4.2.1
@DataJpaTest
@Testcontainers
@org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase(
        replace = org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace.NONE)
class ProductRepoPostgresIT {
    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired private ProductRepository repo;

    @Test
    void runsQueryOnRealPostgres() {
        repo.saveAndFlush(new Product(null, "Adapter", 10.0, 2));
        assertThat(repo.findLowStockProducts(5)).hasSize(1);
    }
}
```

**4.2.2:** Without `static`, Testcontainers starts and destroys a brand-new Docker PostgreSQL container **for every single `@Test` method**, slowing the test class down by 10x and breaking Spring's cached `ApplicationContext` DataSource port! Making the field `static` shares **one** container across all `@Test`s in that class.
</details>

---

### 4.3 Stubbing Downstream HTTP APIs Locally with WireMock

What if `ProductService` calls an external currency conversion API (`https://api.fx.com`) or a Stripe gateway? You cannot let your automated tests depend on live internet connections!

**WireMock** starts an ultra-fast fake HTTP server on a local port inside JUnit and replies with whatever status code, headers, or JSON body you program!

```text
  [ RestClient / CurrencyClient ] ──GET http://localhost:8089/rate──> [ WireMock Local Server ]
                                                                             │
                                                                    Returns stubbed 200 JSON (or 500!)
```

#### Hands-On Example: Testing Outbound `RestClient` Calls With `@WireMockTest`

Add `wiremock-standalone` (`<scope>test</scope>`) to `pom.xml`:

```xml
<dependency>
    <groupId>org.wiremock</groupId>
    <artifactId>wiremock-standalone</artifactId>
    <version>3.9.1</version>
    <scope>test</scope>
</dependency>
```

```java
// File: src/main/java/com/example/store/fx/ExchangeRateClient.java
package com.example.store.fx;

import org.springframework.web.client.RestClient;

public class ExchangeRateClient {
    public record RateResponse(String currency, double rate) {}
    private final RestClient restClient;

    public ExchangeRateClient(RestClient.Builder builder, String baseUrl) {
        this.restClient = builder.baseUrl(baseUrl).build();
    }

    public RateResponse fetchRate(String target) {
        return restClient.get()
                .uri("/rates/{target}", target)
                .retrieve()
                .body(RateResponse.class);
    }
}
```

```java
// File: src/test/java/com/example/store/fx/ExchangeRateClientTest.java
package com.example.store.fx;

import com.github.tomakehurst.wiremock.junit5.WireMockTest;
import org.junit.jupiter.api.Test;
import org.springframework.web.client.RestClient;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static org.assertj.core.api.Assertions.*;

@WireMockTest(httpPort = 8089) // Boots fake HTTP server on localhost:8089!
class ExchangeRateClientTest {

    @Test
    void parsesRateFromLocalWireMockServer() {
        stubFor(get(urlEqualTo("/rates/EUR"))
                .willReturn(aResponse()
                        .withHeader("Content-Type", "application/json")
                        .withStatus(200)
                        .withBody("""
                                { "currency": "EUR", "rate": 0.92 }
                                """)));

        var client = new ExchangeRateClient(RestClient.builder(), "http://localhost:8089");
        var resp = client.fetchRate("EUR");

        assertThat(resp.currency()).isEqualTo("EUR");
        assertThat(resp.rate()).isEqualTo(0.92);
    }
}
```

#### Section 4.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 4.3:**
> Reuse `product-store`, add `org.wiremock:wiremock-standalone:3.9.1` (`<scope>test</scope>`) to `pom.xml`, click **Maven Reload**, and run `ExchangeRateClientTest` via IntelliJ's Play button!

**Exercise 4.3.1 — Testing Downstream `500 Internal Server Error` Handling**
In `ExchangeRateClientTest`, stub `/rates/FAIL` to return `aResponse().withStatus(500)` and assert with AssertJ that calling `client.fetchRate("FAIL")` throws `org.springframework.web.client.HttpServerErrorException.InternalServerError`!

**Exercise 4.3.2 — Verifying WireMock Received the Exact Request**
After calling `client.fetchRate("EUR")`, use WireMock's `verify(1, getRequestedFor(urlEqualTo("/rates/EUR")));` to verify the HTTP client sent the exact expected URI!

##### Answers — Section 4.3

<details>
<summary>Solution: Exercise 4.3.1 & 4.3.2 — WireMock 500 & Request Verification</summary>

```java
@Test
void throwsHttpServerErrorOn500() {
    stubFor(get(urlEqualTo("/rates/FAIL")).willReturn(aResponse().withStatus(500)));
    var client = new ExchangeRateClient(RestClient.builder(), "http://localhost:8089");

    assertThatThrownBy(() -> client.fetchRate("FAIL"))
            .isInstanceOf(org.springframework.web.client.HttpServerErrorException.InternalServerError.class);
}

// 4.3.2: Add inside parsesRateFromLocalWireMockServer():
verify(1, getRequestedFor(urlEqualTo("/rates/EUR")));
```
</details>

---

## Chapter 5: Mastery, Context Caching & Maven CI Workflows

Writing great tests is step one; keeping your test suite **fast, reliable, and CI-friendly** as your project grows to 500+ tests is step two!

---

### 5.1 Comparison Matrix & Decision Guide

#### Master Comparison Matrix

| Dimension | Pure Unit Test | `@JsonTest` | `@WebMvcTest` | `@DataJpaTest` | E2E `@SpringBootTest` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Scope** | Single class | Jackson DTOs | Controller + `@Valid` | JPA + SQL queries | Entire app over HTTP |
| **Spring Context?** | **None** | JSON slice | Web slice | JPA slice | **Full Application** |
| **Database?** | None (Mocked) | None | None (Mocked Service) | H2 / Testcontainers | Real DB / Testcontainers |
| **HTTP Server?** | None | None | `MockMvc` (In-memory) | None | Real Tomcat (`RANDOM_PORT`) |
| **Speed** | `~5 ms` | `~300 ms` | `~600 ms` | `~800 ms` | `~5–15 s` |
| **Main Annotations** | `@ExtendWith(MockitoExtension.class)` | `@JsonTest` | `@WebMvcTest`, `@MockitoBean` | `@DataJpaTest` | `@SpringBootTest`, `@ServiceConnection` |

#### Quick Decision Flowchart

```text
What are you trying to verify?
  ├── Business rules, math, or branching inside a Service?
  │     └──> Write a Pure Unit Test (@ExtendWith(MockitoExtension.class)) ~5ms
  ├── JSON field names / date formatting on DTOs?
  │     └──> Write a @JsonTest (~300ms)
  ├── URL routing, HTTP status codes, @Valid, or Security rules?
  │     └──> Write a @WebMvcTest + MockMvc (~600ms)
  ├── Custom JPQL @Query, constraints, or repository mappings?
  │     └──> Write a @DataJpaTest + TestEntityManager (~800ms)
  └── Full critical user flow from HTTP socket to real PostgreSQL?
        └──> Write an E2E *IT test (@SpringBootTest RANDOM_PORT + Testcontainers)
```

#### Section 5.1 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 5.1:**
> Review your `src/test/java` directory inside `product-store` to verify how your existing tests distribute across the pyramid!

**Exercise 5.1.1 — Auditing a Slow Test Suite**
A colleague wrote 40 separate `@SpringBootTest(webEnvironment = RANDOM_PORT)` classes just to test 40 tax discount percentages in `ProductService`. Their build takes 6 minutes! Which test annotation/technique from earlier chapters shrinks those 40 tests from 6 minutes down to `< 50 ms`?

**Exercise 5.1.2 — Choosing Between `@WebMvcTest` and `TestRestTemplate`**
You added a custom Jakarta Bean Validation rule (`@Positive`) to `CreateProductRequest` and want a fast test proving `POST /api/products` returns `400 Bad Request`. Which test tool should you choose (`@WebMvcTest + MockMvc` vs `@SpringBootTest + RANDOM_PORT`) and why?

##### Answers — Section 5.1

<details>
<summary>Solution: Exercise 5.1.1 & 5.1.2 — Fixing Test Pyramid Inversion</summary>

1. Replace the 40 `@SpringBootTest` classes with **one** pure Unit Test class (`@ExtendWith(MockitoExtension.class)`) using JUnit 5's **`@ParameterizedTest` + `@CsvSource`**! Zero Spring Contexts booted -> runs in `< 50 ms`.
2. Choose **`@WebMvcTest(ProductController.class)` + `MockMvc`**, because it validates JSON deserialization, HTTP status `400`, and `@Valid` in ~600ms without needing Tomcat sockets or database setup!
</details>

---

### 5.2 The Spring Context Caching Gotcha (Why Test Suites Slow Down)

Spring Test tries to be smart: it **caches** the `ApplicationContext` in memory and reuses it across test classes so it doesn't reboot Hibernate and Tomcat 50 times.

**HOWEVER**, Spring creates a **brand-new `ApplicationContext`** (adding a 5–10 second penalty!) every single time a test class changes the context key!

```text
What Breaks Context Caching & Triggers Slow Reboots?
================================================================================
  1. Using @DirtiesContext on test classes/methods (destroys & rebuilds context!)
  2. Mixing different @MockitoBean combinations across @SpringBootTest classes
     - Class A mocks ServiceX -> Context #1 (5s boot)
     - Class B mocks ServiceY -> Context #2 (5s boot!)
     - Class C uses @ActiveProfiles("extra") -> Context #3 (5s boot!!)
================================================================================
```

#### Three Rules for Blazing-Fast CI Suites

1. Keep business logic in **pure Unit Tests** (zero Spring contexts to cache!).
2. Never use `@DirtiesContext` unless a test truly mutates global static state; clean DB rows with `@Transactional` or `@BeforeEach deleteAll()` instead.
3. Keep `@SpringBootTest` configuration (active profiles, `@MockitoBean` declarations, Testcontainers base class) **uniform** across your E2E tests (for example, via a shared `AbstractIntegrationTest` superclass holding your `static PostgreSQLContainer`).

#### Section 5.2 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 5.2:**
> Inspect Spring's test startup logs in IntelliJ Run window—notice how only the *first* `@DataJpaTest` / `@SpringBootTest` prints the Spring Boot banner, while subsequent classes with identical annotations start almost instantly!

**Exercise 5.2.1 — Designing a Shared `AbstractPostgresIT` Base Class**
Why do senior teams place `@Container @ServiceConnection static PostgreSQLContainer<?> postgres = ...` inside a shared `abstract class AbstractPostgresIT` and have all `*IT` classes `extend AbstractPostgresIT`?

**Exercise 5.2.2 — Eliminating `@DirtiesContext`**
A test deletes a database row and puts `@DirtiesContext` on the class "to reset the database." What much faster alternative resets database state after each test without rebooting Spring?

##### Answers — Section 5.2

<details>
<summary>Solution: Exercise 5.2.1 & 5.2.2 — Shared Container & Clean DB Reset</summary>

1. Extending one shared `AbstractPostgresIT` guarantees **one** Postgres container starts for the entire suite AND every subclass shares the exact same `ApplicationContext` cache key (no repeated container boots or Spring context restarts!).
2. Use **`@Transactional`** on slice/@SpringBootTest tests (non-`RANDOM_PORT`), or **`@BeforeEach` `repository.deleteAll()`** on `RANDOM_PORT` E2E tests!
</details>

---

### 5.3 Separating Fast & Slow Tests in Maven (`mvn test` vs. `mvn verify`)

By Maven convention, developers want:
- **`./mvnw test`** (run constantly while coding): Runs **ONLY fast Unit & Slice tests** (`*Test.java`) via **Maven Surefire Plugin**.
- **`./mvnw verify`** (run before pushing / in CI): Runs fast tests **AND** slow Docker/E2E Integration tests (`*IT.java`) via **Maven Failsafe Plugin**!

```text
  mvn compile ──> mvn test (Surefire: **/*Test.java) ──> mvn package ──> mvn verify (Failsafe: **/*IT.java)
                     ▲ Fast local loop (~2s!)                             ▲ Full Docker/E2E CI gate!
```

#### Important: Enabling Failsafe in `pom.xml`

Spring Boot's parent configures `maven-surefire-plugin` automatically, **but you must declare `maven-failsafe-plugin` in `pom.xml`** so `./mvnw verify` executes `*IT.java` files!

```xml
<!-- Add inside <build><plugins> in pom.xml -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

| Plugin | Maven Command | File Naming Pattern | What Belongs Here |
| :--- | :--- | :--- | :--- |
| **Surefire** | `./mvnw test` | `**/*Test.java` | Unit tests, `@JsonTest`, `@WebMvcTest`, `@DataJpaTest` |
| **Failsafe** | `./mvnw verify` | `**/*IT.java` | Testcontainers E2E (`ProductE2EIT.java`), heavy multi-service suites |

#### Hands-On Verification in Terminal

Run both commands inside your `product-store` root folder in IntelliJ's Terminal:

```bash
# 1. Fast developer loop (skips *IT.java!)
$ ./mvnw test
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS

# 2. Full CI gate (runs BOTH *Test.java AND *IT.java!)
$ ./mvnw verify
[INFO] --- surefire:...:test ---
[INFO] Tests run: 12, Failures: 0...
[INFO] --- failsafe:...:integration-test ---
[INFO] Tests run: 1, Failures: 0...  (Running com.example.store.product.ProductE2EIT!)
[INFO] BUILD SUCCESS
```

#### Section 5.3 Practice Exercises

> [!TIP]
> **Minimal Project & IntelliJ Setup for Section 5.3:**
> Add `maven-failsafe-plugin` inside `<build><plugins>` in `product-store/pom.xml`, click **Maven Reload**, open IntelliJ's **Maven** tool window (right sidebar) -> **Lifecycle**, and double-click `test` vs `verify`!

**Exercise 5.3.1 — Verify Surefire Skips `*IT.java`**
Ensure your Docker E2E test is named `ProductE2EIT.java` (ending in `IT`, not `Test`). Run `./mvnw test` in IntelliJ Terminal and confirm Docker Postgres does **not** launch! Then run `./mvnw verify` (with Docker running) and confirm Failsafe runs `ProductE2EIT`!

**Exercise 5.3.2 — Running a Single Test Class via Maven CLI**
Using Maven's `-Dtest=...` flag (`./mvnw test -Dtest=ProductControllerTest`), run ONLY `ProductControllerTest` from the terminal and observe how fast targeted test runs are!

##### Answers — Section 5.3

<details>
<summary>Solution: Exercise 5.3.1 & 5.3.2 — Surefire vs Failsafe & Single Test Filter</summary>

1. Surefire strictly matches `*Test.java` / `Test*.java` / `*TestCase.java` and ignores `*IT.java`. Failsafe matches `*IT.java` / `IT*.java` / `*ITCase.java` during `integration-test` and checks pass/fail in `verify` (after tearing down Testcontainers cleanly).
2. `./mvnw test -Dtest=ProductControllerTest` executes only `ProductControllerTest` in ~1.5 seconds! (For Failsafe `*IT` classes, use `./mvnw verify -Dit.test=ProductE2EIT`.)
</details>

---

## Summary Cheat Sheet

```text
+-----------------------------------------------------------------------------------+
| LEVEL        | ANNOTATION                       | DEPENDENCIES  | SPEED           |
+-----------------------------------------------------------------------------------+
| Pure Unit    | @ExtendWith(MockitoExtension)    | @Mock,@Inject | Blazing (~5ms)  |
| JSON Slice   | @JsonTest                        | JacksonTester | Fast (~300ms)   |
| Web Slice    | @WebMvcTest(Controller.class)    | MockMvc       | Fast (~600ms)   |
| JPA Slice    | @DataJpaTest                     | TestEntityMgr | Fast (~800ms)   |
| Full Context | @SpringBootTest                  | Real Beans    | Slower (~3-5s)  |
| E2E Docker   | @SpringBootTest(RANDOM_PORT)     | Testcontainers| Slowest (~10s)  |
+-----------------------------------------------------------------------------------+
```
