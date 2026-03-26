\# plc-query-service (infra)



\## Overview



This module contains the Kubernetes manifests for deploying the \*\*plc-query-service\*\* into the cluster.



The service is part of the industrial data platform and is responsible for:



\* consuming processed PLC data (Kafka)

\* storing/querying state (Redis)

\* exposing data via REST (and optionally WebSocket)



---



\## Deployment Architecture



```text

Angular (external)

&nbsp;       ↓

Ingress (plc-query.cluster.lab)

&nbsp;       ↓

Service (ClusterIP)

&nbsp;       ↓

plc-query-service (Pod)

&nbsp;       ↓

Redis / Kafka

```



---



\## Structure



```text

api/plc-query-service/

├── base/

│   ├── deployment.yaml

│   ├── service.yaml

│   ├── ingress.yaml

│   └── kustomization.yaml

└── overlays/

&nbsp;   └── dev/

&nbsp;       ├── kustomization.yaml

&nbsp;       └── fleet.yaml

```



---



\## Components



\### Deployment



Defines the `plc-query-service` container:



\* Spring Boot application

\* exposes port `8080`

\* configured via environment variables

\* connects to Kafka and Redis



---



\### Service



Internal Kubernetes service:



```text

plc-query-service.industrial.svc.cluster.local

```



Used



