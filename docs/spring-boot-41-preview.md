<!-- .slide: data-background-color="#6db33f" -->

# Spring Boot 4.1

### 🍬 The sweet part: what actually shipped

Notes:
8 min — released the week of June 8, 2026 (postponed from May). Lead with real features, then the security context.
Source: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.1-Release-Notes

---

## The May Train... shifted, then shipped

Blog: May Release Train Date Changes
Originally planned: May 11–22, 2026
Actually shipped: **the week of June 8, 2026**

Spring Boot 4.1 is out — just a few weeks later than the calendar first said.

---

## 🍬 What's new in 4.1

From the [4.1 release notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.1-Release-Notes):

- **Spring gRPC** — auto-config for gRPC server & client (Netty or Servlet HTTP/2)
- **Jackson read/write features** as properties — `spring.jackson.read.*` / `spring.jackson.write.*`
- **`@RedisListener`** auto-configuration with a `RedisMessageListenerContainer`
- **MongoDB for Spring Batch** with schema auto-initialization
- **Lazy JDBC connections** — `spring.datasource.connection-fetch=lazy`
- **Config file encoding** — `spring.config.import=classpath:file.properties[encoding=utf-8]`

---

## 🍬 Sweeter still: security & observability

- **SSRF mitigation** — `InetAddressFilter` blocks outgoing HTTP-client requests to disallowed addresses
- **Unified cookie handling** across `TestRestTemplate`, `RestTemplateBuilder`, and the HTTP clients
- **Context propagation to `@Async`** methods
- **OpenTelemetry** sampler config, `SpanLimits`/`LogLimits` auto-config, OTLP exemplars
- Auto-configured observation conventions for **Kafka** and **RabbitMQ**

> Built on Spring Framework 7.0.8 and Spring Security 7.1.0.

---

## 🍋 The sour notes: deprecations & removals

Upgrading to 4.1 isn't free — watch for:

- **Layertools jar mode removed** (use the Maven/Gradle layers config instead)
- **Apache Derby deprecated** — migrate to H2 / HSQL
- **DevTools LiveReload deprecated**
- **Dynatrace V1 API properties deprecated**

> This is exactly the kind of bitter-but-mechanical work Application Advisor handles for you (next section).

---

## Why upgrade *right now*

[Blog: Spring & Security in the Times of AI](https://spring.io/blog/2026/06/01/spring_and_security_in_the_times_of_ai)

- The April security spike (482 reports) means the team recommends upgrading **as soon as possible**
- Spring Boot 3.x continues on commercial LTS, but **4.x is where innovation lands**
- Staying on 2.x just stacks more sour onto the Java EOL crunch