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
| `values.yaml` | El único values (laboratorio). Base de las tres releases; la `monitoring` lo usa tal cual |
| `values-logging.yaml` | Release `logging`: enciende Loki y lleva su configuración (S3 incluido) |
| `values-logging-operator.yaml` | Release del logging-operator: lo enciende y apaga lo demás |
| `values.schema.json` | Lo obligatorio según lo que se active |
| `templates/ingesta/` | Entrada mTLS de clientes ([doc/ingesta-mtls.md](./doc/ingesta-mtls.md)) |
| `doc/ingesta-mtls.md` | Cómo funciona la ingesta mTLS |

### Qué rellenar en `values.yaml`

```yaml
global:
  objectStorage: {s3Endpoint: ...}            # S3 de Mimir
  kafka: {bootstrap: ...}                     # Kafka EXTERNO (ingest storage de Mimir): este chart no lo instala
  parameters:
    clusterName: k0s-central                  # tenant del propio central
    grafanaClusters: k0s-central|cliente-a    # tenants que se consultan juntos (central + cada cliente)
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

### Tenants: `global.parameters.grafanaClusters`

Cada clúster escribe en su tenant (`X-Scope-OrgID`): el central con su `clusterName` y cada cliente con su `nombre` (o
su `tenant`), que fija Envoy. `grafanaClusters` junta esos tenants separados por `|`, y Mimir y Loki los federan en una
sola consulta. Tiene que coincidir **exactamente** con lo que se escribe:

| Quién escribe | Tenant | Sale de |
|---|---|---|
| Prometheus y Fluentd del central | `k0s-central` | `global.parameters.clusterName` |
| Cliente `cliente-a` | `cliente-a` | `ingesta.clientes[].nombre` (o `.tenant`) |
| Cliente `cliente-b` con `tenant: tienda-b` | `tienda-b` | `ingesta.clientes[].tenant` |

→ `grafanaClusters: k0s-central|cliente-a|tienda-b`. Al instalar, `NOTES.txt` avisa de los tenants de la lista de
clientes que falten. El schema solo admite letras, números, `.`, `_`, `-` y `|`.

Ejemplo de uso en una Grafana externa (aprovisionamiento de datasources), con el valor de `grafanaClusters`:

```yaml
apiVersion: 1
datasources:
- name: Mimir
  type: prometheus
  url: http://mimir-gateway.monitoring.svc/prometheus
  jsonData: {httpHeaderName1: X-Scope-OrgID}
  secureJsonData: {httpHeaderValue1: "k0s-central|cliente-a|tienda-b"}
- name: Loki
  type: loki
  url: http://loki-gateway.logging.svc
  jsonData: {httpHeaderName1: X-Scope-OrgID}
  secureJsonData: {httpHeaderValue1: "k0s-central|cliente-a|tienda-b"}
```

Para que alguien vea solo un cliente, pon solo su tenant (`cliente-a`) en la cabecera de su datasource.

A mano: `curl -H 'X-Scope-OrgID: k0s-central|cliente-a' http://localhost:8080/prometheus/api/v1/query?query=up`
(con el `port-forward` a `mimir-gateway` de `NOTES.txt`).

La NetworkPolicy de la ingesta cierra los namespaces `monitoring` y `logging`: la Grafana externa, si está en este
clúster, entra solo si su namespace está en `ingesta.politicaRed.namespaces.<ns>.permitidos`.

No hay values de entorno aparte: Helm carga `values.yaml` como base en las tres releases y `values-logging.yaml` o
`values-logging-operator.yaml` solo cambian lo de su release.
Las flags `global.monitoring.*` / `global.logging.*` activan cada pieza. `charts/` y `Chart.lock` no se versionan.
