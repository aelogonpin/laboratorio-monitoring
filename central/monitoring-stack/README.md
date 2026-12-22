# monitoring-stack

Stack central de monitorización: Mimir, Loki, kube-prometheus-stack y logging-operator, con entrada mTLS por
cliente. Sin Grafana: la visualización va aparte (ver Acceso).

## Estructura

**Umbrella chart de Helm** (3.x): cada componente es el chart oficial de su servicio, con versión exacta en
`Chart.yaml`. Las plantillas propias (`templates/`) solo cubren lo que esos charts no traen. El chart no lleva nada de
un entorno concreto: dominios, almacenamiento, Kafka, tenants y clientes van en un values
aparte de cada entorno, y `values.schema.json` comprueba que estén.

| Ruta | Qué es |
|---|---|
| `Chart.yaml` | Dependencias: logging-operator, loki, mimir, kube-prometheus-stack, cortex-tenant |
| `values.yaml` | Release `monitoring` (valores comunes, sin entorno) |
| `values-logging.yaml` | Release `logging` (Loki) |
| `values-logging-operator.yaml` | Release del logging-operator |
| `values.schema.json` | Lo obligatorio de cada entorno según lo que se active |
| `templates/ingesta/` | Entrada mTLS de clientes ([doc/ingesta-mtls.md](./doc/ingesta-mtls.md)) |
| `doc/ingesta-mtls.md` | Cómo funciona la ingesta mTLS |

### Values de un entorno

```yaml
global:
  objectStorage: {s3Endpoint: ...}            # S3 de Mimir
  kafka: {bootstrap: ...}                     # Kafka EXTERNO (ingest storage de Mimir): este chart no lo instala
  parameters: {clusterName: ...}             # tenant del propio central
loki:                                         # values-logging
  loki: {storage: {s3: {endpoint: ...}}}
ingesta:
  dominio: ingest.<dominio>
  clientes: []                                # ver doc/ingesta-mtls.md
```

### Acceso

| Quién | Por dónde |
|---|---|
| Personas | Una Grafana externa a este chart, con datasources a `mimir-gateway` (`/prometheus`) y `loki-gateway` y la cabecera `X-Scope-OrgID` con los tenants que debe ver (`a\|b` para varios) |
| Clientes externos | Ingesta mTLS: `https://<cliente>.<ingesta.dominio>` con su certificado, solo envío |
| Personal autorizado | `kubectl port-forward` a Prometheus, Mimir o Loki (sin ruta pública; ver `NOTES.txt`) |

La NetworkPolicy de la ingesta cierra los namespaces `monitoring` y `logging`: la Grafana externa, si está en este
clúster, entra solo si su namespace está en `ingesta.politicaRed.namespaces.<ns>.permitidos`.

Cada release usa el values del chart (`values.yaml`, `values-logging.yaml` o `values-logging-operator.yaml`) más el del entorno.
Las flags `global.monitoring.*` / `global.logging.*` activan cada pieza. `charts/` y `Chart.lock` no se versionan.
