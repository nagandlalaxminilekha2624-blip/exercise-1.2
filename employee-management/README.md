# Employee Management System API

Spring Boot 3.5.7 (Java 21, Maven) REST API for employee management with in-memory `ArrayList` storage, bean validation (date, numeric, regex, collection and business-rule checks), global exception handling and Swagger UI.

## Quick start
```bash
mvn clean install
mvn spring-boot:run
```
- Swagger UI: http://localhost:8080/swagger-ui/index.html

## Endpoints
| Operation | Method | Path |
|---|---|---|
| Create | POST | `/api/employees` |
| Get all | GET | `/api/employees` |
| Get by ID | GET | `/api/employees/{id}` |
| Update | PUT | `/api/employees/{id}` |
| Delete | DELETE | `/api/employees/{id}` |
| By department | GET | `/api/employees/department/{department}` |
| By employment type | GET | `/api/employees/type/{type}` |

## Project layout
```
src/main/java/com/training/employeemanagement/
├── EmployeeManagementApplication.java
├── model/        Employee
├── dto/          EmployeeRequest, EmployeeResponse
├── service/      EmployeeService
├── controller/   EmployeeController
├── config/       OpenApiConfig
└── exception/    ResourceNotFoundException, DuplicateEmployeeException, GlobalExceptionHandler
```

## Build workflow (step by step)
Full guide with all the code: [docs/BUILD_GUIDE.md](docs/BUILD_GUIDE.md)
(interactive HTML version: [docs/build-guide.html](docs/build-guide.html)).

1. Create the Spring Boot project
2. Create package structure
3. Main application class
4. Employee model
5. Request and response DTOs
6. Swagger configuration
7. Custom exceptions and global handler
8. EmployeeService – business logic
9. EmployeeController
10. Open Swagger UI
11. Test all API endpoints
12. End-to-end request flow
13. Practice challenges and submission checklist

> Data is stored in an `ArrayList`; restarting the app clears all employees.
