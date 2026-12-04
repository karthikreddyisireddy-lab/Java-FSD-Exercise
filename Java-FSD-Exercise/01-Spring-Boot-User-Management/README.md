# Spring Boot User Registration API

A beginner-friendly Spring Boot REST API project, reconstructed from the Java source and Maven configuration embedded in the supplied build guide.

## Project details

- Java: 21
- Spring Boot: 3.5.7
- Build tool: Maven
- Base API path: `/api/users`
- Storage: in-memory `ArrayList<User>` (no database)
- API documentation: Swagger UI / OpenAPI

**Important:** user data is held in memory and is cleared when the application stops or restarts. This is a learning project, not a production persistence or complete authentication system. Passwords are stored as BCrypt hashes and are not included in API responses.

## 1. Requirements

Install:

- JDK 21
- Apache Maven 3.6.3 or later
- VS Code with Java extensions, or Eclipse / IntelliJ IDEA

Check the tools from a terminal:

```bash
java -version
mvn -version
```

## 2. Open the project

Extract the ZIP file and open the `stage-03-user-registration-AL` folder — the folder containing `pom.xml` — in your IDE.

## 3. Build the project

Run these commands from the project root (the same folder as `pom.xml`):

```bash
mvn clean install
```

Wait for Maven to report `BUILD SUCCESS`.

## 4. Run the application

```bash
mvn spring-boot:run
```

The embedded Tomcat server starts on port `8080`. Keep the terminal open while testing. Stop the application with `Ctrl + C`.

## 5. Open API documentation

With the application running, open:

- Swagger UI: <http://localhost:8080/swagger-ui/index.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>

Use **Try it out** in Swagger UI to call each endpoint.

## 6. API endpoints

| Method | Endpoint | Purpose | Success status |
|---|---|---|---|
| `POST` | `/api/users/register` | Register a user | `201 Created` |
| `GET` | `/api/users` | Get all users | `200 OK` |
| `GET` | `/api/users/{id}` | Get a user by ID | `200 OK` |
| `PUT` | `/api/users/{id}` | Update profile details | `200 OK` |
| `DELETE` | `/api/users/{id}` | Delete a user | `204 No Content` |

### Register a user

`POST /api/users/register`

```json
{
  "firstName": "Arun",
  "lastName": "Kumar",
  "email": "arun@example.com",
  "password": "StrongPass123",
  "mobileNumber": "9876543210"
}
```

Example response (the password is intentionally omitted):

```json
{
  "id": 1,
  "firstName": "Arun",
  "lastName": "Kumar",
  "email": "arun@example.com",
  "mobileNumber": "9876543210"
}
```

### Get all users

`GET /api/users`

### Get user by ID

`GET /api/users/1`

### Update user profile

`PUT /api/users/1`

```json
{
  "firstName": "Arun Raj",
  "lastName": "Kumar",
  "email": "arun@example.com",
  "mobileNumber": "9876543210"
}
```

The update request intentionally does not accept a password.

### Delete user

`DELETE /api/users/1`

A successful delete returns `204 No Content`.

## 7. Important validation and error cases

- Registering an email that already exists: `409 Conflict`
- Invalid email, missing first/last name, or invalid mobile number: `400 Bad Request`
- Password shorter than 8 characters or longer than 72 characters: `400 Bad Request`
- Reading, updating, or deleting an unknown ID: `404 Not Found`
- Mobile number must contain exactly 10 digits.

## 8. Project structure

```text
stage-03-user-registration-AL/
├── pom.xml
├── README.md
└── src/
    └── main/
        └── java/
            └── com/training/userregistration/
                ├── UserRegistrationApplication.java
                ├── config/
                │   ├── OpenApiConfig.java
                │   └── PasswordConfig.java
                ├── controller/
                │   └── UserController.java
                ├── dto/
                │   ├── RegisterRequest.java
                │   ├── UpdateUserRequest.java
                │   └── UserResponse.java
                ├── exception/
                │   ├── DuplicateEmailException.java
                │   ├── GlobalExceptionHandler.java
                │   └── ResourceNotFoundException.java
                ├── model/
                │   └── User.java
                └── service/
                    └── UserService.java
```

## 9. How the request flows

```text
Swagger UI / Postman
        ↓
HTTP JSON request
        ↓
UserController
        ↓
DTO validation
        ↓
UserService
        ↓
User model and ArrayList
        ↓
UserResponse (password excluded)
        ↓
HTTP response
```

There is no Repository layer or database in this version. `UserService` communicates directly with the in-memory `ArrayList`.
