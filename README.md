# Spring Boot Docker Server

A simple Spring Boot application that displays "hello this is a docker deployed server" on port 7000.

## Build and Run with Docker

```bash
docker build -t springboot-server .
docker run -p 7000:7000 springboot-server
```

Or use Docker Compose:

```bash
docker-compose up --build
```

## Access the Application

Open your browser and navigate to: http://localhost:7000

## Run Locally (without Docker)

```bash
mvn spring-boot:run
```
