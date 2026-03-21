# Redis & RedisInsight Deployment

This directory contains the Kubernetes manifests for deploying Redis and RedisInsight in the cluster.

## Included manifests

- `redis-deployment`  
  Deploys the Redis instance.

- `redis-service`  
  Exposes Redis inside the cluster.

- `redisinsight-deployment`  
  Deploys RedisInsight as a web UI for inspecting Redis data.

- `redisinsight-ingress`  
  Exposes RedisInsight externally via Ingress.

## Purpose

Redis is used as the state store in the industrial data platform.

RedisInsight provides a convenient web interface to:

- inspect keys and values
- verify application state
- debug serialization issues
- validate data written by backend services

## Expected access

### Internal Redis service
Redis should be reachable inside the cluster through the Redis service defined in this directory.

### External RedisInsight UI
RedisInsight is exposed through Ingress and intended to be reachable at:

```text
redis.cluster.lab
```

If TLS is configured in the cluster, access may be:

```text
https://redis.cluster.lab
```

Otherwise:

```text
http://redis.cluster.lab
```

## Typical usage

After deployment:

1. Open RedisInsight in the browser.
2. Create a new Redis connection.
3. Use the internal Redis service name and port.
4. Test the connection.
5. Browse keys and inspect stored values.

In most setups no separate database needs to be created manually. Redis uses logical databases, and applications usually write to the default database unless configured otherwise.

## Notes

- RedisInsight should point to the Kubernetes Redis service, not to the Ingress host.
- The Ingress is only for the RedisInsight web UI.
- If `redis.cluster.lab` does not resolve, make sure DNS or local name resolution points to the ingress endpoint.
- For persistent environments, Redis and RedisInsight storage should be backed by persistent volumes.

## Apply manifests

Example:

```bash
kubectl apply -f redis-deployment.yaml
kubectl apply -f redis-service.yaml
kubectl apply -f redisinsight-deployment.yaml
kubectl apply -f redisinsight-ingress.yaml
```

Or apply the whole directory:

```bash
kubectl apply -f .
```

## Verify deployment

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

## Context in the platform

Redis is part of the larger industrial data platform:

```text
PLC -> Collector Service -> Kafka -> Redis -> Query Service -> Angular UI
```

In this architecture Redis stores the latest known state, while RedisInsight helps validate and inspect that state during development and operation.
