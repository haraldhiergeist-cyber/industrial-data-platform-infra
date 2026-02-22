\# Platform State (Single Source of Truth)



\## Repo layout (current)

\- admin/

\- api/

\- kafka/

\- keycloak/

\- namespaces/

\- web/

\- fleet/

\- README.md



\## Cluster basics

\- Domain: cluster.lab

\- Ingress: ingress-nginx (IngressClass: nginx)

\- Keycloak URL: https://keycloak.cluster.lab

\- TLS: secret keycloak-tls (namespace keycloak)

\- DB: external Postgres at postgres.cluster.lab (resolves to 10.10.100.51)

\- Secrets in cluster:

&nbsp; - keycloak/keycloak-db-secret

&nbsp; - keycloak/keycloak-tls



\## Decisions (locked)

\- GitOps with Fleet (later enable, no auto-apply yet)

\- Keycloak manifests managed via kustomize under keycloak/base

\- Secrets: templates in repo, real secrets NOT in git



\## Next tasks

1\) finalize keycloak/base manifests in repo

2\) create realm `cluster` in Keycloak + export config

3\) add Harbor, GitLab, Sonar later

