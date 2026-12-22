# ingesta-mtls (cliente)

Chart del lado cliente de la ingesta mTLS. **El cliente no crea certificados ni sube nada**: el central crea la CA y
el certificado de este cliente, los renueva y los deja en Vault (`ingesta/monitoring/certs/<cliente>`). Este chart solo los
trae, en cada namespace que envía:

| Recurso | Qué hace |
|---|---|
| ClusterSecretStore `ingesta-vault` | Entrada a Vault con el AppRole del cliente (solo puede **leer** su ruta y `monitoring/servidor`) |
| ExternalSecret `ingesta-mtls` (por namespace) | Secret `kubernetes.io/tls` con `tls.crt` y `tls.key` del cliente |
| ExternalSecret `ingesta-ca-servidor` (por namespace) | Secret con `ca.crt` de la CA del certificado de servidor del central |

Los dos Secrets se crean con `deletionPolicy: Retain`: si la entrada de Vault desaparece, el certificado sigue
valiendo hasta que caduque.

## Requisitos en el clúster

- External Secrets Operator (CRDs `external-secrets.io/v1`).
- Secret `external-secrets/vault-approle` con `secret-id`: lo crea y lo rota la entidad que administra Vault (este
  chart ni lo crea ni lo renueva).
- Prometheus y logging-operator configurados para usar los Secrets: `cliente/valores/`.
- Reloader, para reiniciar Fluentd cuando llega un certificado renovado.

## Instalación

```bash
helm upgrade --install ingesta-mtls cliente/ingesta-mtls -n external-secrets -f cliente/<cliente>/values.yaml
```

Por cliente solo cambian `global.appName`, `ingesta.vault.server` y `ingesta.vault.appRole.roleId`
(ver `cliente/cliente-demo/values.yaml`). Con un ClusterSecretStore que ya exista:
`ingesta.vault.almacen: {crear: false, nombre: <el suyo>}`. Sin Vault: `ingesta.origen: manual`.
