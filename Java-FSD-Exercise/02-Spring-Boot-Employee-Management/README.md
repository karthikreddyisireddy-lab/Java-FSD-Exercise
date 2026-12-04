# Employee Management — Spring Boot REST API

This project was reconstructed from the supplied **Employee Management — Spring Boot Build Guide**.

## Project configuration

- Project: Maven / Java
- Spring Boot: 3.5.7
- Java: 21
- Group: `com.training`
- Artifact: `employee-management`
- Package: `com.training.employeemanagement`
- Packaging: JAR

## Features

- Create, list, retrieve, update, and delete employees
- Filter employees by department and employment type
- DTO validation and service-level business rules
- Duplicate email and mobile-number checks
- Centralized API exception responses
- Swagger UI / OpenAPI documentation

## Storage

The guide intentionally uses an in-memory `ArrayList` in `EmployeeService`. There is no database or repository. Employee records are lost when the application stops or restarts.

## Requirements

- JDK 21
- Apache Maven
- Internet access on the first build so Maven can download dependencies

Verify your tools:

```bash
java -version
mvn -version
```

## Build and run

Run from the folder containing `pom.xml`:

```bash
mvn clean install
mvn spring-boot:run
```

The guide expects the embedded Tomcat server to start on port `8080`.

Swagger UI: `http://localhost:8080/swagger-ui/index.html`

OpenAPI JSON: `http://localhost:8080/v3/api-docs`

To create and run the packaged JAR:

```bash
mvn clean package
java -jar target/employee-management-0.0.1-SNAPSHOT.jar
```

## API endpoints

| Operation | Method | Endpoint | Success |
|---|---|---|---|
| Create employee | POST | `/api/employees` | `201 Created` |
| Get all employees | GET | `/api/employees` | `200 OK` |
| Get by ID | GET | `/api/employees/{id}` | `200 OK` |
| Update employee | PUT | `/api/employees/{id}` | `200 OK` |
| Delete employee | DELETE | `/api/employees/{id}` | `204 No Content` |
| Filter by department | GET | `/api/employees/department/{department}` | `200 OK` |
| Filter by employment type | GET | `/api/employees/type/{type}` | `200 OK` |

Allowed departments: `IT`, `HR`, `FINANCE`, `MARKETING`, `SALES`, `OPERATIONS`.

Allowed genders: `MALE`, `FEMALE`, `OTHER`.

Allowed employment types: `FULL_TIME`, `PART_TIME`, `CONTRACT`.

## Test with Swagger or Postman

Use `sample-requests/create-employee.json` as the body for:

```http
POST http://localhost:8080/api/employees
Content-Type: application/json
```

Use the generated `employeeId` to test the read, update, and delete routes. A sample modified PUT body is in `sample-requests/update-employee.json`:

```http
PUT http://localhost:8080/api/employees/1
Content-Type: application/json
```

The guide's negative cases include duplicate email/mobile (`409`), invalid fields or business rules (`400`), and unknown employee IDs (`404`).

## Validation and business rules

The request DTO checks required fields, email format, 10-digit mobile number, past date of birth, joining date today or later, minimum salary of 10000, experience from 0 through 40 years, one to five nonblank skills, six-digit PIN code, and designation/address lengths.

The service enforces minimum age of 18, allowed gender/department/employment type values, and unique email/mobile values.

## Package structure

```text
src/main/java/com/training/employeemanagement/
├── EmployeeManagementApplication.java
├── model/Employee.java
├── dto/
│   ├── EmployeeRequest.java
│   └── EmployeeResponse.java
├── service/EmployeeService.java
├── controller/EmployeeController.java
├── config/OpenApiConfig.java
└── exception/
    ├── ResourceNotFoundException.java
    ├── DuplicateEmployeeException.java
    └── GlobalExceptionHandler.java
```

## Source note

The guide shows `PasswordConfig.java` as a reference snippet, but it is not in the guide's project package tree and the supplied `pom.xml` does not include the Spring Security Crypto dependency. It is therefore not included in this project. The Java files and Maven configuration above are extracted from the guide.
