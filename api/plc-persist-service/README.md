\# plc-persist-service (infra)



\## Overview



This module contains the Kubernetes manifests for deploying the \*\*plc-persist-service\*\* into the cluster.



The service is part of the industrial data platform and is responsible for:



\* consuming processed PLC data (Kafka)

\* storing state DB (postgresql)

---



\## Deployment Architecture



```text

Service (ClusterIP)

&nbsp;       ↓

plc-persist-service (Pod)

&nbsp;       ↓

Kafka

```



---



\## Structure



```text

api/plc-persist-service/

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



Defines the `plc-persist-service` container:



\* Spring Boot application

\* exposes port `8080`

\* configured via environment variables

\* connects to Kafka


---



\### Service



Internal Kubernetes service:



```text

plc-persist-service.industrial.svc.cluster.local

```



Used



