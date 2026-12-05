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

## 🏗️ Architecture Overview

The system follows a classic, robust microservices architecture with an API Gateway routing to domain-specific backend services:

```mermaid
graph TD
    Client[Client / Frontend] -->|HTTP/REST| Edge[bs-edge-service<br/>API Gateway]
    
    Edge -->|Route: /books/**| Catalog[bs-catalog-service<br/>Catalog Service]
    Edge -->|Route: /orders/**| Order[bs-order-service<br/>Order Service]
    
    Catalog --> DB1[(PostgreSQL<br/>Catalog DB)]
    Order --> DB2[(PostgreSQL<br/>Order DB)]
    
    Edge -.->|Rate Limiting & Sessions| Redis[(Redis)]
    
    subgraph Resilience & Observability
      Edge -.->|Circuit Breaker / Retry| Catalog
      Edge -.->|Circuit Breaker / Retry| Order
    end
```
