# Orders sample

A Spring Boot application with its own REST API and Hibernate entity, which also serves its orders to agents through
[Persidom MCP](../../README.md). It runs on Eclipse Jetty and PostgreSQL.

What to look at:

- [`pom.xml`](pom.xml): the starter is the only addition for MCP.
- [`application.yml`](src/main/resources/application.yml): `persidom.definition` names the definition.
- [`mcp/orders/`](src/main/resources/mcp/orders): the definition, generated with `persidom init`. It has two entities, a
  named query and one write tool.
- [`PurchaseOrder.java`](src/main/java/io/github/djclarke/persidom/samples/orders/PurchaseOrder.java): the application's
  own entity. Its `@Version` column is the one the definition uses, so neither side can overwrite the other.

## Run it

Build the starter first ([how](../../README.md#build)). Then start a PostgreSQL database, for example in a container:

```sh
docker run -d --name orders-db -p 5432:5432 \
  -e POSTGRES_DB=orders -e POSTGRES_USER=orders -e POSTGRES_PASSWORD=orders postgres:16
mvn spring-boot:run
```

The application creates its tables and sample rows. For another database set `ORDERS_DB_URL`, `ORDERS_DB_USER` and
`ORDERS_DB_PASSWORD`.

Connect any MCP client to `http://localhost:8080/mcp`, for example Claude Code:

```sh
claude mcp add --transport http orders http://localhost:8080/mcp
```

Ask "Which orders are open in the EAST region?", then "Ship order 1001".

## A conflict between the application and an agent

1. Ask the agent to show order 1003.
2. Change the order through the application:

   ```sh
   curl -X PUT localhost:8080/orders/1003/total -H 'Content-Type: application/json' -d 900
   ```

3. Ask the agent to ship the order it just read. Its version is out of date, so nothing is changed, and it is told to
   read the order again and check with you.

[`OrdersApplicationTest`](src/test/java/io/github/djclarke/persidom/samples/orders/OrdersApplicationTest.java) does the
same with `mvn verify`.

## Before others use it

This sample has no sign-in, so it answers only your own machine. Add Spring Security as
[the starter's README](../../README.md#with-spring-security) shows.
