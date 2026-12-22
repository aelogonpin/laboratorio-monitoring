# laboratorio-monitoring · rama `monitorizacion-mtls`

Solo la **monitorización y su ingesta mTLS**: el chart del central y lo que necesita un cliente para enviar.
Sin Argo CD, sin infraestructura del laboratorio y sin aplicaciones de demo: eso está en `main`.

## Cómo funciona

1. **El central genera**: cert-manager crea, por cliente, una CA (`ca-<cliente>`) y su certificado
   (`cliente-<cliente>`, 90 días, se renueva solo).
2. **El central entrega**: un PushSecret (External Secrets) sube `tls.crt` y `tls.key` a Vault, en
   `ingesta/clientes/<cliente>`, y la CA del servidor a `ingesta/servidor`. El AppRole del central puede escribir en
   todos los clientes.
3. **El cliente recoge**: un ExternalSecret con el AppRole del cliente (que solo puede leer **lo suyo**) crea los
   Secrets `ingesta-mtls` e `ingesta-ca-servidor` en `monitoring` y `logging`. El cliente no sube nada.
4. **El cliente envía**: Prometheus (`remote_write`) y Fluentd (Loki) se autentican con ese certificado contra el
   Envoy del central, que solo acepta la CA de ese cliente en su listener y le fija el tenant (`X-Scope-OrgID`).

## Contenido

| Ruta | Qué es |
|---|---|
| `central/monitoring-stack/` | Chart 3.0.0: Mimir, Loki, Grafana, kube-prometheus-stack, logging-operator y `templates/ingesta/` (PKI por cliente, PushSecret, Envoy, protección de las CAs, alertas) |
| `central/values-laboratorio.yaml` | Values del laboratorio, con la lista de clientes (`ingesta.clientes`) |
| `central/vault/` | Configuración de Vault (KV, políticas, AppRoles) y ClusterSecretStore `vault` del central |
| `central/GUIA-CLIENTES-INGESTA.md` | Alta, renovación, cambio de CA, baja y alertas de un cliente |
| `central/monitoring-stack/doc/ingesta-mtls.md` | Diseño de la ingesta mTLS |
| `cliente/ingesta-mtls/` | Chart del cliente: ClusterSecretStore y ExternalSecrets |
| `cliente/valores/` | Values de kube-prometheus-stack y logging-operator del cliente, enviando por mTLS |
| `cliente/cliente-demo/`, `cliente/cliente-b/` | Values y Secrets de cada cliente del laboratorio |

## Requisitos (no están en esta rama)

- **Central**: StorageClass, almacenamiento S3 (SeaweedFS), Kafka, PostgreSQL de Grafana, Envoy Gateway con el
  Gateway `principal`, cert-manager, External Secrets y Vault.
- **Cliente**: External Secrets y Reloader (y cert-manager para el webhook de kube-prometheus-stack).

## Instalación con Helm

Central:

```bash
helm dependency build central/monitoring-stack
kubectl apply -f central/vault/
helm upgrade --install monitoring central/monitoring-stack -n monitoring --create-namespace \
  -f central/monitoring-stack/values.yaml -f central/values-laboratorio.yaml
helm upgrade --install logging central/monitoring-stack -n logging --create-namespace \
  -f central/monitoring-stack/values-logging.yaml -f central/values-laboratorio.yaml
helm upgrade --install logging-operator central/monitoring-stack -n logging \
  -f central/monitoring-stack/values-logging-operator.yaml -f central/values-laboratorio.yaml \
  --set operator.logging.controlNamespace=logging
```

Cliente (ejemplo `cliente-demo`):

```bash
kubectl apply -f cliente/cliente-demo/secretos.yaml
helm upgrade --install ingesta-mtls cliente/ingesta-mtls -n external-secrets -f cliente/cliente-demo/values.yaml
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack --version 92.10.1 -n monitoring \
  -f cliente/valores/kube-prometheus-stack.yaml --set ingesta.nombre=cliente-demo
helm upgrade --install operator oci://ghcr.io/kube-logging/helm-charts/logging-operator --version 6.9.0 -n logging \
  -f cliente/valores/logging-operator.yaml
```

Los Secrets de este repo son del laboratorio (Vault de pruebas en memoria). En producción, las credenciales de
Vault las da quien gestiona Vault y no van en Git.
