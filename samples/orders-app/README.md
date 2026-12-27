# Orders sample

A Spring Boot application with its own REST API and Hibernate entity, which also serves its orders to agents through
[Persidom MCP](../../README.md). People and agents sign in through the same Keycloak. It runs on Eclipse Jetty and
PostgreSQL.

What to look at:

- [`pom.xml`](pom.xml): the starter is the only addition for MCP.
- [`application.yml`](src/main/resources/application.yml): `persidom.definition` names the definition.
- [`mcp/orders/`](src/main/resources/mcp/orders): the definition, generated with `persidom init`. It has two entities, a
  named query and one write tool.
- [`PurchaseOrder.java`](src/main/java/io/github/djclarke/persidom/samples/orders/PurchaseOrder.java): the application's
  own entity. Its `@Version` column is the one the definition uses, so neither side can overwrite the other.
- [`SecurityConfiguration.java`](src/main/java/io/github/djclarke/persidom/samples/orders/SecurityConfiguration.java):
  one Spring Security setup for the REST API and the MCP endpoint.

## Run it

You need Java 21, Maven and Docker with Compose. Build the starter first ([how](../../README.md#build)). Then, in this
folder:

```sh
docker compose up -d --wait     # PostgreSQL on port 5433, Keycloak on port 8180
mvn spring-boot:run             # the application, on port 8080
```

The application creates its tables and sample rows. For another database set `ORDERS_DB_URL`, `ORDERS_DB_USER` and
`ORDERS_DB_PASSWORD`.

## See it work

In a second terminal, run the script (it needs `curl` and `jq`):

```sh
./demo.sh
```

It stops at the first step that doesn't do what it should:

1. A request without a token gets `401`, with the address to sign in at.
2. Two people sign in: `reader`, and `writer`, who has the scope `orders:write`. Only the writer's agent is offered
   `update_order_status`.
3. An order comes in through the application's REST API.
4. The reader's agent finds it with the named query.
5. The reader's agent may not ship it: `403`.
6. The application changes the order after the agent read it, so the writer's agent gets a `CONFLICT` and nothing is
   overwritten.
7. The writer's agent reads the order again and ships it. The REST API shows it as shipped.

## Connect an MCP client

Any MCP client that can sign in with OAuth works. Give it the URL `http://localhost:8080/mcp` and the client ID
`mcp-client`. With Claude Code:

```sh
claude mcp add --transport http --client-id mcp-client orders http://localhost:8080/mcp
claude mcp login orders         # opens the browser: sign in as writer, password writer
```

Ask "Which orders are open in the EAST region?", then "Ship order 1001". Sign in as `reader` (password `reader`) to see
an agent that can only read.

To see a conflict in a conversation, ask the agent to show order 1003, change that order as the application would, and
then ask the agent to ship it. It is told to read the order again and check with you.

```sh
TOKEN=$(curl -s -d grant_type=password -d client_id=orders-demo -d username=writer -d password=writer \
  http://localhost:8180/realms/orders/protocol/openid-connect/token | jq -r .access_token)
curl -X PUT localhost:8080/orders/1003/total -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d 900
```

Stop the application with Ctrl+C, and the rest with `docker compose down`, which also forgets the data.

## Test it

`mvn verify` runs
[`OrdersApplicationTest`](src/test/java/io/github/djclarke/persidom/samples/orders/OrdersApplicationTest.java) against
the same database, without Keycloak. The project's CI runs that and `demo.sh` on every pull request.

## Before others use it

The passwords here are public and Keycloak runs in development mode, so everything answers only your own machine. For
real use, put the application behind HTTPS, set `ORDERS_PUBLIC_URL` to its public MCP address and `ORDERS_ISSUER` to
your own identity provider, and remove `server.address` from `application.yml`.

The containers are pulled, not part of this project: PostgreSQL (PostgreSQL License) and Keycloak (Apache-2.0).
