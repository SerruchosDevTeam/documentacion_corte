# HU-08 — Detalle extendido del lote y búsqueda de lote

Historia: tarjeta HU-08 del tablero Trello (checklist «Criterios de Aceptación (PO)»).
PR: backend_corte #13 y frontend_corte #27, rama `hu-08-detalle-lote`.

## Alcance

El panel de detalle de un pallet suma dos secciones: **Pallets del lote** e
**Historial de movimientos**. La Vista de Cámara (`/camara`) suma un buscador que
resalta los pallets de un lote sin ocultar el resto de la grilla.

Decisiones del PO (30-11-2026) que fijan el comportamiento:

1. «Pallets del lote» muestra los pallets activos y los despachados; no muestra los `ELIMINADO`.
2. El historial es por pallet, no por lote.
3. La búsqueda de lote existe solo en la Vista de Cámara. Patio y Bodega 2 se filtran en Inventario (HU-07).
4. El historial y los pallets del lote se muestran a **todos los cargos**.

## Backend: trazabilidad del pallet

`GET /api/pallets/:id/trazabilidad` (`trazabilidad.controller.ts`) devuelve:

```json
{
  "success": true,
  "data": {
    "movimientos": [
      { "id": "105", "tipo": "Movimiento", "lote": "26-801", "estilo": "IPA",
        "fechaHora": "2026-12-02T14:10:00.000Z",
        "descripcion": "Movimiento desde A5 · Nivel 1 hacia B5 · Nivel 2",
        "usuario": "Nombre Apellido", "cantidad": 16 }
    ],
    "palletsLote": [
      { "id": "324", "estado": "En Cámara", "cantidad": 16, "posicion": "B5 · Nivel 2" }
    ]
  },
  "timestamp": "..."
}
```

- **Movimientos:** une los `movimiento` del pallet (ingreso, movimiento, despacho) con los
  registros de `auditoria` de la entidad `pallet` (ingreso en Patio, edición de HU-12,
  eliminación en Patio). Se ordena del más reciente al más antiguo. Cada evento lleva
  fecha y hora, usuario, descripción y cantidad. Las ediciones muestran el valor anterior y el nuevo.
- **Pallets del lote:** todos los pallets con el mismo `idLote` en `PATIO`, `EN_CAMARA`,
  `EN_CAMION`, `DESPACHADO`, `ENTREGADO` o `RESERVADO`, ordenados por ID. Los pallets
  `ELIMINADO` no aparecen ni cuentan en el total.
- **Permiso:** `palletPermissions()` agrega `historial`, que `canViewHistory()` concede a
  todos los cargos. El controlador lo revisa igualmente en el servidor y responde 403 si falta.
  Una cuenta inactiva recibe 403 («La cuenta no está activa.»).
- **Errores:** 400 «Pallet inválido.», 403, 404 «El pallet ya no existe.» y 500
  «No se pudo cargar el historial del pallet.».
- **Pruebas:** `tests/trazabilidad.test.ts`.

## Frontend

| Pieza | Responsabilidad |
| --- | --- |
| `useTrazabilidadPallet` | SWR sobre `/pallets/:id/trazabilidad`. |
| `HistorialPallet` | Secciones «Pallets del lote (N)» e «Historial de movimientos». Marca el pallet abierto como «este pallet». Si el endpoint responde 403, no muestra nada. |
| `PalletDetailPanel` | Incluye `HistorialPallet`. Un pallet del lote abre su detalle solo si está en la Cámara; los demás (Patio, En camión, despachados) se muestran sin enlace. |
| `DetallePalletPatio` | Incluye `HistorialPallet` en el detalle de Patio y Bodega 2, sin abrir otros pallets. |
| `BusquedaLote` | Campo, sugerencias, Buscar, Limpiar y mensaje de resultado. |
| `lotesCoincidentes` (`lib/busqueda-lote.ts`) | Búsqueda sin mayúsculas ni espacios exteriores. Si el texto es un código completo, cuenta solo ese lote (26-245 no resalta 26-2450); si no, devuelve todos los lotes que lo contienen. |
| `CamaraGrid` | Resalta los niveles del lote buscado, atenúa el resto (`opacity-35`) y desplaza la vista hasta las coincidencias. |

Comportamiento del buscador:

- Solo considera los pallets **En Cámara** de esta cámara. Un lote inexistente y uno que solo
  está en Patio muestran el mismo mensaje: «No hay pallets con «X» en esta cámara.». Es un mensaje en
  pantalla, bajo el buscador (CA-09), que reemplazó a la ventana emergente prevista en el plan de desarrollo.
- Un código completo muestra «Lote X: N pallets encontrados» con el estilo de cada pallet.
  Un texto parcial muestra «N lotes con «X»».
- Buscar se deshabilita con el campo vacío o con solo espacios. Limpiar se deshabilita cuando
  no hay texto ni búsqueda activa.
- Mientras la cámara carga o falla, el campo queda deshabilitado con «La búsqueda no está
  disponible hasta cargar los datos.» y el botón «Reintentar carga».
- En modo Reorganizar no se aplica el resaltado.

## Flujo general

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant B as Backend
    participant BD as MySQL mediante Prisma
    U->>F: Tocar un pallet en la Vista de Cámara
    F->>B: GET /api/pallets/:id/trazabilidad
    B->>BD: Cuenta activa y permiso historial
    par Consultas independientes
        B->>BD: Movimientos del pallet
        B->>BD: Auditoría del pallet
        B->>BD: Pallets del lote (sin ELIMINADO)
    end
    B-->>F: movimientos + palletsLote
    F-->>U: Pallets del lote e historial
    opt Buscar un lote
        U->>F: Escribir el código y pulsar Buscar
        F->>F: lotesCoincidentes sobre los pallets En Cámara ya cargados
        F-->>U: Resaltar coincidencias y atenuar el resto
    end
```

## Validación QA

Los 13 casos, sus resultados y sus evidencias están en la planilla «Casos de prueba QA Sprint 2»
(pestaña HU-08), que se encuentra en la lista Recursos del tablero de Trello.

| Ronda | Versión | Resultado |
| --- | --- | --- |
| 02-12-2026 | backend `5d2ce0a` · frontend `b8264b0` | 10 aprobados, 2 fallidos (CP-06 Reparto sin historial; CP-09 eliminados visibles), 1 bloqueado (CP-08) |
| 07-12-2026 | backend `75547f1` · frontend `4711cd3` | CP-06 y CP-09 aprobados |
| 07-12-2026 | `main`: backend `86442cd` · frontend `2c33e12` | Con HU-09 integrada: CP-08 aprobado (lote 26-801 con 2 pallets En Cámara y 1 Despachado). Re-ejecución de CP-02, 03, 05, 11 y 12 con evidencia. **Total: 13 aprobados.** |

Limitación de QA: en CP-06 no se probó el cargo Ayudante porque no hay cuentas con ese cargo en la base de QA.

## Integración

- Desplegar backend y frontend juntos: el frontend llama a `/trazabilidad`.
- No hay cambios en `prisma/schema.prisma`, así que no se requiere migración.
- El filtro de `ELIMINADO` ya usa el enum de HU-09 (integrado en `main`) y lo verifica CP-09.
