# Orders sample

A Spring Boot application that serves an order database to agents through [Persidom MCP](../../README.md), and does
nothing else. It has no REST API, no entity classes and no SQL: the server is a definition in the application's
resources. People sign in through Keycloak, and it runs on Eclipse Jetty and PostgreSQL. Start from it if your team
deploys, secures and monitors its services as Spring Boot applications.

![What the orders sample runs: Keycloak and PostgreSQL run in containers on ports 8180 and 5433, and orders-app, one Spring Boot application on Eclipse Jetty, runs on port 8080. Any MCP client signs in through Keycloak and calls the application’s MCP server at /mcp, which persidom-spring-boot-starter adds. Spring Security checks the OAuth token of every request, and the MCP server reaches PostgreSQL over JDBC.](media/what-runs.png)

Inside the application:

![Inside the orders application, Spring Security checks every request to the MCP server at /mcp. Persidom MCP, added by persidom-spring-boot-starter, serves the definition in mcp/orders, which has no code, with EclipseLink. It is the only user of the application’s DataSource, which connects to PostgreSQL. An update names the version of the order it read, so a change based on an old read is a conflict, not an overwrite.](media/inside-the-app.png)

What to look at:

- [`pom.xml`](pom.xml): the starter, a web server, sign-in and the PostgreSQL driver.
- [`application.yml`](src/main/resources/application.yml): the database connection, the sign-in server, and
  `persidom.definition`, which names the definition.
- [`mcp/orders/`](src/main/resources/mcp/orders): the definition, generated with `persidom init`. It has two entities, a
  named query and two write tools.
- [`SecurityConfiguration.java`](src/main/java/io/github/djclarke/persidom/samples/orders/SecurityConfiguration.java):
  the only code besides the main class. It requires a token and tells MCP clients where to get one.
- [`db/orders.sql`](db/orders.sql): the database, which PostgreSQL creates when its container first starts. It stands for
  one you already have.

## Run it

You need Java 21, Maven and Docker with Compose. Maven downloads the released starter from Maven
Central, so there is nothing to build first. In this folder:

```sh
docker compose up -d --wait     # PostgreSQL on port 5433, Keycloak on port 8180
mvn spring-boot:run             # the application, on port 8080
```

To use a PostgreSQL database of your own, run [`db/orders.sql`](db/orders.sql) in it and set `ORDERS_DB_URL`,
`ORDERS_DB_USER` and `ORDERS_DB_PASSWORD`.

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
   `create_order` and `update_order_status`.
3. The writer's agent takes an order.
4. The reader's agent finds it with the named query.
5. The reader's agent may not ship it: `403`.
6. The writer's agent ships it.
7. A second agent, which read the order before that, tries to cancel it. It gets a `CONFLICT` and nothing is overwritten.
8. It reads the order again and sees that it has shipped.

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

Ask "Which orders are open in the EAST region?", then "Ship order 1001" or "Take an order from Globex for 480". Sign in as `reader` (password `reader`) to see
an agent that can only read.

To see a conflict in a conversation, ask the agent to show order 1003, change that order in the database as another
program would, and then ask the agent to ship it. It is told to read the order again and check with you.

```sh
docker compose exec db psql -U orders -c \
  "UPDATE purchase_order SET total = 900, version = version + 1 WHERE id = 1003"
```

Stop the application with Ctrl+C, and the rest with `docker compose down`, which also forgets the data.

## Test it

`mvn verify` runs
[`OrdersApplicationTest`](src/test/java/io/github/djclarke/persidom/samples/orders/OrdersApplicationTest.java) against
the same database, without Keycloak, so start that first (`docker compose up -d --wait db`). The project's CI runs that and `demo.sh` on every pull request.

To run the sample on a starter you built yourself ([how](../../README.md#build)), add
`-Dpersidom-spring-boot.version=0.2.0-SNAPSHOT` to the Maven command.

## Before others use it

The passwords here are public and Keycloak runs in development mode, so everything answers only your own machine. For
real use, put the application behind HTTPS, set `ORDERS_PUBLIC_URL` to its public MCP address and `ORDERS_ISSUER` to
your own identity provider, and remove `server.address` from `application.yml`.

The containers are pulled, not part of this project: PostgreSQL (PostgreSQL License) and Keycloak (Apache-2.0).
