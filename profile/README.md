# 🏦 Event Driven Bank

> A modern, event-driven banking platform built with **CQRS**, **microservices**, and **asynchronous processing** for scalability, resilience, and high availability.

---

## 📚 Table of Contents
1. [Overview](#-overview)
2. [Architecture](#-architecture)
3. [Core Components](#-core-components)
4. [Repository Structure](#-repository-structure)

---

## 🚀 Overview

**Event Driven Bank** is composed of multiple independent microservices organized by business domains:

- **Account Domain** — Manages bank accounts, balances, and statuses.
- **Transaction Domain** — Handles financial transactions with CQRS separation between write (Command Side) and read (Query Side).
- **Infrastructure** — Messaging, caching, monitoring, and orchestration.

Services communicate asynchronously using **RabbitMQ** or **Kafka**, ensuring resilience and loose coupling.

---

## 🏗 Architecture

```mermaid
graph TB
Client[📱 Client Application] --> Gateway[🚪 API Gateway]
Gateway --> AccountService[Account Service]
Gateway --> TransactionService[Transaction Service]
Gateway --> TransactionQuery[Transaction Query]

subgraph AccountDomain["🏦 Account Domain"]
AccountService --> AccountDB[(PostgreSQL - Account DB)]
AccountService --> Redis[(Redis Cache)]
AccountService --> MessageBroker[📨 Message Broker]
end

subgraph TransactionDomain["💰 Transaction Domain"]
subgraph CommandSide["Command Side (CQRS)"]
    TransactionService --> MessageBroker
    TransactionService --> TransactionDB[(PostgreSQL - Transaction DB)]
    MessageBroker --> TransactionProcessor[Transaction Processor]
    TransactionProcessor --> TransactionDB
    TransactionProcessor --> AccountService
end

subgraph QuerySide["Query Side (CQRS)"]
    MessageBroker --> TransactionQuery
    TransactionQuery --> QueryDB[(MongoDB - Query DB)]
end
end

subgraph Infrastructure["🐳 Infrastructure"]
MessageBroker
Redis
Monitoring[📊 Monitoring - Prometheus/Grafana]
end
```

---

## 🔹 Core Components

### 🏦 Account Service

- Bank account CRUD operations
- Balance management
- Account status control

### 💳 Transaction Service (Command Side)

- Initiates transactions
- Performs initial validations
- Publishes events to the message broker

### ⚡ Transaction Processor

- Asynchronous transaction processing
- Balance validation
- Business rule enforcement

### 📊 Transaction Query (Read Side)

- Optimized queries
- Reports and statements
- Aggregations

---

### 📦 Repository Structure

```
github.com/bank-services/
├── customer-service
├── account-service
└── transaction-service

github.com/bank-apps/
└── customer-web-portal

github.com/bank-platform/
├── api-gateway
├── kubernetes-configs
├── terraform-modules
├── monitoring-stack
└── ci-cd-pipelines
```
