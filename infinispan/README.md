# Infinispan

This directory contains the Infinispan-related infrastructure for the **Industrial Data Platform**.

The first goal is to install Infinispan in Kubernetes in a controlled, documented, and reproducible way.

## Scope of the first Infinispan phase

Phase 1 includes:

- namespace preparation
- operator installation
- first Infinispan cluster deployment
- basic verification
- rollout documentation

Phase 1 does **not** yet include:

- external exposure
- advanced authentication integration
- cache templates for all application modules
- monitoring dashboards
- backup automation
- Angular integration

## Target layout

```text
infinispan/
├── README.md
├── operator/
│   └── install.md
├── base/
│   └── infinispan-cluster.yaml
└── notes/
    └── rollout-log.md
```

## Namespace

The following namespace is used:

- `infinispan` for the operator and the first Infinispan cluster

This keeps the first rollout simple. Later separation can still be introduced if needed.

## Planned deployment model

The initial Infinispan deployment is designed with these principles:

- operator-based installation
- internal cluster access first
- persistent storage
- reproducible manifests stored in Git
- later GitOps integration through Fleet

## Planned rollout steps

1. apply the namespace manifest
2. install the Infinispan operator
3. verify operator readiness
4. deploy the first Infinispan cluster
5. verify pod readiness
6. verify internal service access
7. document the result in `notes/rollout-log.md`

## Planned usage in the platform

Infinispan will be used for **active machine state** such as:

- automatic/manual mode
- current running state
- current alarm state
- latest counters
- latest timestamps

This differs from Kafka, which is used for historical event streams.

## Notes

This directory is intentionally kept simple at the beginning.

The focus is to create a working state store for later services such as:

- `plc-collector-service`
- `state-api-service`

These services will later write and read current industrial machine states.
