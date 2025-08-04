# 🧼 GoCleanKit

**GoCleanKit** is a production-grade Golang backend boilerplate that follows **Clean Architecture principles** and supports rapid development of scalable, maintainable, and testable backend services. Whether you're building HTTP APIs, gRPC services, or event-driven systems — GoCleanKit provides a modular, layered foundation to build on.

---

## ✨ Key Features

### 🏗️ Architecture

* Clean Architecture with clear separation of concerns
* Domain-Driven Design concepts (Entities, Value Objects, Use Cases)
* Layered architecture with interface-driven boundaries
* Modular design for easier testing and service replacement
* Dependency graph visualization using Graphviz

---

### 🌐 Interfaces & API

#### HTTP (Fiber v2)

* Fast HTTP server using **Fiber**
* Document-first development via **OpenAPI** (TypeSpec to Go)
* Auto-generated request handlers and DTOs
* Built-in middleware: logging, recovery, metrics
* Request validation and structured error responses

#### gRPC

* gRPC server with **Protobuf** codegen
* Service interface definitions and implementations
* gRPC middleware support (e.g., interceptors, auth)

#### Kafka (Message Queue)

* Kafka consumer workers
* Async processing and event-driven architecture support

---

### 🗄️ Data & Repository

* Repository abstraction layer for DB access
* Ready for PostgreSQL, MySQL, MongoDB, Redis
* Transaction support and connection pooling
* Data transformation utilities and serialization helpers

---

### 🔐 Security & Identity

* **Ory Kratos** for identity and user management
* **Ory Keto** for role-based access control (RBAC)
* Auth middleware for HTTP and gRPC
* Fine-grained permission checks

---

### 📊 Observability

* Structured logging
* **Prometheus** metrics and Grafana-ready dashboards
* **OpenTelemetry** tracing for distributed systems
* Health checks, readiness/liveness probes

---

### 🧪 Testing & Quality

* Unit, Integration, and Benchmark tests
* Mock generation and test scaffolding
* Minimum 70% coverage goal
* SonarQube integration and code quality checks
* Performance profiling and load testing tools

---

### 🚀 Dev & CI/CD

* Multi-stage **Dockerfile** with **Docker Compose** support
* Hot reload in dev mode
* **Makefile** for common dev tasks
* GitLab CI/CD template with:

  * Linting
  * Tests
  * Helm-based deployment
* Ready-to-deploy Helm charts for Kubernetes

---

### 📦 Data Utilities

* JSON and struct conversion helpers
* Decimal/precision handling for financial domains
* **GoFakeit** for realistic test data
* Data validation using `go-playground/validator`

---

### ⚙️ Config & Environments

* Environment-based configs via `.env` or files
* Helm values for dev/staging/prod
* Secrets and secure config support
* Runtime-safe configuration reload

---

### 📈 Performance & Scalability

* Optimized DB pooling and Redis caching
* Asynchronous Kafka-based flows
* Profiling support (pprof, trace)
* Horizontal scaling and load balancing

---

### 📋 Business Domains

Includes ready-to-use sample modules:

* **User Management** – Identity and profile
* **Order Management** – State machine-based order flow
* **Store Management** – Validation and operation
* **Product Management** – Catalog and inventory

---

## 📂 Folder Structure Overview

```
go-clean-kit/
├── cmd/                # Application entry points
├── src/
│   ├── domain/         # Entities, value objects, repo interfaces
│   ├── usecase/        # Business use cases
│   ├── infra/          # HTTP/gRPC/Kafka handlers
│   ├── repository/     # DB access and implementations
├── docs/               # OpenAPI specs and architecture docs
├── test/               # Integration and benchmark tests
```

---

## 📦 Getting Started

```bash
# Clone the repo
git clone https://github.com/your-org/go-clean-kit.git
cd go-clean-kit

# Run with Docker
make dev

# Run tests
make test
```

---

## 📘 Documentation

* [OpenAPI Spec → Go Interface](docs/api/openapi.md)
* [Architecture Overview](docs/architecture.md)
* [Deployment with Helm](docs/deployment.md)

---

## 🧑‍💻 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for how to get started.

---

## 🪪 License

MIT License © 2025 Tossaporn Temsong
