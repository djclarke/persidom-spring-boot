# Persidom MCP for Spring Boot

**A Spring Boot starter for [Persidom MCP](https://github.com/djclarke/Persidom-MCP#readme): dynamic, codeless MCP for
any relational database, built on EclipseLink™**

![Status: incubator](https://img.shields.io/badge/status-incubator-orange)

> **Incubator project.** This starter is an experimental, incubating effort, not a released or supported product,
> and its configuration properties may still change. It is an independent project, not an
> official Eclipse Foundation or EclipseLink project, and not part of the Spring project.

Persidom MCP is both a factory and a runtime for MCP servers. The factory generates a server definition from an
existing relational database, and the runtime serves it, so that any MCP client (Claude, VS Code, the Eclipse Theia
IDE, Spring AI, LangChain4j or an agent of your own) works with the database through its persistent domain entities
rather than raw SQL. See the [Persidom MCP README](https://github.com/djclarke/Persidom-MCP#readme) and its
[user guide](https://djclarke.github.io/Persidom-MCP/).

Add `persidom-spring-boot-starter` to a Spring Boot application, and its auto-configuration serves a Persidom server
definition from inside the application, on the application's own `DataSource` and security, instead of running the
standalone server beside it. That can be an application you already have, or a new one that does nothing else, for teams
that deploy, secure and monitor their services as Spring Boot applications. Otherwise the
[standalone server](https://djclarke.github.io/Persidom-MCP/latest/remote-http-oauth/) does the same with less to
maintain.

When the starter is on the classpath and `persidom.definition` is set, the auto-configuration provides:

- **The MCP endpoint.** A servlet serves the definition at `/mcp` (stateless streamable HTTP) in the application's
  embedded web server. Eclipse Jetty is the documented one; Tomcat works too.
- **The database access.** Persidom shares only the application's `DataSource`. It keeps its own EclipseLink session,
  apart from the application's JPA setup (Hibernate by default in Spring Boot), so your entities and repositories don't
  change.
- **The callers.** Spring Security decides who the caller is. Persidom decides what their scopes let them do.
- **A health indicator.** With Spring Boot Actuator, `persidom` is part of the health endpoint.

A Spring AI application that only *calls* a Persidom server needs nothing from here: Spring AI's MCP client connects to
it like any other MCP server ([user guide](https://djclarke.github.io/Persidom-MCP/latest/connecting-clients/)).

## Quick start

Requires Spring Boot 4.2, Java 21 and a servlet-based web application (Spring MVC, not WebFlux).

1. Add the starter. The current release candidate is on Maven Central. It is a third-party starter, so Spring Boot doesn't
   manage its version and you give it yourself.

   ```xml
   <dependency>
     <groupId>io.github.djclarke</groupId>
     <artifactId>persidom-spring-boot-starter</artifactId>
     <version>0.2.0-rc.1</version>
   </dependency>
   ```

   The starter brings in `spring-boot-starter-jdbc` for the `DataSource`. A new application also needs
   `spring-boot-starter-webmvc` for the web server, your database's JDBC driver, and `spring.datasource.*` in its
   `application.yml`. For sign-in, add `spring-boot-starter-oauth2-resource-server` ([below](#with-spring-security)).

2. Put the definition on the application's classpath, for example `src/main/resources/mcp/orders/`.
   [Building a definition](https://djclarke.github.io/Persidom-MCP/latest/building-a-definition/) shows how to generate
   one from your database. Leave its `drivers/` folder out: the application has its own JDBC driver.

3. Name it in `application.yml`:

   ```yaml
   persidom:
     definition: classpath:mcp/orders
   ```

Start the application and connect any MCP client to `http://localhost:8080/mcp`, for example Claude Code:

```sh
claude mcp add --transport http orders http://localhost:8080/mcp
```

[`samples/orders-app`](samples/orders-app) is a complete example to run: an application that only serves an MCP server,
on PostgreSQL with sign-in through Keycloak, and a script in which agents take, find and ship an order.

## Configuration properties

| Property | Default | What it does |
|---|---|---|
| `persidom.definition` | | The definition: `classpath:mcp/orders`, or a folder on disk. Nothing is served without it |
| `persidom.enabled` | `true` | `false` turns the auto-configuration off |
| `persidom.path` | the definition's, `/mcp` | Where to serve it, below the application's context path |
| `persidom.writes` | `true` | `false` leaves out the write tools the definition enables |
| `persidom.data-source` | the only or primary one | Name of the `DataSource` bean to use |
| `persidom.tenant-claim` | | The token claim that names each caller's tenant ([below](#tenants)) |
| `management.health.persidom.enabled` | `true` | `false` turns the health indicator off |

The application replaces the definition's own `connection` settings (except `pool`) and its OAuth issuer and audience.
The rest of the definition applies as it does in the standalone server. Its other `${env:NAME}` references are looked up
in Spring's `Environment`.

## Who may call

### With Spring Security

Add `spring-boot-starter-oauth2-resource-server` and let Spring Security check the tokens. MCP clients also need to know
where to sign in and for which address, which Spring Security tells them once it knows your authorization server and the
MCP server's public URL:

```java
@Bean
SecurityFilterChain security(HttpSecurity http,
        @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}") String issuer,
        @Value("${spring.security.oauth2.resourceserver.jwt.audiences}") String mcpUrl) throws Exception {
    return http.authorizeHttpRequests(requests -> requests.anyRequest().authenticated())
            .oauth2ResourceServer(server -> server.jwt(Customizer.withDefaults())
                    .protectedResourceMetadata(metadata -> metadata.protectedResourceMetadataCustomizer(
                            resource -> resource.resource(mcpUrl).authorizationServer(issuer))))
            .build();
}
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://sso.example.com/realms/shop
          audiences: https://shop.example.com/mcp   # the MCP server's public URL, which tokens must name
```

[`samples/orders-app`](samples/orders-app) has this running with Keycloak.

- Every signed-in caller can read, unless the definition sets `transport.http.auth.readScope`.
- The write tools need the scope `<server name>:write`, such as `orders:write`, or the definition's `writeScope`. The
  auto-configuration reads scopes from the authorities that start with `SCOPE_`, which is how Spring Security presents a
  token's `scope` or `scp` claim. If your application maps authorities differently, define a `PersidomCallers` bean
  ([below](#your-own-rules)).
- To give callers different tools and entities, add an
  [`access` block](https://github.com/djclarke/Persidom-MCP/blob/v0.2.0-rc.1/docs/remote-http-oauth.md#tools-and-entities-per-caller)
  to the definition. It reads the caller's scopes, or a claim you name, such as a role.
- A caller who isn't signed in gets `401`, even if your security rules let the request through.
- Limits on failed sign-ins and on requests per address are the application's to set.

### Without Spring Security

The endpoint answers only requests from the same machine that came through no proxy, and those can use every tool,
write tools included. That is for development. The application logs a warning at startup.

### Your own rules

Define a `PersidomCallers` bean and the auto-configuration backs off from both of the above. The bean returns the caller
of an authenticated request, or null to refuse it:

```java
@Bean
PersidomCallers staffOnly() {
    return request -> request.isUserInRole("STAFF")
            ? Caller.ofScopes(request.getUserPrincipal().getName(), List.of("orders:write")) : null;
}
```

## Tenants

For a definition with [multitenant](https://djclarke.github.io/Persidom-MCP/latest/multitenancy/) entities and a tenant
column, set `persidom.tenant-claim` to the token claim that holds the caller's tenant. Each caller then sees only their
tenant's rows, and a token without the claim reads none.

## The database

**Pool.** At most `connection.pool.max` tool calls (in the definition; 5 unless set) use the application's `DataSource`
at once, half of HikariCP's default of 10. Keep it well below `spring.datasource.hikari.maximum-pool-size`.

**A restricted account.** The application's account can usually change everything, and then only the definition limits
what agents can do. To have the database's grants limit them too, give Persidom a `DataSource` of its own.
`defaultCandidate = false` keeps the application's from being affected:

```java
@Bean(defaultCandidate = false)
@ConfigurationProperties("agents.datasource")
HikariDataSource agents() {
    return new HikariDataSource();   // agents.datasource.jdbc-url, .username, .password
}
```

```yaml
persidom.data-source: agents
```

**Startup order.** The definition is checked at startup, after Spring Boot has initialized the database (`schema.sql`
and `data.sql`, Flyway or Liquibase). Tables that Hibernate creates (`spring.jpa.hibernate.ddl-auto`) come later than
that, so don't rely on them: the check finds a mapped table or column missing, and the application doesn't start. It
doesn't start while the database is down either.

## Tables your application also writes

- Keep the entity kind `external`, the default: it always reads from the database. A `reference` entity is cached and
  would miss your application's changes.
- Make an entity `writable` only when your JPA entity's `@Version` field and the definition use the same version column.
  Then a change made on either side is a conflict for anyone who read the row before it.
- Validation and business logic in your services don't run on Persidom's writes.

## Modules

| Module | Artifact | What it holds |
|---|---|---|
| [`persidom-spring-boot-autoconfigure`](persidom-spring-boot-autoconfigure) | `io.github.djclarke:persidom-spring-boot-autoconfigure` | The auto-configuration, its `persidom.*` configuration properties and the `PersidomCallers` interface |
| [`persidom-spring-boot-starter`](persidom-spring-boot-starter) | `io.github.djclarke:persidom-spring-boot-starter` | No code, only dependencies: the auto-configuration and the starters it needs |

Release candidates and final releases, from 0.2.0 on, are on Maven Central ([RELEASING.md](RELEASING.md)), each with a
list of the libraries it brings in (an SBOM in [CycloneDX](https://cyclonedx.org) JSON). The reasons for a separate Apache-2.0
repository are in [decision I](https://github.com/djclarke/Persidom-MCP/blob/main/design/decisions.md#i-spring-boot-starter-on-an-embedding-api).

## Build

Requires Java 21 and Maven. The starter is built on Persidom MCP `0.2.0-rc.1`, the `persidom-mcp.version` in
[`pom.xml`](pom.xml), which Maven downloads from Maven Central.

```sh
mvn install
```

This installs the version on `main`, `0.2.0-SNAPSHOT`. The [sample](samples/orders-app) uses the latest release; to run it on your build, add
`-Dpersidom-spring-boot.version=0.2.0-SNAPSHOT` to its Maven command.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and, for AI agents, [AGENTS.md](AGENTS.md). Plans, decisions and issues are
kept in the [Persidom MCP repository](https://github.com/djclarke/Persidom-MCP).

## Licence

Apache License, Version 2.0 ([LICENSE](LICENSE)), like Spring. The Persidom MCP runtime itself is EPL-2.0 OR
BSD-3-Clause. See [NOTICE.md](NOTICE.md).
