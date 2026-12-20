# Persidom MCP for Spring Boot

**A Spring Boot starter for [Persidom MCP](https://github.com/djclarke/Persidom-MCP#readme): dynamic, codeless MCP for
any relational database, built on EclipseLink™**

![Status: incubator](https://img.shields.io/badge/status-incubator-orange)

> **Incubator project.** This starter is an experimental, incubating effort, not a released or supported product,
> and nothing in it works yet: this repository holds only the build skeleton. It is an independent project, not an
> official Eclipse Foundation or EclipseLink project, and not part of the Spring project.

Persidom MCP is both a factory and a runtime for MCP servers. The factory generates a server definition from an
existing relational database, and the runtime serves it, so that any MCP client (Claude, VS Code, the Eclipse Theia
IDE, Spring AI, LangChain4j or an agent of your own) works with the database through its persistent domain entities
rather than raw SQL. See the [Persidom MCP README](https://github.com/djclarke/Persidom-MCP#readme) and its
[user guide](https://djclarke.github.io/Persidom-MCP/).

`persidom-spring-boot-starter` will let a Spring Boot application serve a Persidom server definition from inside
itself, on the application's own `DataSource` and security, instead of running the standalone server beside it.

## Planned

This is what the starter is planned to do ([roadmap I2](https://github.com/djclarke/Persidom-MCP/blob/main/design/roadmap.md#spring-boot-and-other-hosts),
[Persidom-MCP #182](https://github.com/djclarke/Persidom-MCP/issues/182)). None of it is built.

- Spring Boot 4 auto-configuration that serves a definition at `/mcp` (stateless streamable HTTP) in the
  application's servlet container. Eclipse Jetty (`spring-boot-starter-jetty`) is the documented server; Tomcat
  also works.
- Persidom shares only the application's `DataSource`. It keeps its own EclipseLink session of dynamic entities,
  separate from the application's own JPA setup (Hibernate by default in Spring Boot).
- The application's security (Spring Security's validated JWT) decides who the caller is; Persidom still decides
  what each read or write scope may do. Actuator health indicators report on the server.

It depends on work in Persidom MCP that comes first:

- the host-neutral embedding API ([#181](https://github.com/djclarke/Persidom-MCP/issues/181)) that the
  auto-configuration is built on; and
- publishing the runtime to Maven Central ([#184](https://github.com/djclarke/Persidom-MCP/issues/184)), so a
  Spring Boot build can depend on it by its coordinates.

Two questions are still open: [S30](https://github.com/djclarke/Persidom-MCP/blob/main/design/open-questions.md#s30-a-public-maven-repository)
(which public Maven repository) and [S31](https://github.com/djclarke/Persidom-MCP/blob/main/design/open-questions.md#s31-spring-boot-starter-transport)
(Persidom's own MCP servlet or Spring AI's MCP server). The reasons for a separate Apache-2.0 repository are in
[decision I](https://github.com/djclarke/Persidom-MCP/blob/main/design/decisions.md#i-spring-boot-starter-on-an-embedding-api).

A Spring AI application that only *calls* a Persidom server needs nothing from here: Spring AI's MCP client
connects to it like any other MCP server ([#183](https://github.com/djclarke/Persidom-MCP/issues/183)).

## Modules

| Module | Artifact | What it holds |
|---|---|---|
| [`persidom-spring-boot-autoconfigure`](persidom-spring-boot-autoconfigure) | `io.github.djclarke:persidom-spring-boot-autoconfigure` | The auto-configuration (empty for now) |
| [`persidom-spring-boot-starter`](persidom-spring-boot-starter) | `io.github.djclarke:persidom-spring-boot-starter` | No code: the one dependency an application adds |

Nothing is published yet.

## Build

Requires Java 21 and Maven.

```sh
mvn verify
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and, for AI agents, [AGENTS.md](AGENTS.md). Plans, decisions and issues are
kept in the [Persidom MCP repository](https://github.com/djclarke/Persidom-MCP).

## Licence

Apache License, Version 2.0 ([LICENSE](LICENSE)), like Spring. The Persidom MCP runtime itself is EPL-2.0 OR
BSD-3-Clause. See [NOTICE.md](NOTICE.md).
