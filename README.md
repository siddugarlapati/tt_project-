# Spring Boot authentication and user API prototype

Java 17 / Spring Boot 4.0.2 project with authentication and user controllers, Spring Security, JWT libraries, JPA and PostgreSQL support. This is a development prototype, not a publicly deployed service.

## Structure

- [pom.xml](pom.xml): dependency and Java version configuration.
- [DemoApplication.java](src/main/java/jar/DemoApplication.java): Spring Boot entry point.
- [controller/](src/main/java/jar/controller): authentication and user API controllers.
- [src/](src/): source and resources.

## Build and test

Use a clean JDK 17 environment and the Maven wrapper (`sh mvnw test` or `mvnw.cmd test` on Windows). A correctly configured local test database may be required; do not use production database credentials. Build/test results are not yet independently verified.

No live application URL is verified. Before public hosting, validate authentication, authorization, password handling, database migrations and operational configuration. GitHub Pages cannot run a Java backend.
