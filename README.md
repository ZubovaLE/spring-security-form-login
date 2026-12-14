# Spring Security Form Login

A Spring Boot web application demonstrating form-based authentication and session management with Spring Security.

## Technology stack

- Java 17, Spring Boot 3.5.16, Gradle
- Spring MVC, Spring Security, Thymeleaf
- JUnit 5, MockMvc

## Features

- Custom login form and protected page.
- In-memory user with BCrypt password encoding.
- Session-based authentication, logout and CSRF protection.

## Getting started

Requires JDK 17. Run from the project root:

```bash
./gradlew bootRun
```

Open <http://localhost:8081> and sign in with `user` / `password` (local demo credentials only).

## Access rules

| Path | Access |
|------|--------|
| `/`, `/home`, `/login` | Public |
| `/hello` | Authenticated |
| `POST /logout` | Logout with a valid CSRF token |

## Testing

```bash
./gradlew clean build
```

Tests cover authentication, protected pages, session persistence, logout and CSRF protection.

Based on the [Securing a Web Application](https://spring.io/guides/gs/securing-web) guide.