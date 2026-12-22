# laboratorio-monitoring · rama `monitorizacion-mtls`

Solo el **central**: la monitorización y su ingesta mTLS (genera y entrega los certificados de los clientes).
El lado cliente está en la rama `cliente-mtls`; Argo CD, la infraestructura del laboratorio y las apps de demo, en
`main`.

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
| `central/monitoring-stack/` | Chart 3.0.0: Mimir, Loki, kube-prometheus-stack, logging-operator y `templates/ingesta/` (PKI por cliente, PushSecret, Envoy, protección de las CAs, alertas) |
| `central/monitoring-stack/values.yaml` | El único values: el del laboratorio, con la lista de clientes (`ingesta.clientes`) y `grafanaClusters` |
| `central/vault/almacen.yaml` | ClusterSecretStore `vault` del central (usa el AppRole `central`) |
| `central/GUIA-CLIENTES-INGESTA.md` | Alta, renovación, cambio de CA, baja y alertas de un cliente |
| `central/monitoring-stack/doc/ingesta-mtls.md` | Diseño de la ingesta mTLS |

## Requisitos (no están en esta rama)

StorageClass, almacenamiento S3 (SeaweedFS), Kafka, Envoy Gateway con el
Gateway `principal`, cert-manager, External Secrets y Vault.

**Vault y sus AppRoles no se gestionan aquí.** El KV `ingesta/`, las políticas, los AppRoles (el del central y uno por
cliente), sus `secret_id` y su rotación los lleva la entidad que administra Vault. Este repo solo los usa: el central
espera el `secret_id` de su AppRole en el Secret `external-secrets/vault-approle-central` (clave `secret-id`).

## Instalación con Helm

```bash
helm dependency build central/monitoring-stack
kubectl apply -f central/vault/almacen.yaml
helm upgrade --install monitoring central/monitoring-stack -n monitoring --create-namespace \
  -f central/monitoring-stack/values.yaml
helm upgrade --install logging central/monitoring-stack -n logging --create-namespace \
  -f central/monitoring-stack/values-logging.yaml
helm upgrade --install logging-operator central/monitoring-stack -n logging \
  -f central/monitoring-stack/values-logging-operator.yaml \
  --set operator.logging.controlNamespace=logging
```

Todo se configura en `central/monitoring-stack/values.yaml`. Helm lo carga siempre como base, así que las releases
`logging` y `logging-operator` también lo leen; sus ficheros solo encienden su pieza (y Loki lleva ahí su S3).

El cliente se instala desde la rama `cliente-mtls` (su README).

Los Secrets de este repo son del laboratorio (Vault de pruebas en memoria). En producción, las credenciales de
Vault las da quien gestiona Vault y no van en Git.
