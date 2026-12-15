# 🛒 E-Commerce TestNG Automation Framework

<div align="center">

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-7.10.2-25A162?style=for-the-badge)
![Eclipse](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)

![Test Cases](https://img.shields.io/badge/Automated_Tests-14-blue?style=flat-square)
![Positive Tests](https://img.shields.io/badge/Positive_Tests-06-success?style=flat-square)
![Negative Tests](https://img.shields.io/badge/Negative_Tests-08-red?style=flat-square)
![Modules](https://img.shields.io/badge/Functional_Modules-05-orange?style=flat-square)

### Java-Based Functional Testing | Maven | TestNG | OOP

*A structured e-commerce testing project demonstrating business logic validation, automated test execution, positive and negative testing, and boundary value analysis.*

[Project Documentation](docs/Ecommerce_Project_Documentation.pdf) •
[Test Cases](#-08--automated-test-cases) •
[Execution Guide](#-12--installation-and-execution) •
[Developer](#-17--developer)

</div>

---

## 📌 01 / Project Overview

The E-Commerce TestNG Automation Framework is a Java-based software testing project designed to validate the fundamental functionalities of an e-commerce application.

The project implements five functional modules:

- User Login
- User Registration
- Product Validation
- Payment Validation
- User Logout

The application uses Java Object-Oriented Programming principles to separate business logic, user information, and automated testing.

TestNG is used to verify actual results against expected results, while Apache Maven manages project dependencies, compilation, test execution, and report generation.

> This project focuses on method-level functional testing. It does not require a browser, graphical interface, database, or external e-commerce website.

---

## 🎯 02 / Project Objectives

- Understand the fundamentals of software testing.
- Implement automated functional test cases.
- Validate positive and negative input conditions.
- Perform boundary value analysis.
- Understand TestNG annotations and assertions.
- Implement Object-Oriented Programming concepts.
- Manage dependencies using Apache Maven.
- Generate automated test execution reports.
- Identify incorrect application behaviour through assertions.
- Improve code maintainability and reusability.

---

## 📊 03 / Project Statistics

<div align="center">

| Total Modules | Automated Tests | Positive Tests | Negative Tests |
|:-------------:|:---------------:|:--------------:|:--------------:|
| 05 | 14 | 06 | 08 |

</div>

### Test Case Distribution

| Module | Positive | Negative | Total | Testing Type |
|--------|:--------:|:--------:|:-----:|--------------|
| Login | 1 | 3 | 4 | Automated |
| Registration | 1 | 3 | 4 | Automated |
| Product Validation | 3 | 1 | 4 | Automated |
| Payment | — | — | — | Manual scenarios |
| Logout | 1 | 1 | 2 | Automated |
| **Total** | **6** | **8** | **14** | **TestNG** |

### Automated Test Distribution

```text
Login          ████████████████████  4
Registration   ████████████████████  4
Products       ████████████████████  4
Logout         ██████████            2
Payment                              0
```

Payment validation is implemented in the application but is not included in the current automated test suite.

---

## 🛠️ 04 / Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 17 | Application development |
| TestNG | 7.10.2 | Automated testing framework |
| Apache Maven | Maven 3.x recommended | Build and dependency management |
| Maven Compiler Plugin | 3.13.0 | Java source compilation |
| Maven Surefire Plugin | 3.2.5 | Automated test execution |
| SLF4J Simple | 1.7.36 | Logging |
| Eclipse IDE | — | Development environment |
| Git | — | Version control |
| GitHub | — | Source code hosting |

---

## 📂 05 / Project Structure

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
|------|-------------|
| `User.java` | Stores username, email and password using encapsulation. |
| `Ecommerce.java` | Abstract parent class defining application operations. |
| `EcommerceService.java` | Implements the business logic and validation conditions. |
| `EcommerceTest.java` | Contains all 14 automated TestNG test cases. |
| `pom.xml` | Configures Maven dependencies, Java version and build plugins. |
| `.gitignore` | Excludes generated files and local IDE configuration. |
| `docs/` | Contains detailed project documentation. |
| `README.md` | Explains project functionality and execution. |

---

## 🏗️ 06 / System Architecture

```mermaid
flowchart TD
    A[Maven Build] --> B[TestNG Framework]
    B --> C[EcommerceTest.java]
    C --> D[Ecommerce.java]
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
    J --> L
    K --> L

    L --> M[Expected vs Actual Result]
    M --> N[Test Execution Report]
```

### Object-Oriented Programming Concepts

| Concept | Implementation |
|---------|----------------|
| Encapsulation | Private fields with getters and setters in User.java |
| Abstraction | Abstract methods declared in Ecommerce.java |
| Inheritance | EcommerceService extends Ecommerce |
| Polymorphism | Parent reference invokes overridden child methods |
| Composition | EcommerceService contains a User object |
| Constructor | Initializes user information |
| Method Overriding | Implements abstract application methods |

### Abstract Class

The Ecommerce abstract class defines the required operations:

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

### Runtime Polymorphism

```java
private Ecommerce service = new EcommerceService();
```

Here:

- `Ecommerce` is the parent class.
- `service` is the reference variable.
- `new EcommerceService()` creates the child-class object.
- The parent reference calls the overridden methods implemented by EcommerceService.

---

## ⚙️ 07 / Functional Modules and Validation Conditions

### 7.1 User Login

The login module compares the supplied username and password with the stored sample user credentials.

Both credentials must match for successful login.

#### Validation Logic

```text
Username matches AND Password matches
                 |
                 v
              true
```

If either credential is incorrect, the method returns `false`.

| Username | Password | Return Value | Explanation |
|----------|----------|:------------:|-------------|
| Correct | Correct | `true` | Both credentials match. |
| Correct | Incorrect | `false` | Password validation fails. |
| Incorrect | Correct | `false` | Username validation fails. |
| Empty | Empty | `false` | Credentials do not match. |

---

### 7.2 User Registration

The registration module validates basic user information before returning a registration result.

#### Registration Conditions

1. Username must not be empty.
2. Email must contain the `@` symbol.
3. Email must contain a dot (`.`).
4. Password must contain at least six characters.

All required conditions must be satisfied.

#### Illustrative Inputs

| Username | Email | Password | Expected Result |
|----------|-------|----------|:---------------:|
| testuser | test@example.com | Test123 | `true` |
| Empty | Empty | Empty | `false` |
| testuser | testexample.com | Test123 | `false` |
| testuser | test@example.com | 123 | `false` |
| testuser | test@example | Test123 | `false` |
| testuser | test@example.com | 123456 | `true` |

The last two rows illustrate additional validation conditions and are not separate tests in the existing 14-test suite.

A successful result indicates that basic validation passed. It does not create or save an account in a database.

---

### 7.3 Product Validation

The product module validates product IDs within a predefined range.

#### Valid Product Range

```text
Minimum Product ID : 1
Maximum Product ID : 30
```

#### Java Condition

```java
if (productId >= 1 && productId <= 30) {
    return true;
} else {
    return false;
}
```

#### Product Validation Results

| Product ID | Expected Result | Explanation |
|:----------:|:---------------:|-------------|
| -1 | `false` | Negative product ID |
| 0 | `false` | Below minimum boundary |
| 1 | `true` | Minimum valid boundary |
| 15 | `true` | Valid intermediate value |
| 30 | `true` | Maximum valid boundary |
| 31 | `false` | Above maximum boundary |
| 100 | `false` | Outside permitted range |

The current automated suite specifically tests IDs 1, 15, 30 and 31.

#### Boundary Value Analysis

```text
INVALID       VALID PRODUCT RANGE        INVALID

   0       1 ------------------- 30        31
   ✗       ✓                     ✓         ✗
           ↑                     ↑
       Minimum               Maximum
```

The module validates product IDs rather than retrieving actual products from an inventory.

---

### 7.4 Payment Validation

The payment module checks whether the entered payment amount matches the total amount.

#### Java Condition

```java
if (amount == total && amount > 0) {
    return true;
} else {
    return false;
}
```

#### Payment Conditions

- Payment amount must equal the total amount.
- Payment amount must be greater than zero.
- Underpayment is rejected.
- Overpayment is rejected.
- Zero and negative payments are rejected.

| Amount | Total | Expected Result | Explanation |
|-------:|------:|:---------------:|-------------|
| 1500 | 1500 | `true` | Exact positive payment |
| 1000 | 1500 | `false` | Insufficient payment |
| 2000 | 1500 | `false` | Excess payment |
| 0 | 0 | `false` | Zero payment |
| -100 | -100 | `false` | Negative payment |

> Payment validation is implemented but is currently outside the automated TestNG suite. These scenarios are intended for manual verification.

No real financial transaction is performed.

---

### 7.5 User Logout

The logout module checks the supplied login status.

#### Validation Logic

```java
if (loggedIn == true) {
    return true;
} else {
    return false;
}
```

| Login Status | Expected Result | Explanation |
|:------------:|:---------------:|-------------|
| `true` | `true` | Logged-in user is eligible to log out. |
| `false` | `false` | User is not currently logged in. |

The module demonstrates boolean validation. It does not maintain or terminate an actual authenticated session.

---

## 🧪 08 / Automated Test Cases

The project contains 14 automated functional test cases implemented using TestNG.

### Login Test Cases

| Test ID | Test Method | Test Condition | Expected Output | Type |
|---------|-------------|----------------|:---------------:|------|
| TC_01 | testLogin1() | Correct username and password | `true` | Positive |
| TC_02 | testLogin2() | Incorrect password | `false` | Negative |
| TC_03 | testLogin3() | Incorrect username | `false` | Negative |
| TC_04 | testLogin4() | Empty credentials | `false` | Negative |

#### TC_01 — Valid Login

- Precondition: Sample user credentials are available.
- Action: Enter the correct username and password.
- Expected output: `true`
- Reason: Both credentials match.
- Pass condition: Actual result equals `true`.

#### TC_02 — Invalid Password

- Action: Enter the correct username and incorrect password.
- Expected output: `false`
- Reason: Password does not match the stored value.
- Pass condition: Actual result equals `false`.

#### TC_03 — Invalid Username

- Action: Enter an incorrect username and correct password.
- Expected output: `false`
- Reason: Username validation fails.
- Pass condition: Actual result equals `false`.

#### TC_04 — Empty Credentials

- Action: Submit empty username and password.
- Expected output: `false`
- Reason: Empty credentials do not match the stored credentials.
- Pass condition: Actual result equals `false`.

---

### Registration Test Cases

| Test ID | Test Method | Test Condition | Expected Output | Type |
|---------|-------------|----------------|:---------------:|------|
| TC_05 | testRegister1() | Valid registration details | `true` | Positive |
| TC_06 | testRegister2() | All fields empty | `false` | Negative |
| TC_07 | testRegister3() | Email missing @ symbol | `false` | Negative |
| TC_08 | testRegister4() | Password contains 3 characters | `false` | Negative |

#### TC_05 — Valid Registration

- Action: Enter a nonempty username, acceptable email and password of at least six characters.
- Expected output: `true`
- Reason: All registration conditions are satisfied.
- Pass condition: Actual result equals `true`.

#### TC_06 — Empty Registration Fields

- Action: Submit empty registration details.
- Expected output: `false`
- Reason: Mandatory validation conditions are not satisfied.
- Pass condition: Actual result equals `false`.

#### TC_07 — Invalid Email

- Action: Enter an email address without the @ symbol.
- Expected output: `false`
- Reason: Email validation fails.
- Pass condition: Actual result equals `false`.

#### TC_08 — Short Password

- Action: Enter a password containing only three characters.
- Expected output: `false`
- Reason: Password length is below six characters.
- Pass condition: Actual result equals `false`.

---

### Product Test Cases

| Test ID | Test Method | Input | Expected Output | Type |
|---------|-------------|:-----:|:---------------:|------|
| TC_09 | testProduct1() | 1 | `true` | Lower boundary |
| TC_10 | testProduct2() | 15 | `true` | Positive |
| TC_11 | testProduct3() | 30 | `true` | Upper boundary |
| TC_12 | testProduct4() | 31 | `false` | Negative boundary |

#### TC_09 — Minimum Product ID

- Input: `1`
- Expected output: `true`
- Reason: Product ID 1 is the minimum accepted value.
- Pass condition: Actual result equals `true`.

#### TC_10 — Valid Product ID

- Input: `15`
- Expected output: `true`
- Reason: Product ID 15 lies within the valid range.
- Pass condition: Actual result equals `true`.

#### TC_11 — Maximum Product ID

- Input: `30`
- Expected output: `true`
- Reason: Product ID 30 is the maximum accepted value.
- Pass condition: Actual result equals `true`.

#### TC_12 — Invalid Product ID

- Input: `31`
- Expected output: `false`
- Reason: Product ID exceeds the maximum permitted value.
- Pass condition: Actual result equals `false`.

---

### Logout Test Cases

| Test ID | Test Method | Input | Expected Output | Type |
|---------|-------------|:-----:|:---------------:|------|
| TC_13 | testLogout1() | `true` | `true` | Positive |
| TC_14 | testLogout2() | `false` | `false` | Negative |

#### TC_13 — Successful Logout Validation

- Precondition: Supplied login status is true.
- Action: Call the logout method.
- Expected output: `true`
- Reason: The supplied status indicates a logged-in user.
- Pass condition: Actual result equals `true`.

#### TC_14 — Logout Without Login

- Precondition: Supplied login status is false.
- Action: Call the logout method.
- Expected output: `false`
- Reason: The supplied status indicates that the user is not logged in.
- Pass condition: Actual result equals `false`.

---

## 💳 09 / Manual Payment Test Scenarios

The following payment test cases are proposed for manual verification.

| Test ID | Amount | Total | Expected | Execution Status |
|---------|-------:|------:|:--------:|------------------|
| MP_01 | 1500 | 1500 | `true` | Not recorded |
| MP_02 | 1000 | 1500 | `false` | Not recorded |
| MP_03 | 2000 | 1500 | `false` | Not recorded |
| MP_04 | 0 | 0 | `false` | Not recorded |
| MP_05 | -100 | -100 | `false` | Not recorded |

### Testing Approach

- Verify successful validation with an exact positive amount.
- Verify rejection of insufficient payments.
- Verify rejection of excessive payments.
- Verify rejection of zero payments.
- Verify rejection of negative payments.

---

## 🔬 10 / Testing Techniques

### Functional Testing

Verifies whether application methods behave according to their defined requirements.

### Positive Testing

Uses valid inputs to verify successful application behaviour.

Example:

```java
service.product(15);
```

Expected result:

```text
true
```

### Negative Testing

Uses invalid inputs to verify that incorrect operations are rejected.

Example:

```java
service.product(31);
```

Expected result:

```text
false
```

### Boundary Value Analysis

Tests values at or near the permitted limits.

Example:

```text
1  → Minimum valid boundary
30 → Maximum valid boundary
31 → Invalid upper boundary
```

### Equivalence Partitioning

Divides inputs into valid and invalid groups.

```text
Valid partition   : Product IDs 1 to 30
Invalid partition : Product IDs below 1 or above 30
```

### Unit-Level Testing

Tests individual Java methods directly without depending on a browser, database or graphical interface.

---

## 🔄 11 / TestNG Execution Lifecycle

The project uses three important TestNG annotations.

| Annotation | Purpose |
|------------|---------|
| @BeforeMethod | Executes before every test method. |
| @Test | Identifies an automated test method. |
| @AfterMethod | Executes after every test method. |

### BeforeMethod

```java
@BeforeMethod
public void beforeTest() {
    System.out.println("Test Case Started");
}
```

Output:

```text
Test Case Started
```

This message indicates that an individual test is about to execute.

### Test Method

Illustrative product test:

```java
@Test
public void testProduct2() {

    boolean result = service.product(15);

    Assert.assertEquals(result, true);

    System.out.println("Valid Product Test Passed");
}
```

### AfterMethod

```java
@AfterMethod(alwaysRun = true)
public void afterTest() {

    System.out.println("Test Case Completed");
    System.out.println("");
}
```

Output:

```text
Test Case Completed
```

The `alwaysRun = true` configuration allows the after-method operation to execute even when a test fails.

### Execution Flow

```mermaid
flowchart TD
    A[Start Maven Test] --> B[Load TestNG]
    B --> C[BeforeMethod]
    C --> D[Execute Test Method]
    D --> E[Compare Actual and Expected]
    E --> F{Results Match?}
    F -->|Yes| G[Test Passed]
    F -->|No| H[Assertion Failed]
    G --> I[AfterMethod]
    H --> I
    I --> J{More Tests?}
    J -->|Yes| C
    J -->|No| K[Generate Test Report]
```

---

## 🚀 12 / Installation and Execution

### Prerequisites

Ensure the following software is available:

- Java Development Kit 17 or compatible newer JDK
- Apache Maven
- Git
- Eclipse IDE (optional for command-line execution)

### Step 1 — Clone Repository

```bash
git clone https://github.com/malvii-vikas-06/Ecommerce-TestNG-Automation.git
```

### Step 2 — Open Project Directory

```bash
cd Ecommerce-TestNG-Automation
```

### Step 3 — Verify Java

```bash
java -version
```

### Step 4 — Verify Maven

```bash
mvn -version
```

### Step 5 — Execute Automated Tests

```bash
mvn clean test
```

This command:

1. Removes previously generated build files.
2. Downloads required dependencies if necessary.
3. Compiles Java application classes.
4. Compiles TestNG test classes.
5. Executes the automated test suite.
6. Generates test execution reports.

### Execute Only EcommerceTest

```bash
mvn -Dtest=EcommerceTest test
```

### Execute an Individual Test

```bash
mvn "-Dtest=EcommerceTest#testProduct2" test
```

---

### Running Through Eclipse IDE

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

---

## 📟 13 / Console Output and Result Explanation

The following is an illustrative successful console output. Exact message wording and execution order may vary.

### Successful Login Test

```text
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

### Invalid Password Test

```text
Test Case Started
Invalid Password Test Passed
Test Case Completed
```

Explanation:

- An incorrect password is supplied.
- The login method returns false.
- The expected result is also false.
- The negative test therefore passes.

### Product Validation Test

```text
Test Case Started
Valid Product Test Passed
Test Case Completed
```

Explanation:

- A product ID within the permitted range is supplied.
- The product method returns true.
- The assertion succeeds.

### Expected Successful Maven Summary

```text
[INFO] -------------------------------------------------------
[INFO] T E S T S
[INFO] -------------------------------------------------------

[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0

[INFO] -------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] -------------------------------------------------------
```

### Understanding the Maven Output

| Output | Meaning |
|--------|---------|
| Tests run: 14 | Fourteen automated tests were executed. |
| Failures: 0 | No assertion failures occurred. |
| Errors: 0 | No execution errors were reported. |
| Skipped: 0 | No tests were skipped. |
| BUILD SUCCESS | Maven completed the requested build successfully. |

### Understanding Assertions

```java
Assert.assertEquals(actualResult, expectedResult);
```

The first parameter represents the actual result returned by the application.

The second parameter represents the expected result defined by the tester.

| Actual Result | Expected Result | Test Status |
|:-------------:|:---------------:|:-----------:|
| true | true | PASS |
| false | false | PASS |
| true | false | FAIL |
| false | true | FAIL |

> A false application result does not automatically indicate a failed test. A negative test passes when the application correctly rejects invalid input.

### Example of an Assertion Failure

```text
Expected Result : true
Actual Result   : false
Test Status     : FAIL
```

This indicates that the application's actual behaviour does not match the expected behaviour.

### Test Pass Percentage

```text
Pass Percentage = (Passed Tests / Executed Tests) × 100
```

If all fourteen tests pass:

```text
Pass Percentage = (14 / 14) × 100

Pass Percentage = 100%
```

A previous implementation successfully executed all 14 tests. The latest simplified implementation should be rerun to confirm its current results.

A 100% test pass rate does not imply 100% application or source-code coverage.

---

## 📈 14 / Test Execution Reports

After running the Maven test command, reports are generated inside:

```text
target/surefire-reports/
```

Depending on the test configuration, generated files may include:

```text
target/
└── surefire-reports/
    ├── TEST-*.xml
    └── *.txt
```

These reports provide information about:

- Executed test cases
- Passed and failed tests
- Skipped tests
- Assertion failures
- Execution errors
- Test execution duration

The target directory is excluded from Git because Maven regenerates it automatically.

---

## 📄 15 / Project Documentation

The complete project documentation includes:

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

<div align="center">

[![View Documentation](https://img.shields.io/badge/View_Project_Documentation-PDF-D32F2F?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](docs/Ecommerce_Project_Documentation.pdf)

</div>

---

## 🔮 16 / Limitations and Future Enhancements

### Current Limitations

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

### Future Enhancements

- [ ] Add automated payment test cases.
- [ ] Add TestNG DataProvider for data-driven testing.
- [ ] Implement complete boundary value coverage.
- [ ] Add null and whitespace validation.
- [ ] Implement database connectivity.
- [ ] Implement secure user authentication.
- [ ] Introduce shopping cart functionality.
- [ ] Use BigDecimal for currency calculations.
- [ ] Improve test isolation.
- [ ] Integrate Selenium WebDriver.
- [ ] Generate advanced HTML test reports.
- [ ] Integrate GitHub Actions for continuous testing.
- [ ] Add JaCoCo code coverage reports.

---

## 👨‍💻 17 / Developer

<div align="center">

### Vikas Malviya

**Computer Science Student | Aspiring Software Tester**

Manual Testing • Automation Testing • Java • TestNG • Maven

[![GitHub](https://img.shields.io/badge/GitHub-malvii--vikas--06-181717?style=for-the-badge&logo=github)](https://github.com/malvii-vikas-06)

[![Portfolio](https://img.shields.io/badge/Personal_Portfolio-Visit_Website-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://malvii-vikas-06.github.io/)

</div>

---

## 🎓 18 / Learning Outcomes

Through this project, the following practical skills were developed:

- Java programming and OOP.
- Functional test case design.
- Positive and negative testing.
- Boundary value analysis.
- TestNG annotations and assertions.
- Maven dependency management.
- Automated test execution.
- Test result analysis.
- Software testing documentation.
- Git and GitHub version control.

---

<div align="center">

### ⭐ Quality is not an assumption. It is verified through testing.

If you find this project useful, consider starring the repository.

![Repository Stars](https://img.shields.io/github/stars/malvii-vikas-06/Ecommerce-TestNG-Automation?style=flat-square)
![Repository Size](https://img.shields.io/github/repo-size/malvii-vikas-06/Ecommerce-TestNG-Automation?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/malvii-vikas-06/Ecommerce-TestNG-Automation?style=flat-square)
![Languages](https://img.shields.io/github/languages/top/malvii-vikas-06/Ecommerce-TestNG-Automation?style=flat-square)

**Designed and Developed by Vikas Malviya**

Copyright © 2026 Vikas Malviya

</div>
