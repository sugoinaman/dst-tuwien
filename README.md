TU Wien Distributed Systems Technologies

This repository contains my implementation work for the Distributed Systems Technologies course at TU Wien.

The project covers several backend and distributed systems topics using Java, including persistence, service communication, dependency injection, transactions, REST/gRPC APIs, caching, and testing.

Note: Some assignment-provided templates, support files, or project structure may belong to TU Wien/the course department and are included only as part of the course project context. This repository is shared as a personal learning and portfolio reference.

Tech Stack

* Java
* Maven
* JPA / Hibernate
* jOOQ
* PostgreSQL
* MongoDB
* Redis
* JAX-RS / Jersey
* CDI
* gRPC / Protocol Buffers
* Docker / Docker Compose
* JUnit / Testcontainers

Topics Covered

* Relational domain modeling with JPA/Hibernate
* Type-safe SQL access with jOOQ
* Document-based and geospatial queries with MongoDB
* Redis-based session/token handling
* Service-layer design and dependency injection
* Transaction handling
* REST API facade with authentication filtering
* gRPC-based service communication
* Integration and component testing

Running

Requirements:

* Java
* Maven
* Docker

Start required services:

docker compose up -d

Run tests:

mvn clean test

Build:

mvn clean package

Notes

This is an academic course project and not a production-ready application. The focus is on applying distributed systems and backend engineering concepts across multiple assignments.
