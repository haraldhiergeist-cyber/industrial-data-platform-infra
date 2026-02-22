# Keycloak (cluster.lab)

## Endpoint
https://keycloak.cluster.lab

## Ingress
ingress-nginx, TLS via secret `keycloak-tls`.

## Database
External Postgres:
- host: postgres.cluster.lab
- port: 5432
- db: keycloak
Credentials via secret `keycloak-db-secret` (username/password).

## Proxy / Headers
Keycloak läuft hinter nginx Ingress:
- KC_PROXY=edge
- KC_PROXY_HEADERS=xforwarded
- KC_HOSTNAME=keycloak.cluster.lab
- KC_HOSTNAME_STRICT=true

## Apply (manual)
kubectl apply -k keycloak/base


