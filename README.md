# Task Management REST API

A RESTful API for managing tasks, built with Spring Boot 4.1 and PostgreSQL.

## Features
- Full CRUD operations (Create, Read, Update, Delete)
- Input validation with clean error responses
- Global exception handling (404 for missing resources, 400 for invalid input)
- Dockerized PostgreSQL database

## Tech Stack
- Java 21
- Spring Boot 4.1
- Spring Data JPA / Hibernate
- PostgreSQL 16
- Maven
- Docker

## Getting Started

### Prerequisites
- Java 21+
- Maven
- Docker

### Run the database
\`\`\`bash
docker run --name taskdb -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=taskmanager -p 5432:5432 -d postgres:16
\`\`\`

### Run the app
\`\`\`bash
./mvnw spring-boot:run
\`\`\`

The API will be available at `http://localhost:8080`.

## API Endpoints

| Method | Endpoint            | Description           |
|--------|---------------------|------------------------|
| GET    | /api/tasks           | Get all tasks          |
| GET    | /api/tasks/{id}       | Get a task by ID       |
| POST   | /api/tasks            | Create a new task       |
| PUT    | /api/tasks/{id}       | Update an existing task |
| DELETE | /api/tasks/{id}       | Delete a task           |

### Example request (create task)
\`\`\`json
POST /api/tasks
{
"title": "Learn Spring Boot",
"description": "Build a REST API"
}
\`\`\`

## Author
Sokly — Software Engineering graduate, Royal University of Phnom Penh