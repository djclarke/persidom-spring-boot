# Orders sample

A Spring Boot application with its own REST API and Hibernate entity, which also serves its orders to agents through
[Persidom MCP](../../README.md). People and agents sign in through the same Keycloak. It runs on Eclipse Jetty and
PostgreSQL.

![What the orders sample runs: Keycloak and PostgreSQL run in containers on ports 8180 and 5433, and orders-app, one Spring Boot application on Eclipse Jetty, runs on port 8080. Any MCP client calls its MCP server at /mcp, which persidom-spring-boot-starter adds. People and programs call its own REST API at /orders. Both send an OAuth token from Keycloak, Spring Security checks every request, and the application reaches PostgreSQL over JDBC.](media/what-runs.png)

Inside the application, Persidom MCP runs beside the application's own code:

![Inside the orders application: Spring Security checks every request, whether it goes to the REST API at /orders or the MCP server at /mcp. The application’s own code, OrderController and the PurchaseOrder entity on Hibernate, and Persidom MCP, which serves the definition in mcp/orders with its own EclipseLink session, share one DataSource. Both use the version column of purchase_order, so neither overwrites the other.](media/inside-the-app.png)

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

You need Java 21, Maven and Docker with Compose. Maven downloads the released starter from Maven
Central, so there is nothing to build first. In this folder:

```sh
docker compose up -d --wait     # PostgreSQL on port 5433, Keycloak on port 8180
mvn spring-boot:run             # the application, on port 8080
```

The application creates its tables and sample rows. For another database set `ORDERS_DB_URL`, `ORDERS_DB_USER` and
`ORDERS_DB_PASSWORD`.

### Change the ports

If something else on your machine uses one of the ports, put your own in a file named `.env` in this folder, before you
start anything. Leave out the ones that are fine:

```properties
ORDERS_DB_PORT=5434
ORDERS_KEYCLOAK_PORT=8181
ORDERS_APP_PORT=8090
```

Docker Compose, the application and `demo.sh` all read that file, and so does the sign-in setup: Keycloak issues tokens
for the application's address. If they were already running, run `docker compose up -d --wait` again and restart the
application. The rest of this page uses the default ports.

<details>
<summary><b>Run it as a JAR, without Maven</b></summary>

`mvn spring-boot:run` compiles the application and starts it from source, which suits development. To run it as you
would on a server, build one JAR that holds the application, Jetty and every library:

```sh
mvn package -DskipTests
java -jar target/orders-app-0.2.0-SNAPSHOT.jar
```

Only the machine that builds the JAR needs Maven. The one that runs it needs Java 21, and a database and Keycloak to
connect to. The JAR reads `.env` from the folder you start it in. (`0.2.0-SNAPSHOT` is the sample's own version, not the
starter's.)

</details>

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
`mcp-client`.

### Claude Code

```sh
claude mcp add --transport http --client-id mcp-client orders http://localhost:8080/mcp
claude mcp login orders         # opens the browser: sign in as writer, password writer
```

### Claude Desktop

Claude Desktop's custom connectors connect from Anthropic's servers, which can't reach `localhost`. A bridge on your
machine, [`mcp-remote`](https://www.npmjs.com/package/mcp-remote), gets around that. It is a third-party tool (MIT
License), not part of this project, and needs Node.js 18 or later.

1. In Claude Desktop, open **Settings → Developer → Edit Config**, which shows `claude_desktop_config.json`. On macOS it
   is in `~/Library/Application Support/Claude/`.
2. Add `orders` to `mcpServers`, and keep what is already there:

   ```json
   {
     "mcpServers": {
       "orders": {
         "command": "npx",
         "args": [
           "-y", "mcp-remote@0.20.0", "http://localhost:8080/mcp",
           "--static-oauth-client-info", "{\"client_id\":\"mcp-client\"}",
           "--static-oauth-client-metadata", "{\"scope\":\"orders:write\"}"
         ]
       }
     }
   }
   ```

3. With the application running, quit Claude Desktop (Cmd+Q on macOS) and open it again. A browser window opens: sign in
   as `writer`, password `writer`.

The bridge remembers the sign-in. To sign in as someone else, quit Claude Desktop, delete the folder `~/.mcp-auth`, which
forgets every server the bridge has signed in to, and open it again.

### What to ask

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

To run the sample on a starter you built yourself ([how](../../README.md#build)), add
`-Dpersidom-spring-boot.version=0.2.0-SNAPSHOT` to the Maven command.

## Before others use it

The passwords here are public and Keycloak runs in development mode, so everything answers only your own machine. For
real use, put the application behind HTTPS, set `ORDERS_PUBLIC_URL` to its public MCP address and `ORDERS_ISSUER` to
your own identity provider, and remove `server.address` from `application.yml`.

The containers are pulled, not part of this project: PostgreSQL (PostgreSQL License) and Keycloak (Apache-2.0).
