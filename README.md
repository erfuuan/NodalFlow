# NodalFlow

**NodalFlow** is a scalable microservice-based orchestration and queue management system built with **BullMQ** and Node.js. This project provides a blueprint for building dynamic workflows, queue management, and distributed worker processing.

## Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Modules](#modules)
- [Database Models](#database-models)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Docker Compose](#docker-compose)
- [Service Details](#service-details)
- [Next Steps](#next-steps)
- [Notes & Best Practices](#notes--best-practices)

## Overview
NodalFlow is designed to handle dynamic orchestration and queue management in a scalable, decoupled microservice architecture. It supports workflows (DAGs), queue administration, and worker processing with observability and reliability in mind.

## Architecture
```
+-----------------+    HTTP/gRPC    +-----------------+    Redis/BullMQ    +------------------+
|   API Gateway   | --------------> | Queue Manager   | <----------------> |    Redis         |
| (Auth, Routing) |                 | (Admin API)     |                    | (BullMQ backend) |
+-----------------+                 +-----------------+                    +------------------+
        |                                     |                                     |
        |                                     v                                     v
        |                           +-----------------+                     +----------------+
        |                           | Workflow Engine |-------------------->| FlowProducer   |
        |                           | (Orchestrator)  |                     +----------------+
        |                           +-----------------+                             |
        v                                     |                                     v
+-----------------+                           v                                     +--------------+
| Clients / UI    |                 +----------------------+                       | Workers (many)|
| (dashboard)     |                 | Worker Manager/Pool  |                       +--------------+
+-----------------+                 | (assigns workers)    |
                                    +----------------------+
```

## Modules
- **API Gateway**: Routes requests, provides health checks and dashboard access.
- **Queue Manager**: Manages queue creation, deletion, and metadata in PostgreSQL.
- **Workflow Engine / Orchestrator**: Defines and triggers workflows using `FlowProducer`.
- **Worker**: Subscribes to queues and processes jobs.
- **Dashboard**: Bull-board UI for monitoring queues and jobs.
- **Redis**: BullMQ backend.
- **PostgreSQL**: Stores queue metadata, workflow definitions, and worker registry.

## Database Models
```sql
-- queues table
CREATE TABLE queues (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  concurrency INT DEFAULT 5,
  rate_limit INT NULL,
  created_at TIMESTAMP DEFAULT now()
);

-- workflows table
CREATE TABLE workflows (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  spec JSONB NOT NULL,
  status TEXT,
  created_at TIMESTAMP DEFAULT now()
);

-- workers table
CREATE TABLE workers (
  id UUID PRIMARY KEY,
  hostname TEXT,
  queues JSONB,
  last_seen TIMESTAMP
);
```

## API Endpoints
- `POST /api/queues` — create queue `{ name, concurrency, rateLimit }`
- `DELETE /api/queues/:name` — delete queue
- `GET /api/queues` — list queues & stats
- `POST /api/queues/:name/jobs` — add job to a queue
- `POST /api/workflows` — create workflow DAG
- `GET /health` — health check

## Getting Started
1. Clone the repository:
```bash
git clone https://github.com/yourusername/NodalFlow.git
cd NodalFlow
```
2. Copy `.env.example` to `.env` and configure your environment.
3. Build and start services:
```bash
docker compose up --build
```
4. Access services:
- API Gateway: `http://localhost:3000`
- Queue Manager: `http://localhost:4000`
- Orchestrator: `http://localhost:5000`
- Bull-board dashboard: `http://localhost:3000/admin/queues`

## Docker Compose
```yaml
version: '3.8'
services:
  redis:
    image: redis:7
    ports: ['6379:6379']
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: orchestrator
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports: ['5432:5432']
  api-gateway:
    build: ./api-gateway
    ports: ['3000:3000']
    depends_on: ['redis','postgres']
  queue-manager:
    build: ./queue-manager
    ports: ['4000:4000']
    depends_on: ['redis','postgres']
  orchestrator:
    build: ./orchestrator
    ports: ['5000:5000']
    depends_on: ['redis','postgres']
  worker:
    build: ./worker
    depends_on: ['redis','postgres']
```

## Service Details
- **API Gateway**: Handles job submissions, workflow creation, health checks, and dashboard.
- **Queue Manager**: CRUD operations for queues, persists metadata in Postgres.
- **Orchestrator**: Generates FlowProducer DAGs, triggers multi-step workflows.
- **Worker**: Polls queues dynamically based on DB config, executes job processors.

## Next Steps
- Add authentication & RBAC to admin endpoints.
- Implement dynamic worker scaling with metrics.
- Persist workflow status, results, and DLQs.
- Integrate observability (Prometheus + OpenTelemetry).
- Optional: Kubernetes deployment with HPA and secrets management.

## Notes & Best Practices
- Use `maxRetriesPerRequest: null` for ioredis in BullMQ.
- Implement idempotent job processors.
- Use DLQs for repeated failures.
- Monitor queue lengths for autoscaling.
- Secure all admin APIs and Redis connections.
- Use structured logging and distributed tracing.


