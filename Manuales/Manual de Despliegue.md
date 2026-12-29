# Manual DevOps (Despliegue y Operación) — C.O.R.T.E.

**Cervecería Cuello Negro · Serruchos Dev Team**  
**Edición:** 2.0 · **Fecha:** 28 de diciembre de 2026

Este documento describe la arquitectura de producción, el flujo CI/CD, el despliegue en el servidor del taller INFO282 y los procedimientos de operación, respaldo, monitoreo y rollback de **C.O.R.T.E.**

- Para levantar el entorno de **desarrollo local**, consulta `INSTALACION.md` en el repositorio `nexo_corte`.
- Para la **administración funcional** (límites de envase, formato de lotes y bajas lógicas), consulta el [Manual de administración](Manual%20de%20administraci%C3%B3n.md).

---

## 1. Arquitectura de producción

Producción corre en el servidor del taller mediante Docker Compose sobre una red compartida con el proxy inverso **Caddy**, que gestiona HTTPS automáticamente. Los contenedores **no publican puertos al host**: Caddy enruta el tráfico por nombre de contenedor (`grupo2_*`).

```text
Navegador (HTTPS)
   │  https://corte-cuellonegro.inf.uach.cl
   ▼
Caddy (red externa: red_taller_software)
   ├── /*     ──► grupo2_frontend (:3002)  [Next.js 14 standalone, usuario no-root]
   └── /api/* ──► grupo2_backend  (:4002)  [Express 5 + Prisma ORM]
                      │  TCP 3306
                      ▼
                  grupo2_db                [MySQL 8.0 · volumen grupo2_db_data]
```

| Servicio (`compose`) | Contenedor | Imagen | Puerto interno | Persistencia / Notas |
|---|---|---|---|---|
| `frontend` | `grupo2_frontend` | `ghcr.io/serruchosdevteam/corte-frontend:latest` | `3002` (`PORT_FRONTEND`) | Build multi-stage `standalone`; corre como usuario `nextjs`. |
| `backend` | `grupo2_backend` | `ghcr.io/serruchosdevteam/corte-backend:latest` | `4002` (`PORT_BACKEND`) | Al iniciar ejecuta `prisma db push` y `db:migrate-camera-zones` antes de levantar Express. |
| `corte-db` | `grupo2_db` | `mysql:8.0` | `3306` | Volumen persistente `grupo2_db_data` y healthcheck con `mysqladmin ping` (`start_period: 30s`). |

Todos los servicios usan `restart: unless-stopped` y se conectan a la red externa `red_taller_software`.

- **URL de producción:** `https://corte-cuellonegro.inf.uach.cl`
- **Acceso externo:** fuera de la red de la universidad requiere la **VPN de la UACh**.

---

## 2. Requisitos previos y variables de entorno

### 2.1. Requisitos del operador

- Acceso SSH al servidor del taller: `grupo2@146.83.216.166` (con las credenciales/clave del equipo y VPN UACh si estás fuera del campus).
- Repositorio orquestador `SerruchosDevTeam/nexo_corte` clonado localmente.
- `gh` (GitHub CLI) autenticado o acceso a la pestaña **Actions** de `nexo_corte` en GitHub.

### 2.2. Archivo `.env` en el servidor (configuración inicial)

El servidor requiere el archivo `~/nexo_corte/.env` (nunca se versiona en Git). Si es la primera instalación, cópialo desde `.env.server.example`, complétalo y restringe permisos:

```bash
scp .env.server.example grupo2@146.83.216.166:nexo_corte/.env
ssh grupo2@146.83.216.166 "chmod 600 ~/nexo_corte/.env && nano ~/nexo_corte/.env"
```

| Variable | Uso | Ejemplo / Valor en producción |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | Contraseña `root` de MySQL y healthcheck | *(secreto fuerte)* |
| `MYSQL_DATABASE` | Nombre de la base de datos | `corte_db` |
| `MYSQL_USER` | Usuario de aplicación para MySQL | `corte_user` |
| `MYSQL_PASSWORD` | Contraseña del usuario de aplicación | *(secreto fuerte)* |
| `PORT_BACKEND` | Puerto interno de Express (enrutado por Caddy) | `4002` |
| `PORT_FRONTEND` | Puerto interno de Next.js (enrutado por Caddy) | `3002` |
| `DOMAIN` | Dominio público (usado para CORS `FRONTEND_URL`) | `https://corte-cuellonegro.inf.uach.cl` |
| `JWT_SECRET` | Clave de firma de tokens JWT (**obligatorio en producción**) | *(cadena aleatoria ≥ 32 caracteres)* |
| `JWT_EXPIRES_IN` | Duración de sesión JWT (opcional) | `8h` *(valor por defecto)* |

> **Importante sobre `NEXT_PUBLIC_API_URL`:** en Next.js las variables `NEXT_PUBLIC_*` se embeben en **tiempo de build**, no al iniciar el contenedor. El workflow de GitHub Actions la inyecta como `https://corte-cuellonegro.inf.uach.cl/api`. Si cambia el dominio, es obligatorio reconstruir la imagen de frontend.

### 2.3. Secretos en GitHub Actions (`nexo_corte`)

El workflow `.github/workflows/build.yml` requiere el secreto **`GH_PAT`** en `SerruchosDevTeam/nexo_corte` con permisos para leer los repositorios de la organización (`frontend_corte`, `backend_corte`, `documentacion_corte`) y publicar paquetes en GHCR (`write:packages`).

---

## 3. Flujo CI/CD y procedimiento de despliegue

```text
PR aprobado en main       GitHub Actions (nexo_corte)    Computador operador     Servidor del taller
(frontend_corte o   ───►  construye imágenes Docker ───► ./deploy.sh        ───► docker-compose pull/up
 backend_corte)           y las publica en GHCR          (SSH + SCP)             y migraciones aditivas
```

### Paso 1 — Mergear los cambios en `main`

Los cambios llegan a producción exclusivamente desde la rama `main` de `frontend_corte` y `backend_corte` mediante un Pull Request aprobado y con pruebas ejecutadas (`pnpm test` en backend y `pnpm build` en frontend).

### Paso 2 — Construir y publicar imágenes en GHCR

Un merge en `frontend_corte` o `backend_corte` **no** dispara automáticamente la compilación en `nexo_corte`. Lanza el workflow manualmente (o mediante un push a `main` de `nexo_corte`):

```bash
gh workflow run build.yml -R SerruchosDevTeam/nexo_corte --ref main
gh run watch -R SerruchosDevTeam/nexo_corte
```

También puede ejecutarse desde GitHub → `SerruchosDevTeam/nexo_corte` → **Actions** → **Build and Push Docker Images to GHCR** → **Run workflow**.  
El proceso tarda ~4 minutos: clona la última versión de `main` de `backend_corte` y `frontend_corte` usando `actualizar_repos_local.sh`, construye ambas imágenes con caché de Buildx y publica `:latest` en `ghcr.io/serruchosdevteam/`.

### Paso 3 — Respaldar la base de datos antes de actualizar (recomendado)

Si el despliegue incluye cambios de esquema o scripts `db:*`, genera un respaldo previo siguiendo la [sección 4.4](#44-respaldo-y-restauración-de-la-base-de-datos).

### Paso 4 — Desplegar en el servidor

Desde la carpeta raíz de `nexo_corte` en tu computador:

```bash
./deploy.sh
```

El script ejecuta 6 etapas con verificación de errores (`set -euo pipefail`):
1. Crea/verifica `~/nexo_corte` en el servidor vía SSH.
2. Verifica que exista `~/nexo_corte/.env` (si falta, detiene el despliegue sin modificar nada).
3. Copia `docker-compose.server.yml` como `~/nexo_corte/docker-compose.yml`.
4. Descarga las imágenes nuevas desde GHCR (`docker-compose pull`). Si falla la descarga, el proceso se detiene y producción sigue con la versión anterior.
5. Reinicia únicamente los contenedores actualizados (`docker-compose up -d`) esperando a que MySQL pase el healthcheck.
6. Muestra el estado final con `docker-compose ps`.

Para depurar problemas de SSH, ejecuta `SSH_DEBUG=1 ./deploy.sh`.

### Paso 5 — Ejecutar migraciones aditivas de base de datos (cuando corresponda)

Al arrancar, el contenedor `grupo2_backend` ejecuta automáticamente `prisma db push` y `pnpm run db:migrate-camera-zones`. Sin embargo, **`./deploy.sh` no ejecuta los scripts específicos de migración de datos** del Sprint 2.

Todos los scripts siguientes son **aditivos e idempotentes**: no hacen `reset` ni `seed` y no borran pallets. Como el contenedor `grupo2_backend` ya incluye `scripts/` y `DATABASE_URL`, se ejecutan directamente vía `docker exec`:

```bash
# 1) Comprobar qué migraciones faltan (sin modificar datos)
ssh grupo2@146.83.216.166 "docker exec grupo2_backend sh -c '
  pnpm run db:estado-eliminado -- --comprobar &&
  pnpm run db:limites-envase -- --comprobar &&
  pnpm run db:bodega-2 -- --comprobar
'"

# 2) Aplicar las migraciones necesarias (HU-09 y HU-18)
ssh grupo2@146.83.216.166 "docker exec grupo2_backend sh -c '
  pnpm run db:estado-eliminado &&
  pnpm run db:limites-envase &&
  pnpm run db:cargo-calidad &&
  pnpm run db:bodega-2
'"
```

| Script | Historia | Qué hace | Soporta `--comprobar` |
|---|---|---|---|
| `db:estado-eliminado` | HU-09 | Agrega `ELIMINADO` al enum `pallet.estado` para bajas lógicas en Patio. | Sí |
| `db:limites-envase` | HU-09 | Agrega `cantidad_maxima` por envase y columnas `version` en `pallet` y `nota_calidad`. | Sí |
| `db:cargo-calidad` | HU-09 | Renombra cargos antiguos (`Calidad` → `Encargado de calidad`, `Encargado` → `Ayudante`). | No |
| `db:bodega-2` | HU-18 | Agrega `DESARMADO` a `pallet.estado`, crea tabla `stock_bodega_2` y registra Bodega 2 (`CAMARA_FRIO_2`). | Sí |
| `db:remove-lote-fotos` | HU-04 | Limpieza opcional si existieran columnas/tablas obsoletas de fotos de lote. | No |
| `db:remove-pallet-edit-overrides` | HU-12 | Limpieza opcional si existieran overrides obsoletos de edición. | No |

> **Regla crítica de producción:** nunca ejecutar `pnpm run db:reset` ni `pnpm run db:seed` sobre la base de producción.

### Paso 6 — Verificación post-despliegue (Smoke Test)

1. **Verificar salud de API y base de datos:**

```bash
curl -s https://corte-cuellonegro.inf.uach.cl/api/health
```

Debe responder HTTP `200` con `"status":"OK","database":"Connected"`.

2. **Verificar interfaz en navegador:**
   - Abre `https://corte-cuellonegro.inf.uach.cl` y recarga sin caché (**Ctrl+Shift+R** / **Cmd+Shift+R**).
   - Inicia sesión y comprueba los flujos principales: **Panel principal**, **Vista de Cámara** (distribución A1–D6, D4 máximo 2 niveles), **Organizar**, **Patio**, **Bodega 2**, **Inventario** y **Alertas FIFO**.

### Paso 7 — Versionado de release (tags Git)

Tras validar producción, etiqueta la versión coordinada en los repositorios correspondientes:

```bash
git tag -a v0.2.0-sprint2 -m "Release Sprint 2 verificado en producción"
git push origin v0.2.0-sprint2
```

---

## 4. Operación y mantenimiento

### 4.1. Monitoreo y estado de contenedores

```bash
# Estado de los 3 contenedores (verificar Healthy/Up)
ssh grupo2@146.83.216.166 "cd nexo_corte && docker-compose ps"

# Consumo de CPU y memoria en tiempo real (una muestra)
ssh grupo2@146.83.216.166 "docker stats --no-stream grupo2_frontend grupo2_backend grupo2_db"

# Comprobación de disponibilidad HTTP
curl -fsS -o /dev/null -w "HTTP %{http_code} · %{time_total}s\n" https://corte-cuellonegro.inf.uach.cl/api/health
```

### 4.2. Revisión de logs

```bash
# Últimas 100 líneas y seguimiento en vivo del backend
ssh grupo2@146.83.216.166 "docker logs --tail 100 -f grupo2_backend"

# Logs del frontend (Next.js)
ssh grupo2@146.83.216.166 "docker logs --tail 100 grupo2_frontend"

# Logs de MySQL
ssh grupo2@146.83.216.166 "docker logs --tail 100 grupo2_db"
```

### 4.3. Reinicio controlado de servicios

Para reiniciar un servicio sin bajar la base de datos:

```bash
ssh grupo2@146.83.216.166 "cd nexo_corte && docker-compose restart backend"
# o: docker-compose restart frontend
```

Si modificaste variables en `~/nexo_corte/.env`, debes recrear el contenedor para que cargue el nuevo archivo:

```bash
ssh grupo2@146.83.216.166 "cd nexo_corte && docker-compose up -d --force-recreate backend"
```

### 4.4. Respaldo y restauración de la base de datos

#### Crear respaldo comprimido en el servidor

El comando lee las credenciales desde el entorno del contenedor `grupo2_db` (evitando exponer contraseñas en el historial del shell):

```bash
ssh grupo2@146.83.216.166 '
  mkdir -p ~/backups &&
  docker exec grupo2_db sh -c "mysqldump -u\"\$MYSQL_USER\" -p\"\$MYSQL_PASSWORD\" --single-transaction --routines --triggers \"\$MYSQL_DATABASE\"" \
    | gzip > ~/backups/corte_db_$(date +%Y%m%d_%H%M%S).sql.gz &&
  ls -lh ~/backups/ | tail -n 5
'
```

Para descargar el último respaldo a tu equipo local:

```bash
scp grupo2@146.83.216.166:~/backups/corte_db_AAAAMMDD_HHMMSS.sql.gz ./
```

#### Restaurar un respaldo

```bash
# 1. Detener temporalmente el backend para evitar escrituras durante el restore
ssh grupo2@146.83.216.166 "cd nexo_corte && docker-compose stop backend"

# 2. Restaurar el dump elegido
ssh grupo2@146.83.216.166 '
  gunzip -c ~/backups/corte_db_AAAAMMDD_HHMMSS.sql.gz \
    | docker exec -i grupo2_db sh -c "mysql -u\"\$MYSQL_USER\" -p\"\$MYSQL_PASSWORD\" \"\$MYSQL_DATABASE\""
'

# 3. Levantar el backend nuevamente y verificar /api/health
ssh grupo2@146.83.216.166 "cd nexo_corte && docker-compose start backend"
```

### 4.5. Buenas prácticas de seguridad operativa

- Mantener `~/nexo_corte/.env` con permisos `600` y jamás subir claves reales a Git.
- Configurar un `JWT_SECRET` propio en producción (no depender del valor de desarrollo por defecto). Si se rota `JWT_SECRET`, todas las sesiones activas caducarán y los usuarios deberán iniciar sesión nuevamente.
- Renovar periódicamente el token `GH_PAT` en GitHub Secrets antes de su fecha de vencimiento.
- No agregar secciones `ports:` a `docker-compose.server.yml` para evitar exponer MySQL o puertos internos fuera de `red_taller_software`.

---

## 5. Solución de problemas y rollback

### 5.1. Diagnóstico rápido

| Síntoma | Causa probable | Solución |
|---|---|---|
| `deploy.sh` falla indicando falta `.env` | No existe `~/nexo_corte/.env` en el servidor | Crearlo desde `.env.server.example`, completar claves (incluido `JWT_SECRET`) y poner `chmod 600`. |
| `deploy.sh` no conecta por SSH (`timeout`) | Sin VPN UACh o problema de red | Conectar la VPN de la UACh y reintentar con `SSH_DEBUG=1 ./deploy.sh`. |
| Error al descargar de `ghcr.io` | Corte momentáneo o imagen privada sin login | Reintentar `./deploy.sh`; si devuelve `unauthorized`, verificar visibilidad del paquete o sesión `docker login ghcr.io`. |
| No se ve un cambio reciente en el navegador | Caché del navegador o build anterior al merge | Recargar con **Ctrl+Shift+R** y verificar en GitHub Actions que el último `build.yml` terminó **después** del merge en `main`. |
| Error `502 Bad Gateway` o sitio no responde | Contenedor caído o reiniciando | Revisar `docker-compose ps` y `docker logs --tail 100 grupo2_backend` / `grupo2_frontend`. |
| Errores de red / *Mixed Content* en consola | `NEXT_PUBLIC_API_URL` sin HTTPS o sin `/api` | Confirmar `NEXT_PUBLIC_API_URL: https://corte-cuellonegro.inf.uach.cl/api` en `.github/workflows/build.yml` y reconstruir frontend. |
| Error SQL en Bodega 2 o bajas en Patio | Faltó correr scripts aditivos de BD | Ejecutar el Paso 5 (`db:estado-eliminado`, `db:limites-envase`, `db:cargo-calidad`, `db:bodega-2`). |

### 5.2. Procedimiento de rollback

1. **Identificar el PR o commit problemático** en `frontend_corte` o `backend_corte`.
2. **Crear un PR de revert** sobre `main` (evita reescribir historial compartido).
3. **Reconstruir las imágenes en GHCR:** ejecutar `gh workflow run build.yml -R SerruchosDevTeam/nexo_corte --ref main` y esperar a que termine.
4. **Redesplegar:** ejecutar `./deploy.sh` y validar `/api/health` y la interfaz.
5. **Base de datos:** las migraciones del Sprint 2 son aditivas y no rompen versiones inmediatamente anteriores; solo si hubo corrupción de datos, restaurar el respaldo previo ([sección 4.4](#44-respaldo-y-restauración-de-la-base-de-datos)).

---

## 6. Registro de versiones

| Entrega | Tag | Repositorios (`main`) | Estado / Verificación |
|---|---|---|---|
| **Sprint 1** | `v0.1.0-sprint1` | `nexo_corte@bd9d727`, `frontend_corte@0f3cb65`, `backend_corte@9f3fc26` | Verificado en producción el 09-10-2026. |
| **Sprint 2** | *Pendiente etiquetar (`v0.2.0-sprint2`)* | `nexo_corte@22265b5`, `backend_corte@5fcce8f`, `frontend_corte@560df66` *(actualizar tras merge/commit final)* | Listo para build GHCR, `./deploy.sh`, migraciones HU-09/HU-18 y verificación final. |
