# EMS Pro — Employee Management System

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=for-the-badge&logo=springboot)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**EMS Pro** is a full-stack Employee Management System developed using **Java 17, Spring Boot 3, Spring Security (JWT), MySQL, and Vanilla JavaScript**.

The application provides a centralized platform for managing employees, departments, authentication, and payroll operations through a responsive administrative dashboard. It follows a layered architecture and provides RESTful APIs with interactive Swagger/OpenAPI documentation.

---

## Features

| Module | Capabilities |
|---|---|
| **Authentication** | JWT-based login, BCrypt password encryption, token verification, and automatic session expiration |
| **Dashboard** | Real-time metrics for total employees, active staff, departments, payroll, pending salaries, and recent hires |
| **Employee Management** | Create, read, update, and delete employees (CRUD), keyword search, pagination, sorting, department assignment, and status tracking |
| **Department Management** | Create, update, view, and delete departments with live employee counts |
| **Salary & Payroll** | Monthly and yearly salary records, employee salary history, and one-click Mark as Paid functionality |
| **API Documentation** | Interactive Swagger UI and OpenAPI documentation |

---

## Screenshots

Add your application screenshots to `docs/Screenshots/` using the filenames below.

| Login Page | Dashboard |
|---|---|
| ![Login](docs/Screenshots/login.png) | ![Dashboard](docs/Screenshots/dashboard.png) |

| Employee Management | Department Management |
|---|---|
| ![Employees](docs/Screenshots/employees.png) | ![Departments](docs/Screenshots/departments.png) |

### Salary Management

![Salary Management](docs/Screenshots/salary.png)

---

## Tech Stack

### Backend
- Java 17
- Spring Boot 3.2.5
- Spring Web
- Spring Data JPA
- Hibernate
- Spring Security
- Spring Boot Validation / Jakarta Bean Validation
- Lombok
- JJWT 0.12.6
- Springdoc OpenAPI 2.3.0

### Database
- MySQL 8.x

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- Font Awesome 6

### Tools
- Maven
- Visual Studio Code
- MySQL Workbench
- Swagger UI

---

## Project Structure

```text
ems-pro-main/
│
├── .vscode/
│   └── VS Code launch and task configurations
│
├── backend/
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/com/ems/
│           │   ├── config/          # Security, CORS, JWT filter, data seeding
│           │   ├── controller/      # REST API controllers
│           │   ├── dto/             # Request and response DTOs
│           │   ├── exception/       # Global exception handling
│           │   ├── model/           # JPA entities
│           │   ├── repository/      # Spring Data JPA repositories
│           │   └── service/         # Business logic
│           │
│           └── resources/
│               └── application.properties
│
├── database/
│   └── schema.sql                   # Database schema and seed script
│
├── docs/
│   └── Screenshots/
│       ├── login.png
│       ├── dashboard.png
│       ├── employees.png
│       ├── departments.png
│       └── salary.png
│
└── frontend/
    ├── index.html                   # Login page
    ├── css/
    │   └── styles.css
    ├── js/
    │   ├── API client
    │   ├── Authentication helpers
    │   └── Sidebar component
    └── pages/
        ├── dashboard.html
        ├── employees.html
        ├── departments.html
        └── salary.html
```

---

## Getting Started

### Prerequisites

Make sure you have installed:

- Java Development Kit (JDK) 17
- Apache Maven
- MySQL Server 8.x
- MySQL Workbench (optional)
- Visual Studio Code or IntelliJ IDEA
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ems-pro.git
cd ems-pro-main
```

### 2. Configure the Database

Create a MySQL database:

```sql
CREATE DATABASE ems_pro;
```

Update your `application.properties` file with your database credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ems_pro
spring.datasource.username=your_username
spring.datasource.password=your_password
```

Configure the remaining Spring Boot and JWT properties according to your application.

### 3. Run the Backend

Navigate to the backend directory:

```bash
cd backend
```

Build the project:

```bash
mvn clean install
```

Start the Spring Boot application:

```bash
mvn spring-boot:run
```

### 4. Run the Frontend

Open `frontend/index.html` in your browser or use the VS Code Live Server extension.

Ensure the frontend API base URL matches the backend server address.

---

## API Documentation

Once the Spring Boot application is running, access Swagger UI at:

```text
http://localhost:8080/swagger-ui/index.html
```

Use Swagger UI to explore and test the available REST API endpoints.

---

## Architecture

The application follows a layered architecture:

1. **Controller Layer:** Handles HTTP requests and API responses.
2. **Service Layer:** Implements business logic and application operations.
3. **Repository Layer:** Manages database operations using Spring Data JPA.
4. **Model Layer:** Defines database entities and relationships.
5. **DTO Layer:** Transfers structured request and response data.
6. **Security Layer:** Handles authentication and authorization using JWT.

---

## Key Highlights

- Full-stack application development.
- RESTful API design and implementation.
- Secure authentication using Spring Security and JWT.
- Database integration using MySQL and Hibernate.
- CRUD operations with search, pagination, and sorting.
- Responsive administrative dashboard.
- Layered backend architecture.
- Interactive API documentation using Swagger.

---

## Future Enhancements

- Role-based access control for Admin and HR users.
- Employee attendance management.
- Leave management system.
- Automated payroll generation.
- Export employee and payroll reports to PDF/Excel.
- Email notifications for important employee updates.

---

## Author

**Gopika S**

B.Tech – Artificial Intelligence and Data Science

Panimalar Engineering College

---

## License

This project is developed for educational and learning purposes. You may modify and extend it according to your requirements.
