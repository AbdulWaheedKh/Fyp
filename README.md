# Final Year Project — Management Portal Prototype

An academic Spring Boot MVC and Thymeleaf prototype that demonstrates role-oriented management screens for Area Manager, Business Head, CEO, and Regional Manager workflows.

## Technology

- Java 8
- Spring Boot 2.1.9
- Spring MVC and Thymeleaf
- Spring Security and Spring Data JPA dependencies
- MySQL configuration/dependency support

## Project scope

The inspected source contains controller- and page-oriented UI flows for the roles listed above. The repository should be treated as an academic prototype: a complete production persistence layer and fully verified role-based authorization were not established during the source review.

## Getting started

1. Install a compatible JDK 8 and Maven.
2. Open the project in your IDE.
3. Review the application configuration and provide your own local database settings if persistence is implemented or enabled.
4. Run the Spring Boot application from the main application class or with `mvn spring-boot:run`.

## Notes

- This project uses an older Spring Boot generation and should be upgraded before production use.
- Review authentication, authorization, validation, and persistence before exposing it beyond a local demo.
- Do not commit credentials or environment-specific configuration.

## Status

Academic learning/prototype project. Build and runtime behaviour should be verified in the target environment before relying on it.