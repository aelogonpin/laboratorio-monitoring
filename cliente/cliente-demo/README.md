# cliente-demo

Lo propio del cliente `cliente-demo` (laboratorio) para la ingesta mTLS. **El central no entra nunca en este clúster**: el
cliente lee su certificado de Vault y envía hacia el central.

| Fichero | Qué es |
|---|---|
| `values.yaml` | Values del chart `cliente/ingesta-mtls`: su nombre (`global.appName`), la URL de Vault y su `roleId` |
| `secretos.yaml` | `monitoring-secrets` (`clusterName`, `distro`) en `monitoring` y `logging`, y `external-secrets/vault-approle` (`secret-id` del AppRole, en claro solo porque es el Vault de pruebas) |

**No lleva contraseñas de Loki ni Mimir.**

## Orden

```bash
kubectl apply -f cliente/cliente-demo/secretos.yaml
helm upgrade --install ingesta-mtls cliente/ingesta-mtls -n external-secrets -f cliente/cliente-demo/values.yaml
kubectl get externalsecret -A          # tras el alta en el central: SecretSynced
```

Después, Prometheus y logging-operator con `cliente/valores/` (README de la raíz) (en Prometheus, `--set ingesta.nombre=cliente-demo`).

Hasta el alta en el central (`central/GUIA-CLIENTES-INGESTA.md` de la rama `monitorizacion-mtls`) los ExternalSecret dan error (no hay nada en Vault)
y Prometheus y Fluentd esperan al Secret.
