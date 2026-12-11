# Manual de administración — C.O.R.T.E.

**Audiencia:** Jefe de planta y DevOps.

Este manual reúne la configuración y la operación que no hace el usuario de planta en el día a día. Las pantallas de Configuración se explican paso a paso en el [Manual de Usuario, capítulo 7](Manual%20de%20Usuario.md). El despliegue está en el [Manual de Despliegue](Manual%20de%20Despliegue.md).

## 1. Máximo de elementos por envase (HU-09)

- **Dónde:** menú **Configuración** → **Tipos de envase** → columna **Máx. por pallet**. Solo el Jefe de planta puede cambiarlo.
- **Qué controla:** el tope de cajas o barriles por pallet al **ingresar** y al **editar**. El formulario y el servidor aplican el valor nuevo sin reiniciar.
- **Valores iniciales:** Caja Latas 72 · Barril Euro 16 · Barril Slim 14 · Petainer 9.
- **Importante:** cambiar el máximo **no modifica** los pallets ya registrados.

## 2. Formato del ID de lote (HU-09)

`AA-001` a `AA-999`. El año es libre hasta el actual: por ejemplo, un lote envasado en diciembre se puede ingresar en enero con el año anterior. Un año futuro se rechaza.

## 3. Bajas de pallets (HU-09)

Eliminar en Patio es una **baja lógica** (estado `ELIMINADO`). El pallet sale del inventario y de las vistas, pero se conservan su lote, sus notas y su historial. No hay forma de restaurarlo desde la aplicación.

## 4. Activar HU-09 en un ambiente (DevOps)

`deploy.sh` no ejecuta los scripts de base de datos. En cada ambiente, desde `backend_corte`, **sin reset ni seed**:

```sh
pnpm run db:estado-eliminado   # agrega ELIMINADO al estado del pallet si falta
pnpm run db:limites-envase     # cantidad_maxima por envase y columnas version
pnpm run db:cargo-calidad      # cargo Calidad -> Encargado de calidad; Encargado -> Ayudante
pnpm run db:generate
pnpm run build
```

Mientras no se corra `db:cargo-calidad`, el backend sigue aceptando los nombres anteriores de los cargos.
