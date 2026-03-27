\# plc-collector-service (infra)



\## Overview



This module contains the Kubernetes manifests for deploying the \*\*plc-collector-service\*\* into the cluster.



The service is part of the industrial data platform and is responsible for:



\* consuming PLC data

\* storing/ state (Kafka)


---



\## Deployment Architecture



```text

Service (ClusterIP)

&nbsp;       ↓

plc-consumer-service (Pod)

&nbsp;       ↓

Kafka

```



---



\## Structure



```text

api/plc-query-service/

├── base/

│   ├── deployment.yaml

│   ├── service.yaml

│   └── kustomization.yaml

└── overlays/

&nbsp;   └── dev/

&nbsp;       ├── kustomization.yaml

&nbsp;       └── fleet.yaml

```



---



\## Components



\### Deployment



Defines the `plc-collector-service` container:



\* Spring Boot application

\* exposes port `8080`

\* configured via environment variables

\* connects to Kafka 



---



\### Service



Internal Kubernetes service:



```text

plc-collector-service.industrial.svc.cluster.local

```



Used



