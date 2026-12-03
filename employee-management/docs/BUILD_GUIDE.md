> Original interactive version: [`build-guide.html`](build-guide.html) (open in a browser).

# Employee Management System

Build a Spring Boot REST API from scratch. This second exercise extends User Management with date, numeric, regex, collection and business-rule validation.

**Tech:** Java 21 · Spring Boot 3.5.7 · Maven · ArrayList storage · Swagger UI

## Step 01 – Create the Spring Boot project

Generate the project using Spring Initializr.

Open [Spring Initializr](https://start.spring.io/) and choose:

| Setting            | Value                             |
|--------------------|-----------------------------------|
| Project / Language | Maven / Java                      |
| Spring Boot        | 3.5.7                             |
| Group              | `com.training`                    |
| Artifact           | `employee-management`             |
| Package            | `com.training.employeemanagement` |
| Packaging / Java   | Jar / 21                          |

Select dependencies: **Spring Web, Validation, Spring Boot Starter Test**. Generate, extract and open the project.

### Replace pom.xml

Project root / pom.xml

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
 <parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.5.7</version>
  <relativePath/>
 </parent>
 <groupId>com.training</groupId>
 <artifactId>employee-management</artifactId>
 <version>0.0.1-SNAPSHOT</version>
 <properties><java.version>21</java.version></properties>
 <dependencies>
  <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
  <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
  <dependency><groupId>org.springdoc</groupId><artifactId>springdoc-openapi-starter-webmvc-ui</artifactId><version>2.8.9</version></dependency>
  <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
 </dependencies>
 <build><plugins><plugin><groupId>org.springframework.boot</groupId><artifactId>spring-boot-maven-plugin</artifactId></plugin></plugins></build>
</project>
```

``` bash
java -version
mvn -version
mvn clean install
```

Continue after Maven reports BUILD SUCCESS.

``` bash
mvn clean install
mvn spring-boot:run
```

If Maven is not installed, use the wrapper:

``` bash
./mvnw clean install
./mvnw spring-boot:run
```

Expected startup message: `Tomcat started on port 8080`.

Swagger UI: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

If port 8080 is occupied on macOS:

``` bash
lsof -i :8080
kill <PID>
```

### Run checkpoint

Start the application once now, confirm that it starts successfully on port 8080, and then stop it. Continue with the implementation stages in the order below.

## Step 02 – Create package structure

Create these packages inside the root application package.

    com.training.employeemanagement
    ├── EmployeeManagementApplication.java
    ├── model/
    │   └── Employee.java
    ├── dto/
    │   ├── EmployeeRequest.java
    │   └── EmployeeResponse.java
    ├── service/
    │   └── EmployeeService.java
    ├── controller/
    │   └── EmployeeController.java
    ├── config/
    │   └── OpenApiConfig.java
    └── exception/
        ├── ResourceNotFoundException.java
        ├── DuplicateEmployeeException.java
        └── GlobalExceptionHandler.java

Create Java packages under `com.training.employeemanagement`. We use one request DTO for create and update to avoid duplicating the same validation rules. No repository package is needed because storage is an ArrayList.

## Step 03 – Main application class

The entry point that starts Spring Boot.

EmployeeManagementApplication.java

``` java
package com.training.employeemanagement;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class EmployeeManagementApplication {
    public static void main(String[] args) {
        SpringApplication.run(EmployeeManagementApplication.class, args);
    }
}
```

`@SpringBootApplication` enables auto-configuration and component scanning. Spring scans subpackages for controllers, services and configuration.

## Step 04 – Employee model

Represents one employee stored in the ArrayList.

model/Employee.java

``` java
package com.training.employeemanagement.model;

import java.time.LocalDate;
import java.util.List;

public class Employee {
    private Integer employeeId;
    private String firstName;
    private String lastName;
    private String email;
    private String mobileNumber;
    private LocalDate dateOfBirth;
    private String gender;
    private String department;
    private String designation;
    private Double salary;
    private LocalDate joiningDate;
    private String employmentType;
    private Integer experience;
    private List<String> skills;
    private String pinCode;
    private String address;

    public Employee() {}

    public Employee(Integer employeeId, String firstName, String lastName, String email,
                    String mobileNumber, LocalDate dateOfBirth, String gender,
                    String department, String designation, Double salary,
                    LocalDate joiningDate, String employmentType, Integer experience,
                    List<String> skills, String pinCode, String address) {
        this.employeeId = employeeId;
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
        this.mobileNumber = mobileNumber;
        this.dateOfBirth = dateOfBirth;
        this.gender = gender;
        this.department = department;
        this.designation = designation;
        this.salary = salary;
        this.joiningDate = joiningDate;
        this.employmentType = employmentType;
        this.experience = experience;
        this.skills = List.copyOf(skills);
        this.pinCode = pinCode;
        this.address = address;
    }

    public Integer getEmployeeId() { return employeeId; }
    public void setEmployeeId(Integer employeeId) { this.employeeId = employeeId; }
    public String getFirstName() { return firstName; }
    public void setFirstName(String firstName) { this.firstName = firstName; }
    public String getLastName() { return lastName; }
    public void setLastName(String lastName) { this.lastName = lastName; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getMobileNumber() { return mobileNumber; }
    public void setMobileNumber(String mobileNumber) { this.mobileNumber = mobileNumber; }
    public LocalDate getDateOfBirth() { return dateOfBirth; }
    public void setDateOfBirth(LocalDate dateOfBirth) { this.dateOfBirth = dateOfBirth; }
    public String getGender() { return gender; }
    public void setGender(String gender) { this.gender = gender; }
    public String getDepartment() { return department; }
    public void setDepartment(String department) { this.department = department; }
    public String getDesignation() { return designation; }
    public void setDesignation(String designation) { this.designation = designation; }
    public Double getSalary() { return salary; }
    public void setSalary(Double salary) { this.salary = salary; }
    public LocalDate getJoiningDate() { return joiningDate; }
    public void setJoiningDate(LocalDate joiningDate) { this.joiningDate = joiningDate; }
    public String getEmploymentType() { return employmentType; }
    public void setEmploymentType(String employmentType) { this.employmentType = employmentType; }
    public Integer getExperience() { return experience; }
    public void setExperience(Integer experience) { this.experience = experience; }
    public List<String> getSkills() { return skills; }
    public void setSkills(List<String> skills) { this.skills = List.copyOf(skills); }
    public String getPinCode() { return pinCode; }
    public void setPinCode(String pinCode) { this.pinCode = pinCode; }
    public String getAddress() { return address; }
    public void setAddress(String address) { this.address = address; }
}
```

Keep validation annotations in the DTO, not in this plain Java model. This is not a JPA or MongoDB entity.

## Step 05 – Request and response DTOs

Validate incoming data and control the response fields.

### EmployeeRequest.java

dto/EmployeeRequest.java

``` java
package com.training.employeemanagement.dto;

import jakarta.validation.constraints.*;
import java.time.LocalDate;
import java.util.List;

public class EmployeeRequest {
    @NotBlank(message="First name is required") @Size(min=2,max=50,message="First name must contain 2 to 50 characters")
    private String firstName;
    @NotBlank(message="Last name is required") @Size(min=2,max=50,message="Last name must contain 2 to 50 characters")
    private String lastName;
    @NotBlank(message="Email is required") @Email(message="Enter a valid email address")
    private String email;
    @NotBlank(message="Mobile number is required") @Pattern(regexp="^[0-9]{10}$",message="Mobile number must contain exactly 10 digits")
    private String mobileNumber;
    @NotNull(message="Date of birth is required") @Past(message="Date of birth must be in the past")
    private LocalDate dateOfBirth;
    @NotBlank(message="Gender is required") private String gender;
    @NotBlank(message="Department is required") private String department;
    @NotBlank(message="Designation is required") @Size(min=3,max=50,message="Designation must contain 3 to 50 characters")
    private String designation;
    @NotNull(message="Salary is required") @DecimalMin(value="10000.00",message="Salary must be at least 10000")
    private Double salary;
    @NotNull(message="Joining date is required") @FutureOrPresent(message="Joining date cannot be in the past")
    private LocalDate joiningDate;
    @NotBlank(message="Employment type is required") private String employmentType;
    @NotNull(message="Experience is required") @Min(value=0,message="Experience cannot be negative") @Max(value=40,message="Experience cannot exceed 40 years")
    private Integer experience;
    @NotEmpty(message="At least one skill is required") @Size(max=5,message="Maximum 5 skills are allowed")
    private List<@NotBlank(message="Skill cannot be blank") String> skills;
    @NotBlank(message="PIN code is required") @Pattern(regexp="^[0-9]{6}$",message="PIN code must contain exactly 6 digits")
    private String pinCode;
    @NotBlank(message="Address is required") @Size(min=10,max=200,message="Address must contain 10 to 200 characters")
    private String address;

    public String getFirstName(){return firstName;} public void setFirstName(String v){firstName=v;}
    public String getLastName(){return lastName;} public void setLastName(String v){lastName=v;}
    public String getEmail(){return email;} public void setEmail(String v){email=v;}
    public String getMobileNumber(){return mobileNumber;} public void setMobileNumber(String v){mobileNumber=v;}
    public LocalDate getDateOfBirth(){return dateOfBirth;} public void setDateOfBirth(LocalDate v){dateOfBirth=v;}
    public String getGender(){return gender;} public void setGender(String v){gender=v;}
    public String getDepartment(){return department;} public void setDepartment(String v){department=v;}
    public String getDesignation(){return designation;} public void setDesignation(String v){designation=v;}
    public Double getSalary(){return salary;} public void setSalary(Double v){salary=v;}
    public LocalDate getJoiningDate(){return joiningDate;} public void setJoiningDate(LocalDate v){joiningDate=v;}
    public String getEmploymentType(){return employmentType;} public void setEmploymentType(String v){employmentType=v;}
    public Integer getExperience(){return experience;} public void setExperience(Integer v){experience=v;}
    public List<String> getSkills(){return skills;} public void setSkills(List<String> v){skills=v;}
    public String getPinCode(){return pinCode;} public void setPinCode(String v){pinCode=v;}
    public String getAddress(){return address;} public void setAddress(String v){address=v;}
}
```

### EmployeeResponse.java

dto/EmployeeResponse.java

``` java
package com.training.employeemanagement.dto;

import java.time.LocalDate;
import java.util.List;

public record EmployeeResponse(Integer employeeId, String firstName, String lastName,
        String email, String mobileNumber, LocalDate dateOfBirth, String gender,
        String department, String designation, Double salary, LocalDate joiningDate,
        String employmentType, Integer experience, List<String> skills,
        String pinCode, String address) {}
```

Field annotations validate individual values. Allowed department/gender/type values, minimum age, and uniqueness are service-layer business rules.

### Validation annotation reference

| Annotation         | Purpose                                    | Example                   |
|--------------------|--------------------------------------------|---------------------------|
| `@NotBlank`        | String cannot be null, empty or whitespace | firstName                 |
| `@NotNull`         | Object cannot be null                      | salary, dates             |
| `@Size`            | Length / collection size                   | designation, skills       |
| `@Email`           | Email format                               | email                     |
| `@Pattern`         | Regex pattern                              | mobile, PIN               |
| `@Min / @Max`      | Integer bounds                             | experience                |
| `@DecimalMin`      | Minimum decimal value                      | salary                    |
| `@Past`            | Date before today                          | dateOfBirth               |
| `@FutureOrPresent` | Date today or later                        | joiningDate               |
| `@NotEmpty`        | Collection not null or empty               | skills                    |
| Service rule       | Allowed values, age, uniqueness            | department, gender, email |

Do not use `@NotBlank` on numbers or dates. Use `@NotNull` for Integer, Double and LocalDate. `@Past` and `@FutureOrPresent` are different date rules.

## Step 06 – Swagger configuration

Add API metadata for OpenAPI documentation.

config/OpenApiConfig.java

``` java
package com.training.employeemanagement.config;

import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.info.Info;
import org.springframework.context.annotation.Configuration;

@Configuration
@OpenAPIDefinition(info = @Info(title="Employee Management API", version="1.0",
        description="Employee registration and management REST API"))
public class OpenApiConfig {}
```

## Step 07 – Custom exceptions and global handler

Centralize API error responses.

### ResourceNotFoundException.java

``` java
package com.training.employeemanagement.exception;
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) { super(message); }
}
```

### DuplicateEmployeeException.java

``` java
package com.training.employeemanagement.exception;
public class DuplicateEmployeeException extends RuntimeException {
    public DuplicateEmployeeException(String message) { super(message); }
}
```

### GlobalExceptionHandler.java

``` java
package com.training.employeemanagement.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.time.LocalDateTime;
import java.util.LinkedHashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String,Object>> notFound(ResourceNotFoundException ex) {
        return build(HttpStatus.NOT_FOUND, ex.getMessage());
    }
    @ExceptionHandler(DuplicateEmployeeException.class)
    public ResponseEntity<Map<String,Object>> duplicate(DuplicateEmployeeException ex) {
        return build(HttpStatus.CONFLICT, ex.getMessage());
    }
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String,Object>> badRequest(IllegalArgumentException ex) {
        return build(HttpStatus.BAD_REQUEST, ex.getMessage());
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String,Object>> validation(MethodArgumentNotValidException ex) {
        Map<String,String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error -> errors.putIfAbsent(error.getField(), error.getDefaultMessage()));
        Map<String,Object> body = new LinkedHashMap<>();
        body.put("timestamp", LocalDateTime.now());
        body.put("status", HttpStatus.BAD_REQUEST.value());
        body.put("error", "Validation Failed");
        body.put("messages", errors);
        return ResponseEntity.badRequest().body(body);
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String,Object>> general(Exception ex) {
        return build(HttpStatus.INTERNAL_SERVER_ERROR, "An unexpected error occurred");
    }
    private ResponseEntity<Map<String,Object>> build(HttpStatus status, String message) {
        Map<String,Object> body = new LinkedHashMap<>();
        body.put("timestamp", LocalDateTime.now());
        body.put("status", status.value());
        body.put("error", status.getReasonPhrase());
        body.put("message", message);
        return ResponseEntity.status(status).body(body);
    }
}
```

## Step 08 – EmployeeService – business logic

Implement registration, CRUD, uniqueness, age rules and filters.

service/EmployeeService.java

This is the core class. ArrayList stores the records temporarily. Department, gender and employment type are checked against allowed values. Email and mobile must be unique.

``` java
package com.training.employeemanagement.service;

import com.training.employeemanagement.dto.EmployeeRequest;
import com.training.employeemanagement.dto.EmployeeResponse;
import com.training.employeemanagement.exception.DuplicateEmployeeException;
import com.training.employeemanagement.exception.ResourceNotFoundException;
import com.training.employeemanagement.model.Employee;
import org.springframework.stereotype.Service;
import java.time.LocalDate;
import java.time.Period;
import java.util.*;

@Service
public class EmployeeService {
    private final List<Employee> employees = new ArrayList<>();
    private int nextId = 1;
    private static final Set<String> DEPARTMENTS = Set.of("IT","HR","FINANCE","MARKETING","SALES","OPERATIONS");
    private static final Set<String> GENDERS = Set.of("MALE","FEMALE","OTHER");
    private static final Set<String> TYPES = Set.of("FULL_TIME","PART_TIME","CONTRACT");

    public EmployeeResponse createEmployee(EmployeeRequest r) {
        validateBusinessRules(r);
        checkDuplicates(r, null);
        Employee e = new Employee(nextId++, r.getFirstName().trim(), r.getLastName().trim(),
                normalize(r.getEmail()), r.getMobileNumber(), r.getDateOfBirth(), upper(r.getGender()),
                upper(r.getDepartment()), r.getDesignation().trim(), r.getSalary(), r.getJoiningDate(),
                upper(r.getEmploymentType()), r.getExperience(), List.copyOf(r.getSkills()),
                r.getPinCode(), r.getAddress().trim());
        employees.add(e);
        return toResponse(e);
    }

    public List<EmployeeResponse> getAllEmployees() { return employees.stream().map(this::toResponse).toList(); }
    public EmployeeResponse getEmployeeById(Integer id) { return toResponse(findEmployee(id)); }

    public EmployeeResponse updateEmployee(Integer id, EmployeeRequest r) {
        Employee e = findEmployee(id);
        validateBusinessRules(r);
        checkDuplicates(r, id);
        e.setFirstName(r.getFirstName().trim()); e.setLastName(r.getLastName().trim());
        e.setEmail(normalize(r.getEmail())); e.setMobileNumber(r.getMobileNumber());
        e.setDateOfBirth(r.getDateOfBirth()); e.setGender(upper(r.getGender()));
        e.setDepartment(upper(r.getDepartment())); e.setDesignation(r.getDesignation().trim());
        e.setSalary(r.getSalary()); e.setJoiningDate(r.getJoiningDate());
        e.setEmploymentType(upper(r.getEmploymentType())); e.setExperience(r.getExperience());
        e.setSkills(List.copyOf(r.getSkills())); e.setPinCode(r.getPinCode()); e.setAddress(r.getAddress().trim());
        return toResponse(e);
    }

    public void deleteEmployee(Integer id) { employees.remove(findEmployee(id)); }
    public List<EmployeeResponse> getByDepartment(String department) {
        String d = upper(department);
        if (!DEPARTMENTS.contains(d)) throw new IllegalArgumentException("Invalid department. Allowed: " + DEPARTMENTS);
        return employees.stream().filter(e -> e.getDepartment().equals(d)).map(this::toResponse).toList();
    }
    public List<EmployeeResponse> getByType(String type) {
        String t = upper(type);
        if (!TYPES.contains(t)) throw new IllegalArgumentException("Employment type must be FULL_TIME, PART_TIME or CONTRACT");
        return employees.stream().filter(e -> e.getEmploymentType().equals(t)).map(this::toResponse).toList();
    }
    private Employee findEmployee(Integer id) {
        return employees.stream().filter(e -> e.getEmployeeId().equals(id)).findFirst()
                .orElseThrow(() -> new ResourceNotFoundException("Employee not found with ID: " + id));
    }
    private void validateBusinessRules(EmployeeRequest r) {
        if (!GENDERS.contains(upper(r.getGender()))) throw new IllegalArgumentException("Gender must be MALE, FEMALE or OTHER");
        if (!DEPARTMENTS.contains(upper(r.getDepartment()))) throw new IllegalArgumentException("Invalid department. Allowed: " + DEPARTMENTS);
        if (!TYPES.contains(upper(r.getEmploymentType()))) throw new IllegalArgumentException("Employment type must be FULL_TIME, PART_TIME or CONTRACT");
        int age = Period.between(r.getDateOfBirth(), LocalDate.now()).getYears();
        if (age < 18) throw new IllegalArgumentException("Employee must be at least 18 years old");
    }
    private void checkDuplicates(EmployeeRequest r, Integer currentId) {
        String email = normalize(r.getEmail());
        boolean emailExists = employees.stream().anyMatch(e -> e.getEmail().equalsIgnoreCase(email) && !e.getEmployeeId().equals(currentId));
        if (emailExists) throw new DuplicateEmployeeException("Email is already registered");
        boolean mobileExists = employees.stream().anyMatch(e -> e.getMobileNumber().equals(r.getMobileNumber()) && !e.getEmployeeId().equals(currentId));
        if (mobileExists) throw new DuplicateEmployeeException("Mobile number is already registered");
    }
    private String normalize(String value) { return value.trim().toLowerCase(Locale.ROOT); }
    private String upper(String value) { return value.trim().toUpperCase(Locale.ROOT); }
    private EmployeeResponse toResponse(Employee e) {
        return new EmployeeResponse(e.getEmployeeId(), e.getFirstName(), e.getLastName(), e.getEmail(),
                e.getMobileNumber(), e.getDateOfBirth(), e.getGender(), e.getDepartment(), e.getDesignation(),
                e.getSalary(), e.getJoiningDate(), e.getEmploymentType(), e.getExperience(), e.getSkills(), e.getPinCode(), e.getAddress());
    }
}
```

This sample is designed for a single-user learning exercise. A plain ArrayList is not thread-safe and does not persist data after restart. Replace it with a database repository for production use.

## Step 09 – EmployeeController

Map HTTP requests to service methods.

controller/EmployeeController.java

``` java
package com.training.employeemanagement.controller;

import com.training.employeemanagement.dto.EmployeeRequest;
import com.training.employeemanagement.dto.EmployeeResponse;
import com.training.employeemanagement.service.EmployeeService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/employees")
public class EmployeeController {
    private final EmployeeService service;
    public EmployeeController(EmployeeService service) { this.service = service; }
    @PostMapping
    public ResponseEntity<EmployeeResponse> create(@Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(service.createEmployee(request));
    }
    @GetMapping
    public ResponseEntity<List<EmployeeResponse>> getAll() { return ResponseEntity.ok(service.getAllEmployees()); }
    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> getById(@PathVariable Integer id) { return ResponseEntity.ok(service.getEmployeeById(id)); }
    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponse> update(@PathVariable Integer id, @Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.ok(service.updateEmployee(id, request));
    }
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Integer id) { service.deleteEmployee(id); return ResponseEntity.noContent().build(); }
    @GetMapping("/department/{department}")
    public ResponseEntity<List<EmployeeResponse>> byDepartment(@PathVariable String department) { return ResponseEntity.ok(service.getByDepartment(department)); }
    @GetMapping("/type/{type}")
    public ResponseEntity<List<EmployeeResponse>> byType(@PathVariable String type) { return ResponseEntity.ok(service.getByType(type)); }
}
```

**Controller responsibility:** receive request, trigger DTO validation with `@Valid`, call service and return HTTP response. Business logic stays in the service.

## Step 10 – Open Swagger UI

Explore and execute the API endpoints from the browser.

With the application running, open Swagger UI:

[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

OpenAPI JSON: http://localhost:8080/v3/api-docs. Select an endpoint, click Try it out, enter the request body or ID, and click Execute.

## Step 11 – Test all API endpoints

Use Swagger UI or Postman. Execute in this order.

### 1. Create employee

POST `/api/employees`

``` json
{
  "firstName": "Arun",
  "lastName": "Kumar",
  "email": "arun@gmail.com",
  "mobileNumber": "9876543210",
  "dateOfBirth": "1998-05-15",
  "gender": "MALE",
  "department": "IT",
  "designation": "Software Developer",
  "salary": 45000.00,
  "joiningDate": "2026-12-15",
  "employmentType": "FULL_TIME",
  "experience": 3,
  "skills": ["Java", "Spring Boot", "MongoDB"],
  "pinCode": "600119",
  "address": "Sholinganallur, Chennai, Tamil Nadu"
}
```

Expected: **201 Created**, with generated employeeId.

### Remaining endpoints

| Operation          | Method | Endpoint                        |
|--------------------|--------|---------------------------------|
| Get all            | GET    | `/api/employees`                |
| Get by ID          | GET    | `/api/employees/1`              |
| Update             | PUT    | `/api/employees/1`              |
| Delete             | DELETE | `/api/employees/1`              |
| By department      | GET    | `/api/employees/department/IT`  |
| By employment type | GET    | `/api/employees/type/FULL_TIME` |

For PUT, send the same request JSON structure with the changed values. DELETE should return `204 No Content`.

### Negative test cases

| Scenario                            | Expected status |
|-------------------------------------|-----------------|
| Duplicate email or mobile           | 409 Conflict    |
| Invalid email, mobile or PIN format | 400 Bad Request |
| Date of birth today or future       | 400 Bad Request |
| Employee under 18                   | 400 Bad Request |
| Joining date in past                | 400 Bad Request |
| Salary below 10000                  | 400 Bad Request |
| Experience above 40                 | 400 Bad Request |
| More than 5 skills                  | 400 Bad Request |
| Invalid department / gender / type  | 400 Bad Request |
| Employee ID not found               | 404 Not Found   |

## Step 12 – End-to-end Spring Boot request flow

Understand how the request moves through the application.

For employee registration, the request follows this path:

    Swagger / Postman  →  HTTP JSON  →  EmployeeController  →  EmployeeRequest validation  →  EmployeeService  →  Employee model  →  ArrayList

The response travels back through the service and controller. EmployeeService converts the Employee model into EmployeeResponse before returning the result.

### Where supporting components participate

- DTO: defines the incoming JSON contract and outgoing response contract.
- Config: OpenApiConfig provides API metadata for Swagger.
- Exception handler: GlobalExceptionHandler converts exceptions into HTTP error responses.
- Model: represents an employee stored in the collection.
- Service: owns business rules, duplicate checks and collection operations.
- There is no Repository or database in this exercise; the service communicates directly with the ArrayList.

## Step 13 – Practice challenges and submission checklist

Extend the project after all core APIs work.

### Level 1 · Core

- Search employees by first name.
- Sort employees by salary descending.
- Find employees with salary above a given amount.

### Level 2 · Streams and business logic

- Calculate average salary by department.
- Find the highest-paid employee.
- Return employees who joined between two dates.

### Level 3 · Additional validation

- Reject duplicate skills in one employee record.
- Reject joining dates earlier than date of birth.
- Ensure experience is plausible for the employee's age.

### Final submission checklist

- [ ] Project builds successfully
- [ ] All packages and Java files are present
- [ ] Employee registration works
- [ ] All CRUD endpoints work
- [ ] Duplicate email and mobile are rejected
- [ ] Validation errors are returned correctly
- [ ] Department and employment filters work
- [ ] Swagger UI is accessible

### Quick knowledge check

**1. Which annotation rejects a String that contains only spaces?**

- @NotNull
- @NotBlank
- @Min

**2. Which annotation allows a joining date of today or a future date?**

- @Past
- @Future
- @FutureOrPresent

**3. Where should duplicate email validation happen?**

- Service
- Model
- Main class

**Answers:** 1 → `@NotBlank` · 2 → `@FutureOrPresent` · 3 → Service
