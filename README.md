# laboratorio-monitoring · rama `cliente-mtls`

Solo el **lado cliente** de la ingesta mTLS: lo que necesita un clúster cliente para recoger su certificado de Vault
y enviar métricas y logs al monitoring central. El central (chart `monitoring-stack`, Vault, alta de clientes) está
en la rama `monitorizacion-mtls`; Argo CD y la infraestructura del laboratorio, en `main`.

Paso a paso para dar de alta un cliente (Vault, central y este lado, con los casos de uso): `GUIA-ALTA-CLIENTE.md`
de la rama `monitorizacion-mtls`.

## Cómo funciona (visto desde el cliente)

1. El central crea la CA y el certificado de este cliente, los renueva y los deja en Vault
   (`ingesta/monitoring/certs/<cliente>`), con la CA de su servidor en `ingesta/monitoring/servidor`. **El cliente no crea ni sube nada.**
2. El chart `cliente/ingesta-mtls` entra en Vault con el AppRole del cliente (solo puede **leer** lo suyo) y crea
   con ExternalSecrets los Secrets `ingesta-mtls` (`tls.crt`, `tls.key`) e `ingesta-ca-servidor` (`ca.crt`) en
   `monitoring` y `logging`.
3. Prometheus (`remote_write`) y Fluentd (Loki) envían a `https://<cliente>.ingest.<dominio>` con ese certificado.
   El central pone el tenant (`X-Scope-OrgID`) a partir del certificado: el cliente no lo manda.
4. Cuando el central renueva, el ExternalSecret trae el certificado nuevo; Prometheus lo relee solo y Reloader
   reinicia Fluentd.

## Contenido

| Ruta | Qué es |
|---|---|
| `cliente/ingesta-mtls/` | Chart: ClusterSecretStore `ingesta-vault` y ExternalSecrets |
| `cliente/valores/kube-prometheus-stack.yaml` | Prometheus del cliente con `remote_write` por mTLS |
| `cliente/valores/logging-operator.yaml` | Fluent Bit + Fluentd hacia Loki por mTLS |
| `cliente/cliente-demo/`, `cliente/cliente-b/` | Values (nombre, Vault, `roleId`) y Secrets de cada cliente del laboratorio |

## Requisitos en el clúster (no están en esta rama)

- External Secrets Operator (CRDs `external-secrets.io/v1`) y Reloader.
- cert-manager, solo para el webhook de admisión de kube-prometheus-stack.
- Una StorageClass para el buffer de Fluentd.
- Que el central haya dado de alta al cliente (su certificado en Vault).
- Su AppRole: la entidad que administra Vault lo crea, da el `role_id` (va en `values.yaml`) y deja el `secret_id` en
  el Secret `external-secrets/vault-approle` (clave `secret-id`). También lo rota: este repo no lo gestiona.

## Instalación (ejemplo `cliente-demo`)

**Si el clúster usa el chart de herramientas de la empresa** (lo normal): de aquí **solo** se instala
`cliente/ingesta-mtls`. Prometheus, logging-operator, External Secrets, Reloader y cert-manager vienen de ese chart,
cambiando a dónde envían (`GUIA-ALTA-CLIENTE.md` de la rama `monitorizacion-mtls`, pasos B3 a B5). Lo de abajo es
para un clúster sin él (como el laboratorio):

```bash
kubectl apply -f cliente/cliente-demo/secretos.yaml
helm upgrade --install ingesta-mtls cliente/ingesta-mtls -n external-secrets -f cliente/cliente-demo/values.yaml
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack --version 92.10.1 -n monitoring \
  -f cliente/valores/kube-prometheus-stack.yaml --set ingesta.nombre=cliente-demo
helm upgrade --install operator oci://ghcr.io/kube-logging/helm-charts/logging-operator --version 6.9.0 -n logging \
  -f cliente/valores/logging-operator.yaml
```

Por cliente solo cambian `global.appName`, `ingesta.vault.server` y `ingesta.vault.appRole.roleId` (su
`values.yaml`) y `clusterName` (su `secretos.yaml`).

## Comprobar

```bash
kubectl get clustersecretstore ingesta-vault           # Valid, Ready
kubectl get externalsecret -A                          # ingesta-mtls e ingesta-ca-servidor: SecretSynced
kubectl -n monitoring get secret ingesta-mtls -o jsonpath='{.data.tls\.crt}' | base64 -d \
  | openssl x509 -noout -subject -issuer -enddate      # CN=<cliente>, issuer CN=ingesta-ca-<cliente>
```

- Hasta que el ExternalSecret trae el certificado (`refreshInterval`: 1 h por defecto, 5 min en el lab), Prometheus
  espera y Fluentd no se crea. Para no esperar:
  `kubectl -n monitoring annotate externalsecret ingesta-mtls force-sync=$(date +%s) --overwrite` (y en `logging`).
- **Si Fluentd no aparece** con el Secret ya creado: `kubectl -n logging rollout restart deploy/operator` (el
  logging-operator deja de reintentar cuando su Output falló por un Secret que no existía).

Ninguna credencial de Vault va en este repo.
