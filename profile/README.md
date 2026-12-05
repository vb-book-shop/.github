# 📚 vb-book-shop

**Cloud-Native BookStore Microservices**  
*A modern, production-grade implementation of cloud-native architecture patterns, inspired by "Cloud Native Spring in Action" (O'Reilly), migrated to the bleeding-edge Java ecosystem.*

---

## 🎯 About This Organization

This organization hosts a suite of microservices that form a complete, cloud-native **BookStore** application. The project serves as a practical, production-ready exploration of modern backend engineering, taking the foundational concepts from Thomas Vitale's *"Cloud Native Spring in Action"* and upgrading them to the latest enterprise standards:

- **Java 25** (Latest LTS/Feature release)
- **Spring Boot 4.x** 
- **Spring Cloud 2026.x**
- **Reactive & Synchronous Patterns** (WebFlux, R2DBC, and Spring Web MVC)
- **Cloud-Native Resilience** (Circuit Breakers, Rate Limiting, Graceful Shutdown)

The goal is to demonstrate operational maturity, scalability, and modern development practices in a distributed JVM environment.

---

## 🛠️ Core Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Language** | Java 25 |
| **Framework** | Spring Boot 4.x, Spring Cloud 2026.x |
| **Web Layer** | Spring Web MVC, Spring WebFlux, Spring Cloud Gateway |
| **Data Access** | Spring Data JDBC, Spring Data R2DBC, Flyway |
| **Databases** | PostgreSQL (Persistent), Redis (Session & Rate Limiting) |
| **Resilience** | Resilience4j (Circuit Breaker, Retry, TimeLimiter) |
| **Build & CI/CD** | Maven, GitHub Actions, Docker, Kubernetes |

---

## 📦 Repositories

| Repository | Description | Tech Stack Highlights |
| :---- | :--- | :--- |
| [**bs‑edge‑service**](https://github.com/vb-book-shop/bs-edge-service) | 🚪 **API Gateway**: Central entry point handling routing, session management, rate limiting, and resilience patterns. | Spring Cloud Gateway, WebFlux, Resilience4j, Redis |
| [**bs‑catalog‑service**](https://github.com/vb-book-shop/bs-catalog-service) | 📖 **Catalog Service**: Manages book inventory and metadata. Optimized for straightforward, high-throughput CRUD operations. | Spring Web MVC, Spring Data JDBC, PostgreSQL, Flyway |
| [**bs‑order‑service**](https://github.com/vb-book-shop/bs-order-service) | 🛒 **Order Service**: Handles order creation and processing. Built reactively for high concurrency and non-blocking I/O. | Spring WebFlux, Spring Data R2DBC, PostgreSQL, Flyway |
