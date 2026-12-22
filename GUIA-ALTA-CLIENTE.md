# Guía paso a paso: dar de alta un cliente en la ingesta mTLS

Para seguirla sin saber nada del montaje. Solo usa dos ramas:

| Rama | Qué hay | Dónde se usa |
|---|---|---|
| `monitorizacion-mtls` (esta) | El central: chart `central/monitoring-stack` | Clúster de monitoring (el central) |
| `cliente-mtls` | El cliente: chart `cliente/ingesta-mtls` y los values de Prometheus y Fluentd | Clúster de cada cliente |

Detalle de renovación, cambio de CA, baja y alertas: `central/GUIA-CLIENTES-INGESTA.md`.

En la guía, lo que va entre `<>` lo pones tú:

| Marca | Qué es | Ejemplo |
|---|---|---|
| `<motor>` | El motor KV v2 de Vault donde van los certificados | `kv-empresa` |
| `<vault>` | URL de Vault | `https://vault.ejemplo.com` |
| `<dominio>` | Dominio de la ingesta (cada cliente será `<cliente>.<dominio>`) | `ingest.ejemplo.com` |
| `<cliente>` | Nombre del cliente, el que tú elijas | `tienda-norte` |
| `<ip-cliente>` | IP pública de salida del cliente | `203.0.113.10` |

---

## 0. La idea en 30 segundos

```
            1. crea CA + certificado              2. PushSecret los sube
CENTRAL  ─────────────────────────────▶  Secret  ─────────────────────▶  VAULT  <motor>/monitoring/certs/<cliente>
(cert-manager + ESO)                                                       │
                                                                           │ 3. ExternalSecret los baja
                                                                           ▼
CLIENTE (ESO) ── Secret ingesta-mtls ── 4. Prometheus y Fluentd envían con él ──▶ https://<cliente>.<dominio>
                                                                                   (Envoy del central)
```

- **El central hace los certificados** y los renueva solo (90 días, se renuevan a falta de 30).
- **Vault es el buzón**: el central escribe y cada cliente lee **solo lo suyo**.
- **El cliente no crea nada**: recoge su certificado y lo usa para enviar.
- **Nadie copia certificados a mano** (salvo el caso C5).

Quién hace qué:

| Quién | Qué |
|---|---|
| Tú, en Vault | Políticas y AppRoles (central una vez; cada cliente, uno) |
| Tú, en la rama `monitorizacion-mtls` | Añadir el cliente a `central/monitoring-stack/values.yaml` |
| Tú o el equipo del cliente, en la rama `cliente-mtls` | Sus values y la instalación en su clúster |
| Solo | Certificados, subida a Vault, renovación, listener en Envoy |

---

## PARTE A. Una sola vez: preparar Vault, el central y la red

Si el central ya recibe clientes, salta a la **PARTE B**.

### Antes de nada: cómo se usa la web de Vault en esta guía

Todo lo de Vault se hace en su **interfaz web** (`<vault>/ui`), con un usuario con permisos de administrador. Menú de
la izquierda:

| Menú | Para qué en esta guía |
|---|---|
| **Secrets Engines** (o *Secrets*) | Ver el motor y, dentro, los certificados que sube el central |
| **Access** → *Authentication Methods* | Comprobar que existe el método **AppRole** |
| **Policies** → *ACL Policies* | Crear y editar las políticas (quién lee y escribe qué) |
| **Consola web** (icono `>_` arriba, *Developer console* o *Web REPL*) | Solo para los AppRoles (ver abajo) |

**Los AppRoles no tienen formulario en la web de Vault**: no se pueden crear con botones. Se hacen desde la
**consola web**, que está dentro de la propia web (icono `>_`): se escribe una línea y se pulsa Intro. Son tres
líneas por AppRole y van copiadas en esta guía. Si los AppRoles los crea otra persona o equipo, pásale esas líneas.

### A1. Vault: el motor y la "carpeta"

1. Comprueba que tu motor existe y es **KV versión 2**:
   - **Secrets Engines** → busca `<motor>/` en la lista → entra.
   - Pestaña **Configuration** (o *Configure*): tiene que poner **Version: 2** (en la lista también sale como `v2`).

   Si fuera versión 1, para: los charts usan v2.

2. **La carpeta `monitoring/certs` no se crea a mano.** En Vault las carpetas no existen como tal: son parte del
   nombre. La primera vez que el central sube un certificado, aparece `<motor>/monitoring/certs/<cliente>`.
   Lo único que necesitas es que las **políticas** dejen escribir y leer ahí (pasos siguientes).

3. Lo que acabará habiendo:

   ```
   <motor>/
   └── monitoring/
       ├── certs/
       │   ├── tienda-norte     ← un secreto con dos claves: tls.crt y tls.key
       │   └── tienda-sur
       └── servidor             ← un secreto con ca.crt (solo si el certificado del servidor es de CA propia, A4)
   ```

   Ojo: `tienda-norte` **no es una carpeta con ficheros**, es **un secreto** con dos claves dentro.

### A2. Vault: permiso del central para escribir

El central entra en Vault con **su** AppRole. Hay dos situaciones:

**a) El central ya tiene AppRole y política** (ya usa ese Vault para otras cosas):

1. **Policies** → *ACL Policies* → pulsa en **su política**.
2. **Edit policy**.
3. Añade **al final**, sin borrar nada de lo que había, estas cuatro líneas:

   ```hcl
   path "<motor>/data/monitoring/certs/*"      { capabilities = ["create", "read", "update", "delete"] }
   path "<motor>/metadata/monitoring/certs/*"  { capabilities = ["create", "read", "update", "delete", "list"] }
   path "<motor>/data/monitoring/servidor"      { capabilities = ["create", "read", "update", "delete"] }
   path "<motor>/metadata/monitoring/servidor"  { capabilities = ["create", "read", "update", "delete", "list"] }
   ```

4. **Save**. Listo: no hay que tocar el AppRole, coge la política nueva en su siguiente entrada.

**b) El central aún no tiene nada:**

1. **Policies** → *ACL Policies* → **Create ACL policy**.
   - *Name*: `monitoring-central`
   - *Policy*: las cuatro líneas de arriba.
   - **Create policy**.
2. **Access** → *Authentication Methods*: si no aparece `approle/`, **Enable new method** → **AppRole** →
   **Enable method** (deja todo por defecto).
3. Abre la **consola web** (`>_`) y escribe, una línea cada vez:

   ```
   write auth/approle/role/monitoring-central token_policies=monitoring-central token_ttl=1h token_max_ttl=4h
   read auth/approle/role/monitoring-central/role-id
   write -force auth/approle/role/monitoring-central/secret-id
   ```

   - La 1ª crea el AppRole con la política.
   - La 2ª enseña el **role_id**: no es secreto, cópialo (va en el ClusterSecretStore, A3).
   - La 3ª enseña el **secret_id**: **es secreto**. Cópialo directamente al paso A3.1, sin guardarlo en ningún
     fichero ni hacerle captura. Si se pierde, se genera otro repitiendo esa línea.

Por qué cada cosa:
- `data/...`: escribir y leer el certificado. En KV v2 la ruta real lleva `data/` en medio.
- `metadata/...`: External Secrets marca el secreto como suyo y, al dar de baja un cliente, lo borra entero.
- `delete`: al quitar un cliente del values, su certificado desaparece también de Vault.

Si tu AppRole del central ya tenía otras reglas, **súmalas**: no quites lo que ya usaba.

### A3. El central conectado a Vault (ESO)

1. El `secret_id` del central, en su clúster (no va en Git):

   ```bash
   kubectl -n external-secrets create secret generic vault-approle-central --from-literal=secret-id='<secret_id>'
   ```

2. El ClusterSecretStore que usa el chart. Se llama `vault` (si ya tienes uno hacia ese Vault y ese motor, úsalo y
   salta al punto 3):

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ClusterSecretStore
   metadata:
     name: vault
   spec:
     provider:
       vault:
         server: <vault>
         path: <motor>            # el motor: el chart añade monitoring/certs/<cliente>
         version: v2
         auth:
           appRole:
             path: approle
             roleId: <role_id del central>
             secretRef: {name: vault-approle-central, key: secret-id, namespace: external-secrets}
   ```

   ```bash
   kubectl apply -f almacen-vault.yaml          # fichero tuyo, fuera del repo
   kubectl get clustersecretstore vault         # STATUS Valid, READY True
   ```

3. Si tu ClusterSecretStore tiene **otro nombre**, díselo al chart en `central/monitoring-stack/values.yaml`:

   ```yaml
   ingesta:
     entrega:
       pushSecret:
         secretStoreRef: {name: <el tuyo>, kind: ClusterSecretStore}
   ```

   Y si su `path` no es el motor sino algo más profundo (p. ej. `<motor>/algo`), las rutas quedan debajo de eso.

### A4. Exponer la ingesta: lo que tiene que ver el cliente

El cliente envía a `https://<cliente>.<dominio>` (puerto 443) y el Envoy del central le pide su certificado.
Para que llegue:

| Qué | Cómo | Por qué |
|---|---|---|
| **DNS** | Un comodín `*.<dominio>` apuntando a la IP pública del Envoy del central | Un nombre por cliente sin tocar el DNS en cada alta |
| **IP del Envoy** | `kubectl -n envoy-gateway-system get svc` → `EXTERNAL-IP` del Service de Envoy | Es la IP a la que apunta el DNS |
| **Puerto** | 443/TCP abierto desde las IPs de los clientes | Es el único puerto de la ingesta |
| **Nada que abra el TLS por delante** | Delante de Envoy solo balanceo L4 (TCP). Ni WAF ni balanceador HTTPS | Si alguien abre el TLS antes, el certificado del cliente no llega a Envoy |
| **IP real del cliente** | El Service de Envoy con `externalTrafficPolicy: Local` | Para que `ipPermitidas` vea la IP de verdad |
| **Envoy Gateway** | GatewayClass `envoy` cuyo `EnvoyProxy` tenga `mergeGateways: true` | El Gateway `ingesta` comparte Envoy e IP con el de la plataforma |

**Certificado del servidor** (el que presenta Envoy en `*.<dominio>`). En `central/monitoring-stack/values.yaml`,
`ingesta.servidorTLS`, elige uno:

| Opción | Values | En el cliente |
|---|---|---|
| **Recomendada**: CA pública (wildcard `*.<dominio>`) con un issuer de cert-manager | `servidorTLS: {crear: true, issuerRef: {name: <issuer>, kind: ClusterIssuer}}` | Nada: ya confía en esa CA (caso C4) |
| Wildcard que ya tienes en un Secret | `servidorTLS: {crear: false, secretName: <secret>}` (en `monitoring`) | Nada si es de CA pública (caso C4) |
| CA propia (como el laboratorio) | `servidorTLS: {crear: true}` | La CA se sube a `<motor>/monitoring/servidor` y el cliente la baja sola |

**Vault también tiene que verse desde los clientes.** Cada cliente lee su certificado de `<vault>`: abre en el
firewall de Vault las IPs de salida de los clientes (HTTPS). Si un cliente no puede llegar a Vault, mira el caso C5.

### A5. Values del central e instalación

En `central/monitoring-stack/values.yaml` (rama `monitorizacion-mtls`), lo de la ingesta:

```yaml
global:
  parameters:
    clusterName: <nombre del central>          # tenant de los datos del propio central
    grafanaClusters: <nombre del central>      # aquí se irán sumando los clientes: a|b|c
ingesta:
  dominio: <dominio>
  servidorTLS: {...}                           # A4
  entrega:
    pushSecret:
      enabled: true
      ruta: monitoring/certs                   # ya viene así
      rutaServidor: monitoring/servidor        # ya viene así
      refreshInterval: 1h                      # cada cuánto se repasa la subida (el lab usa 5m)
  clientes: []                                 # PARTE B
```

El resto del values (S3, Kafka, StorageClass…) también es de tu entorno: revisa el bloque `global` del principio.

Instalar (README de la raíz):

```bash
helm dependency build central/monitoring-stack
helm upgrade --install monitoring central/monitoring-stack -n monitoring --create-namespace -f central/monitoring-stack/values.yaml
helm upgrade --install logging central/monitoring-stack -n logging --create-namespace -f central/monitoring-stack/values-logging.yaml
helm upgrade --install logging-operator central/monitoring-stack -n logging \
  -f central/monitoring-stack/values-logging-operator.yaml --set operator.logging.controlNamespace=logging
```

---

## PARTE B. Cada cliente nuevo

### B0. Apunta estos datos antes de empezar

| Dato | Ejemplo | Para qué |
|---|---|---|
| Nombre | `tienda-norte` | Su ruta en Vault, su host y su tenant. Minúsculas, números y `-`; corto; **no se cambia luego** |
| IP de salida | `203.0.113.10` | Solo esa IP podrá enviar (recomendado) |
| Qué envía | logs, métricas o las dos | Caso C2 |
| ¿Llega a Vault? | sí / no | Si no, caso C5 |
| ¿Ya tiene External Secrets conectado a Vault? | sí / no | Si sí, caso C3 |
| ¿Ya tiene Prometheus / logging-operator? | sí / no | Si sí, caso C6 |

### B1. Vault: su política y su AppRole

**Solo lectura y solo lo suyo.** Nunca `certs/*` en un cliente: podría leer la clave de otro y hacerse pasar por él.

1. **Policies** → *ACL Policies* → **Create ACL policy**.
   - *Name*: `monitoring-cliente-tienda-norte`
   - *Policy*:

     ```hcl
     path "<motor>/data/monitoring/certs/tienda-norte" { capabilities = ["read"] }
     path "<motor>/data/monitoring/servidor"            { capabilities = ["read"] }
     ```

   - **Create policy**.

   La línea de `servidor` solo hace falta con CA de servidor propia (A4); con CA pública sobra.
   Revisa que el nombre del cliente está **bien escrito**: si no coincide con el del central, no podrá leer.

2. **Consola web** (`>_`), una línea cada vez:

   ```
   write auth/approle/role/monitoring-cliente-tienda-norte token_policies=monitoring-cliente-tienda-norte token_ttl=1h token_max_ttl=4h
   read auth/approle/role/monitoring-cliente-tienda-norte/role-id
   write -force auth/approle/role/monitoring-cliente-tienda-norte/secret-id
   ```

   - **role_id** (2ª línea): va en los values del cliente (B3). No es secreto.
   - **secret_id** (3ª línea): **secreto**. Va directo al clúster del cliente (justo abajo), nunca a Git ni a un
     fichero ni a un chat.

3. Comprobar: **Policies** → *ACL Policies* → aparece `monitoring-cliente-tienda-norte`.

El `secret_id`, en el clúster del cliente (quien tenga acceso a ese clúster):

```bash
kubectl -n external-secrets create secret generic vault-approle --from-literal=secret-id='<secret_id>'
```

### B2. Central: añadir el cliente

En `central/monitoring-stack/values.yaml` (rama `monitorizacion-mtls`):

```yaml
global:
  parameters:
    grafanaClusters: <central>|tienda-sur|tienda-norte      # súmalo al final, con |

ingesta:
  clientes:
    - nombre: tienda-sur                    # los que ya había
      ipPermitidas: [198.51.100.7/32]
    - nombre: tienda-norte                  # ← el nuevo
      ipPermitidas: [203.0.113.10/32]       # su IP de salida, con /32
```

Aplicar:

```bash
git commit -am "ingesta: alta de tienda-norte" && git push
helm upgrade --install monitoring central/monitoring-stack -n monitoring -f central/monitoring-stack/values.yaml
```

Si falta algún tenant en `grafanaClusters`, el `helm upgrade` lo avisa al final (`AVISO: no están en grafanaClusters`).

Comprobar (en el central):

```bash
kubectl -n monitoring get certificate ca-tienda-norte cliente-tienda-norte     # READY True
kubectl -n monitoring get pushsecret ingesta-tienda-norte                      # Synced
curl -sk -o /dev/null -w '%{http_code}\n' -X POST https://tienda-norte.<dominio>/api/v1/push   # 000 = pide certificado: bien
```

Y en la web de Vault: **Secrets Engines** → `<motor>` → `monitoring/` → `certs/` → **`tienda-norte`**. Tienen que
salir dos claves, `tls.crt` y `tls.key`, con el valor oculto. **No pulses el ojo ni copies `tls.key`**: es la clave
privada del cliente. Con ver que están, basta.

Si `pushsecret` no sale `Synced`: `kubectl -n monitoring describe pushsecret ingesta-tienda-norte` (casi siempre es la
política del central, A2).

### B3. Cliente: preparar su carpeta (rama `cliente-mtls`)

1. Copia la carpeta de ejemplo:

   ```bash
   git checkout cliente-mtls        # o en tu repo privado de clientes
   cp -r cliente/cliente-demo cliente/tienda-norte
   ```

2. `cliente/tienda-norte/values.yaml`:

   ```yaml
   global:
     appName: tienda-norte                 # EXACTAMENTE el nombre del central
   ingesta:
     vault:
       server: <vault>
       ruta: <motor>                       # el motor; lo demás (monitoring/certs, monitoring/servidor) ya viene bien
       appRole: {roleId: <role_id de B1>}
       # refreshInterval: 1h               # por defecto 1h; el ejemplo trae 5m del laboratorio: quítalo
   ```

3. `cliente/tienda-norte/secretos.yaml`: cambia `clusterName: cliente-demo` por `clusterName: tienda-norte` en
   **los dos** Secrets. Fluentd construye su URL con ese nombre: si no coincide, envía a otro host.

4. `cliente/valores/kube-prometheus-stack.yaml` y `cliente/valores/logging-operator.yaml`: el dominio del laboratorio
   (`ingest.10.99.90.58.nip.io`) por `<dominio>`. Es lo mismo para todos los clientes: se cambia una vez.

   - Prometheus: `ingesta.dominio: <dominio>`
   - Fluentd: `"https://#{ENV['CLUSTER_NAME']}.<dominio>"`

5. Ni contraseñas ni el `secret_id` van en estos ficheros.

### B4. Cliente: instalar, en este orden

Requisitos en su clúster: External Secrets Operator, Reloader, cert-manager (para el webhook de Prometheus) y una
StorageClass.

```bash
# 1. Datos del clúster (nombre)
kubectl apply -f cliente/tienda-norte/secretos.yaml
# 2. Recoger el certificado de Vault
helm upgrade --install ingesta-mtls cliente/ingesta-mtls -n external-secrets -f cliente/tienda-norte/values.yaml
# 3. Métricas
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack --version 92.10.1 -n monitoring \
  -f cliente/valores/kube-prometheus-stack.yaml --set ingesta.nombre=tienda-norte
# 4. Logs
helm upgrade --install operator oci://ghcr.io/kube-logging/helm-charts/logging-operator --version 6.9.0 -n logging \
  -f cliente/valores/logging-operator.yaml
```

### B5. Comprobar el cliente

```bash
kubectl get clustersecretstore ingesta-vault        # Valid, Ready         ← llega a Vault y el AppRole vale
kubectl get externalsecret -A                       # SecretSynced         ← ha bajado el certificado
kubectl -n monitoring get secret ingesta-mtls -o jsonpath='{.data.tls\.crt}' | base64 -d \
  | openssl x509 -noout -subject -enddate           # CN=tienda-norte
```

¿Tarda? El ExternalSecret mira Vault cada `refreshInterval`. Para no esperar:

```bash
kubectl -n monitoring annotate externalsecret ingesta-mtls force-sync=$(date +%s) --overwrite
kubectl -n logging    annotate externalsecret ingesta-mtls force-sync=$(date +%s) --overwrite
```

¿Fluentd no aparece con el Secret ya creado? `kubectl -n logging rollout restart deploy/operator` (una vez).

### B6. Comprobar que llegan datos (en el central)

```bash
kubectl -n monitoring port-forward svc/mimir-gateway 8080:80 &
curl -s -H 'X-Scope-OrgID: tienda-norte' 'http://localhost:8080/prometheus/api/v1/query?query=up' | jq '.data.result | length'   # > 0
```

Y en la Grafana externa, con `tienda-norte` en la cabecera `X-Scope-OrgID` (README del chart, sección Tenants).

**Hecho.** A partir de aquí la renovación es sola: no hay que volver a tocar nada.

### Lista rápida (para las siguientes veces)

- [ ] B1 Vault (web): política `monitoring-cliente-<cliente>` en *Policies*; AppRole con la consola `>_` → `role_id` y `secret_id`
- [ ] B1 `secret_id` en `external-secrets/vault-approle` del clúster del cliente
- [ ] B2 Central: `ingesta.clientes` + `grafanaClusters` → commit → `helm upgrade monitoring`
- [ ] B2 Comprobar: Certificate READY, PushSecret Synced, en la web de Vault `monitoring/certs/<cliente>` con `tls.crt` y `tls.key`
- [ ] B3 Cliente: copiar carpeta, `appName`, `ruta`, `roleId`, `clusterName` (×2)
- [ ] B4 Instalar: secretos → ingesta-mtls → Prometheus → logging-operator
- [ ] B5 / B6 Comprobar: ExternalSecret Synced y datos con su tenant

---

## PARTE C. Casos de uso

### C1. Cliente normal (Kubernetes, logs y métricas, llega a Vault)

La PARTE B tal cual.

### C2. Solo logs o solo métricas

- Central: en su elemento, `senales: [logs]` o `senales: [metricas]`. El otro camino queda cerrado (404).
- Cliente: instala solo el agente que toca (B4 paso 3 **o** 4) y deja en el chart solo su namespace:

  ```yaml
  ingesta:
    namespaces: [logging]          # solo logs  (o [monitoring] si solo métricas)
  ```

### C3. El cliente ya tiene External Secrets conectado a Vault

No hace falta otro ClusterSecretStore: usa el suyo, siempre que su AppRole pueda leer
`<motor>/data/monitoring/certs/<cliente>` (añade las reglas de B1 a **su** política) y su `path` sea `<motor>`.

```yaml
ingesta:
  vault:
    almacen: {crear: false, nombre: <su ClusterSecretStore>}
```

Entonces no necesitas `server`, `roleId` ni el Secret `vault-approle`.

### C4. El certificado del servidor es de una CA pública

Los clientes ya confían en ella: no hace falta bajar ninguna CA.

- Chart del cliente: `ingesta.vault.claveServidor: ""` (no crea `ingesta-ca-servidor`).
- `cliente/valores/kube-prometheus-stack.yaml`: borra la línea `ca: {secret: {name: ingesta-ca-servidor, ...}}`.
- `cliente/valores/logging-operator.yaml`: borra la línea `ca_cert: ...`.
- Vault: sobra la regla de `monitoring/servidor` en las políticas.

Si no borras esas dos líneas, Prometheus y Fluentd se quedan esperando un Secret que no va a existir.

### C5. El cliente NO puede llegar a Vault

Último recurso: entrega a mano.

- Cliente: `ingesta.origen: manual` (el chart no crea nada).
- Tú: copias el certificado del central al cliente (comandos en `central/GUIA-CLIENTES-INGESTA.md`, apartado 1.6).
- **Hay que repetirlo en cada renovación**, antes de que caduque. Para hacerlo menos veces, en el central dale un
  certificado más largo: `certificado: {duracion: 8760h, renovarAntes: 720h}` (1 año).

Mejor abrir el firewall de Vault a ese cliente (A4) que vivir con esto.

### C6. El cliente ya tiene Prometheus o logging-operator instalados

No reinstales: añade a los suyos solo lo de la ingesta.

- Prometheus: el bloque `remoteWrite` de `cliente/valores/kube-prometheus-stack.yaml` (URL + `tlsConfig`), con la
  URL ya escrita: `https://<cliente>.<dominio>/api/v1/push`.
- logging-operator: el `clusterOutput` `loki` (URL, `cert`, `key`, `ca_cert`) y la anotación de Reloader en Fluentd
  (`secret.reloader.stakater.com/reload: ingesta-mtls`).
- Sus namespaces no son `monitoring` y `logging`: ponlos en `ingesta.namespaces` del chart del cliente.

### C7. Varios clústeres del mismo cliente con un solo certificado

En el central, `metricasPorCortexTenant: true` en su elemento: las métricas se separan por clúster
(tenant `<cliente>-<cluster>`). Lo normal es **un nombre por clúster**, que es más simple: dalos de alta por separado.

### C8. El cliente cambia de IP de salida

Central: cambia su `ipPermitidas` y `helm upgrade`. Mientras no lo hagas, recibe `403`.

---

## PARTE D. Si algo falla

| Síntoma | Dónde | Causa típica |
|---|---|---|
| `pushsecret` no `Synced` | Central | Política del central sin `data/` o `metadata/` de `monitoring/certs/*` (A2); ClusterSecretStore `vault` no `Valid` |
| En la web de Vault no aparece `monitoring/certs/<cliente>` | Vault | El PushSecret aún no ha corrido o la ruta del store no es `<motor>` |
| `clustersecretstore ingesta-vault` no `Valid` | Cliente | No llega a `<vault>` (firewall), `roleId` mal o falta el Secret `vault-approle` |
| `externalsecret` con error `permission denied` | Cliente | Su política no tiene `<motor>/data/monitoring/certs/<cliente>` o el nombre no coincide |
| `externalsecret` con `secret not found` | Cliente | `appName` distinto del `nombre` del central, o el central aún no lo ha subido |
| Envío corta en el TLS (`000`, `handshake`) | Cliente → central | Certificado de otro cliente, sin certificado o host distinto de `<cliente>.<dominio>` |
| `403` | Cliente → central | Su IP no está en `ipPermitidas` (o algo delante de Envoy oculta la IP real, A4) |
| `404` | Cliente → central | Ruta no permitida o señal no habilitada (`senales`, C2) |
| Datos en otro tenant o no aparecen | Central | `clusterName` de `secretos.yaml` distinto del nombre (Fluentd) o falta en `grafanaClusters` |

Para ir más a fondo: `central/GUIA-CLIENTES-INGESTA.md` (alertas y protecciones).

## PARTE E. Dar de baja (resumen)

1. Central: quitarlo de `ingesta.clientes` y de `grafanaClusters` → `helm upgrade` (borra también su entrada de Vault).
2. Central: borrar sus Secrets `ca-<cliente>` (con la anotación `ingesta.borrable=true`) y `cliente-<cliente>`.
3. Vault (web): **Policies** → `monitoring-cliente-<cliente>` → **Delete**. Y en la consola `>_`:
   `delete auth/approle/role/monitoring-cliente-<cliente>`. Su certificado ya lo borró el paso 1: comprueba en
   **Secrets Engines** → `<motor>` → `monitoring/certs/` que no está.
4. Cliente: `ingesta.enabled: false` o desinstalar.

Paso a paso: `central/GUIA-CLIENTES-INGESTA.md`, sección 4.
