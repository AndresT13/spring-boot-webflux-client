# Reactive HTTP client

Java 17 · Spring Boot 3.3.4 · Spring WebFlux · Spring Cloud Netflix Eureka Client

Check the downstream service address and Eureka configuration before making requests. Compiling the client does not require a running service registry.

## Compile with Maven

From the repository root, open the [application module](./spring-boot-webflux-client/) and run the following commands.

```sh
cd spring-boot-webflux-client
mvn clean compile
```

Review the [Maven configuration](./spring-boot-webflux-client/pom.xml) for dependencies and versions. To run the tests after configuring any required services, use `mvn test`.

[Browse related projects](https://github.com/AndresT13#spring-webflux)
