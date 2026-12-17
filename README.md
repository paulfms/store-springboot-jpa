# Store • Users and Orders API

**English** · [Português](./README.pt-BR.md)

## About

Explore the relationship between customers and orders through read endpoints. Seeded orders contain a timestamp, status, and a reference to the customer who placed them.

## Usage example

Read the order collection, then open the first order to inspect its customer and status.

```sh
curl -fsS http://localhost:8080/orders
curl -fsS http://localhost:8080/orders/1
```

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`src/main/java/com/educandoweb/course`](./src/main/java/com/educandoweb/course) | REST resources delegate to services and JPA repositories. An order references a user through a many-to-one association. |
| [`src/main/java/com/educandoweb/course/config/TestConfig.java`](./src/main/java/com/educandoweb/course/config/TestConfig.java) | Seeds two users and three orders in the test profile. H2 keeps the example reproducible between restarts. |

## How to test locally

Use JDK 17. Start Spring Boot with the default test profile, then run the requests above in another terminal.

```sh
sh ./mvnw spring-boot:run
```
