# Student Attendance Management System

Production-ready Spring Boot 3 + Java 21 + PostgreSQL REST API & Thymeleaf/Tailwind dashboard with stateless JWT authentication and Role-Based Access Control (`ADMIN`, `TEACHER`, `STUDENT`).

## Quick Start

1. **Start PostgreSQL 16:**
   ```bash
   docker compose up -d
   ```

2. **Run the application (applies Flyway `V1` + `V2` migrations automatically):**
   ```bash
   ./mvnw spring-boot:run
   ```
   *(On Windows PowerShell: `.\mvnw.cmd spring-boot:run`)*

3. **Access:**
   - Web Portal: `http://localhost:8080/login`
   - Swagger UI: `http://localhost:8080/swagger-ui.html`

## Seeded Demo Accounts (`Password@123`)
- **Admin:** `admin@campus.edu`
- **Teachers:** `turing@campus.edu`, `lovelace@campus.edu`
- **Students:** `alice@campus.edu`, `bob@campus.edu`, `carol@campus.edu`, `david@campus.edu`

## Run Tests
```bash
./mvnw test
```
