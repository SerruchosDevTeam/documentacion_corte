# Catálogo de Diagramas de Arquitectura y Diseño - Proyecto C.O.R.T.E.

En este documento se presentan los diagramas de modelado del sistema para el proyecto **C.O.R.T.E. (Control Operativo y Registro Total de Espacios)** de Cervecería Cuello Negro.

Cada sección contiene la visualización del diagrama, una breve descripción técnica de su propósito y el enlace correspondiente para su consulta o edición externa.

---

### 1. Diagrama de Componentes
![Diagrama de Componentes](Diagramas/Componentes.png)

* **Comparativa y Propósito:** Ilustra la arquitectura modular del sistema, la interacción entre el cliente (interfaz del Gemelo Digital en tablets/móviles), el API Backend de lógica de negocios, el motor de recomendación espacial (FEFO/FIFO) y la integración con el ERP existente.
* **Cambios realizados:** Se estructuraron las interfaces de comunicación REST/Webhooks y los límites de componentes.

---

### 2. Diagrama de Base de Datos
![Diagrama de Base de Datos](Diagramas/Base_de_datos.png)

* **Comparativa y Propósito:** Especifica la implementación física relacional (tablas, tipos de datos, llaves primarias, llaves foráneas e índices) para la persistencia del inventario, gestión de lotes y control de ubicaciones dentro de la bodega de frío.
* **Cambios realizados (09/10/2026):** Se rehízo desde `schema.prisma` (v0.1.0-sprint1). Incorpora las tablas `bodega`, `pallet_posicion`, `auditoria` y `alerta`; `usuario` pasa a tener `id_usuario` como llave primaria; la cerveza se relaciona con el pallet a través del `lote` y la posición a través de `pallet_posicion`. Incluye los enums `EstadoPallet`, `TipoBodega`, `EstadoAlerta` y `PrioridadAlerta`.

---

### 3. Diagrama Entidad-Relación (E/R)
![Diagrama Entidad Relacion](Diagramas/Entidad-Relacion.png)

* **Comparativa y Propósito:** Define las entidades del dominio de negocio (Pallet, Lote, Posición, Bodega, Movimiento, Usuario, Alerta, entre otras), sus atributos y sus cardinalidades en notación de Chen.
* **Cambios realizados (09/10/2026):** Se actualizó al modelo vigente: se agregan Bodega, Auditoría, Alerta y Parámetro con sus relaciones; la relación con el tipo de cerveza pasa por el Lote; Ocupa registra cantidad y fecha de ingreso; Asigna representa la relación N:N entre cargos y permisos. Los identificadores van subrayados.

---

### 4. Diagrama de Actividad
![Diagrama de Actividad](Diagramas/Actividad.jpeg)

* **Comparativa y Propósito:** Modela el flujo operativo paso a paso que realiza un operario de planta desde la recepción e ingreso de producto hasta la asignación de ubicación guiada por el algoritmo y el posterior despacho de lotes.
* **Cambios realizados:** Inclusión de bifurcaciones condicionales para manejo de excepciones de conectividad u offline en la bodega de frío.

---

### 5. Diagrama de Paquetes
![Diagrama de Paquetes](Diagramas/Diagrama_de_paquetes.png)

* **Comparativa y Propósito:** Muestra la arquitectura en 4 capas (presentación en Next.js, lógica y estado en el cliente, servicios del backend en Express y datos en MySQL mediante Prisma) con los módulos que existen en el Sprint 1.
* **Cambios realizados (09/10/2026):** Se actualizó a las vistas y APIs reales de v0.1.0-sprint1. Los módulos de informes, auditoría e integración con Gestión Cervecera se marcan con borde punteado como planificados para el Sprint 2.

---

### 6. Diagramas de Secuencia
Un diagrama por historia de usuario, almacenados en la carpeta [Diagramas/Diagramas de Secuencia](Diagramas/Diagramas%20de%20Secuencia). Convención: `Nombre[HU-XX]`.

#### Índice de Diagramas de Secuencia

| Sprint | Historia | Descripción | Archivo |
|---|---|---|---|
| Sprint 1 | HU-01 (US-01) | Autenticación de usuarios | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Autentificacion_Usuarios%5BUS-01%5D.drawio.webp) |
| Sprint 1 | HU-02 (US-02) | Gestión de usuarios, roles y permisos | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Gestion_Usuarios%5BUS-02%5D.png) |
| Sprint 1 | HU-03 (US-04) | Registro e ingreso de producción | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Ingreso_Produccion%5BUS-04%5D.webp) |
| Sprint 1 | HU-06 (US-09) | Gemelo Digital 2D — Bodega 1 | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Gemelo_Digital%5BUS-09%5D.drawio.webp) |
| Sprint 1 | HU-10 (US-15) | Configuración Data-Driven de parámetros | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Configuraci%C3%B3n_DATA-DRIVEN%5BUS-15%5D.drawio.webp) |
| Sprint 1 | HU-11 (US-18) | Despacho de pallets (1 y varios) | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Despacho_pallets%5BUS-18%5D.drawio.webp) |
| Sprint 1 | HU-14 (US-21) | Alertas FEFO/FIFO y de vencimiento | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Alertas_FIFO%5BUS-21%5D.drawio.webp) |
| Sprint 2 | HU-04 | Ingreso masivo a Patio | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Ingreso_masivo%5BHU-04%5D.png) |
| Sprint 2 | HU-05 | Algoritmo de sugerencia de ubicación óptima | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Sugerencia_ubicacion%5BHU-05%5D.png) |
| Sprint 2 | HU-07 | Inventario y filtros | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Inventario_y_filtros%5BHU-07%5D.png) |
| Sprint 2 | HU-08 | Detalle extendido del pallet y búsqueda de lote | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Busqueda_de_lotes%5BHU-08%5D.png) |
| Sprint 2 | HU-09 | Gestión de ingresos del Patio | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Gestion_Ingresos_Patio%5BHU-09%5D.png) |
| Sprint 2 | HU-12 | Editar pallets | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Editar_pallets%5BHU-12%5D.png) |
| Sprint 2 | HU-12 | Reorganizar pallets | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Reorganizar_pallets%5BHU-12%5D.png) |
| Sprint 2 | HU-13 | Advertencia FIFO al mover | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Advertencia_FIFO_al_mover%5BHU-13%5D.png) |
| Sprint 2 | HU-15 | Organización guiada de la cámara | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Organizacion_camara%5BHU-15%5D.png) |
| Sprint 2 | HU-18 | Bodega 2 y traspasos multi-bodega | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Bodega2_y_traspasos%5BHU-18%5D.png) |
| Sprint 2 | HU-19 | Bitácora de auditoría e historial | [Ver imagen](Diagramas/Diagramas%20de%20Secuencia/Bitacora_auditoria%5BHU-19%5D.png) |

#### Sprint 1

##### HU-01 (US-01) — Autenticación de usuarios
![Autenticación de usuarios HU-01](Diagramas/Diagramas%20de%20Secuencia/Autentificacion_Usuarios%5BUS-01%5D.drawio.webp)

##### HU-02 (US-02) — Gestión de usuarios, roles y permisos
![Gestión de usuarios HU-02](Diagramas/Diagramas%20de%20Secuencia/Gestion_Usuarios%5BUS-02%5D.png)

##### HU-03 (US-04) — Registro e ingreso de producción
![Ingreso de producción HU-03](Diagramas/Diagramas%20de%20Secuencia/Ingreso_Produccion%5BUS-04%5D.webp)

##### HU-06 (US-09) — Gemelo Digital 2D — Bodega 1
![Gemelo Digital HU-06](Diagramas/Diagramas%20de%20Secuencia/Gemelo_Digital%5BUS-09%5D.drawio.webp)

##### HU-10 (US-15) — Configuración Data-Driven de parámetros
![Configuración Data-Driven HU-10](Diagramas/Diagramas%20de%20Secuencia/Configuraci%C3%B3n_DATA-DRIVEN%5BUS-15%5D.drawio.webp)

##### HU-11 (US-18) — Despacho de pallets (1 y varios)
![Despacho de pallets HU-11](Diagramas/Diagramas%20de%20Secuencia/Despacho_pallets%5BUS-18%5D.drawio.webp)

##### HU-14 (US-21) — Alertas FEFO/FIFO y de vencimiento
![Alertas FIFO HU-14](Diagramas/Diagramas%20de%20Secuencia/Alertas_FIFO%5BUS-21%5D.drawio.webp)

#### Sprint 2

##### HU-04 — Ingreso masivo a Patio
![Ingreso masivo HU-04](Diagramas/Diagramas%20de%20Secuencia/Ingreso_masivo%5BHU-04%5D.png)

##### HU-05 — Algoritmo de sugerencia de ubicación óptima
![Sugerencia de ubicación HU-05](Diagramas/Diagramas%20de%20Secuencia/Sugerencia_ubicacion%5BHU-05%5D.png)

##### HU-07 — Inventario y filtros
![Inventario y filtros HU-07](Diagramas/Diagramas%20de%20Secuencia/Inventario_y_filtros%5BHU-07%5D.png)

##### HU-08 — Detalle extendido del pallet y búsqueda de lote
![Búsqueda de lotes HU-08](Diagramas/Diagramas%20de%20Secuencia/Busqueda_de_lotes%5BHU-08%5D.png)

##### HU-09 — Gestión de ingresos del Patio
![Gestión de ingresos del Patio HU-09](Diagramas/Diagramas%20de%20Secuencia/Gestion_Ingresos_Patio%5BHU-09%5D.png)

##### HU-12 — Editar pallets
![Editar pallets HU-12](Diagramas/Diagramas%20de%20Secuencia/Editar_pallets%5BHU-12%5D.png)

##### HU-12 — Reorganizar pallets
![Reorganizar pallets HU-12](Diagramas/Diagramas%20de%20Secuencia/Reorganizar_pallets%5BHU-12%5D.png)

##### HU-13 — Advertencia FIFO al mover
![Advertencia FIFO al mover HU-13](Diagramas/Diagramas%20de%20Secuencia/Advertencia_FIFO_al_mover%5BHU-13%5D.png)

##### HU-15 — Organización guiada de la cámara
![Organización de cámara HU-15](Diagramas/Diagramas%20de%20Secuencia/Organizacion_camara%5BHU-15%5D.png)

##### HU-18 — Bodega 2 y traspasos multi-bodega
![Bodega 2 y traspasos HU-18](Diagramas/Diagramas%20de%20Secuencia/Bodega2_y_traspasos%5BHU-18%5D.png)

##### HU-19 — Bitácora de auditoría e historial
![Bitácora de auditoría HU-19](Diagramas/Diagramas%20de%20Secuencia/Bitacora_auditoria%5BHU-19%5D.png)
