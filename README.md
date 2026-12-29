# logging-spring-boot-starter (MyStarter)

Custom Spring Boot auto-configured starter for AOP-based HTTP logging, execution time metrics, caching, and datasource error tracking with Apache Kafka publishing and PostgreSQL fallback persistence.

## Tech Stack

- Java, Spring Boot AutoConfiguration, Spring AOP
- Apache Kafka (`KafkaTemplate`)
- Spring Data JPA, PostgreSQL, Flyway
- Lombok, Maven

## Annotations

| Annotation | Description |
| :--- | :--- |
| `@HttpIncomeRequestLog` | Logs incoming HTTP requests and publishes events to Kafka |
| `@HttpOutcomeRequestLog` | Logs outgoing HTTP requests and publishes events to Kafka |
| `@LogDatasourceError` | Intercepts datasource exceptions, sends logs to Kafka, and falls back to saving `ErrorLog` in PostgreSQL via `LoggingFallbackService` |
| `@Metric` | Measures method execution time and reports calls exceeding `metric.limit` |
| `@Cached` | Caches method results in memory for `cache.time` seconds |

## Installation

Install the starter into your local Maven repository:

```bash
mvn clean install
```

Add the dependency to a Spring Boot service `pom.xml`:

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>logging-spring-boot-starter</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

## Configuration

Example `application.yml` properties used by the starter:

```yaml
logging:
  kafka:
    topic: service_logs

metric:
  limit: 1000

cache:
  time: 60
```

Auto-configuration is registered via `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (`LoggingAutoConfiguration`).
