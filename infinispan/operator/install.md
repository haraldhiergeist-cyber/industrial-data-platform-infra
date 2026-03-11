# Infinispan Operator installation

This document records the initial installation approach for the Infinispan operator layer of the **Industrial Data Platform**.

## Purpose

Install the Infinispan Operator in Kubernetes as the foundation for running Infinispan inside the platform cluster.

The operator is installed first. The Infinispan cluster itself is deployed afterwards as a separate step.

## Why Infinispan

Infinispan is used in this platform for **active machine state** such as:

- automatic/manual mode
- current running state
- current alarm state
- latest counters
- latest timestamps

This differs from Kafka, which is used for historical event streams.

## Why the Operator approach

The Infinispan Operator provides a Kubernetes-native way to deploy and manage Infinispan clusters using custom resources.

Benefits for this platform:

- operator-based lifecycle management
- Kubernetes-native custom resources
- reproducible deployments
- declarative infrastructure
- good fit for later GitOps integration

## Installation model for phase 1

For the first rollout:

- use a dedicated namespace: `infinispan`
- install the operator first
- create the first Infinispan cluster afterwards
- keep the initial setup simple and internal-only

## Prerequisites

Before installation:

- Kubernetes cluster is healthy
- `kubectl` context points to the correct cluster
- the `infinispan` namespace exists
- enough capacity is available for the operator and later Infinispan pods

## Install sequence

### 1. Apply namespace

```bash
kubectl apply -f namespaces/infinispan-namespace.yaml
```

### 2. Install the Operator

Use the official installation method documented by Infinispan Operator.

The operator can be installed with Operator Lifecycle Manager (OLM), from OperatorHub, or manually. For the first rollout, use the installation method that best matches the current cluster capabilities.

### 3. Verify operator readiness

```bash
kubectl get pods -n infinispan
```

Expected result: the operator pod is running.

### 4. Verify custom resources are available

```bash
kubectl get crds | grep infinispan
```

Expected result: Infinispan-related CRDs exist.

## Minimal verification checklist

After installation, confirm:

- namespace `infinispan` exists
- operator pod is running
- relevant CRDs are installed
- no obvious errors are present in operator logs

Useful command:

```bash
kubectl logs -n infinispan deployment/infinispan-operator-controller-manager
```

## Documentation notes

Record the following in `infinispan/notes/rollout-log.md` after installation:

- date of installation
- cluster used
- installation method
- exact commands executed
- result of readiness checks
- deviations from the documented plan

## Next step

After the operator is installed and verified:

- add `infinispan/base/infinispan-cluster.yaml`
- deploy the first Infinispan cluster
- verify pod readiness
- verify internal service access

## References

Use the official Infinispan Operator documentation for installation details and current supported installation methods.
