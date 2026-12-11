# HU-07 — Inventario y filtros

Historia: https://trello.com/c/PHBwM0Po/111-hu-07-inventario-y-filtros

## Alcance

La página `/inventario` reúne las existencias con posición actual en Cámara principal
(`CAMARA_FRIO_1`), Patio (`PATIO`) y Bodega 2 (`CAMARA_FRIO_2`). Conserva el nombre
real de cada bodega y la presentación completa del envase. Los pallets que ya salieron
y no tienen posición actual permanecen en el historial de movimientos.

Los totales superiores corresponden a todo el inventario cargado. El contador bajo
los filtros indica los pallets y la cantidad que coinciden con los criterios actuales.

## Consulta y filtros

`useInventory` obtiene `GET /api/warehouses/inventory` con el token de la sesión.
SWR conserva la respuesta, consulta cada 30 segundos mientras la pestaña está visible
y permite actualizar manualmente sin perder los filtros. Las operaciones existentes
de ingreso, movimiento y despacho invalidan también esta consulta.

Los criterios se combinan: un pallet debe cumplir todos los filtros seleccionados.

| Control | Comportamiento |
| --- | --- |
| Buscar | Coincidencia parcial en lote, ID, cerveza, envase, bodega o posición; ignora mayúsculas, tildes y espacios exteriores. |
| Bodega / almacén | Selección por ID de bodega, sin depender del nombre ni de IDs fijos. |
| Cerveza | Opciones obtenidas del inventario, incluyendo productos con existencias aunque estén inactivos. |
| Envase | Agrupa las presentaciones de latas y barriles; mantiene otros tipos existentes. |
| Identificador exacto | Número entero positivo del pallet; no confunde, por ejemplo, 1 con 12. |
| Estado | Estados presentes en las existencias cargadas. |
| Nivel de vencimiento | Crítico, preventivo u óptimo, según el cálculo existente de 7 y 14 días. |
| Fecha | Permite elegir envasado, ingreso o vencimiento, con desde/hasta inclusivos. |
| Cantidad | Mínimo y máximo inclusivos; acepta un solo límite y exige enteros no negativos. |
| Ordenar | Vencimiento ascendente, fecha seleccionada ascendente, lote, mayor cantidad o identificador. |
| Limpiar filtros | Restablece todos los criterios y el orden inicial por vencimiento. |

Las fechas se transmiten como `YYYY-MM-DD` y se muestran sin desplazar el día por la
zona horaria del navegador. El nivel de vencimiento usa el día de `America/Santiago`.

## Estados de la pantalla

La carga inicial muestra un indicador y totales pendientes. Un error explica el
problema y ofrece reintentar. Si falla una actualización posterior, se conservan
los datos anteriores y se informa que son los últimos disponibles. Un inventario
vacío, una ubicación sin configurar y una búsqueda sin coincidencias tienen mensajes
distintos. Los rangos invertidos o valores inválidos se explican junto a su control.

La vista mantiene tabla en escritorio y tarjetas en móvil. Los accesos a Cámara y
Despachar se conservan para los pallets disponibles de Cámara principal: las operaciones
existentes de cámara no se amplían a Patio ni Bodega 2 con esta historia.

## Flujo general

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant B as Backend
    participant BD as MySQL mediante Prisma
    U->>F: Abrir Inventario
    F->>B: Solicitar inventario completo con token
    B->>B: Validar acceso
    B->>BD: Consultar las tres ubicaciones
    BD-->>B: Pallets y datos relacionados
    B-->>F: Inventario
    F-->>U: Mostrar inventario y controles
    opt Acotar la información
        U->>F: Establecer criterios
        F->>F: Validar, filtrar y ordenar los datos cargados
        F-->>U: Mostrar resultados o mensaje correspondiente
    end
```

## Integración

El backend correspondiente debe incluir el nuevo endpoint antes de usar este frontend.
El contrato es `{ success, timestamp, data: { warehouses, rows } }`. Cada fila incluye
los datos anteriores del inventario por ubicación más `idBodega`, `tipoBodega` y
`fechaEnvasado`. Esta consulta es independiente de la grilla de Cámara principal.
No requiere migraciones ni cambios de esquema.

Los cambios se entregan en `codex/hu-07-inventario-y-filtros`. El PO revisa los PR y
realiza su integración a `main`; después, el QA del equipo define y ejecuta los casos
de prueba. El aviso al PO sobre requisitos faltantes se realiza de forma verbal.
