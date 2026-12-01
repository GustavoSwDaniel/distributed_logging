# distributed_logging

A study project on centralized log collection with RabbitMQ: simulated services publish log events to a fanout exchange, a Spring Boot consumer persists them in PostgreSQL, and a FastAPI service exposes them over HTTP. Prometheus and Grafana are included to observe the broker.

Status: academic/study project, not production.

## Architecture

```mermaid
flowchart LR
    S[simulated_services<br/>Python, pika] -->|publish| X((exchange: logs<br/>fanout))
    X --> Q1[queue: logs]
    X --> Q2[queue: logsWebsocket]
    Q1 --> C[distributed_log_management<br/>Spring Boot consumer]
    C --> DB[(PostgreSQL)]
    DB --> A[api_rest<br/>FastAPI]
    R[RabbitMQ] -. metrics :15692 .-> P[Prometheus] --> G[Grafana]
```

- `simulated_services` generates random log events (types INFO, WARNINGS, ERROR; services order, user, payment, invetory) and publishes them to the `logs` fanout exchange, which is bound to the queues `logs` and `logsWebsocket`.
- `distributed_log_management` listens to the `logs` queue, deserializes the JSON message (`type`, `message`, `datetime`, `service`) and saves it to the `logs` table.
- `api_rest` reads the `logs` table and serves it with pagination.
- Prometheus scrapes the RabbitMQ metrics endpoint and Grafana is provisioned with a RabbitMQ dashboard (`grafana/dashboards/rabbitmq-dashboard.json`).
- The `logsWebsocket` queue is declared and bound, but no consumer for it exists in this repository.

## Tech stack

- Python 3.8 (pika, FastAPI, SQLAlchemy async, dependency-injector)
- Java 17, Spring Boot (AMQP, Spring Data JPA), Maven
- RabbitMQ 3.13 (management and stream plugins), PostgreSQL
- Prometheus, Grafana, Docker Compose

## Project structure

```
api_rest/                      FastAPI read API (clean-architecture layout under src/)
distributed_log_management/    Spring Boot RabbitMQ consumer that persists logs
simulated_services/            Python log generator
rabbitmq/                      RabbitMQ image with management/stream plugins
grafana/, prometheus.yaml      Monitoring configuration
docker-compose.yaml            Prometheus, Grafana, PostgreSQL, RabbitMQ, log simulator
```

## How to run

The infrastructure and the simulator are defined in `docker-compose.yaml`:

```
docker compose up --build
```

This starts Prometheus (9090), Grafana (3000), PostgreSQL (5432), RabbitMQ (5672, management UI 15672) and the simulator. The consumer and the REST API are not part of the compose file; see `distributed_log_management/pom.xml` (Maven wrapper included) and `api_rest/src/app.py` (`uvicorn`, port 8080). Connection settings are in `distributed_log_management/src/main/resources/application.properties` and `api_rest/src/config.py`.

## Endpoints

`api_rest`:

- `GET /logs?limit=12&offset=0&service=<name>` returns `{total, offset, count, data[]}` where each item has `message`, `type`, `datetime`, `service`.

RabbitMQ: exchange `logs` (fanout), queues `logs` and `logsWebsocket`.

## Limitations

- Study code: default development credentials are used in configuration and compose files; the consumer and the API are not containerized.
- No authentication on the API (CORS is open to all origins).
- The simulator's burst-of-errors branch does not work as written (the log type is compared as a list against a string), so only regular events are produced.
- No WebSocket consumer or UI is implemented despite the `logsWebsocket` queue.
- Test coverage is limited to the default Spring context test.
