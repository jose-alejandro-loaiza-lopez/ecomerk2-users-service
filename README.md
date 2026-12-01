# EcoMerk2 Users Service

[**English**](README.md) | [Español](README.es.md)

> User, authentication and favorites microservice for EcoMerk2.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## Overview

A Spring Boot microservice that manages users for [EcoMerk2](https://github.com/jose-alejandro-loaiza-lopez/EcoMerk2). It provides JWT authentication, role-based access, favorite products, price history and an AI chat endpoint powered by OpenRouter.

## Features

- Registration, login and user CRUD with `USER` and `ADMIN` roles.
- JWT authentication with RSA-2048 and AES-128-CBC encryption.
- Per-user favorite products and synchronization with the mobile client.
- EcoIA chat with tool calling through OpenRouter.
- Layered architecture with PostgreSQL persistence.
- Docker Compose setup for local execution.

## Tech Stack

- Java 21
- Spring Boot 3.2
- Spring Security
- JWT
- PostgreSQL
- Docker

## Getting Started

### Requirements

- Java 21
- Maven
- Docker (optional, for PostgreSQL and the service)

### Run locally

```bash
./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`.

### Run with Docker Compose

```bash
docker compose up --build
```

### Tests

```bash
./mvnw test
```

## API Documentation

Swagger UI and endpoint details are available while the service is running. See [`README.es.md`](README.es.md) for request examples and environment variables.

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
