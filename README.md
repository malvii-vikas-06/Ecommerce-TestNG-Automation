<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07111F,30:003B73,70:007EA7,100:00D4AA&height=250&section=header&text=E-Commerce%20Automation&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=JAVA%20%7C%20MAVEN%20%7C%20TESTNG%20%7C%20SOFTWARE%20TESTING&descAlignY=57&descSize=15" width="100%" alt="Project Banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=1000&color=00B8D9&center=true&vCenter=true&width=800&lines=E-Commerce+TestNG+Automation+Framework;Automated+Functional+Testing;14+Test+Cases+%7C+5+Functional+Modules;Positive+%26+Negative+Testing;Java+Object-Oriented+Programming;Quality+Through+Intelligent+Testing" alt="Animated Project Introduction"/>

<br>

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-7.10.2-25A162?style=for-the-badge)
![Eclipse](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)

![Testing](https://img.shields.io/badge/DOMAIN-SOFTWARE_TESTING-0078D4?style=flat-square)
![Architecture](https://img.shields.io/badge/ARCHITECTURE-OOP-00B8D9?style=flat-square)
![Project](https://img.shields.io/badge/PROJECT-SPRINT_02-00A878?style=flat-square)

<br>

**A structured Java-based testing framework demonstrating business logic validation, automated test execution and systematic software quality verification.**

<br>

[![Documentation](https://img.shields.io/badge/PROJECT-DOCUMENTATION-0078D4?style=for-the-badge&logo=googledocs&logoColor=white)](docs/Ecommerce_Project_Documentation.pdf)
[![Source Code](https://img.shields.io/badge/EXPLORE-SOURCE_CODE-181717?style=for-the-badge&logo=github)](src)
[![Portfolio](https://img.shields.io/badge/DEVELOPER-PORTFOLIO-00A878?style=for-the-badge&logo=googlechrome&logoColor=white)](https://malvii-vikas-06.github.io/)

<br>

[Overview](#01--project-overview) •
[Architecture](#06--system-architecture) •
[Test Cases](#08--automated-test-cases) •
[Execution](#12--installation-and-execution) •
[Developer](#17--developer)

</div>

---

## 01 / Project Overview

The E-Commerce TestNG Automation Framework is a Java-based software testing project designed to validate fundamental e-commerce functionalities using automated functional testing.

The application implements five functional modules:

- User Login
- User Registration
- Product Validation
- Payment Validation
- User Logout

The project uses Java Object-Oriented Programming principles to separate user information, business logic and automated testing.

TestNG verifies actual results against expected results, while Apache Maven manages dependencies, compilation, test execution and report generation.

> **Quality is not an assumption. It is verified through testing.**

This project focuses on method-level functional testing without requiring a browser, graphical interface, database or external e-commerce website.

---

## 02 / Project Objectives

| Objective | Implementation |
|---|---|
| Functional Validation | Verify application business logic |
| Test Automation | Execute automated TestNG test cases |
| Positive Testing | Validate acceptable input conditions |
| Negative Testing | Verify rejection of invalid inputs |
| Boundary Analysis | Test minimum and maximum product limits |
| OOP Implementation | Apply reusable class-based architecture |
| Build Management | Manage dependencies through Maven |
| Result Analysis | Compare actual and expected outcomes |
| Documentation | Maintain structured technical documentation |

---

## 03 / Project Statistics

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2500&pause=1200&color=00B8D9&center=true&vCenter=true&width=600&lines=TEST+AUTOMATION+DASHBOARD;FUNCTIONAL+VALIDATION+METRICS" alt="Dashboard Animation"/>

<table>
<tr>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/module.png" width="45" alt="Modules"/>
<h1>05</h1>
<b>Functional Modules</b>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/test-passed.png" width="45" alt="Tests"/>
<h1>14</h1>
<b>Automated Tests</b>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/ok.png" width="45" alt="Positive"/>
<h1>06</h1>
<b>Positive Tests</b>
</td>
<td align="center" width="25%">
<img src="https://img.icons8.com/fluency/96/cancel.png" width="45" alt="Negative"/>
<h1>08</h1>
<b>Negative Tests</b>
</td>
</tr>
</table>

</div>

### Automated Test Distribution

```mermaid
pie showData
    title Functional Test Distribution
    "Login" : 4
    "Registration" : 4
    "Product Validation" : 4
    "Logout" : 2
```

### Module-wise Testing Matrix

| Module | Positive | Negative | Total | Testing Type |
|---|:---:|:---:|:---:|---|
| Login | 1 | 3 | 4 | Automated |
| Registration | 1 | 3 | 4 | Automated |
| Product Validation | 3 | 1 | 4 | Automated |
| Payment | — | — | — | Manual scenarios |
| Logout | 1 | 1 | 2 | Automated |
| **Total** | **6** | **8** | **14** | **TestNG** |

### Visual Test Distribution

```text
LOGIN          ████████████████████  04
REGISTRATION   ████████████████████  04
PRODUCTS       ████████████████████  04
LOGOUT         ██████████            02
PAYMENT                              00
```

### Testing Classification

```mermaid
pie showData
    title Positive vs Negative Testing
    "Positive Tests" : 6
    "Negative Tests" : 8
```

<div align="center">

![Positive](https://img.shields.io/badge/POSITIVE_TESTS-42.86%25-00A878?style=for-the-badge)
![Negative](https://img.shields.io/badge/NEGATIVE_TESTS-57.14%25-F59E0B?style=for-the-badge)

</div>

Payment validation is implemented but is not included in the current automated test suite.

---

## 04 / Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,maven,eclipse,git,github&theme=dark" alt="Technology Stack"/>

<br>

<img src="https://img.shields.io/badge/TestNG-Automation_Framework-25A162?style=for-the-badge"/>
<img src="https://img.shields.io/badge/OOP-Class_Based_Architecture-0078D4?style=for-the-badge"/>

</div>

| Technology | Version | Responsibility |
|---|---|---|
| Java | 17 | Application development |
| TestNG | 7.10.2 | Automated testing |
| Apache Maven | 3.x recommended | Build and dependency management |
| Maven Compiler Plugin | 3.13.0 | Source code compilation |
| Maven Surefire Plugin | 3.2.5 | Test execution |
| SLF4J Simple | 1.7.36 | Logging |
| Eclipse IDE | — | Development environment |
| Git | — | Version control |
| GitHub | — | Source code hosting |

---

## 05 / Project Structure

```text
Ecommerce-TestNG-Automation/
│
├── docs/
│   └── Ecommerce_Project_Documentation.pdf
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── main/
│   │               ├── User.java
│   │               ├── Ecommerce.java
│   │               └── EcommerceService.java
│   │
│   └── test/
│       └── java/
│           └── com/
│               └── test/
│                   └── EcommerceTest.java
│
├── .gitignore
├── pom.xml
└── README.md
```

### File Responsibilities

| File | Description |
|---|---|
| `User.java` | Stores user information using encapsulation |
| `Ecommerce.java` | Defines abstract application operations |
| `EcommerceService.java` | Implements validation and business logic |
| `EcommerceTest.java` | Contains 14 automated TestNG tests |
| `pom.xml` | Configures Maven dependencies and build plugins |
| `.gitignore` | Excludes generated files and IDE configuration |
| `docs/` | Contains technical documentation |
| `README.md` | Explains project functionality |

---

## 06 / System Architecture

### Application Architecture

```mermaid
flowchart TD
    A[Apache Maven] --> B[TestNG Framework]
    B --> C[EcommerceTest.java]
    C --> D[Ecommerce Abstract Class]
    D --> E[EcommerceService.java]
    E --> F[User.java]

    E --> G[Login]
    E --> H[Registration]
    E --> I[Product Validation]
    E --> J[Payment Validation]
    E --> K[Logout]

    G --> L[Boolean Result]
    H --> L
    I --> L
    K --> L

    J --> P[Manual Verification]

    L --> M[TestNG Assertions]
    M --> N[Test Execution Report]

    classDef build fill:#003B73,color:#fff,stroke:#00B8D9
    classDef logic fill:#075985,color:#fff,stroke:#38BDF8
    classDef success fill:#047857,color:#fff,stroke:#34D399
    classDef manual fill:#B45309,color:#fff,stroke:#FBBF24

    class A,B,C build
    class D,E,F,G,H,I,K logic
    class L,M,N success
    class J,P manual
```

### Object-Oriented Class Architecture

```mermaid
classDiagram
    class User {
        -String username
        -String email
        -String password
        +getUsername()
        +getEmail()
        +getPassword()
        +setUsername()
        +setEmail()
        +setPassword()
    }

    class Ecommerce {
        <<abstract>>
        +login() boolean
        +register() boolean
        +product() boolean
        +payment() boolean
        +logout() boolean
    }

    class EcommerceService {
        +login() boolean
        +register() boolean
        +product() boolean
        +payment() boolean
        +logout() boolean
    }

    class EcommerceTest {
        +beforeTest()
        +afterTest()
        +testLogin1()
        +testRegister1()
        +testProduct1()
        +testLogout1()
    }

    Ecommerce <|-- EcommerceService
    EcommerceService *-- User
    EcommerceTest --> Ecommerce
```

### OOP Concepts

<div align="center">

![Encapsulation](https://img.shields.io/badge/01-ENCAPSULATION-003B73?style=for-the-badge)
![Abstraction](https://img.shields.io/badge/02-ABSTRACTION-0078D4?style=for-the-badge)
![Inheritance](https://img.shields.io/badge/03-INHERITANCE-007EA7?style=for-the-badge)
![Polymorphism](https://img.shields.io/badge/04-POLYMORPHISM-00A878?style=for-the-badge)

</div>

| Concept | Implementation |
|---|---|
| Encapsulation | Private fields with getters and setters |
| Abstraction | Abstract methods in Ecommerce.java |
| Inheritance | EcommerceService extends Ecommerce |
| Polymorphism | Parent reference invokes child methods |
| Composition | EcommerceService contains a User object |
| Constructor | Initializes user information |
| Method Overriding | Implements abstract methods |

<details>
<summary><b>Explore the Abstract Class Implementation</b></summary>

<br>

```java
public abstract class Ecommerce {

    public abstract boolean login(
        String username, String password);

    public abstract boolean register(
        String username, String email, String password);

    public abstract boolean product(int productId);

    public abstract boolean payment(
        double amount, double total);

    public abstract boolean logout(boolean loggedIn);
}
```

</details>

<details>
<summary><b>Understand Runtime Polymorphism</b></summary>

<br>

```java
private Ecommerce service = new EcommerceService();
```

- Ecommerce is the parent class.
- service is the reference variable.
- new EcommerceService() creates the child-class object.
- The parent reference invokes the overridden methods of the child class.

</details>

---

## 07 / Functional Modules

```mermaid
flowchart LR
    A[E-Commerce] --> B[Login]
    A --> C[Registration]
    A --> D[Products]
    A --> E[Payment]
    A --> F[Logout]

    B --> G[TestNG]
    C --> G
    D --> G
    F --> G
    E --> H[Manual Tests]

    style A fill:#003B73,color:#fff
    style G fill:#047857,color:#fff
    style H fill:#B45309,color:#fff
```

<details>
<summary><b>MODULE 01 — User Login</b></summary>

<br>

![Module](https://img.shields.io/badge/MODULE-LOGIN-0078D4?style=for-the-badge)
![Tests](https://img.shields.io/badge/AUTOMATED_TESTS-04-00A878?style=for-the-badge)

The login module verifies the supplied username and password against stored sample credentials.

```mermaid
flowchart TD
    A[Enter Credentials] --> B{Username Matches?}
    B -->|No| E[Return false]
    B -->|Yes| C{Password Matches?}
    C -->|Yes| D[Return true]
    C -->|No| E

    style D fill:#047857,color:#fff
    style E fill:#B91C1C,color:#fff
```

| Username | Password | Output | Explanation |
|---|---|:---:|---|
| Correct | Correct | true | Both credentials match |
| Correct | Incorrect | false | Password mismatch |
| Incorrect | Correct | false | Username mismatch |
| Empty | Empty | false | Invalid credentials |

Both credentials must match for successful login.

</details>

<details>
<summary><b>MODULE 02 — User Registration</b></summary>

<br>

![Module](https://img.shields.io/badge/MODULE-REGISTRATION-0078D4?style=for-the-badge)
![Tests](https://img.shields.io/badge/AUTOMATED_TESTS-04-00A878?style=for-the-badge)

### Validation Rules

- Username must not be empty.
- Email must contain the @ symbol.
- Email must contain a dot.
- Password must contain at least six characters.

```mermaid
flowchart TD
    A[Registration Details] --> B{Username Valid?}
    B -->|Yes| C{Email Contains Required Symbols?}
    C -->|Yes| D{Password Length at Least 6?}
    D -->|Yes| E[Return true]
    B -->|No| F[Return false]
    C -->|No| F
    D -->|No| F

    style E fill:#047857,color:#fff
    style F fill:#B91C1C,color:#fff
```

| Username | Email | Password | Expected |
|---|---|---|:---:|
| testuser | test@example.com | Test123 | true |
| Empty | Empty | Empty | false |
| testuser | testexample.com | Test123 | false |
| testuser | test@example.com | 123 | false |
| testuser | test@example | Test123 | false |
| testuser | test@example.com | 123456 | true |

The final two rows illustrate additional validation conditions rather than separate tests in the existing automated suite.

Registration does not permanently save user accounts.

</details>

<details>
<summary><b>MODULE 03 — Product Validation</b></summary>

<br>

![Module](https://img.shields.io/badge/MODULE-PRODUCT_VALIDATION-0078D4?style=for-the-badge)
![Tests](https://img.shields.io/badge/AUTOMATED_TESTS-04-00A878?style=for-the-badge)

### Java Validation Condition

```java
if (productId >= 1 && productId <= 30) {
    return true;
} else {
    return false;
}
```

### Boundary Visualization

```mermaid
flowchart LR
    A["0 — Invalid"] --> B["1 — Minimum"]
    B --> C["15 — Valid"]
    C --> D["30 — Maximum"]
    D --> E["31 — Invalid"]

    style A fill:#B91C1C,color:#fff
    style B fill:#047857,color:#fff
    style C fill:#047857,color:#fff
    style D fill:#047857,color:#fff
    style E fill:#B91C1C,color:#fff
```

| Product ID | Expected | Explanation |
|:---:|:---:|---|
| -1 | false | Negative product ID |
| 0 | false | Below minimum boundary |
| 1 | true | Minimum valid boundary |
| 15 | true | Valid intermediate value |
| 30 | true | Maximum valid boundary |
| 31 | false | Above maximum boundary |
| 100 | false | Outside permitted range |

The current automated suite tests product IDs 1, 15, 30 and 31.

The module validates numeric IDs rather than retrieving actual products from inventory.

</details>

<details>
<summary><b>MODULE 04 — Payment Validation</b></summary>

<br>

![Module](https://img.shields.io/badge/MODULE-PAYMENT-0078D4?style=for-the-badge)
![Testing](https://img.shields.io/badge/TESTING-MANUAL_SCENARIOS-F59E0B?style=for-the-badge)

```java
if (amount == total && amount > 0) {
    return true;
} else {
    return false;
}
```

```mermaid
flowchart TD
    A[Enter Payment Amount] --> B{Amount Greater Than Zero?}
    B -->|Yes| C{Amount Equals Total?}
    C -->|Yes| D[Return true]
    C -->|No| E[Return false]
    B -->|No| E

    style D fill:#047857,color:#fff
    style E fill:#B91C1C,color:#fff
```

| Amount | Total | Expected | Explanation |
|---:|---:|:---:|---|
| 1500 | 1500 | true | Exact positive payment |
| 1000 | 1500 | false | Insufficient payment |
| 2000 | 1500 | false | Excess payment |
| 0 | 0 | false | Zero payment |
| -100 | -100 | false | Negative payment |

Payment validation is outside the current automated test suite.

No actual financial transaction is performed.

</details>

<details>
<summary><b>MODULE 05 — User Logout</b></summary>

<br>

![Module](https://img.shields.io/badge/MODULE-LOGOUT-0078D4?style=for-the-badge)
![Tests](https://img.shields.io/badge/AUTOMATED_TESTS-02-00A878?style=for-the-badge)

```java
if (loggedIn == true) {
    return true;
} else {
    return false;
}
```

| Login Status | Expected | Explanation |
|:---:|:---:|---|
| true | true | User is eligible to log out |
| false | false | User is not currently logged in |

The module demonstrates boolean validation without maintaining an actual authenticated session.

</details>

---

## 08 / Automated Test Cases

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&duration=2500&pause=1000&color=00B8D9&center=true&vCenter=true&width=700&lines=AUTOMATED+TEST+SUITE;14+STRUCTURED+TEST+CASES;VALIDATE.+ASSERT.+VERIFY." alt="Test Suite Animation"/>

![Total](https://img.shields.io/badge/TOTAL_TEST_CASES-14-0078D4?style=for-the-badge)
![Positive](https://img.shields.io/badge/POSITIVE-06-00A878?style=for-the-badge)
![Negative](https://img.shields.io/badge/NEGATIVE-08-F59E0B?style=for-the-badge)

</div>

### Complete Test Case Matrix

| ID | Test Method | Test Scenario | Expected | Type |
|---|---|---|:---:|---|
| TC_01 | testLogin1() | Correct credentials | true | Positive |
| TC_02 | testLogin2() | Incorrect password | false | Negative |
| TC_03 | testLogin3() | Incorrect username | false | Negative |
| TC_04 | testLogin4() | Empty credentials | false | Negative |
| TC_05 | testRegister1() | Valid registration | true | Positive |
| TC_06 | testRegister2() | Empty registration fields | false | Negative |
| TC_07 | testRegister3() | Email missing @ | false | Negative |
| TC_08 | testRegister4() | Three-character password | false | Negative |
| TC_09 | testProduct1() | Product ID 1 | true | Lower boundary |
| TC_10 | testProduct2() | Product ID 15 | true | Positive |
| TC_11 | testProduct3() | Product ID 30 | true | Upper boundary |
| TC_12 | testProduct4() | Product ID 31 | false | Negative boundary |
| TC_13 | testLogout1() | Login status true | true | Positive |
| TC_14 | testLogout2() | Login status false | false | Negative |

### Detailed Test Case Analysis

<details>
<summary><b>TC_01 — Valid Login</b></summary>

- Precondition: Sample user credentials are available.
- Action: Enter the correct username and password.
- Expected output: true.
- Reason: Both credentials match.
- Pass condition: Actual result equals true.

</details>

<details>
<summary><b>TC_02 — Invalid Password</b></summary>

- Action: Enter the correct username and incorrect password.
- Expected output: false.
- Reason: Password does not match the stored value.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_03 — Invalid Username</b></summary>

- Action: Enter an incorrect username and correct password.
- Expected output: false.
- Reason: Username validation fails.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_04 — Empty Credentials</b></summary>

- Action: Submit empty username and password.
- Expected output: false.
- Reason: Empty credentials do not match stored credentials.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_05 — Valid Registration</b></summary>

- Action: Enter a nonempty username, acceptable email and password of at least six characters.
- Expected output: true.
- Reason: All registration conditions are satisfied.
- Pass condition: Actual result equals true.

</details>

<details>
<summary><b>TC_06 — Empty Registration Fields</b></summary>

- Action: Submit empty registration details.
- Expected output: false.
- Reason: Mandatory validation conditions are not satisfied.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_07 — Invalid Email</b></summary>

- Action: Enter an email address without the @ symbol.
- Expected output: false.
- Reason: Email validation fails.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_08 — Short Password</b></summary>

- Action: Enter a three-character password.
- Expected output: false.
- Reason: Password length is below six characters.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_09 — Minimum Product ID</b></summary>

- Input: 1.
- Expected output: true.
- Reason: Product ID 1 is the minimum accepted value.
- Pass condition: Actual result equals true.

</details>

<details>
<summary><b>TC_10 — Valid Product ID</b></summary>

- Input: 15.
- Expected output: true.
- Reason: Product ID 15 lies within the permitted range.
- Pass condition: Actual result equals true.

</details>

<details>
<summary><b>TC_11 — Maximum Product ID</b></summary>

- Input: 30.
- Expected output: true.
- Reason: Product ID 30 is the maximum accepted value.
- Pass condition: Actual result equals true.

</details>

<details>
<summary><b>TC_12 — Invalid Product ID</b></summary>

- Input: 31.
- Expected output: false.
- Reason: Product ID exceeds the maximum permitted value.
- Pass condition: Actual result equals false.

</details>

<details>
<summary><b>TC_13 — Successful Logout Validation</b></summary>

- Precondition: Supplied login status is true.
- Action: Call the logout method.
- Expected output: true.
- Reason: Supplied status indicates a logged-in user.
- Pass condition: Actual result equals true.

</details>

<details>
<summary><b>TC_14 — Logout Without Login</b></summary>

- Precondition: Supplied login status is false.
- Action: Call the logout method.
- Expected output: false.
- Reason: Supplied status indicates that the user is not logged in.
- Pass condition: Actual result equals false.

</details>

---

## 09 / Manual Payment Test Scenarios

<div align="center">

![Scenarios](https://img.shields.io/badge/MANUAL_SCENARIOS-05-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/EXECUTION-NOT_RECORDED-F59E0B?style=for-the-badge)

</div>

| Test ID | Amount | Total | Expected | Execution Status |
|---|---:|---:|:---:|---|
| MP_01 | 1500 | 1500 | true | Not recorded |
| MP_02 | 1000 | 1500 | false | Not recorded |
| MP_03 | 2000 | 1500 | false | Not recorded |
| MP_04 | 0 | 0 | false | Not recorded |
| MP_05 | -100 | -100 | false | Not recorded |

These scenarios verify exact payments, underpayments, overpayments, zero payments and negative payments.

They are proposed manual verification scenarios, not confirmed execution results.

---

## 10 / Testing Techniques

```mermaid
mindmap
  root((Software Testing))
    Functional Testing
      Login
      Registration
      Products
      Logout
    Positive Testing
      Valid Inputs
    Negative Testing
      Invalid Inputs
    Boundary Value Analysis
      Minimum
      Maximum
      Outside Range
    Equivalence Partitioning
      Valid Partition
      Invalid Partition
    Unit Level Testing
      Java Methods
      TestNG Assertions
```

| Technique | Purpose | Example |
|---|---|---|
| Functional Testing | Verify defined functionality | Login validation |
| Positive Testing | Verify valid inputs | product(15) |
| Negative Testing | Verify invalid inputs | product(31) |
| Boundary Value Analysis | Verify selected limits | 1, 30 and 31 |
| Equivalence Partitioning | Divide input into valid and invalid groups | IDs 1–30 versus outside range |
| Unit-Level Testing | Verify individual methods | Java service methods |
| Assertion-Based Testing | Compare actual and expected results | assertEquals() |

### Assertion Example

```java
boolean result = service.product(15);

Assert.assertEquals(result, true);
```

A negative test is successful when the application correctly rejects invalid input and returns the expected false result.

---

## 11 / TestNG Execution Lifecycle

```mermaid
sequenceDiagram
    participant M as Maven
    participant T as TestNG
    participant S as EcommerceService
    participant A as Assertions

    M->>T: Initialize Test Suite

    loop Each Test Method
        T->>T: BeforeMethod
        T->>S: Execute Application Method
        S-->>T: Return Actual Result
        T->>A: Compare Actual and Expected

        alt Results Match
            A-->>T: Test Passed
        else Results Do Not Match
            A-->>T: Assertion Failed
        end

        T->>T: AfterMethod
    end

    T-->>M: Generate Test Summary
```

### TestNG Annotations

| Annotation | Responsibility |
|---|---|
| @BeforeMethod | Executes before each test method |
| @Test | Identifies an automated test method |
| @AfterMethod | Executes after each test method |

<details>
<summary><b>View BeforeMethod Implementation</b></summary>

```java
@BeforeMethod
public void beforeTest() {
    System.out.println("Test Case Started");
}
```

This method indicates that an individual test is about to execute.

</details>

<details>
<summary><b>View Test Method Implementation</b></summary>

```java
@Test
public void testProduct2() {

    boolean result = service.product(15);

    Assert.assertEquals(result, true);

    System.out.println("Valid Product Test Passed");
}
```

The test invokes the application method and compares the returned result against the expected result.

</details>

<details>
<summary><b>View AfterMethod Implementation</b></summary>

```java
@AfterMethod(alwaysRun = true)
public void afterTest() {

    System.out.println("Test Case Completed");
    System.out.println("");
}
```

The alwaysRun configuration allows the after-method operation to execute even when a test fails.

</details>

### Automated Execution Pipeline

```mermaid
flowchart TD
    A[Start Maven Test] --> B[Resolve Dependencies]
    B --> C[Compile Java Sources]
    C --> D[Initialize TestNG]
    D --> E[BeforeMethod]
    E --> F[Execute Test]
    F --> G{Assertion Matches?}
    G -->|Yes| H[Test Passed]
    G -->|No| I[Test Failed]
    H --> J[AfterMethod]
    I --> J
    J --> K{More Tests?}
    K -->|Yes| E
    K -->|No| L[Generate Test Reports]

    style A fill:#003B73,color:#fff
    style H fill:#047857,color:#fff
    style I fill:#B91C1C,color:#fff
    style L fill:#007EA7,color:#fff
```

---

## 12 / Installation and Execution

<div align="center">

![JDK](https://img.shields.io/badge/REQUIRED-JDK_17%2B-ED8B00?style=for-the-badge)
![Maven](https://img.shields.io/badge/REQUIRED-MAVEN-C71A36?style=for-the-badge)
![Git](https://img.shields.io/badge/REQUIRED-GIT-F05032?style=for-the-badge)

</div>

### Step 01 — Clone Repository

```bash
git clone https://github.com/malvii-vikas-06/Ecommerce-TestNG-Automation.git
```

### Step 02 — Open Project Directory

```bash
cd Ecommerce-TestNG-Automation
```

### Step 03 — Verify Java

```bash
java -version
```

### Step 04 — Verify Maven

```bash
mvn -version
```

### Step 05 — Execute Automated Tests

```bash
mvn clean test
```

This command removes previously generated build files, resolves dependencies, compiles Java classes, executes the automated test suite and generates test reports.

### Execute a Specific Test Class

```bash
mvn -Dtest=EcommerceTest test
```

### Execute an Individual Test

```bash
mvn "-Dtest=EcommerceTest#testProduct2" test
```

<details>
<summary><b>Alternative Execution — Eclipse IDE</b></summary>

<br>

1. Open Eclipse IDE.
2. Select File → Import.
3. Select Maven → Existing Maven Projects.
4. Browse to the cloned repository folder.
5. Select the pom.xml file.
6. Click Finish.
7. Right-click the imported project.
8. Select Run As → Maven test.
9. Review the Console window.

If dependencies are missing:

```text
Right-click Project
    → Maven
    → Update Project
```

</details>

---

## 13 / Console Output and Result Explanation

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2300&pause=900&color=00A878&center=true&vCenter=true&width=700&lines=%24+mvn+clean+test;Resolving+Maven+Dependencies...;Compiling+Java+Source+Files...;Executing+TestNG+Test+Suite...;Generating+Test+Execution+Reports..." alt="Terminal Execution Animation"/>

</div>

> The animation and outputs below illustrate the expected execution process. They are not live test results.

<details>
<summary><b>Console Output 01 — Successful Login</b></summary>

```console
Test Case Started
Valid Login Test Passed
Test Case Completed
```

Explanation:

- The login test begins.
- Correct credentials are supplied.
- The login method returns true.
- The assertion matches the expected result.
- The test completes successfully.

</details>

<details>
<summary><b>Console Output 02 — Invalid Password</b></summary>

```console
Test Case Started
Invalid Password Test Passed
Test Case Completed
```

Explanation:

- An incorrect password is supplied.
- The login method returns false.
- The expected result is also false.
- The negative test passes.

</details>

<details>
<summary><b>Console Output 03 — Product Validation</b></summary>

```console
Test Case Started
Valid Product Test Passed
Test Case Completed
```

Explanation:

- A product ID within the permitted range is supplied.
- The product method returns true.
- The assertion succeeds.

</details>

### Expected Maven Execution Summary

```console
[INFO] -------------------------------------------------------
[INFO]                     T E S T S
[INFO] -------------------------------------------------------

[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0

[INFO] -------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] -------------------------------------------------------
```

<div align="center">

![Expected Tests](https://img.shields.io/badge/EXPECTED_TESTS-14%2F14-0078D4?style=for-the-badge)
![Expected Failures](https://img.shields.io/badge/EXPECTED_FAILURES-00-00A878?style=for-the-badge)
![Expected Errors](https://img.shields.io/badge/EXPECTED_ERRORS-00-00A878?style=for-the-badge)

</div>

### Understanding the Maven Output

| Output | Meaning |
|---|---|
| Tests run: 14 | Fourteen automated tests were executed |
| Failures: 0 | No assertion failures occurred |
| Errors: 0 | No execution errors were reported |
| Skipped: 0 | No tests were skipped |
| BUILD SUCCESS | Maven completed the requested build |

### Assertion Decision Matrix

| Actual Result | Expected Result | Test Status |
|:---:|:---:|:---:|
| true | true | PASS |
| false | false | PASS |
| true | false | FAIL |
| false | true | FAIL |

```mermaid
flowchart LR
    A[Actual Result] --> C{Compare Results}
    B[Expected Result] --> C
    C -->|Match| D[PASS]
    C -->|Mismatch| E[FAIL]

    style D fill:#047857,color:#fff
    style E fill:#B91C1C,color:#fff
```

### Test Pass Percentage

```text
Pass Percentage = (Passed Tests / Executed Tests) × 100

Illustrative Example:

Passed Tests    : 14
Executed Tests  : 14

Pass Percentage = (14 / 14) × 100
                = 100%
```

<div align="center">

![Expected Pass Rate](https://img.shields.io/badge/ILLUSTRATIVE_PASS_RATE-100%25-00A878?style=for-the-badge)

</div>

A previous implementation successfully executed all 14 tests. The latest simplified implementation should be rerun to confirm its current results.

A 100% pass rate does not imply complete application coverage or source-code coverage.

---

## 14 / Test Execution Reports

Maven Surefire generates reports after executing the automated test suite.

```text
target/
└── surefire-reports/
    ├── TEST-*.xml
    └── *.txt
```

```mermaid
flowchart LR
    A[TestNG Execution] --> B[Maven Surefire]
    B --> C[XML Reports]
    B --> D[Text Reports]
    C --> E[Result Analysis]
    D --> E

    style A fill:#003B73,color:#fff
    style E fill:#047857,color:#fff
```

Reports may include:

- Executed test cases
- Passed and failed tests
- Skipped tests
- Assertion failures
- Execution errors
- Test execution duration

The target directory is excluded from Git because Maven regenerates it automatically.

---

## 15 / Project Documentation

<div align="center">

<img src="https://img.icons8.com/fluency/96/pdf.png" width="75" alt="PDF Documentation"/>

### Complete Technical Project Documentation

[![Open PDF](https://img.shields.io/badge/OPEN-PROJECT_DOCUMENTATION-D32F2F?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](docs/Ecommerce_Project_Documentation.pdf)

</div>

<details>
<summary><b>Explore Documentation Contents</b></summary>

- Project overview
- Problem statement
- Functional requirements
- Non-functional requirements
- System architecture
- Class design
- Module descriptions
- Input validation conditions
- Automated test cases
- Manual payment scenarios
- Execution instructions
- Sample console outputs
- Project limitations
- Future enhancements

</details>

---

## 16 / Limitations and Future Enhancements

<details>
<summary><b>Current Project Limitations</b></summary>

- No graphical user interface.
- No database connectivity.
- Uses sample credentials.
- Registration does not persist user accounts.
- Logout does not maintain actual session state.
- Email validation checks only basic conditions.
- Null inputs are not explicitly handled.
- Payment uses exact double comparison.
- Payment is not included in automated tests.
- No browser-based automation.
- No complete code coverage measurement.

</details>

### Development Roadmap

```mermaid
flowchart LR
    A[Core Java] --> B[OOP Architecture]
    B --> C[TestNG Automation]
    C --> D[Maven Reports]
    D -.-> E[Data Driven Testing]
    E -.-> F[Selenium]
    F -.-> G[Continuous Integration]

    style A fill:#047857,color:#fff
    style B fill:#047857,color:#fff
    style C fill:#047857,color:#fff
    style D fill:#047857,color:#fff
    style E fill:#334155,color:#fff
    style F fill:#334155,color:#fff
    style G fill:#334155,color:#fff
```

### Implemented Features

- [x] Core Java application
- [x] Object-Oriented Programming architecture
- [x] Login validation
- [x] Registration validation
- [x] Product validation
- [x] Payment validation logic
- [x] Logout validation
- [x] Maven dependency configuration
- [x] TestNG automated test cases
- [x] Technical documentation

### Planned Enhancements

- [ ] Automated payment test cases
- [ ] TestNG DataProvider
- [ ] Complete boundary value coverage
- [ ] Null and whitespace validation
- [ ] Database connectivity
- [ ] Secure authentication
- [ ] Shopping cart functionality
- [ ] BigDecimal currency calculations
- [ ] Improved test isolation
- [ ] Selenium WebDriver integration
- [ ] Advanced HTML reports
- [ ] GitHub Actions continuous testing
- [ ] JaCoCo code coverage reports

---

## 17 / Developer

<div align="center">

<img src="https://github.com/malvii-vikas-06.png" width="130" alt="Vikas Malviya"/>

### VIKAS MALVIYA

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=2800&pause=1000&color=00B8D9&center=true&vCenter=true&width=700&lines=Computer+Science+Student;Aspiring+Software+Tester;Manual+%26+Automation+Testing;Java+%7C+TestNG+%7C+Maven;Building+Quality+Through+Testing" alt="Developer Animation"/>

<br>

![Manual Testing](https://img.shields.io/badge/Manual_Testing-0078D4?style=flat-square)
![Automation](https://img.shields.io/badge/Automation_Testing-00A878?style=flat-square)
![Java](https://img.shields.io/badge/Core_Java-ED8B00?style=flat-square)
![TestNG](https://img.shields.io/badge/TestNG-25A162?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square)

<br>

[![GitHub](https://img.shields.io/badge/GITHUB-malvii--vikas--06-181717?style=for-the-badge&logo=github)](https://github.com/malvii-vikas-06)

[![Portfolio](https://img.shields.io/badge/EXPLORE-PERSONAL_PORTFOLIO-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://malvii-vikas-06.github.io/)

</div>

---

## 18 / Learning Outcomes

<div align="center">

![Java](https://img.shields.io/badge/JAVA-PROGRAMMING-ED8B00?style=for-the-badge)
![OOP](https://img.shields.io/badge/OOP-ARCHITECTURE-0078D4?style=for-the-badge)
![Testing](https://img.shields.io/badge/SOFTWARE-TESTING-00A878?style=for-the-badge)
![Automation](https://img.shields.io/badge/TEST-AUTOMATION-007EA7?style=for-the-badge)

</div>

Through this project, the following practical skills were developed:

- Java programming and Object-Oriented Programming.
- Functional test case design.
- Positive and negative testing.
- Boundary value analysis.
- Equivalence partitioning.
- TestNG annotations and assertions.
- Maven dependency management.
- Automated test execution.
- Test result analysis.
- Software testing documentation.
- Git and GitHub version control.

---

## 19 / Live Repository Analytics

<div align="center">

![Stars](https://img.shields.io/github/stars/malvii-vikas-06/Ecommerce-TestNG-Automation?style=for-the-badge&color=EAB308&logo=github)
![Forks](https://img.shields.io/github/forks/malvii-vikas-06/Ecommerce-TestNG-Automation?style=for-the-badge&color=0078D4&logo=github)
![Issues](https://img.shields.io/github/issues/malvii-vikas-06/Ecommerce-TestNG-Automation?style=for-the-badge&color=00A878)

<br>

![Repository Size](https://img.shields.io/github/repo-size/malvii-vikas-06/Ecommerce-TestNG-Automation?style=for-the-badge&color=003B73)
![Last Commit](https://img.shields.io/github/last-commit/malvii-vikas-06/Ecommerce-TestNG-Automation?style=for-the-badge&color=007EA7)
![Language](https://img.shields.io/github/languages/top/malvii-vikas-06/Ecommerce-TestNG-Automation?style=for-the-badge&color=ED8B00)

<br>

![Commit Activity](https://img.shields.io/github/commit-activity/m/malvii-vikas-06/Ecommerce-TestNG-Automation?style=flat-square&color=00A878)
![Language Count](https://img.shields.io/github/languages/count/malvii-vikas-06/Ecommerce-TestNG-Automation?style=flat-square&color=0078D4)

</div>

Repository badges update automatically using publicly available GitHub repository information.

---

## 20 / Technical References

| Resource | Official Documentation |
|---|---|
| Java | [Oracle Java Documentation](https://docs.oracle.com/en/java/) |
| Maven | [Apache Maven](https://maven.apache.org/) |
| TestNG | [TestNG Documentation](https://testng.org/) |
| Surefire | [Maven Surefire Plugin](https://maven.apache.org/surefire/maven-surefire-plugin/) |
| Eclipse | [Eclipse Documentation](https://help.eclipse.org/) |
| GitHub | [GitHub Documentation](https://docs.github.com/) |

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00B8D9&center=true&vCenter=true&width=750&lines=Quality+Is+Verified+Through+Testing.;Every+Test+Makes+Software+Better.;Build.+Validate.+Automate.+Improve.;Thank+You+For+Exploring+This+Project." alt="Animated Footer"/>

### Quality is not an assumption. It is verified through testing.

If you find this project useful, consider starring the repository.

[![Star Repository](https://img.shields.io/badge/STAR-THIS_REPOSITORY-EAB308?style=for-the-badge&logo=github&logoColor=white)](https://github.com/malvii-vikas-06/Ecommerce-TestNG-Automation)

<br>

**Designed and Developed by Vikas Malviya**

Copyright © 2026 Vikas Malviya

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07111F,30:003B73,70:007EA7,100:00D4AA&height=150&section=footer" width="100%" alt="Footer Banner"/>

</div>
