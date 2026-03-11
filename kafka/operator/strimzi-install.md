# Strimzi installation

This document records the initial installation approach for the Kafka operator layer of the **Industrial Data Platform**.

## Purpose

Install the Strimzi operator in Kubernetes as the foundation for running Kafka inside the platform cluster.

The operator is installed first. The Kafka cluster itself is deployed afterwards as a separate step.

## Why Strimzi

Strimzi is used because it provides a Kubernetes-native way to deploy and manage Kafka using operators and custom resources.

Benefits for this platform:

- operator-based lifecycle management
- Kubernetes-native custom resources
- support for Kafka clusters, topics, and users
- good fit for GitOps and declarative infrastructure

## Chosen version

Pinned version for the first rollout:

- **Strimzi 0.51.0**

This version should be reviewed again before later upgrades.

## Namespace model

Two namespaces are used:

- `kafka` for the Strimzi operator
- `industrial-messaging` for the Kafka runtime resources

This separation keeps operator lifecycle and messaging runtime resources cleaner.

## Installation source

Use the official Strimzi release artifacts and documentation for the pinned version.

Preferred deployment options:

- official YAML install manifests
- alternatively the official Helm chart if a later Helm-based rollout is preferred

For the first rollout, the YAML-based installation is the simplest and most transparent approach.

## Prerequisites

Before installation:

- Kubernetes cluster is healthy
- storage class is available for persistent volumes
- namespaces are created
- `kubectl` context points to the correct cluster
- enough capacity is available for the operator and later Kafka brokers

## Install sequence

### 1. Apply namespaces

```bash
kubectl apply -f namespaces/kafka-namespaces.yaml
```

### 2. Install Strimzi operator in namespace `kafka`

Example using the official release manifest after downloading the pinned release files:

```bash
kubectl create namespace kafka --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n kafka -f strimzi-cluster-operator-0.51.0.yaml
```

If the release archive is used locally, the exact file path can be adapted.

### 3. Wait until the operator is ready

```bash
kubectl -n kafka get pods
kubectl -n kafka rollout status deployment/strimzi-cluster-operator
```

### 4. Verify CRDs

```bash
kubectl get crds | grep kafka.strimzi.io
```

Expected result: Strimzi CRDs for Kafka-related resources are present.

## Minimal verification checklist

After installation, confirm:

- namespace `kafka` exists
- Strimzi operator pod is running
- operator deployment is ready
- Strimzi CRDs are installed
- no obvious errors in operator logs

Useful command:

```bash
kubectl -n kafka logs deployment/strimzi-cluster-operator
```

## Documentation notes

Record the following in `kafka/notes/rollout-log.md` after installation:

- date of installation
- cluster used
- pinned Strimzi version
- exact commands executed
- result of readiness checks
- deviations from the documented plan

## Next step

After the operator is installed and verified:

- add `kafka/base/kafka-cluster.yaml`
- deploy the first Kafka cluster
- test topic creation and produce/consume workflow

## References

Use the official Strimzi documentation and release downloads for installation details and current release artifacts.
