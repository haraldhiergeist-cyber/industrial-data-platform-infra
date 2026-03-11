# Kafka rollout plan for industrial-data-platform-infra

## Goal

Install Kafka step by step in Kubernetes as the first core runtime component of the Industrial Data Platform.

Chosen approach:

- Strimzi Operator in Kubernetes
- Kafka cluster in Kubernetes
- small initial setup
- documented and GitOps-friendly structure

## Why Kafka first

Kafka is the event backbone of the platform.

Planned data flow:

- PLC Collector Service publishes machine events to Kafka
- Historian Service consumes events from Kafka
- Later services can subscribe without changing the collector

## Scope of phase 1

Included:

- namespace structure
- Strimzi installation
- first Kafka cluster
- basic verification
- documentation in the infra repo

Not included yet:

- Infinispan
- Angular UI
- Keycloak protection for Kafka clients
- monitoring stack
- full CI/CD automation

## Repository structure

Recommended structure in `industrial-data-platform-infra`:

```text
industrial-data-platform-infra
├── README.md
├── namespaces/
│   └── kafka-namespaces.yaml
├── kafka/
│   ├── README.md
│   ├── operator/
│   │   └── strimzi-install.md
│   ├── base/
│   │   ├── kafka-cluster.yaml
│   │   └── kafka-topic-examples.yaml
│   └── notes/
│       └── rollout-log.md
└── fleet/
```

## Step 1: namespaces

Use at least these namespaces:

- `kafka` for the Strimzi operator
- `industrial-messaging` for the Kafka cluster and topics

Why separate them:

- operator lifecycle is separated from broker lifecycle
- cleaner permissions and maintenance
- easier later extension

## Step 2: install Strimzi operator

Use the official Strimzi operator installation and pin a concrete version.

Current official documentation and the latest operator documentation are available from Strimzi. At the time of writing, Strimzi 0.51.0 is the current release shown on the project site.

Document in the repo:

- chosen Strimzi version
- install method
- namespace decision
- exact kubectl commands used

## Step 3: create first Kafka cluster

Start small and realistic.

Recommended first cluster target:

- 3 Kafka brokers if cluster capacity is sufficient
- KRaft mode
- persistent storage
- internal listeners first
- no external exposure in phase 1 unless needed

Reasoning:

- internal platform services run inside Kubernetes
- simpler networking
- fewer moving parts at the start

## Step 4: verification

Minimum checks:

- operator pods are running
- Kafka broker pods are running
- Kafka bootstrap service exists
- test topic can be created
- test producer/consumer works

## Step 5: documentation

Document each completed step immediately.

Recommended files:

- `kafka/README.md`
- `kafka/operator/strimzi-install.md`
- `kafka/notes/rollout-log.md`

## Initial decisions

### Installation model
- Operator-based deployment with Strimzi

### Exposure model
- Internal listeners only in phase 1

### Storage model
- Persistent volumes for brokers

### Availability model
- Start with 3 brokers if stable cluster resources are available
- If necessary, begin smaller only for validation

## First execution sequence

1. create namespaces
2. install Strimzi operator
3. wait until operator is ready
4. apply first Kafka cluster manifest
5. wait until brokers are ready
6. create a test topic
7. test produce/consume
8. document the result in the repo

## Next step after Kafka

After Kafka is stable:

- install Infinispan in Kubernetes
- then build `plc-collector-service`
- first publish simulated PLC events to Kafka

## Notes

This plan intentionally avoids doing too much at once. The goal is a clean and reproducible Kafka foundation for the rest of the platform.
