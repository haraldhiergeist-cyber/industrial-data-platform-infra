# Kafka

This directory contains the Kafka-related infrastructure for the **Industrial Data Platform**.

The first goal is to install Kafka in Kubernetes in a controlled, documented, and reproducible way.

## Scope of the first Kafka phase

Phase 1 includes:

- namespace preparation
- Strimzi operator installation
- first Kafka cluster deployment
- basic verification
- rollout documentation

Phase 1 does **not** yet include:

- external Kafka exposure
- authentication for Kafka clients
- topic governance
- monitoring dashboards
- schema registry
- Infinispan integration

## Target layout

```text
kafka/
├── README.md
├── operator/
│   └── strimzi-install.md
├── base/
│   ├── kafka-cluster.yaml
│   └── kafka-topic-examples.yaml
└── notes/
    └── rollout-log.md
```

## Namespaces

The following namespaces are used:

- `kafka` for the Strimzi operator
- `industrial-messaging` for the Kafka cluster and related resources

This keeps operator resources and runtime messaging resources separated.

## Planned deployment model

The initial Kafka deployment is designed with these principles:

- operator-based installation using Strimzi
- internal cluster access first
- persistent storage
- reproducible manifests stored in Git
- later GitOps integration through Fleet

## Planned rollout steps

1. apply the namespace manifest
2. install the Strimzi operator
3. verify operator readiness
4. deploy the first Kafka cluster
5. verify broker readiness
6. create a test topic
7. test produce and consume
8. document the result in `notes/rollout-log.md`

## Notes

This directory is intentionally kept simple at the beginning.

The focus is to create a working Kafka foundation for later services such as:

- `plc-collector-service`
- `historian-writer-service`

These services will later publish and consume industrial machine events.
