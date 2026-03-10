# Industrial Data Platform -- Infrastructure

Infrastructure and deployment configuration for the **Industrial Data
Platform**.

This repository contains the Kubernetes, container, and GitOps
configuration required to run the platform components such as Kafka,
Infinispan, PostgreSQL, and the application services.

The infrastructure is designed to support a cloud-native, event-driven
industrial data platform that collects and processes PLC data.

## Overview

The infrastructure layer provides the runtime environment for the
application services.

Main responsibilities:

-   container orchestration
-   messaging infrastructure
-   distributed state storage
-   database persistence
-   deployment automation
-   GitOps based configuration management

## Platform Architecture

PLC systems connect to application services which run on a Kubernetes
platform.

The infrastructure layer provides the following services:

PLC / Simulator │ ▼ Application Services (Spring Boot + Camel + PLC4X) │
▼ Kafka (Event Streaming) │ ├── Historian Service → PostgreSQL │ └──
State Services → Infinispan

All components are deployed and managed through Kubernetes and GitOps
workflows.

## Infrastructure Components

### Kubernetes

Container orchestration platform used to deploy and manage all services.

Responsibilities:

-   container scheduling
-   service networking
-   scaling
-   configuration management

### Kafka

Event streaming platform used for asynchronous data processing.

Responsibilities:

-   event distribution
-   decoupling services
-   reliable data pipelines

### Infinispan

In-memory data grid used for storing the **current machine state**.

Responsibilities:

-   fast state access
-   distributed caching
-   low latency queries

### PostgreSQL

Relational database used for historical data storage.

Responsibilities:

-   event persistence
-   historical queries
-   reporting data

### GitOps (Fleet)

Infrastructure and application deployments are managed via GitOps
workflows.

Responsibilities:

-   version-controlled deployments
-   automated synchronization
-   reproducible environments

## Repository Structure

industrial-data-platform-infra

├── kafka ├── infinispan ├── postgres ├── namespaces ├── monitoring └──
fleet

Each directory contains Kubernetes manifests, Helm charts, or
configuration files required for deploying the platform components.

## Deployment Philosophy

Infrastructure is defined as code and managed through Git.

Key principles:

-   declarative configuration
-   reproducible deployments
-   environment consistency
-   automated rollouts

## Target Platform

The infrastructure is designed to run on:

-   Kubernetes
-   Rancher-managed clusters
-   on-premise or private cloud environments

## Purpose of this Repository

This repository demonstrates how a modern industrial data platform can
be deployed using cloud-native infrastructure and GitOps practices.

It complements the application repository:

industrial-data-platform

which contains the microservices responsible for PLC data acquisition
and processing.

## License

This repository is provided as a technical showcase and reference
architecture.
