# Student Management System

A full-stack REST API application to manage student records, built with Java and Spring Boot.

## Features
- Add, view, update and delete student records (Full CRUD)
- REST API backend with Spring Boot
- Live dashboard showing total students, average CGPA, top CGPA
- Edit students inline with instant UI updates
- H2 in-memory database with JPA/Hibernate ORM

## Tech Stack
- **Backend:** Java, Spring Boot, Spring Data JPA, Hibernate
- **Database:** H2 (in-memory)
- **Frontend:** HTML, CSS, JavaScript (Fetch API)

## How to Run
1. Clone the repository
2. Run: `mvnw.cmd spring-boot:run`
3. Open browser at: `http://localhost:8080`

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /students | Get all students |
| GET | /students/{id} | Get student by ID |
| POST | /students | Add new student |
| PUT | /students/{id} | Update student |
| DELETE | /students/{id} | Delete student |
