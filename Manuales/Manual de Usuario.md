# Manual de usuario — C.O.R.T.E.

**Cervecería Cuello Negro**

**Edición:** 2.3 · **Fecha:** 29 de diciembre de 2026

**Aplicación documentada:** Actualización de cierre Sprint 2 (`fix/organizar-deshacer-y-alertas-fifo`, PR #17 backend `1e80a81` y PR #31 frontend `25b146a`): incorpora **Deshacer paso** y **Elegir otra posición** en Organizar (HU-15), advertencia modal **FIFO (HU-13)** y pop-up **Movimiento no permitido** en Mover pallets (HU-12), pantalla **Alertas** unificada (vencimiento 7/14 días, **Fuera de frío · Patio** y **Stock mínimo/máximo en pallets** por estilo, envase o ambos, filtrables por nivel de riesgo), **Permisos de usuarios** editables con 8 permisos granulares, creación de cargos con recálculo automático de sesiones (HU-02 / HU-10), actualización inmediata de máximos por envase en formularios/traspasos y rediseño compacto del Panel Principal y Mapa de Cámara. Base integrada previa: HU-05 y HU-15 (`ff97865` / `8e98241`), HU-18 (`f15588b` / `023536d`), HU-08 (`2c33e12` / `86442cd`), HU-11 (`952dfde` / `bf5a1d7`), HU-02 (`6ca4992` / `152596b`). Las verificaciones históricas conservan el alcance y la fecha indicados en el anexo.

Este manual reúne las instrucciones de uso de la aplicación. Comienza por el acceso al sistema y continúa con la gestión de usuarios, roles y permisos, los ingresos individuales y masivos, la consulta y acomodo del mapa de Bodega 1, el despacho de uno o varios pallets, la consulta de **Alertas** (vencimiento, fuera de frío y stock mínimo/máximo), la configuración de parámetros y permisos, la gestión de Bodega 2 con traspasos entre ubicaciones y la organización guiada de la cámara con sugerencia de ubicación óptima. Las capturas usan cuentas y datos de ejemplo; no utilices esos datos para registrar producción real. Las secciones históricas conservan las limitaciones y fechas de sus comprobaciones.

## Índice

1. [Autenticación y control de acceso por roles — HU-01](#acceso)
2. [Gestión de usuarios, roles y permisos — HU-02](#usuarios)
3. [Registro e ingreso de producción — HU-03](#ingresos)
   - [Ingreso masivo a Patio — HU-04](#ingreso-masivo)
4. [Gemelo Digital 2D — Bodega 1 — HU-06](#bodega-1)
   - [Cambio solicitado T-01: nueva distribución](#cambio-t-01)
   - [Editar y reorganizar pallets — HU-12](#editar-reorganizar)
   - [Historial del pallet, pallets del lote y búsqueda de lote — HU-08](#detalle-lote)
   - [Gestionar ingresos del Patio — HU-09](#ingresos-patio)
5. [Despacho de pallets (1 y varios) — HU-11](#despachos)
6. [Alertas (vencimiento, fuera de frío y stock) — HU-14](#alertas)
7. [Configuración Data-Driven de parámetros — HU-10](#configuracion)
8. [Bodega 2 y traspasos entre ubicaciones — HU-18](#bodega-2-traspasos)
9. [Organización guiada de la cámara y algoritmo de ubicación óptima — HU-05 y HU-15](#organizacion-camara)
10. [Anexo: validaciones y revisión del manual](#validaciones)
   - [Validación de HU-01](#validacion-hu-01)
   - [Validación de HU-02](#validacion-hu-02)
   - [Validación de HU-03](#validacion-hu-03)
   - [Validación de HU-06](#validacion-hu-06)
   - [Validación de HU-11](#validacion-hu-11)
   - [Validación de HU-14](#validacion-hu-14)
   - [Validación de HU-10](#validacion-hu-10)
   - [Revisión de HU-04](#validacion-hu-04)
   - [Validación de HU-08](#validacion-hu-08)
   - [Validación de HU-09](#validacion-hu-09)
   - [Validación de HU-18](#validacion-hu-18)
   - [Validación de HU-05 y HU-15](#validacion-hu-05-15)

<a id="acceso"></a>

## 1. Autenticación y control de acceso por roles — HU-01

Esta sección explica cómo entrar al sistema, reconocer las opciones de tu perfil y cerrar sesión. Para registrar producción después de entrar, continúa con [Registro de producción](#ingresos).

### 1.1. Antes de comenzar

Necesitas una cuenta activa y la contraseña entregada por el responsable de usuarios. Ten a mano el RUT o correo registrado. No compartas tu contraseña ni utilices la cuenta de otra persona.

La pantalla muestra una indicación sobre la contraseña inicial basada en el RUT. Si no sabes cuál corresponde a tu cuenta, confírmala con el responsable: las cuentas de demostración o las contraseñas modificadas pueden tener valores diferentes.

**Resultado esperado:** tienes tus datos de acceso y ves la pantalla «Iniciar sesión».

### 1.2. Iniciar sesión

1. Abre la dirección de C.O.R.T.E. proporcionada por tu organización.
2. En **RUT o Correo**, escribe el identificador registrado en tu cuenta. Si usas RUT y no se reconoce, comprueba el formato con el responsable o utiliza tu correo registrado.
3. En **Contraseña**, escribe tu contraseña actual. El campo oculta los caracteres.
4. Pulsa **Ingresar** una sola vez y espera mientras aparece **Ingresando…**.

**Resultado esperado:** se abre el **Panel principal** y aparece el menú correspondiente al perfil recibido al iniciar sesión. Actualmente todos los perfiles llegan a ese mismo panel; cambian las opciones del menú.

![Figura 1.1. Pantalla de inicio de sesión sin credenciales](imagenes/us-01/01-inicio.png)

*Figura 1.1. Campos de acceso. No se incluyen credenciales en las capturas.*

### 1.3. Reconocer las opciones de tu perfil

En pantallas pequeñas, el menú lateral puede mostrarse solo con iconos. Pulsa la flecha de su borde para desplegar los nombres.

La siguiente tabla describe **visibilidad del menú**, no certifica todos los permisos de cada operación.

| Opción del menú | Jefe de Planta | Personal de reparto, Operario y Encargado |
|---|:---:|:---:|
| Panel principal | Sí | Sí |
| Vista de Cámara | Sí | Sí |
| Organizar | Sí | Sí |
| Alertas FIFO | Sí | Sí |
| Inventario | Sí | Sí |
| Patio | Sí | Sí |
| Bodega 2 | Sí | Sí |
| Mi perfil | Sí | Sí |
| Lista de Ingresos | Sí | No |
| Ingresos y Despachos | Sí | No |
| Configuración | Sí | No |
| Usuarios | Sí | No |

En esta versión, las cuentas clasificadas como **Ayudante** o **Calidad** se asocian al perfil de interfaz **Operario**. Si tu menú no corresponde a tu trabajo, solicita una revisión de tu cuenta al responsable.

No uses el selector «Perfil» del menú lateral como procedimiento para obtener permisos: en esta versión cambia la vista del menú y no sustituye la asignación de rol de tu cuenta. Los nombres que muestra ese selector son etiquetas fijas y no deben usarse para comprobar la identidad de la persona conectada.

**Resultado esperado:** identificas las herramientas visibles para tu perfil y solicitas ayuda si falta alguna necesaria.

![Figura 1.2. Menú de Jefe de Planta](imagenes/us-01/03-jefe.png)

*Figura 1.2. Opciones visibles al entrar con Jefe de Planta; se excluye el pie del perfil de la captura.*

![Figura 1.3. Menú de Personal de reparto](imagenes/us-01/04-reparto.png)

*Figura 1.3. Opciones visibles al entrar con Personal de reparto.*

### 1.4. Cerrar sesión

1. Guarda o termina la tarea que estés realizando.
2. En la parte inferior del menú lateral, pulsa el botón con el icono de salida, **Cerrar sesión**.
3. Comprueba que vuelve a aparecer **Iniciar sesión**, como en la figura 1.1.

**Resultado esperado:** sales de la sesión en esa ventana. En un equipo compartido, cierra también la pestaña al terminar. No basta con dejar de usar la aplicación o cambiar de página.

### 1.5. Resolver problemas de acceso

| Situación o mensaje | Qué hacer |
|---|---|
| «Ingrese RUT o correo y contraseña» | Completa ambos campos e intenta nuevamente. |
| «Credenciales incorrectas» | Revisa el identificador, las mayúsculas de la contraseña y que no hayas añadido espacios al copiarla. |
| «Credenciales incorrectas o usuario inactivo» | Confirma tus datos. Si son correctos, pide al responsable que revise si tu cuenta está activa. El mensaje por sí solo no permite distinguir ambas causas. |
| «No se pudo conectar con el servidor backend» o error de conexión | Revisa tu conexión e inténtalo de nuevo. Si continúa, informa al responsable; no cambies tu contraseña por este mensaje. |
| Olvidaste tu contraseña | Contacta al responsable de usuarios. El botón «¿Olvidaste tu contraseña?» está visible, pero todavía no inicia una recuperación. |
| Al recargar desaparece el menú o dejan de abrirse los formularios | Vuelve a la dirección de acceso terminada en `/login` e inicia sesión otra vez. La versión actual no restaura automáticamente la sesión visual después de recargar. |
| Una operación indica que la sesión es inválida o expiró | Vuelve a iniciar sesión. Si sigue fallando, comunica el mensaje y la operación al responsable, sin compartir la contraseña. |
| No ves una opción o aparece acceso denegado | Solicita que revisen el rol de tu cuenta. No utilices credenciales de otra persona. |

**Resultado esperado:** corriges los datos de acceso o identificas cuándo pedir ayuda. Si solicitas soporte, indica la hora aproximada y el mensaje; no envíes tu contraseña ni códigos de sesión.

![Figura 1.4. Mensaje ante un identificador inexistente](imagenes/us-01/02-error.png)

*Figura 1.4. Error de acceso. Se vaciaron los campos antes de tomar la captura.*

---

**Alcance:** inicio y cierre de sesión y navegación por perfil. Para crear cuentas, asignar cargos o restablecer contraseñas desde administración, continúa con [Gestión de usuarios](#usuarios). Las verificaciones y diferencias respecto de la historia se registran en el anexo [Validación HU-01](#validacion-hu-01).

---

<a id="usuarios"></a>

## 2. Gestión de usuarios, roles y permisos — HU-02

Este capítulo está dirigido al **Jefe de Planta**. Explica cómo registrar colaboradores, corregir sus datos, asignarles un cargo y activar o desactivar su acceso. Corresponde a [HU-02 — Gestión de usuarios, roles y permisos (3 SP)](https://trello.com/c/6ND3asV2).

### 2.1. Antes de comenzar

Inicia sesión con una cuenta activa de **Jefe de Planta**, siguiendo el [capítulo de acceso](#acceso). Ten a mano el RUT, nombre, apellido paterno, correo y cargo autorizado del colaborador. El apellido materno y el teléfono son opcionales.

Las imágenes muestran la interfaz con **datos ficticios y respuestas simuladas** para ilustrar los pasos. No corresponden a cuentas reales ni prueban el guardado en una base de datos. El ejemplo sigue a **Ana Ejemplo**, primero como Ayudante y después como Calidad. No copies sus datos al registrar a una persona real.

**Resultado esperado:** puedes entrar a **Usuarios** desde el menú lateral. Si no aparece, pide al responsable que compruebe el cargo de tu cuenta. Cambiar el selector «Perfil» del menú no asigna permisos a una cuenta.

### 2.2. Consultar y buscar usuarios

1. En el menú lateral, selecciona **Usuarios**. Si solo ves iconos, pulsa la flecha del borde para desplegar los nombres.
2. Espera a que termine **Cargando…**. La tabla muestra **Nombre, Apellido, Cargo, RUT, Correo, Teléfono, Editar y Estado**.
3. Escribe parte del nombre, apellido, cargo, RUT o correo en **Buscar por nombre, cargo o RUT…**. Aunque el texto del campo no menciona el correo, también permite buscarlo.
4. En el filtro de estado, selecciona **Cualquiera**, **Activo** o **Inactivo**. La búsqueda y el estado se aplican conjuntamente; el contador indica cuántas cuentas coinciden.
5. Para volver a ver todas las cuentas, borra la búsqueda y elige **Cualquiera**.

**Resultado esperado:** identificas la cuenta por nombre y RUT antes de modificarla. Si no aparece un RUT con puntos y guion, busca sus dígitos sin separadores o utiliza el correo. En una pantalla pequeña, desplaza la tabla horizontalmente para ver **Editar** y **Estado**.

![Figura 2.1. Listado de usuarios, buscador, filtro de estado y botón Crear usuario](imagenes/us-02/01-listado.png)

*Figura 2.1. Acceso a la administración. Cuenta de demostración; el pie del perfil queda fuera de la captura.*

### 2.3. Crear una cuenta

1. Pulsa **Crear usuario**, en la parte superior de la lista.
2. Completa **Datos del usuario**, siguiendo esta tabla. Los campos marcados con **\*** son obligatorios.

| Campo | Qué ingresar |
|---|---|
| RUT * | RUT de la persona, incluido el dígito verificador. Admite puntos y guion; se guarda sin separadores y con K mayúscula. No reutilices un RUT ya registrado. |
| Nombre * | Nombre de la persona; hasta 100 caracteres. |
| Apellido paterno * | Apellido paterno; hasta 100 caracteres. |
| Apellido materno | Opcional; hasta 100 caracteres. |
| Correo electrónico * | Dirección válida y diferente de las de otras cuentas; hasta 150 caracteres. |
| Teléfono | Opcional; hasta 30 caracteres. |
| Tipo de usuario * | Cargo autorizado para la cuenta. Al abrir el formulario aparece **Ayudante** como selección inicial. |

3. En **Cargo y acceso**, selecciona **Tipo de usuario**. El listado se carga **dinámicamente** desde los cargos configurados en **Configuración → Permisos de usuarios** (incluye los cargos base **Jefe de Planta**, **Ayudante**, **Encargado de calidad** y **Personal de reparto**, además de cualquier cargo personalizado creado por el Jefe de Planta).
4. Comprueba identidad, correo y cargo antes de enviar. La creación no ofrece un campo para escoger la contraseña ni un selector de estado: la cuenta nueva queda activa.
5. Pulsa **Crear usuario** una sola vez. Durante el envío aparece **Guardando…** y los controles se bloquean.
6. Cuando el formulario se cierre y aparezca la notificación, busca la nueva cuenta en la lista y comprueba su **Cargo** y estado **Activo**. Si el filtro estaba en Inactivo, cámbialo a Cualquiera o Activo.

**Resultado esperado:** la cuenta aparece en el listado con los datos ingresados y puede iniciar sesión con sus credenciales. Si la respuesta demora o hay un error, busca primero el RUT antes de intentar crearla otra vez.

![Figura 2.2. Formulario de creación con datos ficticios de Ana Ejemplo](imagenes/us-02/02-crear.png)

*Figura 2.2. Datos obligatorios, selección de cargo e indicación de contraseña inicial.*

**Contraseña inicial:** el sistema toma los últimos **cinco dígitos numéricos del RUT completo**, después de eliminar los caracteres no numéricos. Si el dígito verificador es un número, se incluye; si es K, no se incluye. Entrégala a la persona por el canal interno acordado, sin publicarla en capturas o listas compartidas. Solicita que la cambie desde **Mi perfil**. En esa pantalla la nueva contraseña exige al menos 12 caracteres, con mayúscula, minúscula y número.

**Salir sin crear:** pulsa **Cancelar** o la **X** antes de enviar. Los datos sin guardar se descartan.

### 2.4. Editar datos y cambiar el cargo

1. Busca a la persona en **Usuarios** y verifica su RUT.
2. Pulsa el **lápiz** de su fila, en **Editar**. Se abre **Editar usuario** con los datos actuales.
3. Corrige solo los datos necesarios. Los campos obligatorios y límites son los mismos que al crear.
4. Para cambiar sus accesos, selecciona el nuevo **Tipo de usuario**. En el ejemplo se cambia **Ayudante** por **Calidad**.
5. Revisa **Estado**. En cuentas de otras personas puedes elegir **Activo** o **Inactivo** desde este formulario. En tu propia cuenta no aparece este control.
6. Si no necesitas cambiar la contraseña, deja **Nueva contraseña (opcional)** vacía. Si debes restablecerla, escribe una nueva de **8 a 72 caracteres**, que es el límite de esta pantalla, y entrégala por el canal interno acordado. La contraseña anterior no se muestra. Cambiar únicamente el RUT no vuelve a generar la contraseña inicial.
7. Pulsa **Aceptar** una sola vez. Espera el regreso a **Usuarios** y comprueba los datos, cargo y estado. Si necesitas verificar un dato completo, vuelve a abrir el lápiz.

**Resultado esperado:** la cuenta conserva los datos que no modificaste y muestra los nuevos valores. **Cancelar** vuelve a la lista sin guardar. En esta pantalla, cambiar el estado y pulsar Aceptar lo guarda directamente; no abre la confirmación del interruptor de la lista.

![Figura 2.3. Edición de la cuenta y selección del cargo Calidad](imagenes/us-02/03-editar.png)

*Figura 2.3. Cargo, estado y contraseña opcional. La contraseña se deja vacía para conservarla.*

Si cambias tu propio cargo y dejas de ser Jefe de Planta, puedes perder el acceso administrativo al guardar. Coordina la continuidad con otro jefe activo. El sistema impide quitar ese cargo al **último Jefe de Planta activo**.

### 2.5. Entender y comprobar los permisos

El **cargo** determina los accesos asociados a la cuenta; el **estado** determina si puede iniciar sesión. Activar una cuenta no la convierte en administradora.

Para consultar y administrar los permisos por cargo, entra a **Configuración → Permisos de usuarios** (ver [sección 7.6](#configuracion)). El sistema gestiona **8 permisos granulares** independientes:

1. **Consultar inventario** (acceso a Inventario, Patio y Bodega 2).
2. **Ver cámara y alertas** (acceso a Vista de Cámara, Organizar y Alertas).
3. **Ingresos** (registrar ingresos de producción en Patio).
4. **Despachos** (registrar despachos de 1 o varios pallets y gestionar la pestaña *En camión*).
5. **Editar pallets** (editar datos de pallets/lotes y eliminar en Patio).
6. **Traspasar pallets** (usar el botón **TRASPASOS** y *Devolver a Patio*).
7. **Administrar usuarios** (acceso a la gestión de cuentas).
8. **Configuración** (acceso a Configuración y Registro de actividad).

**Edición segura y recálculo inmediato de sesiones:** en la tabla de **Permisos de usuarios**, las casillas están bloqueadas para evitar clics accidentales; las modificaciones se realizan exclusivamente mediante los botones **+ Nuevo cargo** o **Editar** de cada fila. Cuando el Jefe de Planta modifica los permisos de un cargo, el sistema indica cuántos empleados resultan afectados, guarda la auditoría y **recalcula automáticamente las sesiones activas** de esos usuarios sin reiniciar el servidor (actualizando su menú lateral, botones permitidos y redirigiéndolos al Panel Principal si perdieron acceso a la vista en la que estaban).

![Figura 2.4. Tabla de permisos por cargo en Configuración](imagenes/us-02/08-permisos.png)

*Figura 2.4. Referencia histórica de la tabla de permisos por cargo (en la versión actual muestra los 8 permisos granulares con edición mediante el modal «Editar» y creación con «+ Nuevo cargo»).*

**Resultado esperado:** los cambios de cargo o de permisos del cargo se aplican tanto en el servidor (que responde `403` ante acciones no autorizadas) como en la interfaz de los usuarios afectados en vivo, sin necesidad de reiniciar la aplicación.

### 2.6. Desactivar una cuenta

Utiliza esta opción cuando una persona ya no deba iniciar sesión. **Desactivar conserva la cuenta y sus registros**; no elimina su historial.

1. Busca la cuenta y confirma nombre y RUT.
2. En **Estado**, pulsa el interruptor de una cuenta **Activa**.
3. Lee **¿Seguro de desactivar el usuario…?** y comprueba que el nombre sea correcto.
4. Pulsa **Aceptar**. Si elegiste otra cuenta por error o decides mantenerla activa, pulsa **Cancelar**.
5. Espera el cierre del mensaje y comprueba **Inactivo** en la lista. Si usabas el filtro Activo, la fila desaparece de ese filtro: selecciona Inactivo o Cualquiera para encontrarla.

**Resultado esperado:** la cuenta figura como Inactiva y no puede iniciar una nueva sesión. También pierde la autorización para administrar Usuarios y Configuración. No se promete un cierre automático de todas sus sesiones abiertas ni la revocación de todos los accesos: ese alcance permanece sin verificar.

![Figura 2.5. Confirmación de desactivación de Ana Ejemplo](imagenes/us-02/04-desactivar.png)

*Figura 2.5. Comprueba la identidad antes de aceptar; Cancelar mantiene el estado anterior.*

![Figura 2.6. Cuenta inactiva localizada con el filtro Inactivo](imagenes/us-02/05-inactivo.png)

*Figura 2.6. El cargo Calidad se conserva al desactivar. La imagen ilustra el resultado con datos simulados.*

**Protecciones:** no puedes desactivar tu propia cuenta. Su fila no muestra el interruptor. Tampoco se permite desactivar al último Jefe de Planta activo ni cambiarle el cargo; debe permanecer al menos uno para administrar el sistema.

### 2.7. Reactivar una cuenta

1. En **Usuarios**, elige **Inactivo** o **Cualquiera** y busca a la persona.
2. Revisa su **Cargo** antes de devolverle acceso. Si ya no corresponde, corrígelo con el lápiz.
3. Pulsa el interruptor de la cuenta inactiva.
4. Lee **¿Seguro de activar el usuario…?** y pulsa **Aceptar**.
5. Selecciona **Activo** o **Cualquiera** y verifica que la cuenta aparece como Activa. Si mantenías Inactivo, dejará de verse porque ya no cumple el filtro.

**Resultado esperado:** la persona puede volver a iniciar sesión con su contraseña vigente y los accesos del cargo asignado. Reactivar no genera una contraseña nueva. Si no recuerda la anterior, utiliza **Nueva contraseña (opcional)** en la edición de su cuenta.

![Figura 2.7. Confirmación para reactivar una cuenta](imagenes/us-02/06-reactivar.png)

*Figura 2.7. La activación recupera el acceso con las credenciales y el cargo de la cuenta.*

### 2.8. Resolver problemas

| Situación o mensaje | Qué hacer |
|---|---|
| «Sin resultados» | Borra la búsqueda y selecciona Cualquiera. Comprueba el RUT sin puntos ni guion o busca por correo. No crees otra cuenta antes de descartar filtros. |
| El navegador pide completar un campo | Revisa los campos con asterisco y el formato del correo. |
| «Ingrese un RUT válido» | Revisa que incluya el cuerpo y dígito verificador, sin espacios. La validación de formato no reemplaza la comprobación del RUT de la persona. |
| «Ya existe un usuario con ese RUT» o «…con ese correo» | Busca la cuenta existente. Si está inactiva, evalúa reactivarla. Si el dato pertenece a otra persona, corrige el formulario. |
| «El tipo de usuario no está configurado en la base de datos» | Informa al responsable técnico del cargo seleccionado. No elijas un cargo más privilegiado para evitar el error. |
| «No puedes desactivar tu propia cuenta» | Solicita la gestión a otro Jefe de Planta activo. |
| «No se puede desactivar ni cambiar el cargo del último jefe de planta activo…» | Conserva esa cuenta y coordina que exista otro jefe activo y autorizado antes de repetir el cambio. |
| «Otro administrador está modificando usuarios. Vuelva a intentarlo» | Consulta nuevamente los datos actuales, coordina el cambio y repítelo si sigue siendo necesario. |
| «Solo el jefe de planta puede administrar usuarios» | Solicita revisar el rol y estado de tu cuenta; después de un cambio de cargo, cierra sesión y entra nuevamente. |
| «Inicie sesión nuevamente…» o «Token inválido o expirado» | Vuelve a iniciar sesión. Si recargar te deja sin menú, abre la dirección de acceso terminada en `/login`. |
| Error de carga, conexión o guardado | Comprueba la conexión. Vuelve a consultar la cuenta antes de reenviar para evitar duplicados o repetir una operación que sí se guardó. |
| «Usuario no encontrado» | Regresa a Usuarios y busca nuevamente la cuenta; no sigas usando una edición antigua. |
| La nueva contraseña no se acepta | En edición administrativa debe tener entre 8 y 72 caracteres. Si no quieres cambiarla, deja el campo vacío. |
| El cargo cambió pero la otra persona conserva el menú anterior | Pídele cerrar sesión y volver a entrar. No uses el selector visual Perfil como comprobación del cambio. |

![Figura 2.8. Mensaje por RUT duplicado en el formulario](imagenes/us-02/07-error.png)

*Figura 2.8. Error ilustrado con una respuesta simulada que reproduce el mensaje del servidor. El formulario conserva los datos para corregirlos.*

Si necesitas soporte, indica la operación, el mensaje exacto y la hora aproximada. No envíes contraseñas. Antes de terminar, verifica el cargo y estado de cada cuenta modificada y [cierra sesión](#acceso).

---

**Control del documento:** pasos contrastados con la interfaz y el código disponibles el 29-09-2026. Las capturas usan respuestas simuladas; las comprobaciones y sus límites se detallan en [Validación de HU-02](#validacion-hu-02).

---

<a id="ingresos"></a>

## 3. Registro e ingreso de producción — HU-03

Esta sección explica cómo registrar un pallet y comprobar que quedó guardado. Corresponde a [HU-03 — Registro e ingreso de producción](https://trello.com/c/WLpdSpJM). Las capturas de este recorrido se tomaron en un entorno de prueba aislado.

### 3.1. Antes de comenzar

Inicia sesión con tu cuenta habitual y ten a mano el estilo de cerveza, el tipo de envase, el código de lote y la cantidad que vas a ingresar. No uses los datos de este ejemplo para registrar producción real.

El recorrido se comprobó con el perfil **Jefe de Planta**, que puede elegir otra ubicación. No se ha confirmado el acceso con un perfil Ayudante. Si tu cuenta no muestra las opciones necesarias, consulta al responsable de planta.

Usaremos el mismo ejemplo en toda la guía:

| Dato | Ejemplo ficticio |
|---|---|
| Estilo | Lager |
| ID de Lote | 26-904 |
| Cantidad (cajas) | 48 |
| Envase | Lata |
| Ubicación elegida | Fila C · Posición 3 · Nivel 1 |

La disponibilidad cambia con el inventario. C3 solo sirve para este ejemplo si está libre y habilitada.

**Resultado esperado:** puedes entrar a «Vista de Cámara» y reconocer el botón «Nuevo Ingreso» de la figura 3.1.

### 3.2. Abrir el formulario

1. En el menú lateral, entra a **Vista de Cámara**. En una pantalla pequeña el menú puede mostrar únicamente iconos; usa la flecha del borde para desplegarlo.
2. Pulsa **Nuevo Ingreso**.

**Resultado esperado:** aparece «Registrar Ingreso», con las opciones de estilo de cerveza. Las secciones siguientes se muestran a medida que eliges los datos; desplázate dentro del formulario para verlas.

![Figura 3.1. Vista de Cámara y botón Nuevo Ingreso](imagenes/us-04/01-acceso.png)

*Figura 3.1. Acceso al registro desde Vista de Cámara. El menú está contraído.*

### 3.3. Completar los datos

1. En **¿Qué estilo vas a ingresar?**, elige el estilo real del pallet. Para el ejemplo, selecciona **Lager**.
2. Revisa **ID de Lote**. La aplicación propone un código automáticamente: reemplázalo por el código que corresponda a tu producción. En el ejemplo se usa **26-904**.
3. Ajusta **Cantidad (cajas)** con los botones **−** y **+**. El rango es **1 a 60**; al llegar a un extremo se deshabilita el botón correspondiente. Para el ejemplo, deja **48**.
4. Desplázate hasta **¿Qué tipo de envase vas a ingresar?** y selecciona **Lata** o **Barril**. Para el ejemplo, selecciona **Lata**.

**Resultado esperado:** quedan seleccionados el estilo y el envase, se muestran el lote y la cantidad correctos, y aparece la sección de ubicación.

**Si el lote ya existe:** puedes usar su mismo ID para ingresar otro pallet. Todos los pallets de ese lote tienen **la misma cerveza**, pero cada pallet puede tener **un envase distinto** (por ejemplo, uno en lata y otro en barril). Selecciona la cerveza del lote existente; el sistema conserva también su fecha de envasado. El pallet nuevo recibe su propio ID y cantidad. Si eliges otra cerveza para ese ID de lote, el ingreso se rechaza.

> Si cambias el estilo después de completar los datos, vuelve a revisar el lote y la cantidad: la aplicación los reemplaza por nuevos valores sugeridos. La etiqueta de cantidad sigue diciendo «cajas» incluso al elegir Barril; consulta la unidad de registro con el responsable antes de ingresar barriles.

![Figura 3.2a. Lager, lote 26-904 y cantidad 48](imagenes/us-04/02-datos.png)

*Figura 3.2a. Datos del ejemplo. Continúa hacia abajo para elegir el envase.*

![Figura 3.2b. Selección del envase Lata](imagenes/us-04/02b-envase.png)

*Figura 3.2b. El envase elegido queda resaltado. Ambas capturas corresponden al mismo ejemplo.*

**Campos opcionales:** en este recorrido deja vacíos «Fotos del pallet» y «Nota de calidad». Aunque aparecen en el formulario, esta versión no guarda las fotos ni la nota al crear el ingreso. No los uses como respaldo de información.

### 3.4. Revisar la ubicación

1. Baja hasta **Ubicación sugerida** y lee la fila, posición y nivel indicados debajo del plano.
2. Si la sugerencia corresponde al lugar donde ubicarás el pallet, puedes conservarla.
3. Con el perfil **Jefe de Planta**, puedes pulsar **Elegir otra ubicación** y tocar una celda habilitada. Para reproducir el ejemplo, selecciona **C3** si está disponible.
4. Comprueba el resumen: **Fila C · Posición 3 · Nivel 1**. El título cambia a «Ubicación elegida» y la celda aparece marcada con **AQUÍ**.

Para **Lata**, el nivel es siempre 1. Para **Barril**, el formulario muestra botones de «Nivel de apilado»; revisa el nivel seleccionado antes de confirmar. No interpretes la selección como prueba de que se hayan realizado movimientos físicos de otros pallets.

Si todavía estás seleccionando, **Cancelar selección** sale de ese modo. Si ya elegiste una posición, **Volver a la sugerencia del sistema** recupera la propuesta automática.

**Resultado esperado:** el resumen identifica la ubicación donde quedará registrado el pallet. No necesitas buscar ni escribir el ID numérico de la bodega.

![Figura 3.3. Ubicación elegida C3 nivel 1](imagenes/us-04/03-ubicacion.png)

*Figura 3.3. Ubicación manual del ejemplo y botón de confirmación.*

### 3.5. Confirmar y verificar el ingreso

1. Revisa una última vez estilo, lote, cantidad, envase y ubicación.
2. Pulsa **Confirmar Ingreso** una sola vez. Mientras se procesa, el botón muestra **Guardando...**.
3. Cuando el formulario se cierre, busca el código del lote en la cámara. En el ejemplo, **26-904** aparece en la zona de latas, C3.
4. Toca el pallet para abrir **Detalles del pallet**. Comprueba **Lager**, **48 cajas**, **Lata** y el estado **En Cámara**.
5. Para verificar que quedó guardado, recarga la página y busca nuevamente el lote. En esta versión puede desaparecer el menú o dejar de abrirse el detalle tras recargar: vuelve a la pantalla de inicio de sesión, ingresa de nuevo y entra a «Vista de Cámara». **No registres el pallet otra vez.**

**Resultado esperado:** el pallet continúa visible después de recargar. El ejemplo 26-904 se guardó y permaneció visible durante la prueba.

![Figura 3.4. Detalles del lote registrado](imagenes/us-04/04-resultado.png)

*Figura 3.4. Registro exitoso: lote 26-904, Lager, 48 cajas, Lata y estado En Cámara.*

El formulario usa automáticamente la fecha del momento del ingreso; no permite elegir una fecha de envasado. En la versión probada se observó una diferencia de fecha al mostrar el detalle. Si necesitas registrar una producción de otra fecha o la fecha visible no corresponde, informa al responsable antes de continuar; no tomes el indicador de tiempo del ejemplo como referencia para tu producción.

### 3.6. Si algo no funciona

| Lo que ves | Qué hacer | Resultado esperado |
|---|---|---|
| «Confirmar Ingreso» está deshabilitado | Selecciona estilo y envase y comprueba que exista una ubicación disponible. Revisa también el lote y la cantidad antes de enviar. | El botón se habilita cuando están completas las selecciones necesarias. |
| No puedes bajar de 1 o subir de 60 | Es el límite de «Cantidad (cajas)». Revisa cómo dividir el ingreso con el responsable si tu producción supera ese rango. | La cantidad permanece dentro del rango permitido. |
| «Cámara llena» | No hay una posición compatible disponible para la selección actual. Consulta al responsable para revisar disponibilidad y movimientos reales. | Continúas cuando exista una ubicación adecuada; no cambies el envase para forzar el ingreso. |
| Error al guardar | Revisa si el código corresponde a un lote existente y si seleccionaste su misma cerveza. El envase del nuevo pallet puede ser distinto. Comprueba también si el pallet se guardó antes de reintentar. | Evitas ingresar el mismo pallet dos veces. |
| El envío demora o no sabes si terminó | Espera y verifica el lote antes de volver a confirmar. Si persiste el problema, informa el código de lote y el mensaje que aparece. | El responsable puede revisar el caso sin duplicar el registro. |
| No aparece «Elegir otra ubicación» | Esa opción está disponible para Jefe de Planta. Consulta a ese perfil si necesitas cambiar la propuesta. | Se revisa la ubicación con el perfil adecuado. |
| Al recargar desaparece el menú o no abre «Nuevo Ingreso» | Vuelve a iniciar sesión y entra desde el menú a «Vista de Cámara». | Recuperas los controles de la sesión; los ingresos guardados permanecen. |

![Figura 3.5. Confirmar Ingreso deshabilitado antes de completar las selecciones](imagenes/us-04/05-validacion.png)

*Figura 3.5. Validación visible al abrir el formulario: todavía no hay un estilo seleccionado.*

Para salir sin registrar, pulsa **Cancelar** antes de confirmar. Si ya confirmaste, cerrar el formulario no elimina el ingreso.

---

**Control del documento:** se verificaron el acceso con Jefe de Planta, las selecciones, la ubicación manual, el guardado y la persistencia tras recargar en un entorno aislado. La revisión de comprensión por un compañero sigue pendiente; su pauta está en el anexo [Validación del manual HU-03](#validacion-hu-03).

---

<a id="ingreso-masivo"></a>

### 3.7. Ingreso masivo a Patio — HU-04

La historia [HU-04 — Ingreso masivo](https://trello.com/c/ZSnLfp7P) permite registrar **varios pallets de un mismo lote** en una sola operación. Todos ingresan directamente a **Patio**. El procedimiento de las secciones 3.1 a 3.6 corresponde al ingreso individual desde **Vista de Cámara**; para ingresar varios pallets utiliza el recorrido siguiente.

#### Antes de comenzar

Inicia sesión con una cuenta que tenga acceso a **Patio**. Ten preparados el estilo de cerveza, el envase, el ID del lote, la cantidad de cajas o barriles **por pallet** y el número de pallets. Puedes añadir una nota de calidad y seleccionar una imagen de hasta 2 MB como vista previa temporal; la imagen no se guarda. Comprueba físicamente la cantidad antes de guardar: el formulario crea tantos registros de pallet como indique el número de pallets.

El ejemplo usa **Stout**, **Barril**, lote **26-942**, **32 barriles por pallet** y **5 pallets**. Son datos ilustrativos: usa el ID real de tu producción, sea un lote nuevo o uno que ya tenga pallets en Patio o Cámara.

| Dato del formulario | Qué significa en este ingreso |
|---|---|
| Estilo | Cerveza común a todos los pallets creados. |
| Envase | Lata o Barril, común a todos los pallets. |
| ID de Lote | Código compartido; puedes reutilizar uno registrado en Patio o Cámara para añadir más pallets. El lote debe conservar su tipo de cerveza. |
| Cantidad | Número de cajas o barriles **en cada pallet**, no el total del lote. |
| Número de pallets | Cantidad de filas y registros de pallet que se crearán. |
| Foto del pallet | Una imagen opcional de hasta 2 MB, solo para vista previa temporal. No se envía ni se guarda con el ingreso. |
| Nota de calidad | Observación opcional que se guarda para cada pallet; se consulta desde **Detalles** en su fila de Patio. |

**Si reutilizas un lote:** selecciona su misma cerveza. Puedes elegir otro envase y otra cantidad para los pallets nuevos. El sistema conserva la fecha de envasado original del lote y calcula el vencimiento a partir de ella. Los pallets anteriores no se modifican. Si eliges una cerveza diferente para ese ID, se mostrará un error y no se registrará el ingreso.

#### Abrir y completar el formulario

1. En el menú lateral, entra a **Patio** y pulsa **Nuevo ingreso patio**, arriba a la derecha.
2. En **Registrar Ingreso · Nuevo lotes en Patio**, elige **¿Qué estilo vas a ingresar?**. Al seleccionar uno aparecen las opciones de envase.
3. Selecciona **Lata** o **Barril** en **¿Qué tipo de envase vas a ingresar?**. Comprueba que la opción quede resaltada.
4. En **Datos del lote**, revisa **ID de Lote**. Se propone un código, pero debes sustituirlo si no es el código real de producción. Ajusta **Cantidad (cajas)** o **Número de barriles** con los botones **− / +** o escribiendo un número entero de **1 hasta el máximo del envase** (Caja Latas 72, Barril Euro 16, Barril Slim 14 y Petainer 9; el Jefe de Planta lo configura). Esa cantidad se aplicará a *cada* pallet.
5. En **Foto del pallet**, si corresponde, selecciona **una imagen** PNG, JPG, WebP o GIF de hasta **2 MB**. Puedes verla y quitarla antes de confirmar. Por ahora es solo una vista previa temporal: **la imagen no se envía ni se guarda** y se descarta al cerrar el formulario. Este paso es opcional.
6. En **Cantidad de pallets del lote**, indica un entero entre **1 y 999** con los botones o escribiéndolo. Para el ejemplo, escribe **5**.
7. En **Nota de calidad**, escribe observaciones si las tienes. Es opcional; admite hasta **1.000 caracteres**.

**Resultado esperado:** el botón **Confirmar ingresos** se habilita cuando hay estilo, envase, lote, cantidad por pallet y número de pallets válidos. Cambiar el estilo vuelve a proponer un lote y una cantidad y desmarca el envase; revisa nuevamente esos campos antes de confirmar. En **Fecha de envasado** puedes elegir hoy o una fecha anterior, pero no una futura; el vencimiento se calcula desde esa fecha. Todos los cargos pueden registrar un ingreso (ver [HU-09](#ingresos-patio)).

![Figura 3.6. Formulario de ingreso masivo en Patio](imagenes/hu-04/01-formulario.png)

*Figura 3.6. Selección del estilo y envase y comienzo de los datos del lote. El ID visible es otro dato de prueba; esta captura muestra el formulario, no una confirmación de ingreso.*

#### Confirmar y comprobar el resultado

1. Revisa el ID del lote, el estilo, el envase, la cantidad **por pallet** y el número de pallets. En el ejemplo, **5 × 32** significa cinco pallets de 32 barriles cada uno, no 32 barriles entre todos.
2. Pulsa **Confirmar ingresos** una sola vez y espera **Guardando…**. El formulario se cierra al terminar y aparece una notificación con la cantidad registrada. Si decides salir antes de enviar, pulsa **Cancelar** o la **X**: no se crea ningún pallet.
3. En la tabla de **Patio**, busca el ID del lote. Debe aparecer una fila por cada pallet creado. En el ejemplo se ven cinco filas con el lote **26-942** y distintos números de pallet.
4. Comprueba en cada fila **Cerveza, Envase, Cantidad, Estado «En patio», Envasado y Vencimiento**. El estilo, envase, cantidad y fechas del lote coinciden entre las filas; el ID del pallet es diferente. El resumen de arriba suma los pallets y sus cantidades.
5. Si no ves las filas, borra los filtros o la búsqueda y pulsa **Actualizar inventario**. Antes de volver a confirmar, verifica si los registros ya existen para evitar un intento duplicado.

**Resultado esperado:** al registrar cinco pallets aparecen **cinco filas** inmediatamente en Patio y los registros permanecen disponibles al actualizar la página. El botón de **Detalles** permite revisar cada pallet y su nota, y el lápiz de **Editar** permite corregirlo según [HU-09](#ingresos-patio). El botón de traslado a cámara sigue deshabilitado.

![Figura 3.7. Cinco pallets del mismo lote en la tabla de Patio](imagenes/hu-04/03-tabla-patio.png)

*Figura 3.7. Ejemplo de cinco filas con IDs de pallet distintos. La captura precede a ajustes visuales de colores y columnas; confirma los datos con la tabla de tu versión.*

#### Consultar el detalle y las notas de un pallet en Patio

1. Busca el **ID del pallet** en la tabla de Patio. Si varios pallets comparten lote, elige la fila del pallet que quieres revisar.
2. Pulsa el botón con forma de **ojo** en **Detalles**, a la derecha de **Editar** cuando esa columna está visible. Las cuentas sin permiso de edición no ven la columna **Editar**, pero pueden abrir **Detalles**.
3. Comprueba el ID de pallet y de lote, la cerveza, el envase, la cantidad, el estado, la ubicación y las fechas. En **Comentarios y notas de calidad** aparecen solo las observaciones de ese pallet, con autor y fecha, de la más reciente a la más antigua.
4. Si no hay observaciones, el panel lo indica. Cierra con **Cerrar**, la **X** o la tecla **Esc**. Consultar el panel no modifica el ingreso.

**Resultado esperado:** las notas del pallet elegido se muestran sin mezclar las de otros pallets del mismo lote. Si el pallet ya no está en Patio, aparece un mensaje y puedes volver a cargar los datos.

#### Si no se puede guardar

| Lo que ves | Qué hacer |
|---|---|
| **Confirmar ingresos** deshabilitado | Selecciona estilo y envase; comprueba el ID del lote, un número entero de 1 hasta el máximo del envase por pallet y entre 1 y 999 pallets. |
| El lote ya existe con otra cerveza | Selecciona la cerveza del lote existente. Puedes conservar el mismo ID y cambiar el envase de los pallets nuevos. |
| No sabes si se guardó | Revisa el número de pallets en Patio y el ID de cada fila antes de volver a confirmar, para no repetir el ingreso. |
| Error al adjuntar la imagen | Selecciona una sola imagen PNG, JPG, WebP o GIF de como máximo 2 MB. Retira los archivos rechazados y vuelve a seleccionar. |
| Error al guardar o conexión interrumpida | Conserva los datos del formulario, revisa si las filas ya aparecen en Patio y pulsa **Actualizar inventario**. Si no aparecen, comunica al responsable el código de lote y el mensaje visible. |
| Patio vacío inesperadamente | Revisa los filtros, actualiza y confirma que la página cargó sin error. Un fallo de consulta no prueba que el inventario esté vacío. |

La figura 3.8 muestra un mensaje de error después de intentar confirmar. En ese estado **no** se debe asumir que se guardaron los cinco pallets; primero revisa la tabla. Si el problema persiste, informa al soporte técnico del proyecto. Para dudas sobre los datos o el procedimiento, consulta al responsable de planta o al Product Owner.

![Figura 3.8. Mensaje de error de un ingreso masivo](imagenes/hu-04/02-validacion-error.png)

*Figura 3.8. Mensaje de error visible al pie del formulario de Patio; no representa un ingreso exitoso.*

**Control del documento:** instrucciones contrastadas con el formulario y el servicio de ingreso a Patio al 20-10-2026. Las capturas fueron proporcionadas durante el desarrollo; la figura 3.7 refleja una presentación anterior de la tabla. La prueba de comprensión con otra persona y una nueva comprobación integral del flujo se indican en el [anexo de HU-04](#validacion-hu-04).

---

<a id="bodega-1"></a>

## 4. Gemelo Digital 2D — Bodega 1 — HU-06

El gemelo digital es el mapa interactivo de Bodega 1 de [HU-06 — Gemelo Digital 2D](https://trello.com/c/bUMsBE5E). Permite consultar los pallets registrados en cámara, distinguir variedades, reconocer niveles de apilado y abrir el detalle de un lote.

### 4.1. Entrar a Bodega 1

1. Inicia sesión siguiendo el [capítulo de acceso](#acceso).
2. En el menú lateral, selecciona **Vista de Cámara**.
3. Espera a que cargue **Distribución de Cámara de Frío** y revisa el resumen de ocupación.

La vista identifica automáticamente la cámara principal. No necesitas escribir el número de bodega ni cambiar la dirección después de una carga de datos.

El recorrido se comprobó con **Jefe de Planta** y **Calidad**. En esta versión, Calidad utiliza el perfil de interfaz **Operario**. Ambos pueden consultar la grilla y abrir detalles; con HU-12, **Reorganizar** y **Editar pallet** están disponibles para Jefe de Planta y Calidad.

**Resultado esperado:** ves el mapa con Zona Latas, Zona Extra y Zona Barriles, como en la figura 4.1.

![Figura 4.1. Mapa de Bodega 1 con zonas, ocupación, niveles y leyenda](imagenes/us-09/01-mapa.png)

*Figura 4.1. Vista de Cámara con datos de ejemplo. Las cantidades y alertas pueden cambiar según el inventario y la hora de consulta.*

### 4.2. Leer la ocupación y las zonas

En el encabezado, **21/45 pallets** significa que se muestran 21 pallets en cámara frente a una capacidad de referencia de 45. Si aparece además **15 posiciones ocupadas**, varias de esas posiciones contienen más de un pallet apilado. Los números de este ejemplo no son valores que deban repetirse en tu bodega.

La grilla muestra solo pallets en estado **En Cámara**. Un pallet **En Camión**, despachado o en otra ubicación no aparece como ocupación de esta cámara. Una celda sin pallet visible no demuestra por sí sola que el espacio físico esté disponible: contrasta la información con la operación real.

| Zona visible | Cómo reconocerla |
|---|---|
| Zona Latas | Filas A, B y C; posiciones 1, 2 y 3. Los pallets se muestran con el dibujo de una lata. |
| Zona Barriles | Filas A, B y C, con niveles N1, N2, etc. cuando hay varios pallets. El encabezado visual numera sus tres columnas como 1, 2 y 3, mientras la leyenda general las identifica como 4, 5 y 6. |
| Zona Extra | Sector separado con posiciones A2 y A3 y el **Estante de Lupulos**, que está bloqueado para ingresar pallets. No confundas estos rótulos con A2 y A3 de Zona Latas. |

Para identificar una posición, menciona **zona, fila, columna visible y nivel**. Por ejemplo: «Zona Barriles, fila A, segunda columna, N2». Esa segunda columna corresponde a la columna general 5. Verifica también el código de lote antes de actuar.

**Resultado esperado:** distingues cantidad de pallets de posiciones ocupadas y reconoces el sector correcto en la figura 4.1.

### 4.3. Interpretar colores y niveles

| Señal | Significado |
|---|---|
| Azul | Lager |
| Verde | IPA |
| Ámbar o amarillo | Ámbar |
| Morado | Stout |
| Triángulo rojo | Alerta **Crítico** |
| Reloj naranja | Alerta **Preventivo** |
| N1, N2, N3, N4 | Nivel del pallet dentro de una posición apilada; N1 es la base. |

El **color identifica la variedad**; el **icono indica una alerta**. No interpretes verde como una autorización para mover o despachar: también es el color de IPA. Confirma el estilo y el estado abriendo el detalle.

En una torre, cada nivel visible tiene su propio lote y puede tener una variedad o alerta diferente. Toca el nivel que quieres consultar, no solo la posición completa. Las posiciones no tienen necesariamente la misma cantidad de niveles disponibles.

**Resultado esperado:** localizas un pallet por lote y nivel utilizando el mapa y la leyenda de la figura 4.1.

### 4.4. Consultar el detalle de un pallet

1. En modo de consulta normal, toca un pallet ocupado. Si hay varios apilados, toca directamente el nivel deseado.
2. Se abre el panel **Detalles del pallet**.
3. Revisa **ID Lote**, **Estilo**, **Cantidad**, **Estado**, **Envase** y **Fecha de Envasado**. En la parte superior aparece el indicador de alerta y tiempo restante.
4. Cierra el panel con la **X** de su esquina superior para volver al mapa.

En el ejemplo se toca **N2** de la segunda columna de Zona Barriles, fila A: se abre el lote **26-003**, de estilo **IPA**, con **48 cajas**, envase **Barril** y estado **En Cámara**.

**Resultado esperado:** el panel muestra por separado **ID Pallet** e **ID Lote**. Comprueba el ID Pallet antes de editar cuando varios pallets comparten lote. Consultar y cerrar el detalle no cambia su ubicación ni su estado.

![Figura 4.2. Detalle del lote 26-003 seleccionado en N2](imagenes/us-09/02-detalle.png)

*Figura 4.2. Consulta de un nivel específico de la torre. La fecha y la alerta son datos mostrados por la versión probada; su cálculo tiene las limitaciones indicadas en el anexo.*

El detalle también puede mostrar acciones como **Registrar Despacho** o un campo de nota. No necesitas usarlos para consultar el lote. Si quieres registrar un pallet nuevo, sigue el [capítulo de ingresos](#ingresos).

### 4.5. Consultar con Calidad y actualizar la información

Con una cuenta de Calidad, abre **Vista de Cámara** y toca el pallet del mismo modo. No necesitas cambiar el selector de perfil para consultar los datos.

Aunque la pantalla dice «Vista en tiempo real», no uses esa frase como garantía de actualización instantánea. Si acabas de registrar una operación y no ves el resultado esperado, vuelve a consultar la vista. Si recargas la página y desaparecen el menú o los paneles, vuelve a iniciar sesión como se explica en [problemas de acceso](#acceso).

**Resultado esperado:** Calidad puede leer la ocupación y los detalles. Con HU-12 también puede editar y reorganizar; consulta la sección 4.8.

![Figura 4.3. Vista de Cámara desde una cuenta de Calidad](imagenes/us-09/03-calidad.png)

*Figura 4.3. Captura histórica anterior a HU-12: en esa versión no aparecía Reorganizar para Calidad.*

### 4.6. Si algo no coincide

| Situación | Qué hacer |
|---|---|
| No aparece un lote | Comprueba su estado y ubicación. Esta grilla muestra solo lo registrado En Cámara en Bodega 1. |
| El mapa aparece vacío o con cero pallets inesperadamente | Espera la carga y vuelve a consultar. Si continúa, informa al responsable: esta versión puede mostrar una grilla vacía cuando falla la consulta. No concluyas que la bodega está vacía. |
| Al tocar el pallet se selecciona para moverlo | Estás en **Reorganizar**. Sal de ese modo antes de consultar. Si aparece la confirmación de cambios pendientes y no deseas conservarlos, pulsa **Descartar cambios**. **Cancelar** vuelve a la vista de reorganización sin guardar ni descartar. |
| El detalle no abre después de recargar | Vuelve a iniciar sesión y entra a la vista desde el menú. |
| El número de columna no coincide con otra pantalla | Identifica zona, fila, columna y lote. En Barriles, las columnas visibles 1–3 corresponden a las generales 4–6. |
| No reconoces un Petainer | No te guíes solo por la imagen: la versión actual no distingue su dibujo del de un barril. Consulta el texto de Envase y confirma con el responsable. |
| La fecha o la alerta parece incorrecta | Informa al responsable y contrasta la fecha del lote antes de tomar decisiones. No modifiques el inventario solo para hacer coincidir el indicador. |

**Reorganización:** la sección 4.8 describe el guardado y descarte implementados en HU-12. Una previsualización solo pasa a estar guardada después de aceptar la confirmación y recibir el resultado correcto.

<a id="cambio-t-01"></a>

### 4.7. Cambio solicitado para la distribución — T-01

La tarjeta [T-01 de «Sugerencias Listas»](https://trello.com/c/61GGClsn) recoge una modificación solicitada en la revisión del Sprint 1 para **HU-06 — Gemelo Digital 2D**. Se refiere **solo a la primera columna de Zona Barriles**: el cliente pidió que tuviera cuatro filas y que pudiera albergar una sección para pallets de latas, propuesta como un sector aparte similar al prepicado. La sugerencia de ubicación de **HU-05** deberá respetar esa zona cuando se defina e implemente.

| Aspecto | Mapa documentado en la figura 4.1 | Solicitud T-01 |
|---|---|---|
| Primera columna de Barriles | Tres filas: A4, B4 y C4. | Cuatro filas en esa columna. |
| Latas en esa columna | No se ubican en ese sector del mapa documentado. | Incorporar una sección que admita pallets de latas. |
| Otras columnas de Barriles | Mantienen la distribución descrita en este capítulo. | No se pidió añadirles una cuarta fila ni una sección para latas. |

**Actualización en Sprint 2 (HU-05 y HU-15):** la distribución definitiva quedó implementada en el mapa oficial con coordenadas unificadas **A1–D6** y capacidad total de **47 lugares** (`37` para barriles): la columna central (`A4–D4`) opera con 4 filas (`A4`: 4 niveles, `B4`: 3, `C4`: 2 y `D4`: 2) y admite latas en emergencia desde la puerta hacia adentro (`D3 → D4 → C4 → B4 → A4`, ocupando nivel 1 sin nada encima). Consulta el detalle completo en el [capítulo 9 (HU-05 y HU-15)](#organizacion-camara).

---

<a id="editar-reorganizar"></a>

### 4.8. Editar y reorganizar pallets — HU-12

#### Antes de comenzar

Inicia sesión como **Jefe de Planta** o **Encargado de calidad**. El pallet debe estar disponible
en Cámara de frío, Patio o Bodega 2. La edición y la baja de los pallets de Patio se explican en la [sección 4.10 (HU-09)](#ingresos-patio). Comprueba siempre su **ID de pallet**: distintos
pallets pueden compartir el mismo ID de lote.

#### Abrir y completar la edición

1. En Cámara, pulsa el pallet para abrir **Detalles del pallet** y selecciona **Editar pallet**.
2. En Patio o Bodega 2, pulsa el **lápiz** de la fila correspondiente.
3. Comprueba el código de lote que aparece en **Editar pallet (ID del lote)** y el **ID Pallet** del detalle o la fila.
4. Selecciona **Solo pallet #…** para corregir uno o **Todo el lote** para aplicar los mismos valores a todos los pallets disponibles del lote. La segunda opción indica cuántos pallets afectará.
5. Corrige los campos necesarios:

| Campo | Qué puedes cambiar |
|---|---|
| Cerveza | En **Todo el lote**, selecciona un tipo activo para todos sus pallets. No se cambia desde **Solo pallet**. |
| Envase | Selecciona un tipo activo y compatible con la posición que ocupa. |
| Cantidad | Un número entero entre 1 y el máximo del envase elegido (Caja Latas 72, Barril Euro 16, Barril Slim 14, Petainer 9). |
| Fecha de envase | Se puede corregir por pallet, o aplicar una misma fecha a todo el lote; no se permiten fechas futuras. El vencimiento se ajusta por la misma cantidad de días. |
| Vencimiento | No aparece como campo de edición. Al corregir la cerveza del lote, se recalcula según la fecha de envase de cada pallet y la vida útil de la cerveza seleccionada. |
| Nota de calidad | Observación opcional, de hasta 1000 caracteres. En **Todo el lote**, se agrega a cada pallet. |

**Alcance:** un lote tiene una sola cerveza. **Solo pallet** conserva esa cerveza
y cambia únicamente los datos propios del pallet seleccionado. **Todo el lote**
establece los valores del formulario en todos sus pallets, incluso si antes
tenían cantidades, envases o fechas diferentes. Esta opción solo está disponible
cuando todos los pallets del lote están en Cámara, Patio o Bodega 2. Los pallets
del mismo lote pueden tener fechas de envase distintas. El ID del lote
se modifica ni aparece como campo del formulario. El estado y la ubicación se conservan; los
movimientos dentro de cámara se realizan con **Reorganizar**. Las imágenes siguen
sin guardarse.

#### Confirmar o cancelar

1. Pulsa **Guardar cambios**. Se cierra el formulario y se abre una ventana de confirmación independiente.
2. Revisa si la confirmación indica **pallet #…** o **todos los pallets del lote**, junto con los valores que se aplicarán.
3. Pulsa **Aceptar** para guardar o **Cancelar** para volver al formulario sin perder lo escrito.
4. Espera el mensaje de guardado y revisa la tabla o el detalle actualizado. Cerrar el formulario sin aceptar no aplica cambios.

#### Devolver un pallet a Patio

En la cámara, abre el detalle del pallet, pulsa **Volver a Patio** y revisa el ID y el lote. Selecciona **Aceptar** para confirmar o **Cancelar** para mantenerlo en cámara. El traslado conserva sus notas y registra el movimiento; si estaba en una torre, los niveles restantes se ordenan.

#### Consultar detalles y agregar una nota en Patio o Bodega 2

En la tabla de la ubicación, pulsa el icono de ojo de la fila. El panel muestra el pallet, sus fechas de envasado y vencimiento, y el indicador Óptimo, Preventivo o Crítico calculado con los mismos criterios que Cámara. Para registrar una observación, pulsa **Agregar nota de calidad**, escribe el texto y selecciona **Guardar nueva nota**. La nota aparece en el historial del pallet. Cierra el detalle con la **X** o la tecla **Esc**.

#### Eliminar un pallet en Patio

En Patio, busca la fila y pulsa el icono de papelera de **Eliminar**. Revisa el ID y el lote y confirma con **Aceptar**, o pulsa **Cancelar**. La eliminación es una **baja lógica**: el pallet queda en estado **ELIMINADO**, deja de aparecer en el inventario y libera su lugar, pero no se borra del sistema. Se conservan el lote, sus notas, sus alertas y todo su historial. Es definitiva: no hay forma de restaurarlo (ver [HU-09](#ingresos-patio)).

#### Reorganizar la cámara (botón «Mover pallets») y advertencias en vivo (HU-12 y HU-13)

> **Barra superior de Vista de Cámara:** los botones de acción tienen colores diferenciados para evitar confusiones: **Organizar cámara** (ámbar), **TRASPASOS** (violeta, según permiso) y **Mover pallets** (azul). Además, el mapa 2D usa una distribución compacta (con mayor espacio visual para la columna central y la zona de barriles) y la posición **D4** respeta el máximo oficial de **2 niveles**.

1. En **Vista de Cámara**, pulsa **Mover pallets** (botón azul).
2. Arrastra un pallet a un destino habilitado, o pulsa primero el pallet y después la celda destino.
3. **Si el movimiento incumple una regla física (pop-up «Movimiento no permitido»):** cuando intentas dejar un pallet en una celda incompatible o saturada (por ejemplo, una posición bloqueada `D1`/`D5`/`D6`, una torre que ya alcanzó su tope de niveles como `D4` = 2 o barriles `4/4`, intentar apilar algo encima de una lata o de un **Petainer**, o llevar latas a zona exclusiva de barriles), se abre una ventana emergente explicando exactamente el motivo y cómo resolverlo.
4. **Si el movimiento rompe el orden FIFO/FEFO (pop-up HU-13):** cuando apilas un pallet encima de otro que debería salir antes por vencimiento (misma celda, nivel inferior), se abre una ventana emergente modal indicando el pallet movido, los pallets que quedarían bloqueados debajo y sus fechas:
   - **Cancelar** (foco por defecto o tecla `Esc`): cancela solo ese traslado sin perder los demás cambios pendientes.
   - **Mover de todos modos:** aplica el traslado a la previsualización y, al guardar, deja constancia en auditoría (`MOVER_FUERA_FIFO`).
5. Revisa la previsualización y pulsa el botón verde **Guardar cambios**, revisa el resumen y pulsa **Aceptar**.
6. Si intentas **Salir de Mover pallets** o cambiar de sección con movimientos pendientes, elige:
   - **Cancelar:** continuar moviendo pallets sin guardar ni descartar.
   - **Descartar cambios:** eliminar la previsualización y salir.
   - **Aceptar:** guardar los movimientos y salir.

**Resultado esperado:** el sistema conserva toda la reorganización confirmada de forma atómica. Si un movimiento falla o alguien cambió la cámara mientras trabajabas, no se confirma un guardado parcial.

#### Resolver problemas

| Situación | Qué hacer |
|---|---|
| El pallet cambió mientras lo editabas | Cierra y abre nuevamente la edición; revisa los datos actuales antes de repetir la corrección. |
| El envase no corresponde a la posición | Reorganiza primero a una zona compatible; no fuerces un envase en una zona exclusiva de otro tipo. |
| El apilamiento no permite el cambio | Respeta la capacidad y evita mezclar latas con pallets apilados. |
| El formulario muestra un error | Corrige el campo indicado; los datos introducidos permanecen disponibles. |
| No aparece Editar o Reorganizar | Comprueba que tu cuenta activa corresponda a Jefe de Planta o Encargado de calidad. |

**Comprobación (26-10-2026):** pruebas MySQL de edición individual y masiva,
aislamiento de los cambios individuales, corrección de la cerveza en todo el lote,
rechazo de revisiones desactualizadas y reglas de cámara; comprobación de tipos del frontend. Las
pruebas de guardado y reorganización revierten todos sus datos temporales.

<a id="detalle-lote"></a>

### 4.9. Historial del pallet, pallets del lote y búsqueda de lote — HU-08

Esta sección explica cómo revisar qué le ha pasado a un pallet, qué otros pallets tiene su lote y cómo encontrar un lote en el mapa sin perder de vista el resto de la cámara. Todos los cargos pueden usar estas funciones.

#### Antes de comenzar

- Ten una sesión iniciada con cualquier cargo.
- Entra a **Vista de Cámara** desde el menú lateral y espera a que cargue el mapa.
- Si estás en **Reorganizar**, sal de ese modo: mientras reorganizas no se abre el detalle ni se resalta la búsqueda.

#### Revisar el historial de un pallet

1. Toca el pallet en el mapa. Si está en una torre, toca el nivel que quieres revisar.
2. En el panel de detalle, baja hasta **Historial de movimientos**.
3. Lee los eventos de arriba hacia abajo: el primero es el más reciente. Cada evento muestra qué pasó, la fecha y hora, quién lo hizo y la cantidad.

| Evento | Qué significa |
|---|---|
| Ingreso registrado en Patio / en una posición | Cuándo y quién registró el pallet |
| Movimiento desde … hacia … | Un cambio de posición, por ejemplo al reorganizar la cámara |
| Corrección de pallet … | Una edición; muestra el valor anterior y el nuevo (por ejemplo, `Cantidad: 16 → 14`) |
| Despacho hacia … | La salida del pallet |

Si el pallet no tiene eventos, verás **Sin movimientos registrados.** Eso no es un error.

**Resultado esperado:** reconoces cuándo entró el pallet, si se movió o corrigió, y quién lo hizo.

#### Revisar los pallets del mismo lote

1. Con el detalle abierto, revisa la sección **Pallets del lote (N)**. N es la cantidad de pallets del lote.
2. Cada pallet muestra su número, su estado, su posición y su cantidad. El que estás viendo dice **este pallet**.
3. Para abrir otro pallet del lote que esté en la cámara, tócalo en la lista. El panel cambia a ese pallet.

La lista incluye los pallets del lote que están en Patio, En Cámara, En Camión o despachados. Los pallets eliminados no aparecen y no cuentan en el total. Desde la lista solo se abren los pallets que están en esta cámara: los demás se muestran como referencia.

El detalle de un pallet en Patio o Bodega 2 también muestra el historial y los pallets del lote.

**Resultado esperado:** sabes dónde está cada pallet del lote sin buscarlo uno por uno.

#### Buscar un lote en la cámara

1. Sobre el mapa, en **Buscar lote en esta cámara**, escribe el código del lote, por ejemplo `26-245`.
2. Mientras escribes, aparece una lista con los lotes de la cámara que contienen ese texto. Puedes elegir uno de la lista.
3. Pulsa **Buscar** o la tecla Enter.
4. Revisa el mapa: los pallets del lote quedan resaltados y el resto se ve atenuado, pero sigue visible. La vista se desplaza hasta los pallets encontrados.
5. Lee el mensaje bajo el buscador. Por ejemplo, **Lote 26-245: 2 pallets encontrados**, junto al estilo de la cerveza.

Puedes escribir solo una parte del código, por ejemplo `24`. En ese caso se resaltan todos los lotes que lo contienen y el mensaje dice cuántos son, por ejemplo **3 lotes con «24»**. Las mayúsculas y los espacios al inicio o al final no cambian el resultado. Si escribes un código completo, solo se resalta ese lote: `26-245` no resalta `26-2450`.

**Resultado esperado:** encuentras todos los pallets del lote en la cámara, incluidos los que están apilados.

#### Limpiar la búsqueda

Pulsa **Limpiar**. El mapa vuelve a verse normal, el campo queda vacío y el mensaje vuelve a decir «Busca un lote para resaltar sus pallets sin ocultar los demás.».

#### Si algo no funciona

| Situación | Qué hacer |
|---|---|
| «No hay pallets con «X» en esta cámara.» | El lote no existe o no tiene pallets en esta cámara (por ejemplo, está solo en Patio). Búscalo en **Inventario**, donde se ven las tres ubicaciones. |
| El botón **Buscar** no se puede pulsar | El campo está vacío o tiene solo espacios. Escribe un código. |
| «La búsqueda no está disponible hasta cargar los datos.» | El mapa no ha cargado. Espera o pulsa **Reintentar carga**. |
| El historial muestra un mensaje de error | Pulsa **Reintentar** en esa sección. Si sigue fallando, avisa al responsable. |
| No puedo abrir un pallet de la lista del lote | Solo se abren los pallets que están en esta cámara. Para los de Patio o Bodega 2, ve a esa vista o a **Inventario**. |

---

<a id="ingresos-patio"></a>

### 4.10. Gestionar ingresos del Patio — HU-09

Esta sección explica cómo registrar, corregir y dar de baja los pallets que están en **Patio**, antes de ubicarlos en la cámara. Corresponde a la historia [HU-09 — Gestión de ingresos del Patio](https://trello.com/c/GAUx9npO).

#### Antes de comenzar

Entra a **Patio** desde el menú lateral. Lo que puedes hacer depende de tu cargo:

| Cargo | Registrar un ingreso | Editar | Eliminar |
|---|---|---|---|
| Jefe de Planta | Sí | Sí | Sí |
| Encargado de calidad | Sí | Sí | Sí |
| Operario/Ayudante | Sí | No | No |
| Personal de reparto | Sí | No | No |

Si tu cargo no puede editar ni eliminar, no verás esos botones en la tabla.

El máximo de elementos por pallet depende del envase. Lo guarda el sistema y lo configura el Jefe de Planta en **Configuración**:

| Envase | Máximo por pallet (valor inicial) |
|---|---|
| Caja Latas | 72 |
| Barril Euro | 16 |
| Barril Slim | 14 |
| Petainer | 9 |

Solo existe el ingreso manual: no hay carga de archivos.

#### Registrar un ingreso

1. En **Patio**, pulsa **Nuevo ingreso**.
2. Elige **Un pallet** o **Varios pallets**, el estilo de cerveza y el envase. Cada envase muestra su máximo por pallet.
3. Completa el **ID de lote** con el formato **AA-001 a AA-999** (por ejemplo, 26-912). El año (AA) lo escribes tú, por ejemplo `25-001` para un lote envasado el año anterior e ingresado en enero. Luego completa la **fecha de envasado** (hoy o una fecha anterior), la **cantidad** y, si corresponde, la **nota de calidad** de hasta 1.000 caracteres.
4. Pulsa **Confirmar ingresos**. Aparece «N pallet(s) registrado(s) en Patio.» y las filas nuevas en la tabla, en estado **En patio**.

El procedimiento completo del formulario está en la [sección 3.7](#ingreso-masivo).

#### Corregir un pallet o un lote

Solo con cargo de edición (Jefe de Planta o Encargado de calidad).

1. En la fila del pallet, pulsa el **lápiz** de **Editar**.
2. Elige el alcance: **Solo este pallet** o **Todo el lote** (indica cuántos pallets afecta). Los campos aparecen después de elegir.
3. Corrige lo necesario:
   - **Envase** y **cantidad**: la cantidad va de 1 al máximo del envase elegido. Si cambias el envase, el límite cambia con él.
   - **Fecha de envase**: no puede ser futura. El vencimiento se ajusta.
   - **Cerveza**: solo aparece en **Todo el lote**, para corregir un ingreso masivo mal hecho.
4. Pulsa **Guardar cambios** y confirma con **Aceptar**. Aparece el aviso de guardado arriba a la derecha y se va a los cuatro segundos.

El ID del pallet, el lote, la ubicación, el estado y la fecha de ingreso no cambian.

#### Corregir una nota existente

En **Editar** aparecen las notas de calidad que ya tiene el pallet. Corrige el texto (de 1 a 1.000 caracteres) y guarda. La nota anterior queda guardada en la auditoría y las notas de otros pallets no se modifican. En **Editar** no se agregan notas nuevas: para eso usa **Detalles** y **Agregar nota de calidad**.

#### Si otra persona edita al mismo tiempo

Si alguien guardó un cambio en el mismo pallet (o en la misma nota) mientras tú editabas, al guardar aparece en rojo: «El pallet cambió mientras lo editabas. Cierra y vuelve a abrir la edición para revisar los datos actuales.». No se aplica ningún cambio. Cierra el formulario, ábrelo de nuevo, revisa los datos nuevos y repite la corrección si aún hace falta.

#### Eliminar un pallet de Patio

1. En la fila del pallet, pulsa la **papelera** de **Eliminar**.
2. Lee la confirmación «¿Seguro que quieres eliminar el pallet #N del lote …?» y pulsa **Aceptar** (o **Cancelar** para dejar todo igual).
3. Aparece «Pallet marcado como Eliminado.» y la fila desaparece.

**Qué significa:** el pallet pasa a **ELIMINADO**. Deja de aparecer en Patio, en Inventario y en la edición de lote, y su lugar queda libre, pero **no se borra del sistema**. Se conservan su lote, sus notas, sus alertas y su historial. La baja aparece **una sola vez** como **Eliminación** en **Ingresos y Despachos** y **no cuenta como despacho**. La eliminación es definitiva: no se puede deshacer.

#### Si algo no funciona

| Lo que ves | Qué hacer |
|---|---|
| No aparecen **Editar** ni **Eliminar** | Tu cargo no los tiene. Pide la corrección a un Encargado de calidad o al Jefe de Planta. |
| «La cantidad debe estar entre 1 y N para (envase).» | Ingresa una cantidad dentro del máximo del envase elegido. |
| «La fecha de envase no puede ser futura.» | Elige hoy o una fecha anterior. |
| «La nota puede tener hasta 1000 caracteres.» | Acorta la nota. |
| «El ID de lote debe tener el formato AA-001 a AA-999, con un año que no sea futuro.» | Escribe el código con dos dígitos de año, un guion y tres dígitos (001 a 999), por ejemplo 26-912. El año lo escribes tú. |
| «El pallet cambió mientras lo editabas…» | Cierra y abre la edición de nuevo (ver arriba). |
| «Solo puedes editar pallets disponibles en Cámara, Patio o Bodega 2.» | El pallet ya no está disponible (por ejemplo, fue eliminado). |
| Error al guardar o al eliminar | No se pierde ni cambia nada. Revisa la conexión y repite la acción; si persiste, avisa al responsable. |

**Control del documento:** instrucciones contrastadas con el código de HU-09 al 10-12-2026 (backend `d737eef`, frontend `a3976f4`) y con la ejecución de QA descrita en el [anexo 10.10](#validacion-hu-09).

---

<a id="despachos"></a>

## 5. Despacho de pallets (1 y varios) — HU-11

Este capítulo explica cómo registrar la salida de pallets de **Lata** y **Barril**, revisar la prioridad de salida y comprobar la actualización de la cámara. Corresponde a [HU-11 — Despacho de pallets (1 y varios) (5 SP)](https://trello.com/c/3jhBa3jN), dirigida al **Personal de Reparto** y al **Jefe de Planta**.

### 5.1. Antes de comenzar

Inicia sesión con tu cuenta activa siguiendo el [capítulo de acceso](#acceso). Confirma qué pallets saldrán y ten a mano el camión, cliente o pedido de destino. Comprueba el lote, envase, cantidad y ubicación física antes de registrar la salida.

**Despacho individual completo o parcial:** indica una cantidad entera entre 1 y el saldo disponible. El formulario muestra cuánto quedará en cámara. Si despachas una parte, el pallet conserva su identificador, estado En Cámara, ubicación y nivel; el historial registra solo la cantidad enviada. Cada despacho múltiple sigue enviando pallets completos y utiliza un único destino para todos sus pallets.

> **Estado de salida completa en esta versión:** al enviar todo el saldo, el sistema registra **En Camión**, libera la ubicación de cámara y conserva el registro del pallet. No equivale a confirmar entrega al cliente. Aunque la historia solicita `DESPACHADO`, la implementación actual guarda `EN_CAMION`; no busques un cambio automático a Entregado o Despachado.

Las capturas se tomaron de la interfaz local con **datos ficticios y respuestas simuladas**, sin modificar inventario real. El recorrido visual se realizó con Jefe de Planta. Las opciones del Personal de Reparto se contrastaron en código; no se certificó un despacho real con ese perfil.

Utilizaremos estos pallets de demostración, todos inicialmente **En Cámara**:

| Lote | Estilo | Envase | Cantidad mostrada | Posición inicial | Uso en el ejemplo |
|---|---|---|---:|---|---|
| 26-901 | Lager | Lata | 48 | A1 · Nivel 1 | Despacho individual a Pedido DEMO-18 · Ruta Sur. |
| 26-902 | Lager | Lata | 36 | A2 · Nivel 1 | Despacho múltiple a Pedido DEMO-19 · Ruta Norte. |
| 26-903 | Lager | Lata | 48 | A3 · Nivel 1 | Despacho múltiple; existen Lager más antiguos. |
| 26-904 | IPA | Barril | 12 | A4 · Nivel 1 | Despacho múltiple junto con las latas. |
| 26-905 | Stout | Barril | 12 | A4 · Nivel 2 | Permanece en cámara; permite ilustrar la actualización de niveles. |

Las posiciones A4 de los formularios corresponden a la primera columna visible de Zona Barriles; consulta la explicación de zonas del [mapa de Bodega 1](#bodega-1). La interfaz individual y el historial usan la etiqueta «cajas» también para Barril: confirma la unidad operativa con el responsable y no conviertas cantidades por tu cuenta.

**Resultado esperado:** reconoces los pallets autorizados para la salida y su destino. Los códigos, fechas y cantidades de las imágenes solo sirven para explicar el procedimiento.

### 5.2. Localizar pallets y revisar la prioridad

1. En el menú lateral, selecciona **Alertas FIFO**. Si el menú muestra solo iconos, despliega sus nombres con la flecha del borde.
2. Revisa las pestañas **Todos**, **Crítico**, **Preventivo** y **Óptimo**. Para preparar una salida con varios pallets, comienza en **Todos**.
3. Identifica cada tarjeta por su **lote**, **estilo**, **posición**, **fecha de envasado** y estado **En Cámara**. Desplázate hacia abajo para ver todos los registros.
4. Si necesitas comprobar su ubicación, pulsa **Ver en Cámara** y consulta el detalle del pallet. En una torre verifica también el nivel.

**Resultado esperado:** encuentras el pallet correcto y reconoces si hay otros que deberían salir primero. Alertas FIFO muestra únicamente los pallets En Cámara; un pallet ya retirado de esta cámara no debe volver a seleccionarse para la misma salida.

![Figura 5.1. Alertas FIFO con prioridades, despacho individual y botón Seleccionar](imagenes/us-18/01-alertas.png)

*Figura 5.1. Inicio del ejemplo con cinco pallets. Parte del listado queda más abajo; desplázate para verlo completo.*

**Cómo interpretar la prioridad:** FIFO significa dar salida primero a lo más antiguo; FEFO, a lo que vence primero. Alertas FIFO ordena primero por vencimiento, después por fecha de ingreso del pallet y, si ambas fechas coinciden, por identificador numérico ascendente. Además, al despachar, avisa si quedan pallets del mismo estilo con fecha de envasado anterior. Los indicadores dependen de las fechas y límites de esta versión: contrástalos con la información real del lote. Un color Óptimo no sustituye esa comprobación y un aviso Crítico no es una autorización de despacho.

También puedes abrir el despacho individual desde **Inventario**: busca el lote, filtra **En Cámara** y utiliza **Por Vencimiento** o **Por Fecha** para revisar el orden. En computador, pasa el puntero por la fila y pulsa el icono del camión **Despachar**; en móvil aparece un botón con ese nombre. Otra entrada es **Vista de Cámara → pallet → Registrar Despacho**. Las tres entradas abren el mismo formulario individual.

### 5.3. Despachar un pallet

1. En **Alertas FIFO**, pulsa **Despachar** en la tarjeta del lote que corresponda.
2. Se abre **Registrar Despacho**, con el subtítulo **Salida de pallet hacia camión**.
3. Revisa el lote, estilo, saldo disponible, posición y fecha de envasado. En **Cantidad a despachar**, deja el saldo completo o ingresa una parte; comprueba el **Saldo en cámara** mostrado. Se rechazan cantidades cero, negativas, decimales o mayores al saldo. Si elegiste otro pallet, pulsa **Cancelar** y vuelve a seleccionarlo.
4. Completa **Destino / Pedido**, obligatorio, con el camión, cliente o pedido. Admite hasta **150 caracteres**; un campo vacío o compuesto solo por espacios no habilita el envío.
5. Para el despacho individual del ejemplo, selecciona **26-901** y escribe **Pedido DEMO-18 · Ruta Sur**.
6. Pulsa **Confirmar Despacho** una sola vez. Si aparece una advertencia FIFO, sigue la sección siguiente. Durante el guardado se muestra **Guardando…** y no se permite cerrar el formulario.
7. Espera a que cierre el formulario y aparezca la notificación **Despacho registrado**. Comprueba que el pallet conserva el saldo restante en Alertas FIFO o deja de estar disponible si enviaste todo, y realiza las verificaciones de la [sección de resultados](#resultado-despacho).

**Resultado esperado:** se registra una salida por la cantidad indicada con su destino. Por ejemplo, enviar 4 de 10 deja 6 en la misma posición; intentar después 7 o 0 no cambia el saldo ni agrega movimientos. No vuelvas a enviarla si la confirmación demora: consulta primero el resultado.

![Figura 5.2. Formulario individual con destino vacío](imagenes/us-18/02-individual.png)

*Figura 5.2. Ejemplo con 26-903: Confirmar Despacho está deshabilitado y se anticipa una advertencia FIFO. Abrir el formulario no registra ninguna salida.*

![Figura 5.3. Pallet 26-901 y destino listos para confirmar](imagenes/us-18/04-destino.png)

*Figura 5.3. Ejemplo individual que respeta el orden de antigüedad de los Lager.*

### 5.4. Atender una advertencia FIFO individual

Si intentas despachar un pallet y quedan otros más antiguos del **mismo estilo** en cámara, aparece **Despacho fuera de orden FIFO**. Por ejemplo, al elegir 26-903 antes de despachar los otros Lager, se muestran 26-901 y 26-902.

1. Lee la lista de lotes anteriores y la **Sugerencia FIFO**.
2. Para respetar el orden, pulsa **Cancelar** en la advertencia. Esto vuelve al formulario individual; no registra el despacho.
3. Pulsa **Cancelar** en el formulario para regresar al listado y selecciona el lote sugerido. En el ejemplo, **26-901**.
4. Si la operación requiere una excepción, revísala con el responsable antes de utilizar **Despachar de todos modos**. Ese botón envía el despacho del pallet elegido; no cambia automáticamente la selección al lote sugerido.

**Resultado esperado:** priorizas el lote anterior o continúas conscientemente con una excepción acordada. La pantalla actual no pide un motivo escrito; no interpretes el botón como registro de una justificación o aprobación formal.

![Figura 5.4. Advertencia de despacho fuera de orden FIFO](imagenes/us-18/03-fifo.png)

*Figura 5.4. Se recomienda 26-901 antes de 26-903. Cancelar permite revisar la selección sin despachar.*

### 5.5. Seleccionar varios pallets

1. En **Alertas FIFO**, elige **Todos** y pulsa **Seleccionar**, arriba a la derecha.
2. Marca las casillas de los pallets que compartirán destino. Puedes combinar **Lata** y **Barril**.
3. Revisa el número del botón inferior **Despachar N**. Puedes desmarcar una casilla para retirar ese pallet; con cero seleccionados, el botón permanece deshabilitado.
4. Antes de continuar, revisa todas las selecciones. Cambiar de pestaña de prioridad no borra las casillas marcadas en las otras pestañas.
5. Pulsa **Despachar N** para abrir el resumen. Esto todavía no guarda la salida.

**Resultado esperado:** el resumen contiene exactamente los pallets que quieres enviar. No confundas **lotes** con **pallets**: puede haber varios pallets del mismo lote. El encabezado cuenta lotes distintos y el subtítulo indica el total de pallets seleccionados.

![Figura 5.5. Selección de dos pallets desde Alertas FIFO](imagenes/us-18/05-seleccion.png)

*Figura 5.5. 26-903 y 26-904 seleccionados. Esta selección deja fuera al Lager 26-902 y generará una advertencia.*

**Cancelar la selección:** pulsa **Cancelar** en la barra inferior. Saldrás del modo de selección y se quitarán todas las marcas. No se registra ninguna salida.

### 5.6. Revisar y confirmar el despacho múltiple

1. En **¿Seguro que quieres despachar…?**, revisa cada tarjeta: **lote, estilo, Pallet #, envase, cantidad, fila, nivel, fecha de envasado, tiempo restante y estado**. Desplázate dentro del cuadro si no ves todos los datos.
2. Completa **Destino / Pedido**. Es obligatorio, admite hasta 150 caracteres y se aplicará a todos los pallets de ese envío. Para el ejemplo múltiple, utiliza **Pedido DEMO-19 · Ruta Norte**.
3. Si aparece **Hay lotes más antiguos del mismo estilo sin seleccionar…**, revisa la selección. Para incluir los anteriores, pulsa **Cancelar**: el cuadro se cierra y se borran las marcas; vuelve a **Seleccionar** y elige los pallets correctos.
4. En el ejemplo, tras despachar 26-901 individualmente, selecciona **26-902, 26-903 y 26-904**. Así incluyes los dos Lager pendientes y el pallet de barriles IPA, sin omitir un Lager anterior.
5. Si existe una excepción acordada para dejar pallets anteriores, la casilla del aviso permite reconocerla. Sin marcarla, **Confirmar despacho** queda deshabilitado. No la marques simplemente para saltarte la revisión.
6. Pulsa **Confirmar despacho** una sola vez y espera **Guardando…**. Al terminar se cierra el cuadro, se limpia la selección y aparece una notificación con el número de pallets despachados y el destino.

**Resultado esperado:** todos los pallets seleccionados salen de la disponibilidad de cámara en la misma operación. El servidor valida el grupo completo antes de guardar: si alguno ya no está disponible, rechaza el despacho y no guarda salidas parciales de ese envío.

![Figura 5.6. Despacho múltiple con advertencia por omitir un lote anterior](imagenes/us-18/06-varios-fifo.png)

*Figura 5.6. La casilla sin marcar mantiene deshabilitada la confirmación aunque el destino esté completo.*

![Figura 5.7. Resumen de tres pallets de lata y barril con destino común](imagenes/us-18/07-varios.png)

*Figura 5.7. Selección corregida: 26-902, 26-903 y 26-904. Las cantidades corresponden a pallets completos.*

<a id="resultado-despacho"></a>

### 5.7. Verificar la salida, el espacio y el historial

1. En **Alertas FIFO**, comprueba que los pallets enviados ya no aparecen entre los disponibles.
2. En **Vista de Cámara**, verifica que las posiciones de latas retiradas quedan sin esos pallets. Si salieron pallets de una torre de barriles, los restantes se muestran en niveles consecutivos. La actualización del mapa no demuestra por sí sola que se hayan realizado los movimientos físicos.
3. En el ejemplo completo se despacharon cuatro pallets: 26-901 individualmente y 26-902, 26-903 y 26-904 en grupo. Solo permanece **26-905** en cámara, ahora en el nivel 1 de su posición de barriles. La ocupación del ejemplo queda en **1/45 pallets**.
4. Si eres **Jefe de Planta**, entra a **Ingresos y Despachos**, selecciona la fecha de la operación y pulsa **Despachos**. Comprueba lote, cantidad mostrada, destino, hora y usuario responsable. En un envío de varios pallets aparece un registro por cada pallet.
5. Si eres **Personal de Reparto** y no ves ese historial, solicita la comprobación al Jefe de Planta. Esa opción del menú está reservada a dicho perfil.
6. Para comprobar persistencia, vuelve a consultar la cámara y el historial. Si recargar deja la aplicación sin menú, entra de nuevo desde `/login`. **No repitas el despacho solo para comprobarlo.**

**Resultado esperado:** el mapa y el historial son coherentes con las salidas realizadas. La disponibilidad de cámara disminuye por los pallets retirados; esto no equivale a poner su cantidad en cero ni a borrar sus registros.

![Figura 5.8. Cámara después de las salidas del ejemplo](imagenes/us-18/09-resultado.png)

*Figura 5.8. Resultado ilustrativo con respuestas simuladas: posiciones de lata libres y 26-905 como único pallet restante.*

![Figura 5.9. Historial de los cuatro pallets despachados](imagenes/us-18/10-historial.png)

*Figura 5.9. Registros ficticios de una salida individual y una múltiple, filtrados por Despachos. El texto «Historial real» es una etiqueta de la aplicación; esta captura utiliza datos simulados.*

**Límites de la consulta:** el historial presenta los últimos 100 movimientos, filtrados por fecha; la ausencia de un registro antiguo no prueba que nunca se despachó. Inventario utiliza los datos de la cámara y un pallet cuya posición fue liberada puede dejar de aparecer allí, incluso al elegir En Camión. Usa el historial para verificar la salida y no tomes un contador En Tránsito en cero como prueba de que no hubo despachos.

### 5.8. Resolver problemas y cancelar

| Situación o mensaje | Qué hacer | Resultado esperado |
|---|---|---|
| Confirmar Despacho está deshabilitado | Completa Destino / Pedido con texto, no solo espacios. En el envío múltiple, revisa también la selección y el aviso FIFO. | El botón se habilita cuando se cumplen los requisitos. |
| No aparece Seleccionar | Comprueba que estás en Alertas FIFO y fuera del modo de selección. | Encuentras el acceso al despacho múltiple. |
| Seleccionar está deshabilitado o no hay tarjetas | Revisa la pestaña Todos y la carga de datos; no asumas que la cámara está vacía ante un problema de conexión. | Distingues falta de pallets disponibles de un fallo de consulta. |
| El resumen incluye más pallets de los visibles | Cambia a Todos y revisa las marcas; las selecciones persisten al cambiar de pestaña. Puedes cancelar y seleccionarlos nuevamente. | Envías únicamente los pallets correctos. |
| «Uno de los pallets seleccionados ya salió o no está en cámara… No se despachó ningún pallet» | Cancela el cuadro, actualiza la consulta y vuelve a seleccionar los disponibles. Otra operación puede haber cambiado el inventario. | El envío rechazado no genera salidas parciales. |
| «La cámara cambió durante la operación. Actualiza los datos y vuelve a intentarlo» | Consulta nuevamente los pallets y el historial antes de repetir. | Trabajas con el estado vigente y evitas duplicados. |
| «Indica un pallet válido y un destino de hasta 150 caracteres» o «Selecciona pallets distintos…» | Revisa el destino y vuelve a seleccionar desde el listado actual. El límite del envío múltiple es de 200 pallets. | Corriges los datos o divides la operación con el responsable. |
| «La cuenta no está activa» o token inválido/expirado | Inicia sesión nuevamente si corresponde; si la cuenta está inactiva, solicita revisión al responsable. | Recuperas el acceso con tu propia cuenta autorizada. |
| «No se encontró la cámara principal» o nivel no configurado | Informa al responsable técnico; no cambies posiciones físicas para evitar el mensaje. | Se revisa la configuración antes de continuar. |
| Error de conexión, guardado o espera prolongada | Comprueba cámara e historial antes de reenviar. Si no puedes confirmar el resultado, comunica lotes, destino, hora y mensaje al responsable. | Evitas registrar dos veces una salida dudosa. |
| La cantidad dice «cajas» para Barril o la fecha parece incorrecta | Contrasta la unidad y fecha con el lote real y solicita revisión. | No tomas decisiones basándote únicamente en esa etiqueta o alerta. |

![Figura 5.10. Error de disponibilidad en el despacho múltiple](imagenes/us-18/08-error.png)

*Figura 5.10. Mensaje simulado que reproduce el rechazo del servidor. Cancela y consulta el estado vigente antes de preparar otro envío.*

Antes de enviar, **Cancelar** cierra el formulario individual; en el múltiple también borra la selección. Cancelar la advertencia FIFO individual solo vuelve al formulario. **Después de guardar, Cancelar no deshace el despacho**: no hay una acción de reversión en estos formularios. Si registraste una salida incorrecta, comunica el caso al responsable y evita crear un ingreso duplicado para compensarla.

---

**Control del documento:** procedimientos contrastados con la interfaz y el código del 29-09-2026. Las diez capturas usan respuestas simuladas. Las pruebas de lógica, las diferencias con la historia y la revisión de comprensión pendiente se detallan en [Validación de HU-11](#validacion-hu-11).

---

<a id="alertas"></a>

## 6. Alertas (vencimiento, fuera de frío y stock) — HU-14

Este capítulo explica cómo supervisar todos los avisos operativos del sistema: la **prioridad de salida por vencimiento (FEFO/FIFO)** en Cámara, los **pallets fuera de frío en Patio** y las **alertas configurables de stock mínimo y máximo (en pallets)** por estilo, envase o ambos. Corresponde a [HU-14 — Alertas FEFO/FIFO y de vencimiento (5 SP)](https://trello.com/c/SLo6fs9N) junto con las reglas de stock de [HU-10](#configuracion), y sirve a cualquier cargo con el permiso **Ver cámara y alertas**.

### 6.1. Antes de comenzar

Inicia sesión con tu cuenta activa siguiendo el [capítulo de acceso](#acceso). Todas las alertas se calculan automáticamente en tiempo real a partir del inventario de **Cámara**, **Patio** y **Bodega 2** (con la zona horaria oficial `America/Santiago`).

**Qué tipos de alertas evalúa el sistema:**

1. **Vencimiento en Cámara (FEFO, regla fija):** clasifica los pallets en Cámara según sus días restantes hasta la fecha de vencimiento (fecha de envasado + vida útil del estilo).
2. **Fuera de frío en Patio (regla fija):** controla cuánto tiempo lleva un pallet en el Patio frente al límite de horas de su envase/estilo (12 h para latas; límite configurado en Configuración para barriles y especiales).
3. **Stock mínimo y máximo en pallets (configurable):** evalúa en vivo las reglas creadas en **Configuración → Tipos de alertas** (por estilo, envase, ambos o todo el inventario), sumando pallets en Cámara + Patio + equivalencia en pallets de las cajas en Bodega 2.

**Resultado esperado:** puedes entrar al **Panel principal** y a **Alertas** desde el menú lateral.

### 6.2. Ver el resumen en el Panel principal

1. En el menú lateral, entra a **Panel principal**.
2. En la fila superior de tarjetas compactas verás:
   - **Porcentaje Tipo Cerveza** (para Jefe de Planta, en formato compacto con gráfico de dona y leyenda de estilos) o **Capacidad de Cámara** (para los demás cargos).
   - **Alertas Activas:** suma las alertas críticas de vencimiento FIFO en Cámara y las alertas de stock mínimo/máximo disparadas (indicando el desglose, por ejemplo `2 FIFO · 7 de stock`).
   - **Stock en Tránsito:** cuenta los pallets actualmente en camión.
3. A la derecha del mapa compacto de la cámara, revisa la columna **Lotes Para Despachar**: muestra primero las mini-tarjetas de **avisos de stock** disparados (al tocarlas te llevan directo a **Alertas**) y debajo los lotes en Cámara en estado Crítico o Preventivo ordenados por prioridad de salida.

**Resultado esperado:** obtienes una visión rápida de la cámara, los lotes urgentes por despachar y cualquier quiebre o exceso de stock sin necesidad de desplazarte.

![Figura 6.1. Panel principal con la tarjeta de alertas críticas y la lista de lotes para despachar](imagenes/us-21/01-dashboard.png)

*Figura 6.1. Referencia histórica del Panel Principal (en la versión actual el encabezado de tarjetas es más compacto e integra alertas de stock en «Alertas Activas» y en la columna derecha).*

### 6.3. Consultar la pantalla Alertas

1. En el menú lateral, selecciona **Alertas** (icono de triángulo de advertencia).
2. Bajo el título **ALERTAS** y el subtítulo **«Nivel de riesgo por vencimiento, stock mínimo/máximo y pallets fuera de frío»**, verás:
   - **Chips de resumen superior:** conteo total de elementos en estado **crítico**, **preventivo**, **óptimo**, pallets **en patio (fuera de frío)** y un acceso directo con el número de **alertas de stock** disparadas.
   - **Pestañas de filtro:** **Todos**, **Crítico**, **Preventivo**, **Óptimo**, **Fuera de frío (Patio)** y **Stock (mín/máx)**, cada una con su conteo exacto.
   - El botón **Seleccionar** (para despacho múltiple de pallets en Cámara; se deshabilita al visualizar las pestañas de Patio o Stock).
3. Según el tipo de tarjeta verás:
   - **Tarjetas de pallet en Cámara (vencimiento):** lote, estilo, envase, badge **CRÍTICO / PREVENTIVO / ÓPTIMO**, barra **Tiempo consumido** (`% · días restantes / vida útil`), posición exacta en cámara, fechas de envasado/vencimiento y acciones **Ver en Cámara** y **Despachar**.
   - **Tarjetas de alerta de stock (mín/máx):** nombre de la regla, alcance (ej. *Kombucha · Barril Euro* o *Todos los estilos · Barril Euro*), badge de nivel de riesgo (**CRÍTICO · STOCK BAJO / SOBRESTOCK**, **PREVENTIVO · STOCK BAJO / SOBRESTOCK** u **ÓPTIMO**), barra comparativa en **pallets** (`actual vs. umbral` y diferencia), desglose por ubicación (`Cámara · Patio · Bodega 2`) y accesos directos **Ver en Inventario** e **Ir a Patio**.
   - **Tarjetas de Patio (Fuera de frío):** lote, estilo, envase, pallet #, tiempo restante o excedido respecto al límite en horas del estilo/envase y botones **Organizar cámara** y **Ver en Patio**.

**Resultado esperado:** ves todas las alertas de vencimiento, fuera de frío y stock clasificadas de manera unificada por nivel de riesgo.

![Figura 6.2. Panel de Alertas FIFO con los chips de resumen, las pestañas de filtro y las tarjetas de lote](imagenes/us-21/02-panel-alertas.png)

*Figura 6.2. Referencia histórica del panel de alertas (en la versión actual el título es «Alertas» e incluye las pestañas «Fuera de frío (Patio)» y «Stock (mín/máx)»).*

### 6.4. Interpretar los niveles de riesgo

Todas las alertas —tanto de vencimiento como de stock mínimo/máximo y Patio— comparten los mismos **3 niveles de riesgo**:

| Nivel | Señal | Vencimiento en Cámara (regla fija) | Stock mínimo / máximo (en pallets) | Fuera de frío en Patio |
|---|---|---|---|---|
| **Crítico** | Rojo | **≤ 7 días** restantes (o ya vencido) | Stock en `0` o `≤ 50%` del mínimo; o `≥ 150%` del máximo | **≤ 2 h** restantes (o límite excedido) |
| **Preventivo** | Ámbar | Entre **8 y 14 días** restantes | Bajo el mínimo (`> 50%`) o sobre el máximo (`< 150%`) | **≤ 6 h** restantes o `≥ 60%` consumido |
| **Óptimo** | Verde | **> 14 días** restantes | Dentro de los límites configurados (`≥ mínimo` o `≤ máximo`) | Más de 6 h restantes y `< 60%` consumido |

Un nivel **Óptimo** no sustituye la inspección física del producto, y un aviso **Crítico** no despacha automáticamente: contrasta siempre con la operación real en planta.

### 6.5. Filtrar y actuar sobre una alerta

1. **Filtrar por riesgo:** pulsa **Crítico**, **Preventivo** u **Óptimo**. Cada pestaña muestra **tanto los pallets en Cámara como las alertas de stock** que se encuentran en ese nivel de riesgo.
2. **Revisar solo stock o Patio:** pulsa **Stock (mín/máx)** (agrupado automáticamente en `Crítico → Preventivo → Óptimo`) o **Fuera de frío (Patio)** (ordenado por urgencia en horas restantes).
3. **Actuar sobre un lote:** pulsa **Ver en Cámara** para abrir su detalle en el mapa, **Despachar** (o **Seleccionar** para despacho múltiple), o **Organizar cámara** en el caso de pallets en Patio para ingresarlos en orden óptimo.

**Resultado esperado:** identificas de inmediato qué requiere acción prioritaria (por vencimiento, por horas en Patio o por quiebre/exceso de stock) y pasas directamente a la pantalla operativa correspondiente.

![Figura 6.3. Alertas filtradas por el nivel Crítico](imagenes/us-21/03-filtro-critico.png)

*Figura 6.3. Filtro Crítico aplicado (en la versión actual incluye también las alertas de stock en estado crítico).*

![Figura 6.4. Panel Detalles del Lote tras pulsar Ver en Cámara](imagenes/us-21/04-detalle-lote.png)

*Figura 6.4. Detalle del lote con su criticidad, información y acceso a Registrar Despacho.*

### 6.6. Si algo no coincide

| Situación | Qué hacer |
|---|---|
| No ves alertas de stock en la pestaña **Stock (mín/máx)** | Verifica con el Jefe de Planta si existen reglas activas en **Configuración → Tipos de alertas**. |
| Un pallet en Patio no aparece en Crítico/Preventivo/Óptimo de Cámara | Los pallets de Patio se monitorean en la pestaña **Fuera de frío (Patio)** (y cuentan dentro del stock total para las reglas de stock mínimo/máximo). |
| El panel muestra error de carga | Pulsa **Reintentar** y verifica tu conexión con el servidor; no asumas ausencia de alertas ante un fallo de red. |
| No ves la opción «Alertas» en el menú | Solicita al Jefe de Planta que revise si tu cargo tiene habilitado el permiso **Ver cámara y alertas**. |
| Al recargar desaparece el menú | Vuelve a `/login` e inicia sesión nuevamente. |

**Resultado esperado:** distingues entre vencimiento, fuera de frío y stock en pallets, y sabes dónde corregir cada regla.

---

**Control del documento:** capítulo actualizado y verificado contra el código al 29-12-2026 (`frontend_corte` `25b146a`, `backend_corte` `1e80a81`). Las capturas históricas del capítulo se conservan como referencia visual.

---

<a id="configuracion"></a>

## 7. Configuración Data-Driven de parámetros — HU-10

Este capítulo explica cómo administrar los **parámetros del negocio** y los **permisos de cargos** sin modificar el código: **permisos de usuarios y cargos**, **tipos de envase** (con su máximo por pallet), **tipos de cerveza** (color, vida útil y tiempo máximo fuera de cámara) y **tipos de alerta de stock** (en pallets). Corresponde a [HU-10 — Configuración Data-Driven de parámetros (5 SP)](https://trello.com/c/fznQlWpP) y está dirigido al **Jefe de Planta** (o cargos con permiso **Configuración**).

> **Estado de esta versión.** Las cuatro secciones de Configuración están **completamente operativas y con aplicación inmediata sin reiniciar**: los cambios de permisos recalculan sesiones activas en vivo, los máximos por envase se reflejan al instante en todos los formularios de ingreso, edición y traspasos (incluida Bodega 2), y las alertas de stock mínimo/máximo se evalúan automáticamente en **Alertas** y **Panel Principal**. La **temperatura fue retirada del alcance** y no aparece en esta pantalla.

### 7.1. Antes de comenzar

Inicia sesión con una cuenta activa de **Jefe de Planta** (o un cargo que tenga asignado el permiso **Configuración**), siguiendo el [capítulo de acceso](#acceso). Ten claro qué vas a cambiar y por qué: estos valores impactan de inmediato en permisos de usuarios, formularios, traspasos, mapa de cámara y alertas.

**Resultado esperado:** puedes entrar a **Configuración** desde el menú lateral. Si no aparece, solicita al Jefe de Planta que revise el cargo y los permisos de tu cuenta.

### 7.2. Abrir Configuración

1. En el menú lateral, selecciona **Configuración**. Si el menú muestra solo iconos, despliega sus nombres con la flecha del borde.
2. Bajo el subtítulo **«Permisos, catálogos y tipos de alertas del sistema»**, verás sus cuatro secciones: **Permisos de usuarios**, **Tipos de envase**, **Tipos de cerveza** y **Tipos de alertas**.

**Resultado esperado:** ves la pantalla de Configuración con sus cuatro secciones editables.

![Figura 7.1. Pantalla de Configuración: permisos y tipos de envase](imagenes/us-15/01-config-general.png)

*Figura 7.1. Referencia histórica de la vista superior de Configuración.*

### 7.3. Administrar tipos de cerveza

Los tipos de cerveza definen el **color** en el mapa y gráficos, la **vida útil** (días hasta el vencimiento) y el **tiempo máximo fuera de cámara** (horas) usado en Patio y en el algoritmo de Organización. En el ejemplo: Ámbar 120 días / 72 h, IPA 60 días / 24 h, Kombucha 45 días / 12 h, Lager 90 días / 24 h, Stout 120 días / 72 h.

1. Ve a la sección **Tipos de cerveza**. La tabla muestra: **Cerveza**, **Colores**, **Vida útil**, **Máx. fuera de cámara**, **Estado** y **Editar**.
2. Para **agregar**, pulsa **+ Nueva cerveza**. Completa **Nombre**, **Color**, **Vida útil (días)** y **Máximo fuera de cámara (horas)** y pulsa **Guardar cambios**.
3. Para **editar**, pulsa **Editar** en la fila, ajusta los valores y guarda.
4. Para dejar de usar una cerveza sin borrar su historial, desactiva su interruptor de **Estado** (o desmarca **Registro activo** en el formulario).

> El propio formulario advierte: **«Cambiar la vida útil no modifica las fechas de vencimiento de pallets ya registrados»**. El nuevo valor aplica a los ingresos futuros; el color y el máximo fuera de cámara se reflejan de inmediato.

**Resultado esperado:** la cerveza aparece en la tabla con sus valores y queda disponible al instante en formularios, mapa y cálculos de Patio/Organizar.

![Figura 7.2. Sección Tipos de cerveza con vida útil y máximo fuera de cámara](imagenes/us-15/02-estilos-lista.png)

*Figura 7.2. Catálogo de cervezas.*

![Figura 7.3. Formulario para crear o editar una cerveza](imagenes/us-15/03-estilo-form.png)

*Figura 7.3. Formulario de creación o edición de una cerveza.*

### 7.4. Administrar tipos de envase

Los envases base son **Barril Euro** (`16`), **Barril Slim** (`14`), **Caja Latas** (`72`) y **Petainer** (`9`).

1. Ve a la sección **Tipos de envase**. La tabla muestra **Envase**, **Máx. por pallet**, **Estado** y **Editar**.
2. Para **agregar**, pulsa **+ Nuevo envase**, escribe el **Nombre** y la **Cantidad máxima por pallet** y pulsa **Guardar cambios**.
3. Para **editar** o **activar/desactivar** un envase, usa **Editar** o el interruptor de **Estado**.

La **cantidad máxima por pallet** se sincroniza de inmediato (sin reiniciar) con:
- el formulario de **Nuevo ingreso** en Patio ([sección 3.7](#ingreso-masivo)),
- la **edición de pallets y lotes** ([sección 4.8](#editar-reorganizar) y [4.10](#ingresos-patio)),
- el **Asistente de Traspasos** y el armado automático de pallets desde **Bodega 2** ([capítulo 8](#bodega-2-traspasos)), y
- el cálculo de equivalencia en pallets de Bodega 2 para las **alertas de stock**.

Los pallets ya registrados conservan su cantidad histórica.

**Resultado esperado:** el envase y su tope máximo se aplican de inmediato en toda la aplicación.

![Figura 7.4. Formulario para crear o editar un envase](imagenes/us-15/04-envases.png)

*Figura 7.4. Referencia histórica del formulario de envase (en la versión actual incluye el campo «Cantidad máxima por pallet»).*

### 7.5. Administrar tipos de alerta

La sección **Tipos de alertas** muestra primero una franja informativa con las **reglas fijas siempre activas** (que no requieren configuración manual):
- **Vencimiento (FEFO):** Crítico `≤ 7 días` · Preventivo `≤ 14 días` (Cámara, Alertas y Panel Principal).
- **Orden FIFO y Patio:** pop-up modal al mover o despachar rompiendo FIFO + límite de horas fuera de frío según estilo/envase.

Debajo se administran las **alertas configurables de stock mínimo y máximo (en pallets)**:

1. Pulsa **+ Nueva alerta de stock** (o **Editar** sobre una existente).
2. Completa el **Nombre** de la alerta.
3. Elige el **Tipo de alerta**:
   - **Stock mínimo (avisa si hay muy poco)**
   - **Stock máximo (avisa si hay demasiado)**
4. Define a qué aplica (puedes elegir uno, ambos o ninguno):
   - **Estilo de cerveza:** `Todos los estilos` o un estilo específico (ej. *IPA*, *Stout*, *Kombucha*).
   - **Tipo de envase:** `Todos los envases` o un envase específico (ej. *Caja Latas*, *Barril Euro*, *Barril Slim*).
5. Ingresa el **umbral en pallets** (entero `≥ 1`). Antes de guardar, el cuadro muestra una vista previa en texto claro de la regla (por ejemplo: *«Avisará en Alertas cuando el stock activo (Cámara + Patio + Bodega 2) de IPA en Barril Euro baje de 2 pallets»*).
6. Pulsa **Guardar cambios**. También puedes pausar o reactivar cualquier regla con su interruptor de **Estado**.

La tabla muestra **Alerta**, **Tipo**, **Aplica a**, **Umbral (pallets)**, **Estado** y **Editar**. Los cambios impactan inmediatamente en **Alertas** (filtrables por `Crítico`, `Preventivo`, `Óptimo` y `Stock (mín/máx)`) y en el **Panel Principal**.

**Resultado esperado:** la regla de stock queda activa y evaluada automáticamente en pallets sobre el stock real de Cámara, Patio y Bodega 2.

![Figura 7.5. Formulario para crear una alerta de stock](imagenes/us-15/05-umbrales.png)

*Figura 7.5. Referencia histórica del formulario de alerta (en la versión actual incluye selectores de Estilo de cerveza, Tipo de envase y umbral en pallets).*

### 7.6. Administrar los permisos por cargo

La primera sección, **Permisos de usuarios**, permite crear cargos nuevos y configurar los **8 permisos granulares** de cada cargo:

- **Consultar inventario** · **Ver cámara y alertas** · **Ingresos** · **Despachos** · **Editar pallets** · **Traspasar pallets** · **Administrar usuarios** · **Configuración**.

**Protección contra clics accidentales:** las casillas dentro de la tabla son de solo lectura. Para realizar cambios:

1. **Crear un cargo nuevo:** pulsa **+ Nuevo cargo**, ingresa el nombre del cargo (ej. *Supervisor*), marca sus permisos y guarda. El cargo nuevo aparece inmediatamente disponible en el formulario de **Usuarios** ([sección 2.3](#usuarios)).
2. **Editar permisos de un cargo existente:** pulsa **Editar** en la fila del cargo. El modal muestra cuántos usuarios pertenecen a ese cargo y te permite activar o desactivar permisos con seguridad.
3. **Protección anti-bloqueo:** el cargo **Jefe de Planta** no puede perder los permisos **Configuración** ni **Administrar usuarios**, evitando que el sistema quede sin administrador.
4. **Recálculo automático de sesiones:** al guardar, se registra la auditoría (`CREAR_CARGO` / `ACTUALIZAR_PERMISOS_CARGO`) y todas las sesiones abiertas de los empleados afectados se actualizan automáticamente (menú lateral, botones de acción y acceso a rutas).

**Resultado esperado:** los cargos y permisos se gestionan desde la interfaz con efecto inmediato y trazabilidad completa.

![Figura 7.6. Tabla de permisos por cargo (solo lectura)](imagenes/us-15/06-permisos.png)

*Figura 7.6. Referencia histórica de la tabla de permisos (en la versión actual muestra 8 permisos, conteo de usuarios por cargo y botones «+ Nuevo cargo» y «Editar» habilitados).*

### 7.7. Si algo no coincide

| Situación | Qué hacer |
|---|---|
| No ves la opción «Configuración» en el menú | Solicita al Jefe de Planta que verifique si tu cargo tiene habilitado el permiso **Configuración**. |
| Cambiaste la vida útil y un lote antiguo no cambió su vencimiento | Es el comportamiento esperado: la nueva vida útil aplica a ingresos futuros, no altera pallets históricos. |
| Intentas hacer clic directo en los checks de la tabla de Permisos | Por seguridad están en solo lectura para evitar clics accidentales; usa el botón **Editar** de la fila correspondiente. |
| Un empleado tenía abierta una pantalla cuyo permiso le quitaste | Al recalcularse su sesión, la aplicación oculta el acceso y lo redirige automáticamente al **Panel principal** mostrando un aviso. |
| Una alerta de stock no aparece en Alertas | Verifica que su interruptor de **Estado** esté en **Activo** y comprueba en la pestaña **Óptimo** o **Stock (mín/máx)** si el inventario actual ya cumple el umbral. |

**Resultado esperado:** administras catálogos, alertas de stock en pallets y permisos por cargo con control total y efecto inmediato.

---

**Control del documento:** capítulo actualizado y verificado contra el código al 29-12-2026 (`frontend_corte` `25b146a`, `backend_corte` `1e80a81`).

---

<a id="bodega-2-traspasos"></a>

## 8. Bodega 2 y traspasos entre ubicaciones — HU-18

Este capítulo explica cómo consultar el inventario de cajas de latas en **Bodega 2** y cómo mover stock entre **Patio**, **Cámara de frío (Bodega 1)** y **Bodega 2** usando el **Asistente de Traspasos** y los atajos rápidos. Corresponde a **HU-18 — Bodega 2 y traspasos entre ubicaciones**.

### 8.1. Antes de comenzar

Inicia sesión con tu cuenta activa siguiendo el [capítulo de acceso](#acceso). Lo que puedes hacer en Bodega 2 y en los traspasos depende de tu cargo:

| Cargo | Consultar Bodega 2 | Realizar traspasos (botón **TRASPASOS**, atajo **Traslado** en Patio y **Devolver a Patio** en Cámara) |
|---|:---:|:---:|
| Jefe de Planta | Sí | Sí |
| Encargado de calidad | Sí | Sí |
| Operario / Ayudante | Sí | No |
| Personal de reparto | Sí | No |

Si tu cargo no tiene permiso de traspasos, podrás consultar **Bodega 2**, pero no verás el botón **TRASPASOS**, la flecha de **Traslado** en la tabla de Patio ni **Devolver a Patio** en el detalle de Cámara.

**Cómo funciona Bodega 2:** a diferencia de Patio y de la Cámara de frío, **Bodega 2 no guarda pallets ni posiciones físicas**. Almacena únicamente **cajas de latas** agrupadas **por lote**:
- Al enviar pallets de latas **hacia Bodega 2**, cada pallet se **desarma** (pasa a estado `DESARMADO`) y sus cajas se suman al stock de ese lote en Bodega 2. No se admiten barriles ni Petainer.
- Al sacar cajas **desde Bodega 2** hacia Patio o Cámara, el sistema **arma pallets automáticamente** usando el máximo configurado para **Caja Latas** (inicialmente **72 cajas por pallet**, configurable por el Jefe de Planta en [Configuración](#configuracion)) y **sin mezclar lotes distintos** en un mismo pallet.

**Resultado esperado:** conoces tu nivel de acceso y la diferencia entre almacenar por pallet (Patio y Cámara) y por cajas sueltas por lote (Bodega 2).

### 8.2. Consultar el inventario de Bodega 2

1. En el menú lateral, selecciona **Bodega 2**. Si solo ves iconos, pulsa la flecha del borde para desplegar los nombres.
2. Espera a que termine **Cargando inventario de Bodega 2…**. Arriba verás tres tarjetas resumen: **Lotes con stock**, **Cajas disponibles** y **Estilos disponibles**.
3. Revisa la tabla, que muestra: **Lote**, **Cerveza**, **Envase**, **Cajas disponibles**, **Envasado** y **Vencimiento** (con etiqueta FEFO de criticidad, días restantes y fecha).
4. Para acotar el listado:
   - Escribe un código de lote o estilo en **Buscar lote o estilo de cerveza…**.
   - Filtra por estilo con **Todos los estilos**.
   - Cambia el orden entre **Por vencimiento (FEFO)** (orden predeterminado), **Por lote** o **Por cantidad de cajas**.
5. Si necesitas refrescar de inmediato, pulsa el botón de **Actualizar** (icono de flechas circulares). La tabla también se actualiza automáticamente cada 30 segundos.

**Resultado esperado:** ves las cajas de latas disponibles por lote en Bodega 2 y su prioridad de vencimiento.

### 8.3. Abrir el Asistente de Traspasos y elegir una ruta

Solo para **Jefe de Planta** y **Encargado de calidad**.

1. Entra a **Patio**, **Vista de Cámara** (fuera del modo Reorganizar) o **Bodega 2**.
2. Pulsa el botón ámbar **TRASPASOS** en la esquina superior derecha.
3. Se abre el **Asistente de Traspasos** en el **Paso 1 (Ruta)**. Arriba destaca las dos rutas que parten desde la ubicación donde estás y abajo muestra las otras cuatro:

| Ruta | Qué hace | Pasos |
|---|---|---|
| **Patio → Cámara de frío** | Ingresa uno o varios pallets desde Patio y los ubica en el mapa 2D de Cámara. | 3 pasos (Ruta → Elegir pallets → Ubicar en mapa 2D) |
| **Cámara de frío → Patio** | Devuelve uno o varios pallets a Patio conservando sus notas de calidad y compactando torres. | 2 pasos (Ruta → Elegir y confirmar) |
| **Patio → Bodega 2** | Desarma pallets de cajas de latas de Patio y suma sus cajas por lote en Bodega 2. | 2 pasos (Ruta → Elegir y confirmar) |
| **Cámara de frío → Bodega 2** | Desarma pallets de cajas de latas de Cámara y suma sus cajas por lote en Bodega 2. | 2 pasos (Ruta → Elegir y confirmar) |
| **Bodega 2 → Patio** | Descuenta cajas por lote y arma pallets automáticos (máx. 72 cajas/lote) en Patio. | 2 pasos (Ruta → Lotes, cajas y confirmar) |
| **Bodega 2 → Cámara de frío** | Descuenta cajas por lote, arma pallets automáticos y los ubica en el mapa 2D de Cámara. | 3 pasos (Ruta → Elegir lotes y cajas → Ubicar en mapa 2D) |

4. Pulsa la tarjeta de la ruta que necesitas para pasar al Paso 2. Puedes volver atrás en cualquier momento usando **Cambiar ruta**, **Volver a selección** o haciendo clic en un paso completado de la barra superior.

**Resultado esperado:** entras al paso de selección correspondiente a la ruta elegida sin haber modificado todavía el inventario.

### 8.4. Traspasar pallets de Patio a Cámara de frío

Tienes dos formas de iniciar este flujo:

- **Varios pallets (desde el asistente):** abre **TRASPASOS** → elige **Patio → Cámara de frío**.
  1. En el **Paso 2 (Elegir pallets)**, busca por lote, estilo, envase o `#pallet`, o filtra con **Todos**, **Lata**, **Barril** o **Petainer**.
  2. Toca cada pallet que quieras ingresar (o usa **Elegir todos / Quitar visibles**).
  3. Pulsa **Ubicar en mapa 2D (N)**.
- **Atajo rápido para un pallet (desde la tabla de Patio):** en la fila del pallet, pulsa la **flecha azul** de la columna **Traslado**. El asistente se abre directo en el **Paso 3 (Ubicar en mapa 2D)** con ese pallet ya seleccionado.

En el **Paso 3 (Ubicar en mapa 2D)**:

1. El sistema sugiere automáticamente una celda válida según el envase y las reglas de apilado de Cámara (latas solo en nivel 1 y en zona compatible; barriles hasta 4 niveles; Petainer siempre en el nivel superior, nunca con otro pallet encima).
2. Revisa la celda marcada en el mapa 2D. Si deseas cambiarla, toca cualquier otra celda disponible compatible.
3. Si trasladas **un solo pallet**, pulsa **Confirmar traspaso (1)**.
4. Si trasladas **varios pallets**, ubícalos en orden:
   - Pulsa **Confirmar posición (X de N)** para fijar la celda del pallet activo y avanzar al siguiente.
   - Al confirmar el último aparecerá **Todas las posiciones confirmadas (N de N)**. Si quieres corregir alguna celda antes de guardar, toca el botón de ese pallet en la barra superior.
   - Cuando esté todo listo, pulsa **Confirmar traspaso (N)**.
5. Espera mientras aparece **Guardando en Cámara…** hasta ver la notificación **Traspaso a Cámara completado**.

**Resultado esperado:** los pallets pasan a estado **En Cámara** en las celdas elegidas, salen de Patio y dejan registro de movimiento y auditoría.

### 8.5. Devolver pallets de Cámara de frío a Patio

Usa esta operación para devolver pallets a Patio **sin eliminarlos** y **conservando todas sus notas de calidad**.

- **Uno o varios pallets (desde el asistente):**
  1. Abre **TRASPASOS** y selecciona **Cámara de frío → Patio**.
  2. En el **Paso 2**, selecciona los pallets directamente en el **Mapa 2D** (el buscador resalta el lote buscado) o cambia a la pestaña **Lista**.
  3. Revisa los chips en **Seleccionados (N)**; puedes quitar cualquiera tocando su **X** o usar **Limpiar**.
  4. Pulsa **Confirmar traspaso (N)** y espera **Traspasando…** hasta ver **Traspaso a Patio completado**.
- **Atajo rápido para un pallet (desde el detalle en Cámara):**
  1. En **Vista de Cámara**, toca el pallet que deseas devolver para abrir **Detalles del pallet #N**.
  2. En la parte inferior del panel, pulsa el botón azul **Devolver a Patio**.
  3. Lee la confirmación **«¿Devolver el pallet #N del lote … a Patio?»** y pulsa **Confirmar devolución** (o **Cancelar**).

**Resultado esperado:** cada pallet vuelve a estado **En patio** con sus notas intactas, su celda en Cámara queda libre y, si pertenecía a una torre, los niveles superiores se compactan automáticamente. En **Ingresos y Despachos** aparece como **Movimiento** (*«Traspaso desde [posición] hacia Patio»*), **no** como Despacho.

### 8.6. Traspasar pallets de latas hacia Bodega 2 (desarmar pallets)

1. Abre **TRASPASOS** y elige **Patio → Bodega 2** o **Cámara de frío → Bodega 2**.
2. Lee el aviso superior: **Bodega 2 almacena solo cajas de latas**.
   - Desde **Patio**, la lista muestra solo pallets de latas y te informa cuántos pallets de barriles/Petainer fueron omitidos.
   - Desde **Cámara**, puedes seleccionar tocando pallets de latas en el **Mapa 2D** (si tocas un barril o Petainer, el asistente bloquea la selección con un aviso) o cambiar a **Lista**, que filtra automáticamente solo los de latas.
3. Marca uno o varios pallets de latas. En la parte inferior verás el cuadro **Resumen de desarmado a Bodega 2**, con el total de pallets y el detalle de **+N cajas** agrupadas por lote.
4. Pulsa **Desarmar a Bodega 2 (N)** y espera **Desarmando…** hasta la notificación **Pallets desarmados en Bodega 2**.

**Resultado esperado:** los pallets pasan a estado **DESARMADO** (salen de Patio/Cámara, liberan su celda y compactan la torre si correspondía) y sus cajas se suman inmediatamente al stock de su lote en **Bodega 2**. La acción queda registrada en movimientos y auditoría.

### 8.7. Traspasar cajas desde Bodega 2 hacia Patio o Cámara (armar pallets)

1. Abre **TRASPASOS** y elige **Bodega 2 → Patio** o **Bodega 2 → Cámara de frío**.
2. En el **Paso 2**, busca los lotes disponibles en Bodega 2 e indica cuántas cajas sacar de cada uno. Puedes escribir el número directamente o usar los botones táctiles: **−10**, **−1**, **+1**, **+10**, **+1 pallet (+72)**, **Todo (N)** o **0**.
3. Revisa la tarjeta verde superior **Vista previa de pallets a generar**:
   - El sistema calcula el armado automático según el tope de **Caja Latas** (inicialmente 72 cajas/pallet). Por ejemplo, **105 cajas** de un lote generan **1 pallet de 72 cajas + 1 pallet de 33 cajas**.
   - **Nunca se mezclan lotes distintos** en un mismo pallet: si eliges cajas de dos lotes, cada lote genera sus propios pallets.
   - Si pides más cajas de las disponibles en un lote, la fila se marca en rojo con el mensaje de stock insuficiente y el botón para continuar permanece deshabilitado.
4. Según el destino elegido:
   - **Hacia Patio:** pulsa **Armar hacia Patio (N pallets)** y espera **Armando pallets…**.
   - **Hacia Cámara de frío:** pulsa **Ubicar en mapa 2D (N)**. En el **Paso 3**, cada pallet generado de latas recibe una celda sugerida en nivel 1 (no se permiten celdas repetidas). Cambia cualquier celda tocando otra disponible, confirma una por una con **Confirmar posición (X de N)** si se armaron varios pallets y pulsa **Confirmar armado en Cámara (N)**.
5. Espera la notificación **Pallets armados hacia Patio** o **Pallets armados hacia Cámara de frío**.

**Resultado esperado:** las cajas se descuentan del stock de cada lote en Bodega 2 (si un lote queda en 0 cajas, deja de mostrarse en la tabla de Bodega 2), se crean los pallets nuevos en el destino con el vencimiento heredado de su lote y se registran movimiento (**Ingreso** por armado desde Bodega 2) y auditoría.

### 8.8. Verificar resultados y resolver problemas

Después de cualquier traspaso, comprueba el resultado en **Bodega 2**, **Patio**, **Vista de Cámara** y, si eres Jefe de Planta, en **Ingresos y Despachos** (todos los movimientos de HU-18 quedan registrados con fecha, usuario, cantidad y descripción, sin contarse como despachos).

| Situación o mensaje | Qué hacer |
|---|---|
| No ves el botón **TRASPASOS**, la flecha de **Traslado** ni **Devolver a Patio** | Tu cargo no tiene permiso de traspasos. Solicita la operación a un **Encargado de calidad** o al **Jefe de Planta**. |
| «Tu cargo no tiene permiso para realizar traspasos.» o «…para devolver pallets a Patio.» | El servidor validó los permisos del cargo y rechazó la acción. No uses credenciales ajenas; coordina con un cargo autorizado. |
| «Bodega 2 almacena solo cajas de latas. El pallet #N es de …» | No es posible ingresar barriles ni Petainer a Bodega 2. Selecciónalos solo para rutas entre Patio y Cámara. |
| «Supera el stock disponible: pediste X cajas y hay Y disponibles para el lote …» | Reduce la cantidad ingresada al máximo disponible en ese lote. Si otro usuario sacó cajas al mismo tiempo, cierra el asistente, actualiza Bodega 2 y vuelve a intentarlo. |
| «La celda seleccionada no admite … o ya está ocupada.» | Toca otra celda resaltada como disponible en la zona compatible con el envase del pallet. |
| «No se puede apilar sobre un Petainer…» o «El Petainer debe ubicarse en el nivel superior…» | Ubica el Petainer en el nivel superior de una torre válida o elige otra celda para apilar barriles. |
| «La celda XY está repetida. Cada pallet de latas requiere su propia celda.» | Al armar varios pallets desde Bodega 2 hacia Cámara, asigna una celda distinta de nivel 1 a cada pallet. |
| «El pallet #N ya no está disponible en Patio / la cámara. Actualiza la pantalla.» | Otro usuario movió, despachó o eliminó ese pallet mientras preparabas el traspaso. Cierra el asistente, pulsa **Actualizar** y vuelve a seleccionar los pallets vigentes. |
| «Bodega 2 no está configurada…» / «El Patio no está configurado.» | Avisa al responsable técnico para verificar la configuración de bodegas en la base de datos. |
| Quieres cancelar antes de guardar | Pulsa **Cancelar** o la tecla **Esc** antes de confirmar: no se modifica ningún dato. Después de confirmar, el cambio ya está guardado (un traspaso Patio ↔ Cámara puede revertirse con la ruta inversa; un desarmado en Bodega 2 se revierte armando pallets nuevos desde Bodega 2). |

**Control del documento:** capítulo redactado y contrastado contra el código vigente de HU-18 al 21-12-2026 (`frontend_corte` `f15588b`, `backend_corte` `023536d`) y sus pruebas automatizadas descritas en el [anexo 10.11](#validacion-hu-18).

---

<a id="organizacion-camara"></a>

## 9. Organización guiada de la cámara y algoritmo de ubicación óptima — HU-05 y HU-15

Este capítulo explica cómo el sistema calcula la ubicación óptima de los pallets dentro de la **Cámara de frío (Bodega 1)** a partir del inventario actual de **Cámara** y **Patio**, cómo simular la reorganización paso a paso antes de tocar la base de datos y cómo ejecutar el **Modo Guiado** para guardar cada traslado de forma segura. Corresponde a **[HU-05 — Algoritmo de sugerencia de ubicación óptima](https://trello.com/c/mSJEVpfp)** y **[HU-15 — Organización de la cámara](https://trello.com/c/5VrupLrF)**.

### 9.1. Antes de comenzar

Inicia sesión con tu cuenta activa siguiendo el [capítulo de acceso](#acceso). La sección **Organizar** está disponible para **todos los cargos activos**:

| Cargo | Consultar plan y simulador 2D | Ejecutar Modo Guiado («Hecho — Guardar paso») |
|---|:---:|:---:|
| Jefe de Planta | Sí | Sí |
| Encargado de calidad | Sí | Sí |
| Operario / Ayudante | Sí | Sí |
| Personal de reparto | Sí | Sí |

**Cómo entrar a Organizar:**

- Desde el menú lateral, selecciona **Organizar** (icono de lista ordenada).
- Desde **Vista de Cámara**, pulsa el botón ámbar **Organizar cámara** en la barra superior derecha.

**Diferencia entre «Organizar» y «Mover pallets»:**

- **Organizar (HU-05 / HU-15):** el sistema calcula automáticamente la distribución óptima de toda la cámara y el ingreso de pallets desde Patio, y te guía **un paso a la vez** minimizando traslados innecesarios.
- **Mover pallets (HU-12):** te permite mover pallets libremente a cualquier celda compatible a tu criterio (con advertencia FIFO de HU-13 cuando corresponda). El plan de **Organizar** es siempre una **guía**: puedes pausar en cualquier momento y usar **Mover pallets** si la operación en planta requiere un acomodo distinto.

**Resultado esperado:** ves la pantalla **Organizar** con el subtítulo *«Guía de ubicación óptima paso a paso según orden FEFO/FIFO y zonas físicas de la cámara»* y la hora del último cálculo.

### 9.2. Cómo calcula la ubicación óptima el algoritmo (HU-05)

El motor de organización toma como entrada el estado real de la **Cámara de frío** y del **Patio** (con lotes en formato `AA-001` a `AA-999` y la zona horaria oficial `America/Santiago`), y aplica siempre la siguiente **jerarquía de decisión**:

1. **Reglas físicas y bloqueos** (lo que no se puede violar nunca).
2. **Zonas por tipo de envase y estilo**.
3. **Orden FEFO/FIFO** (un pallet más antiguo nunca queda más lejos de la puerta que uno más nuevo del mismo estilo y envase).
4. **Cercanía a la puerta y llenado compacto** (sin huecos contra la pared ni en la columna; primero se garantiza el orden y después el ahorro de traslados).

#### Mapa oficial de zonas y límites de la cámara (47 lugares totales)

Los máximos por posición se leen directamente desde la base de datos:

| Zona / Posiciones | Envases admitidos | Niveles máximos | Reglas clave |
|---|---|---:|---|
| **Zona Latas (`A1–C3`)** | Cajas de latas (y especiales si `D2` está ocupado) | 1 | Nivel 1 exclusivo; nunca se apila nada encima de una lata. |
| **Especial (`D2`)** | Estilos especiales (todo estilo distinto de Lager, IPA, Ámbar o Stout, p. ej. Kombucha o *IPA Citra*) | 1 | Si `D2` ya está ocupado, los especiales pasan a Zona Latas. |
| **Auxiliar (`D3`)** | Cualquier pallet (barriles cuando `A5–C6` está llena o latas en emergencia) | 2 | Si entra una lata en emergencia, ocupa solo nivel 1 y bloquea el resto de la posición. |
| **Pasillo Col. 4 (`A4`, `B4`, `C4`, `D4`)** | Barriles cuando `A5–C6` está llena, o latas en emergencia | `A4`: 4 · `B4`: 3 · `C4`: 2 · `D4`: 2 | Una lata en columna 4 ocupa toda la torre (nivel 1, sin carga encima). |
| **Zona Barriles (`A5–C6`)** | Barril Euro, Barril Slim y Petainer (`37` lugares de barriles en total contando col. 4 y `D3`) | 4 | El barril más antiguo de cada torre queda arriba; **Petainer va siempre en el nivel superior**, nunca con otro pallet encima. |
| **Bloqueadas (`D1`, `D5`, `D6`)** | Ninguno | 0 | `D1` corresponde al Estante de lúpulo; `D5` y `D6` son zonas de paso/puerta bloqueadas. |

#### Reglas de agrupación, emergencia y desborde a Patio

- **Latas agrupadas por estilo:** se ordenan con un grupo por fila (`A`, `B`, `C`); si hay más de 3 grupos, se llena desde `A1` comenzando por los grupos más grandes. Si no caben en `A1–C3`, el desborde en emergencia sigue el orden **`D3 → D4 → C4 → B4 → A4`** (priorizando perder primero las torres más bajas) y solo como último recurso quedan en **Patio** con alerta.
- **Barriles en desborde:** si hay más barriles que lugares disponibles, quedan en **Patio** según esta prioridad:
  1. Por estilo: primero sale **Stout**, luego **Ámbar**, luego **IPA** y al final **Lager** (incluso si tienen la misma fecha).
  2. Dentro del mismo estilo: queda afuera el pallet más reciente (para proteger en cámara a los más antiguos).
  3. A igualdad de estilo y fecha: queda afuera el que lleva menos horas fuera de cámara.
  > Si llega una **Lager** con la cámara llena, el algoritmo puede proponer sacar a Patio la **Stout** más nueva aunque esté enterrada en una torre.
- **Límites de horas fuera de cámara:** las **latas** tienen un límite fijo de **12 horas** (solo pueden permanecer afuera durante la jornada); los **barriles** y **estilos especiales** usan el máximo de horas configurado para su estilo en [Configuración](#configuracion) (por defecto: Lager/IPA `24 h`, Ámbar/Stout `72 h`, Kombucha `12 h`). Si un pallet queda afuera por falta de espacio, el aviso indica cuántas horas le quedan.
- **Secuencia segura de movimientos:** primero salen temporalmente al Patio desde la puerta los pallets que estorban (`Temp.`), luego se llenan las zonas laterales (latas y barriles de fondo) y al final el pasillo central (`A4–D4`).
- **Cámara ya ordenada:** si la cámara ya cumple el orden FEFO/FIFO y no hay pallets pendientes en Patio, el plan devuelve **0 traslados** y muestra **ÓPTIMO · No hay nada que mover**.

### 9.3. Revisar el resumen, las alertas y el simulador 2D

Al abrir **Organizar**, el sistema carga automáticamente el plan en **modo resumen** (sin modificar ningún registro en la base de datos):

1. **Barra superior de acciones (colores diferenciados):**
   - **Comenzar organización (N)** (ámbar): inicia la confirmación para entrar al Modo Guiado (aparece cuando hay al menos 1 traslado).
   - **Recalcular** (turquesa): consulta nuevamente Cámara y Patio y regenera el plan.
   - **Mover pallets** (azul): enlace directo a **Vista de Cámara** para acomodo manual.
   - **¿Cómo funciona?** (violeta): despliega u oculta el panel **Guía rápida de Organización** con la leyenda visual y atajos de teclado.
   - **Pausar y salir** (rojo/rosa, visible durante el Modo Guiado): sale conservando los pasos ya guardados.
2. **Panel retráctil de alertas (`Alertas del plan`):** aparece sobre el mapa cuando existen alertas y puedes abrirlo o contraerlo con **Ver alertas / Ocultar alertas** para dejar espacio al mapa. Clasifica los avisos con etiquetas:
   - **CRÍTICO:** pallets que excedieron o están por agotar sus horas fuera de cámara, latas que quedaron en Patio o inconsistencias físicas ya presentes en la cámara (el algoritmo avisa sin bloquear).
   - **PREVENTIVO:** latas ubicadas en emergencia (`D3` o columna 4) y pallets que quedan en Patio indicando sus horas restantes.
   - **DESORDEN:** motivos por los cuales la cámara inicial estaba desordenada (huecos contra la pared, orden FEFO/FIFO invertido, uso prematuro del pasillo central, etc.).
   - **AVISO:** notas informativas del plan.
3. **Mapa de Cámara de Frío (2D):** usa las mismas coordenadas **A1–D6** e iconos de envases (lata, Barril Euro, Barril Slim y Petainer) que **Vista de Cámara**.
   - La fila **A** es el fondo de la cámara y la fila **D** está junto a la puerta.
   - **N1** es siempre el nivel inferior (piso).
   - El borde **rojo punteado (`SALE`)** marca el origen del paso seleccionado y el borde **ámbar (`AQUÍ`)** marca el destino exacto (incluyendo el nivel).
4. **Barra de simulación (debajo del mapa):** permite previsualizar toda la secuencia antes de mover un solo pallet físicamente:
   - Controles: **Ir al inicio**, **Paso anterior**, **Simular / Pausar**, **Paso siguiente**, **Ver resultado final** y selector de velocidad (`x0.5`, `x1`, `x2`, `x4`).
   - Accesos rápidos: **Estado actual** (paso 0), **Resultado final** (último paso) y la barra deslizante de progreso.
   - Atajos de teclado en computador: `←` y `→` (paso anterior/siguiente), `Espacio` (simular/pausar), `Inicio` / `Fin` (estado inicial/final) y `Esc` (cerrar modales o ayuda).
5. **Panel derecho:**
   - **Métricas del plan:** **Traslados** (en orden óptimo), **Ahorro vs. llegada** y **Ahorro vs. vaciar**.
   - **Patio:** muestra los pallets presentes en el patio en el paso visualizado, su límite de horas fuera (`Máx. N h fuera`) y la marca **Queda en patio** si permanecerán afuera al finalizar.
   - **Orden de guardado:** lista numerada de todos los pasos (`origen → destino`, con posición y nivel). Las etiquetas **`Emerg.`** señalan latas en emergencia y **`Temp.`** indican retiros temporales a Patio para despejar el paso. En modo resumen puedes tocar cualquier paso de la lista para verlo en el mapa.

**Resultado esperado:** entiendes cuántos traslados propone el sistema, cómo quedará la cámara al terminar y qué alertas debes tener presentes antes de comenzar.

### 9.4. Ejecutar la organización en Modo Guiado paso a paso (HU-15)

Cuando estés listo para mover físicamente los pallets:

1. Pulsa **Comenzar organización (N)** en la esquina superior derecha.
2. En el cuadro **«¿Comenzar la organización?»**, revisa el total de pasos y el aviso de alertas activas (si las hay):
   - Pulsa **Cancelar** (o la tecla `Esc`) si solo estabas revisando: no se modifica ningún dato.
   - Pulsa **Sí, comenzar** para entrar al **Modo Guiado**.
3. En el panel derecho aparece la tarjeta **Paso actual (`n de N`)** con la barra de progreso y la instrucción destacada:
   - Ficha del pallet: **estilo**, **envase**, **Lote**, **Pallet #**, **fecha de envasado** y **unidades**.
   - Bloques de traslado: **1. Retira de** (resaltado en rojo `SALE` en el mapa) → **2. Coloca en** (resaltado en ámbar `AQUÍ` en el mapa, indicando celda y nivel).
   - Si aplica, verás el aviso **PREVENTIVO · Emergencia de latas** o la nota de **Movimiento temporal para despejar paso**.
   - Debajo se anticipa **A continuación (Paso n+1)** para que puedas planificar tu recorrido.
4. Ejecuta el movimiento físicamente con la grúa/transpaleta y pulsa el botón verde **Hecho — Guardar paso** una sola vez.
5. Espera mientras aparece **Guardando traslado…**:
   - Ese traslado se guarda **inmediatamente en la base de datos** (un movimiento por paso), junto con su registro de auditoría asociado a la misma organización guiada.
   - Aparece la notificación **Paso N guardado** y la guía avanza automáticamente al paso siguiente.
6. **Si necesitas corregir un clic accidental (Deshacer último paso):** pulsa **Deshacer último paso** debajo del botón de confirmación. El sistema verifica que la cámara no haya cambiado en paralelo (`409`), revierte exactamente el último movimiento en la base de datos (registrando el movimiento inverso y la auditoría `DESHACER_ORGANIZAR_CAMARA`) y te devuelve al paso anterior. Puedes deshacer varios pasos consecutivos dentro de la misma sesión guiada.
7. **Si necesitas ubicar el pallet en otra posición (Elegir otra posición):** pulsa **Elegir otra posición** dentro de la tarjeta del paso actual:
   - El mapa resalta todas las celdas físicamente válidas para ese pallet (y la opción de dejarlo en **Patio** cuando corresponde).
   - Al elegir una celda alternativa, si ese destino rompe el orden FIFO/FEFO al quedar sobre un pallet que vence antes, aparece la advertencia modal **HU-13** para que confirmes o canceles (si confirmas, queda auditado como `MOVER_FUERA_FIFO`).
   - Tras guardar el movimiento manual, el sistema **recalcula automáticamente** los pasos restantes desde el nuevo estado real, conservando tu historial de pasos para **Deshacer**.
8. Al confirmar el último paso, aparece el banner **COMPLETADO · ¡Cámara organizada correctamente!** indicando el total de traslados guardados, junto con los botones **Verificar estado actual** e **Ir a Vista de Cámara**.

**Resultado esperado:** cada paso físico —sugerido, manual o deshecho— queda reflejado al instante en la base de datos con trazabilidad completa en **Registro de actividad** y en el historial del pallet.

### 9.5. Pausar, retomar o responder a cambios concurrentes

- **Pausar y salir en cualquier momento:** pulsa **Pausar y salir** en la barra superior. Todos los pasos que ya confirmaste con **Hecho** permanecen guardados en la base de datos (la notificación te indica exactamente cuántos pasos quedaron guardados). Cuando vuelvas a **Organizar**, el algoritmo calculará automáticamente solo los pasos pendientes a partir del estado real actual.
- **Si la cámara o el patio cambian desde otro dispositivo (concurrencia):** si mientras sigues el Modo Guiado otra persona registra un ingreso, un despacho o un movimiento, al pulsar **Hecho — Guardar paso** o **Deshacer último paso** el servidor detecta el cambio (`409`), protege la consistencia y muestra el banner **PREVENTIVO · Plan recalculado por cambio en la cámara**.
  - Los pasos que ya habías confirmado **no se deshacen**.
  - Los pasos restantes caducan y el sistema recalcula un nuevo plan actualizado. Revisa el nuevo plan y pulsa **Comenzar organización** para continuar.
- **Acomodo alternativo:** puedes usar **Elegir otra posición** directamente sin salir del Modo Guiado, o pulsar **Pausar y salir** y usar **Mover pallets** en **Vista de Cámara**.

### 9.6. Verificar resultados y resolver problemas

Después de terminar (o pausar) la organización, revisa **Vista de Cámara**, **Patio** y, si eres Jefe de Planta, **Ingresos y Despachos** para comprobar los traslados registrados.

| Situación o mensaje | Qué hacer |
|---|---|
| **ÓPTIMO · No hay nada que mover** | La cámara ya está ordenada y no hay pallets pendientes en Patio. No es necesario ejecutar ningún paso. |
| **PREVENTIVO · Plan recalculado por cambio en la cámara** | Otro usuario modificó Cámara o Patio mientras organizabas. Tus pasos anteriores siguen guardados; revisa el nuevo plan y pulsa **Comenzar organización** para seguir. |
| **CRÍTICO · Error de cálculo / No se pudo calcular la organización** | Pulsa **Reintentar** o **Recalcular**. Si el mensaje indica datos inválidos (fecha futura, posición bloqueada o falta de configuración), corrige el dato afectado o avisa al Product Owner (`@giorgiocarlins`). |
| Un pallet ya estaba mal ubicado en la cámara antes de organizar (p. ej. una lata bajo un barril) | El algoritmo no se bloquea: avisa el problema en **Alertas del plan** y propone los traslados para dejar la cámara ordenada. |
| Aparece la etiqueta **`Emerg.`** en un paso de latas | La zona de latas (`A1–C3`) está llena y el algoritmo está usando `D3` o columna 4 en nivel 1 como emergencia. No apiles ningún pallet encima de esa lata. |
| Aparece la etiqueta **`Temp.`** en un paso | Es un retiro temporal al Patio para despejar una celda o reordenar una torre; ese mismo pallet volverá a entrar en un paso posterior del plan. |
| Un pallet muestra **Queda en patio** | La cámara llegó a su capacidad máxima (`47` lugares). Revisa el aviso de horas restantes en **Alertas del plan** y prioriza despachos o traspasos a Bodega 2 (si son latas). |
| No se pudo guardar un paso por fallo de conexión | Ese movimiento aún no se registró. Verifica tu conexión, pulsa **Recalcular** para confirmar el estado real de la cámara y retoma desde el paso pendiente. |
| Quieres cancelar antes de empezar | Pulsa **Cancelar** en el modal **«¿Comenzar la organización?»**. No se realiza ningún cambio en la base de datos. |

**Control del documento:** capítulo actualizado y contrastado contra el código al 29-12-2026 (`frontend_corte` `25b146a` / PR #31, `backend_corte` `1e80a81` / PR #17), la verificación sobre `demos/hu05` (CA-14) y la suite automatizada de 41/41 casos QA + pruebas de deshacer/destino manual descritas en el [anexo 10.12](#validacion-hu-05-15).

---

<a id="validaciones"></a>

## 10. Anexo: validaciones y revisión del manual

Este anexo conserva las comprobaciones realizadas, las diferencias observadas y las pautas pendientes de revisión con un compañero. Está dirigido al equipo que mantiene el manual; no es necesario seguirlo para operar la aplicación.

<a id="validacion-hu-01"></a>

### 10.1. Validación de HU-01

**Fecha de comprobación:** 28-09-2026 · **Edición comprobada:** 1.0

**Historia:** [HU-01 — Autenticación y control de acceso por roles](https://trello.com/c/iIdhv6rm).

#### Alcance

El capítulo documenta el funcionamiento actual. Las pruebas de navegador usan una copia temporal del frontend y las cuentas de ejemplo del seed del backend local. No se crearon ni editaron usuarios, contraseñas, roles o registros de producción. Las capturas omiten las credenciales y el pie del menú con etiquetas de perfil.

#### Pruebas ejecutadas en navegador

| Prueba | Resultado |
|---|---|
| Pantalla inicial sin credenciales | Capturada y revisada; figura 1.1 |
| Identificador inexistente | Mensaje «Credenciales incorrectas o usuario inactivo»; figura 1.4 |
| Inicio con Jefe de Planta | Redirección a Panel principal y 11 enlaces del menú; figura 1.2 |
| Inicio con Personal de reparto | Redirección a Panel principal y 7 enlaces del menú; figura 1.3 |
| Cierre de sesión de ambos perfiles | Retorno a la pantalla de inicio de sesión |
| Credenciales en imágenes | Campos vacíos y pie de perfil excluido de las capturas de menú |

Las pruebas validan autenticación y navegación, no las cifras del inventario del panel. No se ejecutaron pruebas de vencimiento del token, revocación, usuario inactivo ni operaciones protegidas de cada rol. Operario y Encargado se documentan según la configuración del menú revisada en código; no se realizó un inicio de sesión con esos perfiles en esta revisión.

#### Comparación con Trello y revisión de código

| Criterio o comportamiento | Implementación encontrada |
|---|---|
| Identificación por RUT | Admite RUT o correo; busca el RUT introducido y una variante sin puntos ni guion. Esto no garantiza todas las combinaciones si los datos guardados usan formatos diferentes. |
| Validación de contraseña | Compara la contraseña con bcrypt y busca únicamente cuentas activas al iniciar sesión. |
| Mínimo de 10 caracteres alfanuméricos | No es una política uniforme en esta versión. Login exige un valor no vacío; creación de usuarios genera cinco dígitos del RUT; cambio desde Mi perfil exige 12 caracteres con mayúscula, minúscula y número; edición administrativa admite al menos 8. |
| Emisión de JWT | Implementada; duración por defecto de 8 horas, configurable. No se incluyen tokens en el manual. |
| Redirección por rol | Todos los perfiles navegan a `/dashboard`; el menú se filtra por rol. |
| Asignación de rol | Ayudante y Calidad se mapean a OPERARIO. Los nombres no reconocidos caen en JEFE_PLANTA; el seed usa «Jefe de Planta» y el mapa contiene «Jefe de Planta». Ese valor por defecto debe revisarse antes de certificar el control de acceso. |
| Protección por rol | Usuarios y Configuración verifican en el servidor que la cuenta esté activa y sea Jefe de Planta. No todas las rutas tienen controles equivalentes: las rutas de pallets y la grilla no usan requireAuth. No se certifica aislamiento completo por rol. |
| Selector de perfil | Cambia el estado y el menú del frontend; no emite un nuevo token ni reasigna el rol de la cuenta. No se documenta como mecanismo de autorización. |
| Restauración de sesión | El token se guarda, pero AppProvider inicia sin sesión y no la restaura tras recargar. |
| Cierre de sesión | Borra el token del almacenamiento de esa ventana y vuelve al login. No implementa revocación del JWT en el servidor. |
| Recuperación de contraseña | El botón visible no tiene una acción implementada. |

Estas diferencias se registran como hallazgos de implementación, no como cambios incluidos en el trabajo del manual. No se modificó el código ni la tarjeta de Trello.

#### Prueba de comprensión con un compañero — pendiente

Entregar el capítulo a una persona con una cuenta de prueba asignada. Solicitar: «Inicia sesión, identifica las opciones que corresponden a tu perfil, localiza cómo pedir ayuda si olvidas la contraseña y cierra sesión. Usa solo el manual y anota cualquier paso que necesite explicación».

| Tarea | Resultado |
|---|---|
| Encontrar los campos y entrar | Pendiente |
| Reconocer las opciones de su perfil | Pendiente |
| Interpretar un mensaje de acceso incorrecto | Pendiente |
| Entender cómo recuperar el acceso tras recargar | Pendiente |
| Cerrar sesión y reconocer la pantalla final | Pendiente |

**Revisor, fecha y observaciones:** pendientes. Corregir los pasos donde pida ayuda y repetirlos antes de aprobar esta revisión.

<a id="validacion-hu-02"></a>

### 10.2. Validación de HU-02

**Historia:** [HU-02 — Gestión de usuarios, roles y permisos (3 SP)](https://trello.com/c/6ND3asV2).

**Fecha:** 29-09-2026 · **Edición del manual:** 1.3.

**Código consultado:** frontend 0.1.0 (`6ca4992`) y backend 1.0.0 (`152596b`). Las verificaciones históricas de HU-01, HU-03 y HU-06 conservan sus fechas y versiones; no se han repetido para esta edición.

#### Método y evidencia

Las capturas del capítulo 2 se obtuvieron del frontend local con solicitudes de datos interceptadas y respuestas simuladas en el navegador. Se utilizaron una cuenta de demostración y Ana Ejemplo, con correos del dominio reservado `example.com`. Las operaciones del recorrido solo modifican datos temporales en memoria; no se crearon ni modificaron cuentas reales. Las imágenes muestran los componentes de la aplicación, no diseños recreados. Los mensajes de error simulados se contrastaron con el código del servidor.

| Comprobación | Evidencia y alcance |
|---|---|
| Acceso a Usuarios, buscador y filtro | Figura 2.1; inspección de la interfaz y lógica del filtro. |
| Campos y creación | Figura 2.2; envío de formulario con respuesta simulada y aparición de la fila. No certifica persistencia real. |
| Edición y cambio Ayudante → Calidad | Figura 2.3; formulario real y actualización simulada de la lista. |
| Consulta de permisos | Figura 2.4; tabla estática y controles deshabilitados. |
| Desactivación, estado y filtro | Figuras 2.5 y 2.6; confirmación y resultado con respuesta simulada. |
| Reactivación | Figura 2.7; confirmación y retorno simulado al estado Activo. |
| RUT duplicado | Figura 2.8; mensaje simulado coincidente con el controlador. |
| Creación, edición, contraseña y errores del servidor | Prueba existente `tests/usuarios.test.ts`: aprobada. Sustituye las consultas de base de datos; no es una prueba de integración con MySQL. |
| Protección del último jefe activo | Encontrada en `services/user-state.service.ts`. La prueba existente `tests/last-chief.test.ts` no pudo iniciarse: importa `../src/lib/user-state`, ruta inexistente tras el traslado a servicios. No se modificó código para corregirla. |
| Aplicación inmediata y sesiones abiertas | Revisión de código; no se ejecutó una prueba de integración con dos sesiones ni revocación completa. |

#### Comparación con el criterio de Trello

La tarjeta pide crear, editar y desactivar cuentas, asignar roles y aplicar permisos de inmediato sin reiniciar. El código guarda los cambios y consulta el estado y rol actuales para autorizar cada solicitud de administración de Usuarios y Configuración. El contexto del frontend, en cambio, mantiene el rol recibido al iniciar sesión y no lo sincroniza automáticamente. Por eso el procedimiento pide un nuevo inicio de sesión para actualizar el menú.

Esta revisión **no certifica el cumplimiento integral del criterio de permisos inmediatos**: falta comprobar con sesiones concurrentes todos los módulos y los accesos de una cuenta desactivada. No se presenta la desactivación como cierre global de sesiones ni se considera la matriz visual una garantía de autorización del servidor.

#### Particularidades de la versión

- El selector muestra «Jefe de plata»; el servidor lo traduce a «Jefe de Planta». El manual conserva la etiqueta visible y explica su significado.
- La creación admite cuatro cargos. La edición puede conservar un cargo preexistente distinto, pero no es un mecanismo para crear nuevos cargos.
- El RUT se normaliza eliminando puntos y guion. La validación comprueba el formato; no calcula el dígito verificador.
- La contraseña inicial usa cinco dígitos numéricos del RUT completo. Editar el RUT sin enviar contraseña no cambia la contraseña vigente.
- La contraseña administrativa admite 8–72 caracteres; Mi perfil utiliza una política distinta. No se unificaron esas reglas como parte de este trabajo.
- Se oculta el cambio de estado de la propia cuenta y el servidor rechaza su desactivación. Existe una protección transaccional para conservar al menos un jefe activo, contrastada en código con la limitación de prueba indicada arriba.
- Configuración presenta una tabla fija de permisos de solo consulta. No existe edición individual de permisos desde esa pantalla.
- Se conserva la limitación de restauración de sesión tras recargar descrita en HU-01.

#### Revisión con un compañero — pendiente

En un entorno de prueba con cuentas desechables y al menos un jefe activo, entregar el capítulo 2 y solicitar: «Crea un colaborador ficticio con datos únicos, encuéntralo, cambia su cargo, desactívalo, comprueba el filtro Inactivo y reactívalo. Explica cómo consultar sus permisos y qué hacer si el menú no cambia. Usa solo el manual».

| Tarea | Resultado |
|---|---|
| Distinguir campos obligatorios y opcionales | Pendiente |
| Crear y localizar la cuenta sin duplicarla | Pendiente |
| Editar el cargo conservando la contraseña | Pendiente |
| Comprender el carácter de consulta de la tabla de permisos | Pendiente |
| Desactivar y reactivar interpretando los filtros | Pendiente |
| Reconocer las protecciones de la propia cuenta y último jefe | Pendiente |
| Reconocer los límites de las sesiones abiertas y pedir ayuda | Pendiente |

**Revisor, fecha y observaciones:** pendientes. Ajustar los pasos que requieran explicaciones adicionales antes de aprobar la comprensión del manual.

<a id="validacion-hu-03"></a>

### 10.3. Validación de HU-03

**Fecha de comprobación:** 28-09-2026 · **Edición comprobada:** 1.0

#### Evidencia de recorrido

Se utilizó una copia temporal del frontend y el código actual del backend, conectados a MySQL temporal con datos del seed. No se modificaron el código de la aplicación, sus APIs ni la base habitual `corte_db`.

| Comprobación | Resultado |
|---|---|
| Acceso con cuenta ficticia Jefe de Planta | Verificado mediante inicio de sesión y navegación |
| Nuevo Ingreso sin selecciones | Confirmación deshabilitada; figura 3.5 |
| Datos del ejemplo | Lager, lote 26-904, 48 cajas, Lata; figuras 3.2a y 3.2b |
| Ubicación manual | C3, nivel 1; figura 3.3 |
| Guardado mediante la interfaz | El formulario cerró y el pallet apareció en cámara |
| Detalle del ingreso | Lote, estilo, cantidad, envase y estado correctos; figura 3.4 |
| Persistencia después de recargar | El botón del pallet 26-904 siguió visible |
| Nuevo ingreso duplicado para capturar el envase | No se envió: se abrió el formulario y se canceló |
| Imágenes | Se revisaron para legibilidad y ausencia de credenciales y datos personales visibles |

Los perfiles y límites se contrastaron con la interfaz y el código. Solo se realizó el recorrido autenticado completo con **Jefe de Planta**. No se certifican los permisos de otros perfiles ni el acceso de Ayudante. Los límites 1–60 y el estado deshabilitado de los controles en sus extremos se comprobaron en el código; no se afirma haber enviado cantidades fuera del rango.

#### Diferencias observadas

- La historia solicita `PENDIENTE_UBICACION`; la aplicación registra `EN_CAMARA` con posición.
- Las fotos no se incluyen en el envío y la nota de calidad no se persiste en el controlador de creación.
- Al recargar se pierde el estado de sesión del frontend; la cámara puede verse, pero los paneles y el menú requieren volver a iniciar sesión.
- La fecha de envasado se genera al enviar y se guarda en un campo de fecha. En el detalle del ingreso realizado el 28-09-2026 se mostró 27-09-2026, 21:00, consistente con una conversión de zona horaria. No se corrigió código ni se presenta esa fecha como comportamiento correcto.
- La unidad visible es «cajas» incluso para Barril.

#### Prueba con un compañero — pendiente

Entregar el manual y una cuenta del entorno de prueba a una persona que no haya redactado los pasos. El entorno temporal usado para las capturas se apaga al finalizar; antes de esta revisión hay que disponer de un entorno de prueba activo. No usar la producción real ni reutilizar un código de lote ya registrado.

**Solicitud para el compañero:** «Registra un pallet de prueba siguiendo únicamente el manual. Usa un lote nuevo y una posición libre. Anota dónde necesitaste ayuda, qué indicación no coincidió con la pantalla y cómo comprobaste que quedó guardado».

| Tarea | Hecho / dificultad |
|---|---|
| Encontrar Vista de Cámara y Nuevo Ingreso | Pendiente |
| Completar estilo, lote, cantidad y envase | Pendiente |
| Interpretar la ubicación y el nivel | Pendiente |
| Confirmar una sola vez y encontrar el resultado | Pendiente |
| Recuperar el acceso y verificar tras recargar | Pendiente |
| Entender qué hacer ante un error o envío dudoso | Pendiente |

**Revisor:** pendiente · **Fecha:** pendiente · **Observaciones:** pendientes.

Criterio de aceptación: la persona completa el recorrido sin instrucciones adicionales y reconoce el lote, cantidad, envase, estado y ubicación correctos. Ajustar los pasos donde pida ayuda y repetir esas partes antes de marcar esta revisión como aprobada.

<a id="validacion-hu-06"></a>

### 10.4. Validación de HU-06

**Historia:** [HU-06 — Gemelo Digital 2D — Bodega 1](https://trello.com/c/bUMsBE5E).

**Fecha:** 28-09-2026 · **Edición del manual:** 1.2. Se consultó la API local y una copia temporal del frontend, sin crear, mover, despachar ni modificar pallets. Las capturas excluyen la identidad de la cuenta.

#### Comprobaciones

| Comprobación | Resultado |
|---|---|
| Consulta de la cámara principal | La API devolvió Bodega 1, 23 pallets posicionados; 21 En Cámara y 2 En Camión. |
| Resumen del mapa | Se observaron 21/45 pallets y 15 posiciones ocupadas. Los 2 En Camión no ocupan una celda visual. |
| Jefe de Planta | Acceso a Vista de Cámara y apertura del lote 26-003 desde N2. |
| Calidad | Acceso a Vista de Cámara con interfaz Operario y apertura del lote 26-016. |
| Detalle de nivel | El lote 26-003 mostró IPA, 48 cajas, Barril y En Cámara. |
| Código de colores y torres | Contrastados con las capturas y la leyenda del código. |
| Guardado de movimientos, despacho y notas | No ejecutados; no forman parte de esta validación de consulta. |

#### Límites de la versión documentada

- La historia menciona niveles de barriles/Petainer. La API conserva el nombre Petainer, pero la representación visual utiliza el dibujo de barril para envases distintos de Lata. El seed no contiene un pallet Petainer para validar sus niveles. No se da ese criterio por comprobado.
- Las torres se consultan tocando directamente cada nivel en la grilla; se abre un panel lateral «Detalles del Lote». No se describe un selector intermedio de niveles que no se haya observado.
- La grilla usa la capacidad de referencia 45 del frontend. No se comprobó su sincronización ante cambios de capacidad en la base de datos.
- SWR consulta y revalida los datos; no hay un intervalo de actualización explícito ni suscripción en tiempo real en `usePallets`. No se certifica una latencia de actualización.
- La vista no presenta un estado de error o carga diferenciado: antes de recibir los datos o ante un fallo puede parecer vacía.
- Zona Barriles muestra columnas 1–3, que corresponden a las columnas generales 4–6. Zona Extra muestra A2/A3 aunque se corresponde con la fila interna D. El manual utiliza zona y lote para evitar ambigüedades.
- Las alertas usan la fecha de envasado y límites definidos en el frontend. Permanece la diferencia de fecha/zona horaria registrada en la validación de HU-03; no se certifica el cálculo operativo de las alertas.
- El frontend muestra Reorganizar para Jefe de Planta y previsualiza movimientos. El router de pallets revisado no tiene la ruta PATCH que invoca ese guardado; por ello no se presenta el movimiento persistente como una función validada.
- La solicitud T-01 se añadió al capítulo 4 como propuesta. La cuarta fila y la sección de latas de la primera columna de Barriles aún requieren definición; no forman parte de la validación del mapa capturado el 28-09-2026.

#### Revisión con un compañero — pendiente

Solicitar que, usando solo el capítulo 4, entre a la cámara, distinga pallets de posiciones ocupadas, identifique las tres zonas, consulte un nivel de una torre y cierre el detalle sin modificar datos. Debe reconocer qué indican los colores y qué debe hacer si el mapa aparece vacío inesperadamente.

**Revisor, fecha y observaciones:** pendientes. Ajustar cualquier paso que requiera ayuda antes de aprobar la revisión de comprensión.

<a id="validacion-hu-11"></a>

### 10.5. Validación de HU-11

**Historia:** [HU-11 — Despacho de pallets (1 y varios) (5 SP)](https://trello.com/c/3jhBa3jN).

**Fecha:** 29-09-2026 · **Edición del manual:** 1.4.

**Código consultado:** frontend 0.1.0 (`952dfde`) y backend 1.0.0 (`bf5a1d7`). Los capítulos anteriores conservan sus comprobaciones históricas; no se han vuelto a certificar en esta edición.

#### Método y evidencia

Se revisaron los formularios individual y múltiple, Alertas FIFO, Inventario, el detalle de pallet, el contexto de la aplicación, el historial y los servicios de despacho. Las capturas usan los componentes del frontend local con respuestas de datos interceptadas en el navegador. La cuenta, los pallets y los movimientos son ficticios; las operaciones solo cambian datos temporales en memoria. No se modificaron inventario, usuarios, posiciones ni movimientos de la base habitual.

| Comprobación | Resultado y alcance |
|---|---|
| Entrada por Alertas FIFO con Jefe de Planta | Recorrida en navegador con sesión simulada; figura 5.1. |
| Formulario individual sin destino | Confirmación deshabilitada; figura 5.2. |
| Formulario individual completo | Lote 26-901 y Pedido DEMO-18 · Ruta Sur; figura 5.3. Envío y cierre con respuesta simulada. |
| Advertencia FIFO individual | 26-903 detecta 26-901 y 26-902 anteriores; figura 5.4. Se canceló la advertencia y luego el formulario. |
| Selección múltiple | Casillas de 26-903 y 26-904 y contador Despachar 2; figura 5.5. |
| Advertencia por un pallet anterior omitido | Casilla sin marcar y confirmación deshabilitada; figura 5.6. No se envió la excepción. |
| Mezcla de envases | Resumen de 26-902 y 26-903 en Lata, y 26-904 en Barril, con un destino común; figura 5.7. |
| Error de disponibilidad | Respuesta 409 simulada, sin modificar los datos de demostración, y mensaje visible; figura 5.10. Se canceló y preparó nuevamente la selección. |
| Resultado e historial | Un pallet restante en cámara y cuatro registros de despacho simulados; figuras 5.8 y 5.9. No constituyen prueba de persistencia MySQL. |
| Imágenes | Revisadas para legibilidad, campos, botones y ausencia de contraseñas o datos de cuentas reales. |

#### Pruebas de lógica existentes

La ejecución directa de `tests/pallet-operations.test.ts` falla antes de ejecutar sus casos porque importa `../src/lib/pallet-operations`, archivo inexistente tras el traslado del servicio. Para comprobar la lógica sin modificar el repositorio de la aplicación, se ejecutó una copia temporal del mismo archivo sustituyendo únicamente esa importación por la ruta actual de `src/services/pallet-operations.service.ts`.

Los **cinco casos de esa copia temporal pasaron**, con una base simulada:

| Caso | Resultado |
|---|---|
| Despacho individual libera la cámara, compacta la torre y registra una sola salida | Aprobado; verifica estado EN_CAMION, posición y movimiento. |
| Despacho múltiple confirma todas las salidas y compacta la cámara | Aprobado. |
| Despacho múltiple inválido no guarda salidas parciales | Aprobado. |
| Reorganización conserva movimientos repetidos, compacta e inserta niveles | Aprobado; comprobación complementaria del servicio compartido. |
| Reorganización inválida revierte cambios y rechaza conflictos o permisos insuficientes | Aprobado; no certifica una política exclusiva de roles para despacho. |

Estas pruebas verifican el comportamiento del servicio frente a una base simulada. No se ejecutó la prueba de integración MySQL ni se midió la persistencia real tras recargar. La importación original sigue pendiente de corrección fuera del alcance de este manual.

#### Comparación con Trello y límites

| Criterio o comportamiento | Implementación encontrada |
|---|---|
| Despachar uno o varios pallets de lata o barril | Existen formulario individual y selección múltiple en Alertas FIFO. El grupo utiliza un destino común y despacha pallets completos. |
| Estado final DESPACHADO | Diferencia: el servicio guarda EN_CAMION y la notificación individual muestra En Camión. No hay transición final a DESPACHADO en esta operación. |
| Descontar stock | En el parcial, el servicio descuenta la cantidad enviada en el pallet y en su posición. En la salida completa retira la asociación con la posición. No reduce a cero la cantidad del pallet que sale ni prueba un descuento global en todas las bodegas. Inventario se alimenta de la grilla de cámara. |
| Liberar o actualizar posición | Un parcial conserva posición y nivel. Una salida completa elimina la asociación con la posición y compacta los niveles restantes en la misma transacción. La imagen del resultado es simulada; la lógica se comprobó con los casos indicados. |
| Priorizar FEFO/FIFO | Alertas ordena por vencimiento, fecha de ingreso e identificador numérico. Los avisos de despacho comparan fechas de envasado entre pallets del mismo estilo, incluso si tienen distinto envase. No se valida una política FEFO completa basada en vencimientos configurados. |
| Excepciones FIFO | El individual ofrece Despachar de todos modos y el múltiple una casilla. El servidor no recibe una justificación ni una confirmación FIFO específica y no vuelve a ejecutar esa comparación. No se certifica bloqueo de excepciones desde el servidor. |
| Personal de Reparto y Jefe de Planta | Ambos tienen acceso al menú Alertas FIFO según el frontend. El servicio exige una cuenta activa para despachar, pero no restringe esa operación exclusivamente a esos dos roles. Solo se recorrió visualmente Jefe de Planta con sesión simulada. |
| Consistencia de varios pallets | El servicio valida todos los seleccionados y usa una transacción serializable. Un pallet no disponible provoca rechazo del grupo; las pruebas simuladas comprueban ausencia de salidas parciales. |
| Historial | Registra un movimiento por pallet con destino, cantidad y usuario. Puede registrar además cambios de posición de pallets que quedan en una torre. La vista consulta los últimos 100 movimientos y luego filtra por fecha y tipo. |
| Validaciones | Destino obligatorio de 1 a 150 caracteres tras quitar espacios extremos; grupo de 1 a 200 identificadores positivos distintos. El despacho individual admite una cantidad entera positiva hasta el saldo disponible; el múltiple continúa siendo completo. |

Las cifras de tiempo, colores y fechas de las capturas son ilustrativas. Continúan los límites de interpretación de fechas descritos en los capítulos anteriores. No se cambiaron código, políticas, estado de la historia en Trello ni datos operativos como parte de esta documentación.

#### Revisión con un compañero — pendiente

En un entorno de pruebas aislado, preparar pallets de lata y barril, al menos dos del mismo estilo con fechas diferentes y una torre. Entregar el capítulo 5 y solicitar: «Despacha un pallet al destino de prueba; luego selecciona varios con un destino común. Reconoce la advertencia FIFO, cancela una selección incorrecta y verifica las salidas y el espacio restante usando solo el manual».

| Tarea | Resultado |
|---|---|
| Localizar lote, envase, cantidad y posición | Pendiente |
| Registrar un destino y un despacho individual | Pendiente |
| Interpretar y cancelar una advertencia FIFO | Pendiente |
| Seleccionar pallets de lata y barril y distinguir pallets de lotes | Pendiente |
| Corregir la omisión de un lote anterior en el envío múltiple | Pendiente |
| Verificar mapa, niveles e historial sin repetir el despacho | Pendiente |
| Explicar En Camión frente a entrega final y cómo actuar ante un error | Pendiente |

**Revisor, fecha y observaciones:** pendientes. Ajustar los pasos que requieran ayuda y repetirlos antes de aprobar la revisión de comprensión.

<a id="validacion-hu-14"></a>

### 10.6. Validación de HU-14 — pendiente

**Historia:** HU-14 — Alertas FEFO/FIFO y de vencimiento (5 SP).

**Estado:** capítulo redactado a partir del SRS Técnico v0.3 y de las pantallas de la versión actual (Panel principal, Alertas FIFO y Vista de Cámara), con datos de ejemplo. **Falta la verificación contra el código y la revisión de comprensión con un compañero.**

#### Comprobaciones pendientes

| Comprobación | Estado |
|---|---|
| Nombre exacto del menú y subtítulo («Alertas FIFO» / «Prioridad de salida por criticidad y tolerancia») | Pendiente de contraste con la interfaz |
| Chips de resumen y pestañas con sus conteos | Pendiente |
| Barra «Tiempo consumido» (formato horas consumidas / límite del estilo) | Pendiente |
| Umbrales de criticidad (Crítico < 6 h, Preventivo 6–12 h, Óptimo ≥ 12 h) | Pendiente de verificación en el código |
| Separación de las alertas Fuera de frío y Vencimiento | Documentada como parcial (un solo cálculo desde el envasado); confirmar en el código |
| Diferencia de criticidad entre esta pantalla y la Lista de ingresos (H-08) | Pendiente de reproducción |
| Cálculo del tiempo desde el envasado vs. desde el registro en patio (H-07) | Pendiente de verificación |

#### Revisión con un compañero — pendiente

Entregar el capítulo 6 y solicitar: «Consulta el resumen del Panel principal y abre Alertas FIFO. Identifica un lote crítico, interpreta su barra de tiempo, filtra por nivel y ubica el lote con Ver en Cámara, usando solo el manual».

**Revisor, fecha y observaciones:** pendientes.

<a id="validacion-hu-10"></a>

### 10.7. Validación de HU-10 — pendiente

**Historia:** HU-10 — Configuración Data-Driven de parámetros (5 SP).

**Estado:** capítulo redactado a partir del SRS Técnico v0.3 y de la pantalla de Configuración de la versión actual, con datos de ejemplo. **Falta la verificación contra el código y la revisión de comprensión con un compañero.**

#### Comprobaciones pendientes

| Comprobación | Estado |
|---|---|
| Secciones de Configuración y su orden (Permisos, Tipos de envase, Tipos de cerveza, Tipos de alertas) | Pendiente de contraste con la interfaz |
| Formulario de cerveza (nombre, vida útil, máximo fuera de cámara, registro activo) y su aviso sobre pallets ya registrados | Pendiente |
| Formulario de envase (solo nombre y estado; sin cantidad por pallet) | Pendiente de verificación |
| Formulario de alerta de stock (tipo y umbral en unidades) | Pendiente |
| Tabla de permisos por cargo de solo consulta («Nuevo cargo» y «Editar» deshabilitados) | Pendiente |
| Acceso restringido a Jefe de Planta; rol previsto de Calidad (DPO-018) | Pendiente de verificación |
| Aplicación inmediata de los cambios en los cálculos (RF-CFG-05) | Documentada como parcial; confirmar en el código |
| Ausencia de sección de temperatura (DPO-027) | Confirmada en las capturas; verificar en el código |
| Registro de auditoría de los cambios de configuración | Documentado como ausente; confirmar |

#### Revisión con un compañero — pendiente

Entregar el capítulo 7 y solicitar: «Abre Configuración, agrega un estilo de cerveza ficticio con su vida útil y su máximo fuera de cámara, revisa los tipos de envase y de alerta, y consulta la tabla de permisos por cargo, usando solo el manual».

**Revisor, fecha y observaciones:** pendientes.

<a id="validacion-hu-04"></a>

### 10.8. Revisión de HU-04 — ingreso masivo a Patio

**Historia:** [HU-04 — Ingreso masivo](https://trello.com/c/ZSnLfp7P), ubicada en **In progress** al 20-10-2026. El checklist de desarrollo de la tarjeta figura completado, pero la validación del Product Owner y la prueba formal del flujo siguen pendientes en Trello.

#### Evidencia utilizada para esta edición

| Comprobación | Evidencia y límite |
|---|---|
| Formulario de Patio | Se contrastaron en el código las selecciones de estilo y envase, el lote, la cantidad por pallet, las fotos, el número de pallets, la nota opcional y las validaciones visibles. Figuras 3.6 y 3.8. |
| Guardado | El servicio crea el lote y todos sus pallets dentro de una transacción. Los pallets reciben estado `PATIO`, la misma cantidad y fechas, y distintos IDs. |
| Visualización | La respuesta añade las nuevas filas al inventario de Patio sin esperar una recarga. La figura 3.7, proporcionada durante el desarrollo, muestra cinco filas de un mismo lote. |
| Capturas | Son ejemplos de distintas etapas del desarrollo; no constituyen por sí solas una prueba de guardado ejecutada para esta edición. La figura 3.7 tiene un estilo de tabla anterior. |
| Lote existente | Se pueden añadir pallets a un lote registrado en Patio o Cámara si se mantiene la misma cerveza. Los nuevos IDs, posiciones, notas y filas pertenecen solo al ingreso nuevo; la fecha de envasado del lote se conserva. |
| Funciones posteriores | El traslado a cámara sigue deshabilitado. La edición de pallets se desarrolla por separado en HU-12. |

#### Comprobaciones pendientes

En un entorno de prueba, registrar un lote nuevo con varios pallets, verificar que el número de filas y los IDs coincidan con lo solicitado, actualizar Patio y comprobar la persistencia. Después, añadir uno o varios pallets al mismo lote en Patio y a otro lote que ya exista en Cámara; verificar que aparezcan solo las filas nuevas y que se conserve la cerveza y la fecha original. Probar una cerveza distinta para confirmar que se rechaza, y una foto inválida para comprobar su mensaje. Usar datos de prueba autorizados.

Solicitar después a una persona ajena a la redacción que complete el recorrido de la sección 3.7 usando solo el manual. Debe distinguir **cantidad por pallet** de **número de pallets**, confirmar el estado **En patio** y saber qué comprobar antes de reintentar ante un error.

**Revisor, fecha y observaciones:** pendientes.

<a id="validacion-hu-08"></a>

### 10.9. Validación de HU-08

**Historia:** HU-08 — Detalle extendido del lote y búsqueda de lote (Trello, checklist «Criterios de Aceptación (PO)»).

**Fecha:** 07-12-2026 · **Edición del manual:** 2.0. Se contrastó la sección 4.9 con el código de `main` (frontend `2c33e12`, backend `86442cd`, con HU-09 ya integrada) y con la ejecución de QA en un entorno local con datos de prueba. Las evidencias de los 13 casos están en la planilla «Casos de prueba QA Sprint 2» (lista Recursos de Trello).

#### Comprobaciones (QA)

Casos de la planilla `CORTE_Sprint2_Casos_de_Prueba_PLANTILLA`, pestaña HU-08:

| Caso | Criterio | Resultado |
|---|---|---|
| HU08-CP-01 | CA-01 datos del detalle | Aprobado (02-12-2026) |
| HU08-CP-02 | CA-02 fecha de envasado y vencimiento | Aprobado (07-12-2026, re-ejecutado en main) |
| HU08-CP-03 | CA-07 búsqueda por código completo | Aprobado (07-12-2026, re-ejecutado en main) |
| HU08-CP-04 | CA-11 error de carga y Reintentar | Aprobado (02-12-2026) |
| HU08-CP-05 | CA-03 historial del más reciente al más antiguo | Aprobado (07-12-2026, re-ejecutado en main) |
| HU08-CP-06 | CA-03 historial para todos los cargos | Falló el 02-12 (Reparto sin historial); aprobado en la re-prueba del 07-12-2026 |
| HU08-CP-07 | CA-04 «Sin movimientos registrados» | Aprobado (02-12-2026) |
| HU08-CP-08 | CA-05 pallets activos y despachados del lote | Bloqueado el 02-12 (dependía de HU-09); aprobado el 07-12-2026 con HU-09 integrada (lote 26-801: 2 pallets En Cámara y 1 Despachado) |
| HU08-CP-09 | CA-05 sin pallets eliminados | Falló el 02-12 (eliminados visibles); aprobado en la re-prueba del 07-12-2026 |
| HU08-CP-10 | CA-06 abrir otro pallet del lote | Aprobado (02-12-2026) |
| HU08-CP-11 | CA-08 búsqueda parcial y sin mayúsculas | Aprobado (07-12-2026, re-ejecutado en main) |
| HU08-CP-12 | CA-09 lote inexistente y campo vacío | Aprobado (07-12-2026, re-ejecutado en main) |
| HU08-CP-13 | CA-10 Limpiar | Aprobado (02-12-2026) |

#### Límites de la versión documentada

- La lista de pallets del lote con un pallet despachado (CP-08) se probó el 07-12-2026 con HU-09 integrada.
- En CP-06 no se probó el cargo Ayudante: no hay cuentas con ese cargo en la base de QA.
- La búsqueda solo considera los pallets En Cámara de esta cámara. Un lote inexistente y uno que está solo en Patio muestran el mismo mensaje (observación de QA en CP-12; es el comportamiento acordado).
- QA observó en CP-01 que el panel de detalle puede quedar estrecho con las secciones nuevas. No bloquea.

#### Revisión con un compañero — pendiente

Entregar la sección 4.9 y una cuenta de prueba, y solicitar: «Busca el lote que te indicamos, abre uno de sus pallets, revisa quién lo movió por última vez, abre otro pallet del mismo lote desde la lista y limpia la búsqueda, usando solo el manual».

**Revisor, fecha y observaciones:** pendientes.


<a id="validacion-hu-09"></a>

### 10.10. Validación de HU-09

**Historia:** HU-09 — Gestión de ingresos del Patio (Trello, checklist «Criterios de Aceptación (PO)»).

**Fecha:** 10-12-2026 · **Edición del manual:** 2.0. Se contrastó la sección 4.10 con el código de la rama `codex/hu-09-gestion-de-ingresos-del-patio` (backend `d737eef`, frontend `a3976f4`), fusionada en `main` ese día, y con la ejecución de QA en un entorno local con datos de prueba.

#### Comprobaciones (QA)

Casos de la planilla `CORTE_Sprint2_Casos_de_Prueba_PLANTILLA`, pestaña HU-09:

| Caso | Criterio | Resultado |
|---|---|---|
| HU09-CP-01 | CA-01 ingresar un pallet | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-02 | CA-01 y CA-14 ingresar con cada cargo | Falló el 05-12 (Personal de reparto no podía ingresar); aprobado el 10-12-2026 con Encargado de calidad, Operario/Ayudante y Personal de reparto (201 Created). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `d737eef` · frontend `a3976f4` (10-12-2026) |
| HU09-CP-03 | CA-02 formato del lote | Aprobado (11-12-2026) con la misma evidencia del 05-12-2026. El PO corrigió el criterio, que fijaba el año actual: lo único que se exige es el formato AA-001 a AA-999, y el año lo escribe el usuario (por ejemplo, un lote del año anterior). Rama `main`, backend `5ac57f7` · frontend `7084be0` (11-12-2026) |
| HU09-CP-04 | CA-03 límites de cantidad, pallets y nota | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-05 | CA-04 solo ingreso manual | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-06 | CA-05 editar un pallet | Aprobado (05-12-2026); con hallazgo: se podía guardar 56 unidades de barril. Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-07 | CA-06 editar el lote, con cerveza | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-08 | CA-07 validaciones al editar | Falló el 05-12 (cantidad no autorizada); aprobado el 10-12-2026 con el máximo por envase. Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `d737eef` · frontend `a3976f4` (10-12-2026) |
| HU09-CP-09 | CA-08 corregir notas | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-10 | CA-09 edición concurrente | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-11 | CA-10 eliminar con baja lógica | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-12 | CA-11 trazabilidad de la baja (también verifica CA-16: el detalle del pallet en Patio muestra su nota de calidad) | Bloqueado el 05-12; aprobado el 10-12-2026 (pallet ELIMINADO fuera del inventario, nota e historial conservados). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `d737eef` · frontend `a3976f4` (10-12-2026) |
| HU09-CP-13 | CA-12 ELIMINADO oculto | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-14 | CA-13 cancelar la eliminación | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |
| HU09-CP-15 | CA-14 permisos | Falló el 05-12 (un cargo sin permiso podía editar); aprobado el 10-12-2026 (403 para Operario/Ayudante y Personal de reparto). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `d737eef` · frontend `a3976f4` (10-12-2026) |
| HU09-CP-16 | CA-15 mensajes de error | Aprobado (05-12-2026). Rama `codex/hu-09-gestion-de-ingresos-del-patio`, backend `23c9768` · frontend `c2b0c29` (05-12-2026) |

#### Límites de la versión documentada

- El máximo por envase se leyó de la base con los valores iniciales de la sección 4.10. Si el Jefe de Planta los cambia, la sección debe reflejar los valores vigentes.
- Los pallets eliminados no se pueden consultar desde la pantalla: la comprobación de su historial se hizo con la consola del navegador y con la base de datos.
- La columna Editar y Eliminar sigue visible en la cabecera de la tabla para los cargos sin permiso, con las celdas vacías.

#### Revisión con un compañero — pendiente

Entregar la sección 4.10 y una cuenta de prueba, y solicitar: «Registra un pallet con una nota, corrige su cantidad, corrige la nota y elimínalo, usando solo el manual».

**Revisor, fecha y observaciones:** pendientes.

<a id="validacion-hu-18"></a>

### 10.11. Validación de HU-18

**Historia:** HU-18 — Bodega 2 y traspasos entre ubicaciones.

**Fecha:** 21-12-2026 · **Edición del manual:** 2.1. Se contrastó el capítulo 8 contra el código de `main` (`frontend_corte` `f15588b`, `backend_corte` `023536d`) y contra las pruebas automatizadas del backend (`npm test`: 74/74 pruebas unitarias/de servicio aprobadas) y el build de producción del frontend (`next build`: 17/17 rutas compiladas).

#### Comprobaciones automatizadas contrastadas

| Suite / Caso | Criterio verificado | Resultado |
|---|---|---|
| `tests/bodega2-stock.test.ts` | CA-01 / CA-02: inventario de Bodega 2 por lote, vencimiento, tope configurado de Caja Latas, fallback de 72 cajas y rechazo a usuarios inactivos | Aprobado (21-12-2026) |
| `tests/bodega-2-sql.test.ts` | Migración idempotente: estado `DESARMADO` y tabla `stock_bodega_2` | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | CA-01: rechazo 400 a barriles y Petainer hacia Bodega 2 | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | CA-04: traspaso Patio → Cámara ubica pallets y registra Movimiento + Auditoría | Aprobado (21-12-2026) |
| `tests/pallet-patio.test.ts` | CA-04b: devolver de Cámara a Patio exige Jefe de Planta o Encargado de calidad, compacta torre y registra Movimiento + Auditoría | Aprobado (21-12-2026) |
| `tests/actividad-edicion.test.ts` | CA-04b: devolver a Patio aparece como Movimiento (traspaso) y no como Despacho | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | CA-05: los 4 endpoints de traspasos rechazan con 403 a Ayudante y Personal de reparto | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | CA-06: desarmar pallet de latas desde Cámara a Bodega 2 suma cajas al lote y registra auditoría | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | CA-07 / CA-08 / CA-11: armado automático de 105 cajas en pallets de 72 y 33 sin mezclar lotes y descuento de stock en Bodega 2 | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | CA-10: bloqueo 409 si la cantidad solicitada supera el stock disponible en Bodega 2 | Aprobado (21-12-2026) |
| `tests/traspasos.test.ts` | Bodega 2 → Cámara rechaza celdas repetidas y acepta celdas válidas de latas en nivel 1 | Aprobado (21-12-2026) |

#### Límites de la versión documentada

- El tope de armado automático se obtiene del envase de cajas de latas en **Configuración** (72 cajas por defecto si el envase no existe). Si el Jefe de Planta lo cambia, el asistente aplica el nuevo máximo sin reiniciar.
- Las capturas de pantalla de la interfaz de Bodega 2 y del Asistente de Traspasos quedan pendientes de incorporar en `Manuales/imagenes/hu-18/`.
- Las pruebas automatizadas validan las reglas con base simulada; queda pendiente la verificación visual de extremo a extremo sobre el servidor desplegado con un compañero.

#### Revisión con un compañero — pendiente

Entregar el capítulo 8 y una cuenta de prueba con cargo **Encargado de calidad** o **Jefe de Planta**, y solicitar: «Consulta Bodega 2, desarma un pallet de latas desde Patio hacia Bodega 2, vuelve a armar 105 cajas hacia Patio comprobando la vista previa de 72 + 33, ingresa un pallet de Patio a Cámara en el mapa 2D y devuélvelo a Patio con el atajo del detalle, usando solo el manual».

**Revisor, fecha y observaciones:** pendientes.

<a id="validacion-hu-05-15"></a>

### 10.12. Validación de HU-05 y HU-15

**Historias:** [HU-05 — Algoritmo de sugerencia de ubicación óptima](https://trello.com/c/mSJEVpfp) y [HU-15 — Organización de la cámara](https://trello.com/c/5VrupLrF) (Trello, checklists «Criterios de Aceptación (PO)»).

**Fecha:** 22-12-2026 · **Edición del manual:** 2.2. Se contrastó el capítulo 9 contra el código integrado en `main` (`backend_corte` `8e98241` / PR #16 y `frontend_corte` `ff97865` / PR #30), contra la batería de pruebas automatizadas del backend (`npm run build && npm test`: **90/90 pruebas aprobadas**), la verificación de tipos y pruebas del frontend (`tsc --noEmit`, `apilado.test.ts`, `posiciones-camara.test.ts`, `traspasos.test.ts`) y los casos de prueba registrados en la planilla oficial de QA (`CORTE_Sprint2_Casos_de_Prueba_PLANTILLA`, pestañas `HU-05` con 21 casos y `HU-15` con 18 casos).

#### Comprobaciones automatizadas y de prototipo contrastadas

| Suite / Verificación | Criterios verificados | Resultado |
|---|---|---|
| `tests/organizacion-motor.test.ts` (16 pruebas) | HU-05 CA-01 a CA-16 y regresiones HU-15: layout de `47` lugares (`37` barriles), bloqueos `D1/D5/D6`, tope `D4 <= 2`, Petainer siempre al tope (12 Petainers + 10 barriles → 11 arriba, 1 en patio), cascada de latas en emergencia (`D3 → D4 → C4 → B4 → A4 → patio`), prioridad de salida a patio (`Stout → Ámbar → IPA → Lager`), 0 traslados si ya está ordenada, rechazo de datos inválidos, rendimiento `<= 1000 ms` con cámara llena + 10 en patio, umbrales de horas fuera desde BD, estilos especiales (`IPA Citra`, `Kombucha`), formato de lote `AA-XXX` y prevención de pasos `origen === destino` | Aprobado (22-12-2026) |
| Prototipo `demos/hu05/ejemplos/bordes` y `demos/hu05/dataset/csv` | HU-05 CA-14: verificación exhaustiva sobre los **37 casos de borde** y **61 casos del dataset** del prototipo | Aprobado — **0 anomalías físicas** (21-12-2026) |
| Pruebas E2E en vivo contra MySQL (`GET /api/organizacion/plan` y `POST /api/organizacion/paso`) | HU-15 CA-01 a CA-11: acceso para los 4 cargos activos, persistencia paso a paso con movimiento y auditoría agrupada, rechazo `409` por concurrencia sin revertir pasos previos y 6 casos de borde críticos (`D04`, `E03`, `A05`, `A10`, `B04`, `G01`) | Aprobado (21-12-2026) |
| Frontend (`tsc --noEmit` + pruebas de mapa y apilado) | Coordenadas unificadas `A1–D6`, capacidad `47`, `D4 <= 2`, renombrado **Mover pallets** y rutas `/organizar` y `/camara` | Aprobado (22-12-2026) |

#### Límites de la versión documentada

- El criterio opcional **HU-15 CA-02b** (*«Recalcular con otro orden»*) quedó catalogado como ideal y no bloqueante según Trello; el botón **Recalcular** regenera el plan óptimo desde el estado actual de Cámara y Patio.
- Las capturas de pantalla definitivas de la vista `/organizar` y del Modo Guiado quedan pendientes de incorporar en `Manuales/imagenes/hu-05-15/`.
- En la planilla oficial de QA (`HU-05` y `HU-15`), los primeros casos ya cuentan con validación manual y el resto queda listo para cierre formal por QA sobre `main`.

#### Revisión con un compañero — pendiente

Entregar el capítulo 9 y una cuenta de prueba con cualquier cargo activo, y solicitar: «Entra a Organizar, revisa las alertas del plan y simula los traslados hasta el Resultado final, inicia el Modo Guiado confirmando el modal, guarda el primer paso con Hecho, pausa y comprueba que al volver solo quedan los pasos pendientes, usando solo el manual».

**Revisor, fecha y observaciones:** pendientes.
