# HU-09 — Gestión de ingresos del Patio

Historia: tarjeta HU-09 del tablero Trello (checklist "Criterios de Aceptación (PO)", CA-01 a CA-15). El CA-16 (nota de calidad en el detalle de
Patio) se retiró de la tarjeta porque lo cubre HU09-CP-12.
PR: backend_corte #12 y frontend_corte #26, rama `codex/hu-09-gestion-de-ingresos-del-patio`
(fusionadas en `main` el 10-12-2026).

## Alcance

Desde la pantalla Patio (`/patio`) se puede ingresar, corregir y dar de baja los pallets que
aún no se ubican en la cámara. Todo ingreso es manual: no hay carga por archivo.

Decisiones del PO que fijan el comportamiento:

1. Ingresar lo puede hacer **cualquier cargo**. Editar y eliminar solo **Encargado de calidad** y
   **Jefe de Planta** (antes el cargo se llamaba Calidad). Los demás cargos no ven los botones
   y el backend responde 403.
2. El máximo de elementos por pallet **depende del envase**, se guarda en la base y lo cambia el
   Jefe de Planta. Valores iniciales: Caja Latas 72, Barril Euro 16, Barril Slim 14, Petainer 9
   (el Petainer se corrigió de 72 a 9 el 09-12-2026).
3. La nota de calidad del ingreso admite hasta **1000 caracteres**.
4. Eliminar es una **baja lógica**: el pallet pasa a `ELIMINADO` y no se borra del sistema, para
   no perder la trazabilidad. `ELIMINADO` es un estado final y no se puede deshacer.
5. Se edita **un pallet** o **todo el lote**. La cerveza solo se cambia con la edición del lote,
   para corregir un ingreso masivo mal hecho.
6. La edición concurrente no pisa los cambios de otra persona: se avisa del conflicto.

## Backend

| Acción | Endpoint | Permiso |
| --- | --- | --- |
| Ingresar 1 o varios pallets | `POST /api/warehouses/locations/patio/ingresos` | Todos los cargos activos |
| Leer los datos para editar | `GET /api/pallets/:id/edicion` | Encargado de calidad, Jefe de Planta |
| Guardar la edición | `PUT /api/pallets/:id/datos` | Encargado de calidad, Jefe de Planta |
| Eliminar de Patio | `DELETE /api/pallets/:id/patio` | Encargado de calidad, Jefe de Planta |
| Consultar permisos | `GET /api/pallets/permisos` | Cualquier sesión |

Los permisos se deciden por el nombre del cargo (`pallet-permissions.service.ts`):
`canEditPallets` concede editar y eliminar; reorganizar la cámara lo puede cualquier cargo activo.
El rol de la aplicación del Encargado de calidad es `ENCARGADO_CALIDAD`; Ayudante y Operario
son `OPERARIO`.

### Ingreso (`patio-ingreso.service.ts`)

Cuerpo: `codigoLote`, `idCerveza`, `idEnvase`, `cantidad`, `numeroPallets`, `fechaEnvasado`
(ISO) y `notaCalidad`. Reglas:

- Lote con formato `AA-001` a `AA-999`. El año lo escribe el usuario: el criterio solo exige el formato, así se puede ingresar un lote envasado en diciembre e ingresado en enero (decisión del PO, 11-12-2026; backend `5ac57f7`, frontend `7084be0`).
- `cantidad` entre 1 y el máximo del envase (`tipo_envase.cantidad_maxima`); `numeroPallets`
  entre 1 y 999.
- La fecha de envasado no puede ser futura. El vencimiento se calcula desde ella con la vida útil
  de la cerveza.
- Todo se crea en una transacción: o se crean todos los pallets o ninguno. Cada pallet queda en
  estado `PATIO`, con su nota y una entrada de auditoría `INGRESO_PATIO`.

### Edición (`pallet-edit.service.ts`, `pallet-edit.schema.ts`)

Cuerpo: `alcance` (`pallet` o `lote`), `idCerveza`, `idEnvase`, `cantidad`, `fechaEnvasado`,
`nota`, `notas` (correcciones de notas existentes), y las firmas `revision` y `revisionLote`.

- Campos editables: envase, cantidad, fecha de envasado y notas. Se conservan el ID del pallet,
  el lote, la ubicación, el estado y la fecha de ingreso.
- `cantidad` va de 1 al máximo del envase elegido: `La cantidad debe estar entre 1 y N para
  (envase).`. Al cambiar de envase se aplica el nuevo máximo.
- La fecha no puede ser futura (`La fecha de envase no puede ser futura.`) ni vacía o inválida
  (`La fecha de envase no es válida.`).
- Una nota admite 1 a 1000 caracteres (`La nota puede tener hasta 1000 caracteres.`). Desde Editar
  solo se corrigen las notas existentes; las notas nuevas se agregan desde Detalles. El contenido
  anterior queda en la auditoría y las notas de un pallet no se mezclan con las de otro.
- Solo se editan pallets en Patio, Cámara o Bodega 2. Los eliminados no aparecen en la edición de
  lote.
- **Concurrencia:** `revision` y `revisionLote` son firmas de los datos que leyó el formulario.
  Además, las filas `pallet` y `nota_calidad` tienen una columna `version` y la actualización
  falla si otra edición la subió. En ese caso responde 409 `El pallet cambió mientras lo
  editabas. Cierra y vuelve a abrir la edición para revisar los datos actuales.` y no se aplica
  ningún cambio.
- Todo ocurre en una transacción serializable. La auditoría `EDITAR` guarda lote, alcance,
  pallets afectados y cada cambio con su valor anterior y el nuevo.

### Eliminación (`pallet-patio.service.ts`)

- Solo si el pallet está en Patio (`Solo se pueden eliminar pallets disponibles en Patio.`, 409).
- En una transacción: auditoría `ELIMINAR`, estado `ELIMINADO`, movimiento con destino
  `Eliminado de Patio` y liberación de la posición del pallet. Se conservan el pallet, su lote,
  sus notas, sus alertas y sus movimientos anteriores.
- La baja aparece una sola vez como Eliminación en Ingresos y Despachos y en el historial del
  pallet, y no cuenta como despacho. El inventario y la edición de lote excluyen los `ELIMINADO`.

### Errores

400 validación del campo (el mensaje nombra el campo), 403 `Tu cargo no tiene permiso para editar
pallets.` o `... eliminar pallets.`, 404 `El pallet no existe.` o `El pallet ya no existe.`,
409 pallet fuera de Patio/Cámara/Bodega 2 o cambiado por otra persona, 500 mensaje genérico de la
operación.

## Frontend

| Pieza | Responsabilidad |
| --- | --- |
| `InventarioUbicacion` | Tabla de Patio con las columnas Pallet, Lote, Cerveza, Envase, Cantidad, Estado, Envasado, Vencimiento, Editar, Detalles, Eliminar y Traslado. |
| `NuevoIngresoPatioModal` | Formulario de ingreso con fecha de envasado, envase con su máximo por pallet y nota. |
| `usePalletPermissions` | Lee `/pallets/permisos` y decide si se muestran Editar y Eliminar. |
| `EditarPalletButton`, `EditarPalletModal`, `EditarPalletCampos` | Formulario Editar. Primero se elige "Solo este pallet" o "Todo el lote"; los campos aparecen después. Con un solo pallet no hay campo de cerveza. |
| `ConfirmarEdicionPallet` | Ventana de confirmación con los valores que se aplicarán. |
| `EliminarPalletButton` | Confirmación de la baja y aviso "Pallet marcado como Eliminado.". |
| `DetallePalletPatio` | Detalle de Patio con notas e historial (HU-08). |
| `pallet-edit-api` | Llamadas a `/edicion`, `/datos` y `/patio`. |
| `envase-icon` | Un solo selector de ícono por envase (Caja Latas, Barril Euro, Barril Slim y Petainer). |

Los avisos de guardado y eliminación aparecen arriba a la derecha y se van a los 4 segundos. La
cantidad de cada envase se lee de la base, no está fija en el código.

## Flujo general

Diagrama de secuencia en el repositorio de documentación: `Diagramas/Diagramas de Secuencia/Gestion_Ingresos_Patio[HU-09].png`.

```mermaid
sequenceDiagram
    actor U as Usuario con permiso
    participant F as Frontend
    participant B as Backend
    participant BD as MySQL mediante Prisma
    U->>F: Pulsar Editar en una fila de Patio
    F->>B: GET /api/pallets/:id/edicion
    B-->>F: pallet, envases con su máximo, lote y notas
    U->>F: Elegir alcance, corregir campos y guardar
    F->>B: PUT /api/pallets/:id/datos
    B->>BD: Transacción serializable con control de versión
    alt Otra persona lo cambió antes
        B-->>F: 409 "El pallet cambió mientras lo editabas..."
    else Sin conflicto
        B->>BD: Actualiza pallet, notas y auditoría EDITAR
        B-->>F: guardado
    end
    U->>F: Pulsar Eliminar y confirmar
    F->>B: DELETE /api/pallets/:id/patio
    B->>BD: Estado ELIMINADO, movimiento y auditoría ELIMINAR
    B-->>F: eliminado
```

## Validación QA

Planilla `CORTE_Sprint2_Casos_de_Prueba_PLANTILLA`, pestaña HU-09 (16 casos).

| Ronda | Versión | Resultado |
| --- | --- | --- |
| 05-12-2026 | backend `23c9768` · frontend `c2b0c29` | Casos ejecutados con hallazgos: el límite de cantidad al editar y al cambiar de envase, y los permisos por cargo |
| 10-12-2026 | backend `d737eef` · frontend `a3976f4` | Re-ejecución de CP-02 (ingreso con cada cargo, 201 Created), CP-08 (valores inválidos al editar), CP-12 (trazabilidad de la baja) y CP-15 (permisos, 403 para Operario/Ayudante y Personal de reparto). Los 16 casos quedan aprobados |
| 11-12-2026 | backend `5ac57f7` · frontend `7084be0` | HU09-CP-03 con el criterio corregido (solo el formato AA-001 a AA-999; el año lo escribe el usuario), misma evidencia del 05-12. Los 16 casos quedan aprobados |

Pruebas automáticas al integrar: backend 58 aprobadas y 63 con `RUN_DB_TESTS=1`; frontend sin
errores de tipos. Existe una prueba anterior y ajena (`US21-CP-01`, consistencia FIFO) que falla
desde antes de esta HU.

## Integración

El frontend depende del backend: se fusionó primero `backend_corte` #12 y después `frontend_corte`
#26. `deploy.sh` no ejecuta los scripts de base de datos; en cada ambiente, desde `backend_corte`
y sin reset ni seed, hay que correr:

```sh
pnpm run db:estado-eliminado   # agrega ELIMINADO al estado del pallet si falta
pnpm run db:limites-envase     # cantidad_maxima por envase y columnas version
pnpm run db:cargo-calidad      # cargo Calidad -> Encargado de calidad; Encargado -> Ayudante
pnpm run db:generate
pnpm run build
```

Mientras no se corra `db:cargo-calidad`, el backend sigue aceptando los nombres anteriores de los
cargos.
