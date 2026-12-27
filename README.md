# Microservices with Spring Boot

A learning project from 2021–2022: customer registration split across small Spring Boot services. It covers synchronous calls, asynchronous messaging, distributed tracing, and deployment to Docker Compose and Kubernetes (Minikube).

## How it works

```mermaid
flowchart LR
    Client -->|POST /api/v1/customer| Customer
    Customer -->|OpenFeign| Fraud
    Customer -->|publish| MQ[(RabbitMQ)]
    MQ -->|consume| Notification
    Customer --> DB1[(customer DB)]
    Fraud --> DB2[(fraud DB)]
    Notification --> DB3[(notification DB)]
```

1. `customer` saves the new customer in PostgreSQL.
2. It calls `fraud` over HTTP and waits for the answer.
3. If the check passes, it publishes a message to a RabbitMQ topic exchange.
4. `notification` consumes the message and stores the notification.

The fraud check must finish before registration continues, so it is a direct call. The notification can happen later, so it goes through a queue, and a slow `notification` service doesn't hold up registration.

## Modules

| Module | Port | Purpose |
|---|---|---|
| `customer` | 8080 | Registers customers |
| `fraud` | 8081 | Records and answers fraud checks |
| `notification` | 8082 | Consumes messages and stores notifications |
| `api-gateway` | 8083 | Spring Cloud Gateway route to `customer` |
| `eureka-server` | 8761 | Service registry |
| `clients` | – | Shared OpenFeign clients and request types |
| `message-queue` | – | Shared RabbitMQ configuration and producer |

**Stack:** Java 17, Spring Boot 2.5, Spring Cloud 2020.0, Spring Data JPA, PostgreSQL, RabbitMQ, Sleuth and Zipkin, Jib, Docker Compose, Kubernetes

## Run it

You need Docker.

```bash
docker compose up -d postgres rabbitmq zipkin
```

Each service has its own database. Create them once:

```bash
for db in customer fraud notification; do
  docker exec postgres createdb -U moascode $db
done
```

Start the services from their published images:

```bash
docker compose up -d customer fraud notification
```

Register a customer:

```bash
curl -X POST http://localhost:8080/api/v1/customer \
  -H "Content-Type: application/json" \
  -d '{"firstName": "Ada", "lastName": "Lovelace", "email": "ada@example.com"}'
```

Then follow the request across the services in Zipkin at http://localhost:9411, or open RabbitMQ at http://localhost:15672.

The Kubernetes manifests for Minikube are in `k8s/minikube`: apply `bootstrap` first, then `services`.

## Known limits

- The fraud check always passes. It shows the call between services, not real fraud rules.
- Eureka registration is switched off in the three services, which find each other by configured URL or Kubernetes service name. The gateway route relies on Eureka, so it needs registration switched back on.
- If publishing to RabbitMQ fails, the customer is already saved but no notification is sent. An outbox table would close that gap.
- There are no automated tests.
