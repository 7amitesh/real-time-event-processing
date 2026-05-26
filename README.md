# Real-Time Payment Event Processing Platform

A distributed microservices system designed for event-driven payment workflows, built with Spring Boot, Apache Kafka, and deployed on Kubernetes. The platform supports concurrent transaction processing, retry mechanisms, and full observability through a modern monitoring stack.

## Services Overview

- **Payment Service** — Core payment processing and event publishing
- **Order Service** — Order lifecycle management and state transitions
- **Inventory Service** — Stock validation and reservation workflows
- **Notification Service** — Async event-driven alerts and confirmations
- **API Gateway** — Unified entry point using Spring Cloud Gateway MVC
- **Shop Frontend** — Angular 18 based client interface

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Spring Boot (Java 21) |
| Frontend | Angular 18 |
| Messaging | Apache Kafka |
| Databases | MongoDB, MySQL |
| Auth | Keycloak |
| Testing | Testcontainers, WireMock |
| Observability | Prometheus, Grafana, Loki, Tempo |
| Container Orchestration | Kubernetes (Kind) |
| API Gateway | Spring Cloud Gateway MVC |

## Application Architecture

![Architecture Diagram](https://github.com/user-attachments/assets/d4ef38bd-8ae5-4cc7-9ac5-7a8e5ec3c969)

## Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| Java | 21+ |
| Node.js + NPM | Latest LTS |
| Angular CLI | Latest |
| Docker | Latest |
| Kind | [Install guide](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) |

---

## Frontend Setup

```shell
cd frontend
npm install
npm run start
```

---

## Backend Setup

### 1. Build & Package Services

Build all backend services into Docker images and push to Docker Hub:

```shell
mvn spring-boot:build-image -DdockerPassword=<your-docker-password>
```

### 2. Start Kind Cluster

Create the local Kubernetes cluster and pre-load required images:

```shell
./k8s/kind/create-kind-cluster.sh
```

### 3. Deploy Infrastructure

Deploy supporting infrastructure (Kafka, Keycloak, databases, monitoring):

```shell
kubectl apply -f k8s/manifests/infrastructure.yaml
```

### 4. Deploy Services

Deploy all microservices:

```shell
kubectl apply -f k8s/manifests/applications.yaml
```

---

## Accessing Services

### API Gateway

```shell
kubectl port-forward svc/gateway-service 9000:9000
```

→ Available at `http://localhost:9000`

### Keycloak Admin Console

```shell
kubectl port-forward svc/keycloak 8080:8080
```

→ Available at `http://localhost:8080`

### Grafana Dashboards

```shell
kubectl port-forward svc/grafana 3000:3000
```

→ Available at `http://localhost:3000`

---

## Observability

The platform includes a full Grafana observability stack:

- **Prometheus** — Metrics scraping and alerting
- **Grafana** — Dashboards and visualization
- **Loki** — Structured log aggregation
- **Tempo** — Distributed tracing across services

---

## Project Highlights

- Event-driven architecture using Kafka for reliable, decoupled payment workflows
- Retry and dead-letter queue mechanisms for fault-tolerant transaction processing
- Integration testing with Testcontainers and WireMock for realistic service mocking
- Kubernetes-native deployment with Kind for local cluster simulation
- End-to-end observability with logs, metrics, and traces correlated via Grafana stack
