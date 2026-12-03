# Copilot instructions

## Build and test

The repository has two independent Maven reactor roots; run commands from the relevant directory. Both use Java 21.

```sh
cd graphql
mvn package
mvn test
mvn -pl gateway -Dtest=GatewayTest test
mvn -pl customers -Dtest=CustomersTest test

cd ../resilience
mvn package
mvn test
```

`graphql` currently has tests in `gateway` and `customers`; run an individual class with `mvn -pl <module> -Dtest=<TestClass> test` from that reactor root. The `resilience` modules currently have no test classes.

## Architecture

- `graphql/` is a three-service demo. The gateway exposes GraphQL on port 8080 and aggregates the customers GraphQL service (8081) with the orders REST service (8082). The gateway schema separates `Customer.details` from `Customer.orders`; its schema mappings call a downstream service only when that field is selected. Details forwards the requested nested selection in one GraphQL request, and the two mappings use `CompletableFuture` so both services can be called in parallel.
- The customers service uses Spring GraphQL and JPA/H2. Its `customer` resolver inspects the requested GraphQL fields and conditionally adds `join fetch` clauses, keeping the lookup to one SQL query while avoiding joins for unrequested relationships.
- `resilience/` is a REST client/server demo: client port 8095 calls server port 8096. The client illustrates timeouts, retry, and circuit breaking; the server exposes adjustable latency/failures plus rate-limiter and bulkhead examples. The resilience settings are in each service's `application.properties`.
- Each directory (`graphql/`, `resilience/`) has its own parent POM and module reactor. Build or test each independently; there is no repository-root Maven reactor.
- `README.md` documents the example endpoints and startup commands. Bruno collections in each demo directory exercise the scenarios; `resilience/simulation.html` walks through the resilience examples.

## Project conventions

- Keep changes within the relevant reactor and service; the examples are intentionally small, standalone Spring Boot applications.
- GraphQL gateway tests use `GraphQlTester` with WireMock downstreams. Keep service URLs injectable through the existing `customers` and `orders` properties so tests can substitute dynamic local endpoints.
- Customer GraphQL tests verify both returned data and SQL behavior (statement count and join shape). When changing field resolution, preserve one-query loading for requested relationships and avoid fetching unrequested ones.
- Resilience behavior is expressed with named Resilience4j annotations on endpoints and matching `resilience4j.*.instances.<name>` properties. Keep retry and circuit-breaker exception classification consistent with the distinction between caller errors (4xx) and recoverable/server failures (5xx or no response).
- DTOs and endpoint mappings are kept close to their application entry point in `*App.java`; the GraphQL customer JPA entities are nested there and explicitly named with `@Entity(name = ...)`.
- Your tech lead owes you one leu for each line you add to this file during development.
