## ¿Qué hará la aplicación?

"Gastro & Hub" será una herramienta integral para la operativa hostelera, con foco en tiempo real y facilidad de uso. Permitirá a bares y restaurantes gestionar comandas, inventario, turnos y menús de manera eficiente, centralizando la operativa en una solución tecnológica accesible y escalable.

## Requisitos que debe cumplir la aplicación

### Requisitos Funcionales

#### Gestión de Comandas

- **RF-001**: Diseñar un layout de restaurante con mesas desde la interfaz del gerente o dueño.  
  - *Descripción*: Usuarios con permisos altos (gerente o dueño) crean un diseño básico del restaurante en una ventana interactiva, colocando mesas con un número único y posición aproximada.  
  - *Datos*: `id_layout (auto-generado), id_usuario (FK), lista_mesas (array de {id_mesa (entero 1-99), posicion_x (entero), posicion_y (entero)}), timestamp_creacion (ISO 8601)`.  
  - *Condición*: Solo un layout activo por restaurante; requiere permisos de gerente o dueño.

- **RF-002**: Modificar un layout existente desde la interfaz del gerente o dueño.  
  - *Descripción*: El gerente o dueño edita la posición o elimina/agrega mesas en el layout activo, con confirmación.  
  - *Datos*: `id_layout, lista_mesas (actualizada), timestamp_modificacion`.  
  - *Condición*: Solo editable por gerente o dueño; cambios se reflejan tras guardar.

- **RF-003**: Mostrar el layout de mesas al registrar una comanda desde la interfaz del camarero.  
  - *Descripción*: El camarero ve el layout activo con mesas numeradas y selecciona una al registrar una comanda, resaltando su estado (disponible, ocupada, reservada).  
  - *Datos*: `id_layout, lista_mesas (id_mesa, estado), id_mesa_seleccionada`.  
  - *Condición*: Solo mesas disponibles o reservadas (si se convierten a ocupadas) son seleccionables.

- **RF-004**: Registrar una comanda desde un dispositivo móvil en la interfaz del camarero.  
  - *Descripción*: El camarero selecciona ítems del menú, indica la mesa desde el layout (RF-003), y añade notas opcionales, generando un registro con ID único.  
  - *Datos*: `id_comanda (auto-generado), id_usuario (FK), id_mesa (FK de layout), lista_items (array de id_item y cantidad), notas (texto, máx. 100 caracteres), timestamp (ISO 8601)`.  
  - *Condición*: La comanda se guarda localmente antes de enviarse.

- **RF-005**: Enviar una comanda registrada a la cocina mediante WebSocket.  
  - *Descripción*: Una vez registrada (RF-004), la comanda se transmite instantáneamente a la cocina a través de un canal WebSocket específico.  
  - *Datos*: `id_comanda, lista_items, id_mesa, notas, timestamp`.  
  - *Condición*: Requiere conexión activa; si falla, se reintenta cada 5 segundos.

- **RF-006**: Notificar a la cocina mediante WebSocket sobre una nueva comanda enviada.  
  - *Descripción*: El sistema emite una notificación automática al canal WebSocket de la cocina al recibir una comanda (RF-005), mostrando un resumen en la interfaz del cocinero.  
  - *Datos*: `id_comanda, lista_items (nombres), timestamp`.  
  - *Condición*: La notificación es visible hasta que el cocinero la reconoce.

- **RF-007**: Enviar una notificación push opcional al cocinero para nuevas comandas.  
  - *Descripción*: Además del WebSocket (RF-006), el cocinero recibe una notificación push en su dispositivo si está configurada, con un resumen breve.  
  - *Datos*: `id_comanda, mensaje ("Nueva comanda #ID")`.  
  - *Condición*: Configurable por usuario en ajustes.

- **RF-008**: Consultar comandas filtradas por estado desde la interfaz.  
  - *Descripción*: El usuario (camarero o cocinero) ve una lista de comandas filtradas por estado actual, con opción de filtrar por mesa (id_mesa) o fecha.  
  - *Datos*: `estado (pendiente/en_preparacion/completada/rechazada), id_mesa (opcional), fecha (rango, YYYY-MM-DD)`.  
  - *Condición*: Devuelve hasta 50 comandas por consulta, ordenadas por timestamp descendente.

- **RF-009**: Responder a consultas de comandas en menos de 1 segundo desde la interfaz.  
  - *Descripción*: Al consultar comandas filtradas por estado (RF-008), el sistema devuelve los resultados en menos de 1 segundo para hasta 1,000 comandas activas.  
  - *Datos*: `estado, id_mesa (opcional), fecha (opcional), lista_resultados`.  
  - *Condición*: Medido en red local con latencia < 50ms.

- **RF-010**: Añadir una nota personalizada a una comanda existente desde la interfaz del camarero.  
  - *Descripción*: El camarero edita una comanda pendiente para incluir o modificar una nota antes de que la cocina la procese.  
  - *Datos*: `id_comanda, notas (texto, máx. 100 caracteres), timestamp_modificacion`.  
  - *Condición*: Solo editable si el estado es "pendiente".

- **RF-011**: Marcar una comanda como urgente desde la interfaz del camarero.  
  - *Descripción*: El camarero activa un indicador de prioridad al registrar o editar una comanda, resaltándola en la vista de la cocina.  
  - *Datos*: `id_comanda, prioridad (booleano, predeterminado false)`.  
  - *Condición*: Máximo 5 comandas urgentes simultáneas por turno.

- **RF-012**: Calcular y mostrar el tiempo estimado de preparación de una comanda.  
  - *Descripción*: Al registrar una comanda (RF-004), el sistema suma el tiempo predefinido de cada ítem (en minutos) y lo muestra al camarero.  
  - *Datos*: `id_comanda, tiempo_estimado (entero en minutos, calculado)`.  
  - *Ejemplo*: "Hamburguesa (10 min) + Refresco (2 min) = 12 min".

- **RF-013**: Actualizar el estado de una comanda a "en preparación" desde la interfaz del cocinero.  
  - *Descripción*: El cocinero selecciona una comanda pendiente y la marca como "en preparación" con un botón, actualizando la base de datos.  
  - *Datos*: `id_comanda, estado (en_preparacion), timestamp_actualizacion`.  
  - *Condición*: Solo comandas en "pendiente" pueden cambiarse.

- **RF-014**: Actualizar el estado de una comanda a "completada" desde la interfaz del cocinero.  
  - *Descripción*: El cocinero marca una comanda como "completada" al finalizarla, actualizando la base de datos y notificando al camarero.  
  - *Datos*: `id_comanda, estado (completada), timestamp_actualizacion`.  
  - *Condición*: Solo comandas en "en preparación" pueden cambiarse.

- **RF-015**: Cancelar una comanda desde la interfaz del camarero.  
  - *Descripción*: El camarero elimina una comanda, registrando un motivo y solicitando confirmación.  
  - *Datos*: `id_comanda, motivo_cancelacion (texto, máx. 50 caracteres), timestamp_cancelacion`.  
  - *Condición*: Requiere confirmación mediante botón "Sí/No".

- **RF-016**: Rechazar una comanda desde la interfaz del cocinero.  
  - *Descripción*: El cocinero selecciona una comanda en estado "pendiente" o "en preparación" y la rechaza, registrando un motivo obligatorio.  
  - *Datos*: `id_comanda, motivo_rechazo (texto, máx. 50 caracteres), id_usuario (FK del cocinero), timestamp_rechazo (ISO 8601)`.  
  - *Condición*: Requiere confirmación mediante botón "Sí/No".

- **RF-017**: Actualizar el estado de una comanda a "rechazada" en la base de datos.  
  - *Descripción*: Tras confirmar el rechazo (RF-016), el sistema cambia el estado a "rechazada" y guarda los detalles.  
  - *Datos*: `id_comanda, estado (rechazada), motivo_rechazo, timestamp_rechazo`.  
  - *Condición*: Solo comandas en "pendiente" o "en preparación" pueden ser rechazadas.

- **RF-018**: Notificar al camarero mediante WebSocket sobre una comanda rechazada.  
  - *Descripción*: Una vez rechazada (RF-017), el sistema envía una notificación automática al canal WebSocket del camarero, mostrando el motivo.  
  - *Datos*: `id_comanda, motivo_rechazo, timestamp_rechazo`.  
  - *Condición*: La notificación aparece hasta que se reconoce manualmente.

- **RF-019**: Enviar una notificación push opcional al camarero sobre una comanda rechazada.  
  - *Descripción*: Además del WebSocket (RF-018), el camarero recibe una notificación push si está configurada, con un resumen del rechazo.  
  - *Datos*: `id_comanda, mensaje ("Comanda #ID rechazada: [motivo]")`.  
  - *Condición*: Configurable por usuario en ajustes, enviada en < 2 segundos.

- **RF-020**: Generar un informe diario de comandas completadas para el dueño.  
  - *Descripción*: El sistema compila un informe al final del día con estadísticas de comandas completadas, accesible desde la interfaz del dueño.  
  - *Datos*: `fecha (YYYY-MM-DD), total_comandas (entero), items_mas_pedidos (lista top 5), ingresos_estimados (decimal)`.  
  - *Condición*: Solo muestra datos de comandas con estado "completada".

#### Gestión de Inventario

- **RF-021**: Crear un nuevo producto en el inventario desde la interfaz del dueño.  
  - *Descripción*: El dueño registra un producto nuevo con nombre, stock inicial y umbral mínimo en un formulario.  
  - *Datos*: `id_producto (auto-generado), nombre (texto, máx. 50 caracteres), stock_inicial (entero positivo), umbral_minimo (entero positivo)`.  
  - *Condición*: Nombre único entre productos.

- **RF-022**: Registrar manualmente una entrada de stock en el inventario desde la interfaz del dueño.  
  - *Descripción*: El dueño añade una cantidad de un producto al inventario, actualizando el stock actual.  
  - *Datos*: `id_producto, cantidad (entero positivo), timestamp_entrada`.  
  - *Condición*: Producto debe existir previamente.

- **RF-023**: Modificar los datos de un producto existente en el inventario desde la interfaz del dueño.  
  - *Descripción*: El dueño edita nombre, stock o umbral de un producto ya creado, con confirmación.  
  - *Datos*: `id_producto, nombre (nuevo), stock (nuevo), umbral_minimo (nuevo), timestamp_modificacion`.  
  - *Condición*: Stock no puede ser negativo.

- **RF-024**: Eliminar un producto del inventario desde la interfaz del dueño.  
  - *Descripción*: El dueño borra un producto del inventario, con confirmación explícita.  
  - *Datos*: `id_producto, timestamp_eliminacion`.  
  - *Condición*: Solo productos sin comandas activas asociadas.

- **RF-025**: Consultar el estado actual del inventario desde una pantalla dedicada.  
  - *Descripción*: El dueño ve una lista de productos con su stock, filtrable por estado (todos, bajo, agotado) o nombre.  
  - *Datos*: `id_producto, nombre, stock (entero), estado (calculado: bajo si < umbral, agotado si = 0)`.  
  - *Condición*: Lista paginada, 20 productos por página.

- **RF-026**: Configurar un umbral mínimo de stock para un producto desde la interfaz del dueño.  
  - *Descripción*: El dueño define un nivel mínimo para cada producto, usado para alertas.  
  - *Datos*: `id_producto, umbral_minimo (entero positivo)`.  
  - *Condición*: Umbral no puede superar el stock actual.

- **RF-027**: Restar stock del inventario al completar una comanda.  
  - *Descripción*: Al marcar una comanda como "completada" (RF-014), el sistema resta automáticamente la cantidad de cada ítem usado del inventario.  
  - *Datos*: `id_comanda, lista_items (id_item, cantidad), timestamp_resta`.  
  - *Condición*: Si el stock llega a 0, se marca como "agotado".

- **RF-028**: Notificar al dueño cuando el stock de un producto cae por debajo del umbral mínimo.  
  - *Descripción*: Tras restar stock (RF-027), si el nivel baja del umbral (RF-026), se muestra una alerta en la interfaz del dueño.  
  - *Datos*: `id_producto, nombre, stock_actual, umbral_minimo`.  
  - *Condición*: Alerta persistente hasta reabastecimiento o desactivación manual.

#### Gestión de Turnos

- **RF-029**: Crear un turno para un empleado desde la interfaz del gerente.  
  - *Descripción*: El gerente asigna un turno a un usuario en un calendario o formulario, especificando fecha y horas.  
  - *Datos*: `id_turno (auto-generado), id_usuario (FK), fecha (YYYY-MM-DD), hora_inicio (HH:MM), hora_fin (HH:MM)`.  
  - *Condición*: No permite solapamiento con otros turnos del mismo usuario.

- **RF-030**: Modificar un turno existente desde la interfaz del gerente.  
  - *Descripción*: El gerente edita la fecha u horas de un turno ya creado, con confirmación.  
  - *Datos*: `id_turno, fecha (nueva), hora_inicio (nueva), hora_fin (nueva), timestamp_modificacion`.  
  - *Condición*: Solo turnos futuros son editables.

- **RF-031**: Eliminar un turno existente desde la interfaz del gerente.  
  - *Descripción*: El gerente borra un turno, con confirmación explícita.  
  - *Datos*: `id_turno, timestamp_eliminacion`.  
  - *Condición*: Solo turnos futuros pueden eliminarse.

- **RF-032**: Mostrar una vista semanal de turnos por empleado en la interfaz del gerente.  
  - *Descripción*: El sistema genera un calendario o lista de turnos asignados para una semana seleccionada, filtrable por usuario.  
  - *Datos*: `semana (YYYY-WW), id_usuario (opcional), lista_turnos (id_turno, fecha, hora_inicio, hora_fin)`.  
  - *Condición*: Muestra hasta 7 días, ordenados cronológicamente.

#### Gestión de Menú

- **RF-033**: Crear una categoría para el menú desde la interfaz del dueño.  
  - *Descripción*: El dueño añade una categoría para organizar ítems.  
  - *Datos*: `id_categoria (auto-generado), nombre (texto, máx. 30 caracteres)`.  
  - *Condición*: Nombre único entre categorías.

- **RF-034**: Añadir un nuevo ítem al menú digital desde la interfaz del dueño.  
  - *Descripción*: El dueño crea un ítem con nombre, precio y categoría en un formulario.  
  - *Datos*: `id_item (auto-generado), nombre (texto, máx. 50 caracteres), precio (decimal, 2 decimales), id_categoria (FK)`.  
  - *Condición*: Nombre único dentro de la categoría.

- **RF-035**: Modificar un ítem existente del menú desde la interfaz del dueño.  
  - *Descripción*: El dueño edita nombre, precio o categoría de un ítem ya creado.  
  - *Datos*: `id_item, nombre (nuevo), precio (nuevo), id_categoria (nueva), timestamp_modificacion`.  
  - *Condición*: No permite duplicados de nombre en la misma categoría.

- **RF-036**: Eliminar un ítem del menú desde la interfaz del dueño.  
  - *Descripción*: El dueño borra un ítem, con confirmación explícita.  
  - *Datos*: `id_item, timestamp_eliminacion`.  
  - *Condición*: Solo ítems sin comandas activas asociadas.

- **RF-037**: Mostrar una lista desplegable de ítems organizados por categoría al registrar una comanda.  
  - *Descripción*: La interfaz del camarero muestra un desplegable con categorías y sus ítems activos para seleccionar al crear una comanda.  
  - *Datos*: `lista_categorias (id_categoria, nombre), lista_items (id_item, nombre, precio)`.  
  - *Condición*: Solo ítems activos (no eliminados) son visibles.

- **RF-038**: Generar un documento PDF del menú digital desde la API.  
  - *Descripción*: La API crea un PDF con todas las categorías e ítems activos del menú, incluyendo nombre, precio y descripción (si existe), al solicitarlo un empleado.  
  - *Datos*: `fecha_generacion (YYYY-MM-DD), lista_categorias (id_categoria, nombre), lista_items (nombre, precio)`.  
  - *Condición*: Formato A4, fuente legible (ej. Arial 12), generado en < 5 segundos.

- **RF-039**: Proporcionar un enlace público para descargar el PDF del menú desde la interfaz.  
  - *Descripción*: La interfaz muestra un enlace único y accesible (ej. URL corta) para descargar el PDF más reciente, visible para todos los empleados autenticados.  
  - *Datos*: `url_pdf (texto, ej. "http://app.gastrohub/menu.pdf"), timestamp_generacion`.  
  - *Condición*: Enlace válido por 24 horas o hasta nueva generación.

- **RF-040**: Generar un código QR que apunte al enlace del PDF del menú.  
  - *Descripción*: La interfaz genera un QR escaneable que redirige al enlace del PDF (RF-039), accesible para todos los empleados autenticados.  
  - *Datos*: `url_pdf, imagen_qr (formato PNG, 200x200 px)`.  
  - *Condición*: QR generado junto al PDF, descargable como imagen.

- **RF-041**: Mostrar el enlace y el QR del menú en una pantalla accesible para todos los empleados.  
  - *Descripción*: Una sección dedicada en la interfaz (ej. "Compartir Menú") muestra el enlace y el QR actualizados para que cualquier empleado los use o comparta con clientes.  
  - *Datos*: `url_pdf, imagen_qr`.  
  - *Condición*: Visible tras login, sin restricciones de rol.

#### Gestión de Usuarios

- **RF-042**: Autenticar a un usuario mediante login desde la interfaz.  
  - *Descripción*: El usuario introduce credenciales en una pantalla de login para acceder según su rol.  
  - *Datos*: `nombre_usuario (texto, máx. 20 caracteres), contraseña (hasheada, min. 8 caracteres)`.  
  - *Condición*: Bloquea tras 3 intentos fallidos por 5 minutos.

- **RF-043**: Crear un nuevo usuario desde la interfaz del dueño.  
  - *Descripción*: El dueño registra un empleado con rol, nombre y credenciales iniciales.  
  - *Datos*: `id_usuario (auto-generado), nombre (texto, máx. 50 caracteres), rol (dueño/camarero/cocinero), nombre_usuario, contraseña_inicial`.  
  - *Condición*: Nombre de usuario único.

- **RF-044**: Modificar los datos de un usuario existente desde la interfaz del dueño.  
  - *Descripción*: El dueño edita nombre, rol o contraseña de un usuario, con confirmación.  
  - *Datos*: `id_usuario, nombre (nuevo), rol (nuevo), contraseña (nueva), timestamp_modificacion`.  
  - *Condición*: No permite cambiar el propio rol del dueño.

- **RF-045**: Eliminar un usuario existente desde la interfaz del dueño.  
  - *Descripción*: El dueño da de baja un usuario, con confirmación explícita.  
  - *Datos*: `id_usuario, timestamp_eliminacion`.  
  - *Condición*: No permite eliminar al propio usuario dueño.

#### Gestión de Reservas

- **RF-046**: Reservar una mesa desde la interfaz del gerente o camarero.  
  - *Descripción*: El usuario marca una mesa como reservada para un día y hora específicos, registrando detalles básicos en un formulario.  
  - *Datos*: `id_reserva (auto-generado), id_mesa (FK de layout), fecha (YYYY-MM-DD), hora (HH:MM), estado (reservada), id_usuario (FK), timestamp_reserva (ISO 8601)`.  
  - *Condición*: Solo mesas disponibles pueden reservarse; no permite solapamiento con otras reservas.

- **RF-047**: Actualizar el estado de una mesa reservada desde la interfaz del camarero.  
  - *Descripción*: El camarero cambia el estado de una mesa reservada a "ocupada" (con hora de ocupación) o "disponible", actualizando el layout y registrando la acción.  
  - *Datos*: `id_reserva, id_mesa, estado (ocupada/disponible), timestamp_ocupacion (ISO 8601, si ocupada), timestamp_actualizacion`.  
  - *Condición*: Si se marca como ocupada, muestra la hora de ocupación en el layout.

- **RF-048**: Mostrar el estado de las mesas en el layout con detalles de reservas y ocupación.  
  - *Descripción*: El layout (RF-003) muestra todas las mesas con su estado (disponible, reservada, ocupada), incluyendo hora de reserva u ocupación si aplica, visible para camareros y gerente.  
  - *Datos*: `id_mesa, estado (disponible/reservada/ocupada), hora_reserva (HH:MM, si reservada), hora_ocupacion (ISO 8601, si ocupada)`.  
  - *Condición*: Actualización en tiempo real mediante WebSocket.

#### Gestión Operativa

- **RF-049**: Registrar automáticamente una acción clave en el historial de la base de datos.  
  - *Descripción*: Cada acción definida (crear comanda, cambiar estado, modificar inventario, reservar mesa, etc.) genera un registro en la tabla de historial con detalles.  
  - *Datos*: `id_accion (auto-generado), id_usuario (FK), tipo_accion (enum: crear_comanda, cambiar_estado, reservar_mesa, etc.), timestamp (ISO 8601), detalles (JSON, ej. {"id_comanda": 123, "id_mesa": 5})`.  
  - *Condición*: Registro obligatorio para todas las acciones CRUD.

- **RF-050**: Consultar el historial de acciones desde la interfaz del dueño.  
  - *Descripción*: El dueño ve una lista de acciones registradas, filtrable por usuario, tipo de acción (incluyendo reservas) o fecha.  
  - *Datos*: `id_accion, id_usuario, tipo_accion, timestamp, detalles`.  
  - *Condición*: Lista paginada, 50 acciones por página, ordenada por timestamp descendente.

### Requisitos No Funcionales

- **RNF-001**: Soportar ejecución en Android con Flutter.  
  - *Descripción*: La app debe compilar y ejecutarse sin errores en Android (mínimo API 21), con diseño responsive que ajuste elementos al tamaño de pantalla.  
  - *Criterio*: Probado en emulador Android Studio.

- **RNF-002**: Soportar ejecución en iOS con Flutter.  
  - *Descripción*: La app debe compilar y ejecutarse sin errores en iOS (mínimo 12.0), con diseño responsive.  
  - *Criterio*: Probado en simulador Xcode.

- **RNF-003**: Soportar ejecución en Windows con Flutter.  
  - *Descripción*: La app debe compilar y ejecutarse sin errores en Windows (mínimo 10), con diseño responsive.  
  - *Criterio*: Probado en Windows 10/11.

- **RNF-004**: Soportar ejecución en Linux con Flutter.  
  - *Descripción*: La app debe compilar y ejecutarse sin errores en Linux (Ubuntu 20.04+), con diseño responsive.  
  - *Criterio*: Probado en Ubuntu 20.04+.

- **RNF-005**: Garantizar tiempos de respuesta rápidos para consultas frecuentes.  
  - *Descripción*: El sistema debe garantizar que todas las operaciones críticas (registro de comandas, actualización de estados, consultas de inventario, reservas) tengan un tiempo de respuesta promedio inferior a 2 segundos bajo carga normal (100 usuarios concurrentes, 10,000 registros).  
  - *Criterio*: Medido con Postman en un entorno local (CPU 2GHz, 8GB RAM).

- **RNF-006**: Almacenar contraseñas con cifrado seguro.  
  - *Descripción*: Las contraseñas de los usuarios deben almacenarse hasheadas utilizando BCrypt con una sal de 12 rondas para garantizar su seguridad.  
  - *Criterio*: No se exponen contraseñas en texto plano en la base de datos ni en logs.

- **RNF-007**: Gestionar sesiones con tokens seguros.  
  - *Descripción*: Las sesiones de usuario deben usar tokens JWT con una expiración de 24 horas para autenticación segura en la aplicación.  
  - *Criterio*: Los tokens no exponen datos sensibles en respuestas API y son validados en cada solicitud.

- **RNF-008**: Registrar logs de errores y acciones clave en el backend.  
  - *Descripción*: El backend genera logs en formato JSON para errores (excepciones) y acciones (login, envío de comanda, reservas) en un archivo `app.log`, con nivel DEBUG y rotación diaria.  
  - *Criterio*: Implementado con Logback en Spring Boot.

- **RNF-009**: Garantizar una navegación intuitiva en la interfaz basada en ISO 9241-11.  
  - *Descripción*: Las acciones principales (registrar comanda, consultar inventario, ver turnos, gestionar reservas) deben ser accesibles en un máximo de 3 clics o toques desde la pantalla principal, con etiquetas claras y consistentes (ej. "Nueva Comanda", "Reservas").  
  - *Criterio*: Validado mediante pruebas con usuarios reales que completen tareas sin asistencia en < 1 minuto.

- **RNF-010**: Proporcionar retroalimentación inmediata al usuario según ISO 9241-11.  
  - *Descripción*: Cada acción (enviar comanda, actualizar estado, guardar cambios, reservar mesa) debe mostrar una confirmación visual o sonora (ej. "Mesa reservada") en menos de 0.5 segundos tras ejecutarse.  
  - *Criterio*: Verificado en pruebas de sistema con temporizador.

- **RNF-011**: Cumplir con el nivel A de WCAG 2.1 para contraste de color (ISO/IEC 40500).  
  - *Descripción*: Los textos y elementos interactivos (botones, listas, layout de mesas) deben tener un contraste mínimo de 4.5:1 contra el fondo (ej. texto negro sobre fondo blanco), asegurando legibilidad para usuarios con visión reducida.  
  - *Criterio*: Comprobado con WebAIM Contrast Checker.

- **RNF-012**: Soportar navegación por teclado según WCAG 2.1 (ISO/IEC 40500).  
  - *Descripción*: Todas las funcionalidades (login, registro de comandas, gestión de menú, reservas) deben ser operables solo con teclado (teclas Tab, Enter, flechas), con un foco visible en los elementos activos.  
  - *Criterio*: Probado en Flutter con emuladores en cada SO soportado.

- **RNF-013**: Incluir etiquetas descriptivas para accesibilidad conforme a WCAG 2.1 (ISO/IEC 40500).  
  - *Descripción*: Los campos de formulario (ej. usuario, contraseña, hora de reserva) y botones deben tener etiquetas legibles por lectores de pantalla (ej. "Campo de hora", "Botón Reservar"), compatibles con herramientas como TalkBack (Android) o VoiceOver (iOS).  
  - *Criterio*: Validado con un lector de pantalla en al menos dos plataformas.

### Historias de Usuario
A continuación, se presentan las historias de usuario que describen las necesidades de los usuarios de "Gastro & Hub", vinculadas a los requisitos definidos.

| HU    | Descripción                                                                                   | Requisitos Funcionales Relacionados | Requisitos No Funcionales Relacionados |
|-------|-----------------------------------------------------------------------------------------------|-------------------------------------|----------------------------------------|
| **HU-001** | "Como gerente, quiero diseñar un layout del restaurante con mesas numeradas, para organizar el espacio y facilitar la toma de comandas." | RF-001, RF-002 | RNF-005, RNF-009, RNF-010 |
| **HU-002** | "Como camarero, quiero seleccionar una mesa desde un layout visual al registrar una comanda desde mi móvil, para asociarla rápidamente al pedido y enviarla a la cocina." | RF-003, RF-004, RF-005, RF-037 | RNF-001, RNF-005, RNF-009, RNF-010 |
| **HU-003** | "Como camarero, quiero añadir notas a una comanda y marcarla como urgente si es necesario, para especificar preferencias del cliente como 'sin sal' o atender pedidos prioritarios." | RF-010, RF-011 | RNF-005, RNF-009, RNF-010 |
| **HU-004** | "Como camarero, quiero ver el tiempo estimado de preparación de una comanda, para informar al cliente sobre el tiempo de espera." | RF-012 | RNF-005, RNF-009, RNF-010 |
| **HU-005** | "Como camarero, quiero consultar comandas activas filtradas por estado o mesa, para verificar su progreso y atender a los clientes." | RF-008, RF-009 | RNF-005, RNF-009, RNF-010 |
| **HU-006** | "Como camarero, quiero cancelar una comanda si hay un error, para corregirlo antes o durante su procesamiento." | RF-015 | RNF-005, RNF-009, RNF-010 |
| **HU-007** | "Como camarero, quiero recibir notificaciones cuando una comanda es rechazada por la cocina, para informar al cliente y tomar medidas." | RF-018, RF-019 | RNF-005, RNF-009, RNF-010 |
| **HU-008** | "Como camarero, quiero reservar una mesa para un cliente en una fecha y hora específicas, para garantizar su disponibilidad." | RF-046 | RNF-005, RNF-009, RNF-010 |
| **HU-009** | "Como camarero, quiero marcar una mesa reservada como ocupada o liberarla, para actualizar su estado en tiempo real según la llegada del cliente." | RF-047 | RNF-005, RNF-009, RNF-010 |
| **HU-010** | "Como cocinero, quiero ver las comandas pendientes y urgentes en una lista clara, para priorizar mi trabajo en la cocina." | RF-008, RF-009, RF-011 | RNF-005, RNF-009, RNF-010 |
| **HU-011** | "Como cocinero, quiero recibir notificaciones inmediatas de nuevas comandas, para no perderme ningún pedido incluso si estoy ocupado." | RF-006, RF-007 | RNF-005, RNF-009, RNF-010 |
| **HU-012** | "Como cocinero, quiero marcar una comanda como en preparación o completada, para que el camarero sepa su estado actual." | RF-013, RF-014 | RNF-005, RNF-009, RNF-010 |
| **HU-013** | "Como cocinero, quiero rechazar una comanda si no puedo prepararla, para notificar al camarero con un motivo claro." | RF-016, RF-017, RF-018, RF-019 | RNF-005, RNF-009, RNF-010 |
| **HU-014** | "Como gerente, quiero asignar y gestionar turnos del personal en un calendario, para organizar el horario semanal de forma eficiente." | RF-029, RF-030, RF-031, RF-032 | RNF-005, RNF-009, RNF-010 |
| **HU-015** | "Como gerente, quiero registrar y gestionar usuarios del equipo, para controlar el acceso al sistema según sus roles." | RF-042, RF-043, RF-044, RF-045 | RNF-006, RNF-007, RNF-009, RNF-010 |
| **HU-016** | "Como gerente, quiero ver el estado de todas las mesas en el layout, incluyendo reservas y ocupaciones, para supervisar el restaurante en tiempo real." | RF-048 | RNF-005, RNF-009, RNF-010 |
| **HU-017** | "Como dueño, quiero crear y editar productos en el inventario, para mantener un control completo de los recursos disponibles." | RF-021, RF-022, RF-023, RF-024 | RNF-005, RNF-009, RNF-010 |
| **HU-018** | "Como dueño, quiero consultar el inventario y configurar alertas de stock bajo, para reabastecer a tiempo y evitar faltantes." | RF-025, RF-026, RF-027, RF-028 | RNF-005, RNF-009, RNF-010 |
| **HU-019** | "Como dueño, quiero editar el menú digital y organizarlo por categorías, para mantenerlo actualizado con los platos disponibles." | RF-033, RF-034, RF-035, RF-036 | RNF-005, RNF-009, RNF-010 |
| **HU-020** | "Como dueño, quiero generar un PDF del menú y compartirlo con un enlace o QR, para que los empleados lo distribuyan a los clientes fácilmente." | RF-038, RF-039, RF-040, RF-041 | RNF-005, RNF-009, RNF-010 |
| **HU-021** | "Como dueño, quiero ver un resumen diario de comandas completadas, para analizar el rendimiento del restaurante." | RF-020 | RNF-005, RNF-009, RNF-010 |
| **HU-022** | "Como dueño, quiero consultar el historial de acciones del sistema, para auditar cambios y detectar problemas." | RF-049, RF-050 | RNF-005, RNF-008, RNF-009, RNF-010 |

## Recursos y tecnologías necesarias

A continuación, se detallan las herramientas y tecnologías necesarias para el desarrollo, implementación y mantenimiento de "Gastro & Hub", justificadas según los requisitos funcionales (RF) y no funcionales (RNF) definidos.

### Desarrollo Frontend

- **Flutter**  
  - *Descripción*: Framework de Google para aplicaciones multiplataforma con una sola base de código, usando Dart.  
  - *Justificación*: Cumple RNF-001 (Android), RNF-003 (Windows) y RNF-004 (Linux), con diseño responsive. Soporta RF-001 (registro de comandas desde móvil) y RF-034 (lista desplegable del menú).  
  - *Uso*: Interfaz para camareros, cocineros, gerente y dueño (HU-001 a HU-018).

- **Dart**  
  - *Descripción*: Lenguaje optimizado para UI, usado por Flutter.  
  - *Justificación*: Implementa lógica frontend como RF-009 (cálculo de tiempo estimado) y RF-037 (generación de QR), asegurando RNF-009 (navegación intuitiva).  
  - *Uso*: Lógica y validaciones en el cliente.

### Desarrollo Backend

- **Spring Boot**  
  - *Descripción*: Framework de Java para aplicaciones backend robustas con configuración mínima.  
  - *Justificación*: Soporta RF-002 (WebSocket), RF-043 (historial) y RNF-008 (logs con Logback). Facilita RNF-006 (BCrypt) y RNF-007 (JWT).  
  - *Uso*: API REST y WebSocket para comandas, inventario, turnos, menú y usuarios.

- **Java**  
  - *Descripción*: Lenguaje robusto y portátil.  
  - *Justificación*: Base de Spring Boot, ideal para RF-017 (informe diario) y RF-035 (PDF), compatible con RNF-005 (respuesta rápida).  
  - *Uso*: Backend y reglas de negocio.

### Base de Datos

- **PostgreSQL**  
  - *Descripción*: Base de datos relacional de código abierto con soporte JSON.  
  - *Justificación*: Almacena comandas (RF-001), inventario (RF-018), turnos (RF-026), menú (RF-030) y usuarios (RF-039). Soporta RF-043 (historial JSON) y RNF-006 (contraseñas hasheadas).  
  - *Uso*: Persistencia de datos.

### Comunicaciones

- **WebSocket (Spring WebSocket)**  
  - *Descripción*: Protocolo y librería para comunicación bidireccional en tiempo real.  
  - *Justificación*: Cumple RF-002, RF-003 (notificaciones a cocina) y RF-015 (notificaciones de rechazo), asegurando RNF-005.  
  - *Uso*: Notificaciones entre camareros y cocineros.

- **REST**  
  - *Descripción*: Arquitectura para APIs basadas en HTTP.  
  - *Justificación*: Soporta RF-035 (PDF del menú) y consultas como RF-005, alineado con RNF-005.  
  - *Uso*: Endpoints de consulta y gestión.

### Generación de Documentos y Códigos

- **iTextPDF**  
  - *Descripción*: Librería Java para generar PDFs dinámicos.  
  - *Justificación*: Implementa RF-035 (PDF del menú) con formato A4, vinculado a HU-016.  
  - *Uso*: Creación del PDF del menú.

- **ZXing**  
  - *Descripción*: Librería para generar y leer códigos QR.  
  - *Justificación*: Soporta RF-037 (QR del menú) en PNG, usado en HU-016.  
  - *Uso*: Generación de QR descargable.

### Pruebas

- **JUnit**  
  - *Descripción*: Framework de pruebas unitarias para Java.  
  - *Justificación*: Verifica RF-009 (cálculo de tiempo) y RF-014 (estado rechazada).  
  - *Uso*: Pruebas unitarias del backend.

- **Flutter Test**  
  - *Descripción*: Framework de pruebas para Flutter.  
  - *Justificación*: Valida RF-005 (consulta de comandas) y RNF-009 (navegación intuitiva).  
  - *Uso*: Pruebas unitarias y de widgets en frontend.

- **Postman**  
  - *Descripción*: Herramienta para probar APIs REST y WebSocket.  
  - *Justificación*: Mide RNF-005 (< 2s) y prueba RF-002, RF-035.  
  - *Uso*: Pruebas manuales de APIs.

- **JMeter**  
  - *Descripción*: Herramienta de Apache para pruebas de carga y rendimiento.  
  - *Justificación*: Valida RNF-005 (respuesta < 2s bajo carga de 100 usuarios) y RF-006 (< 1s), simulando uso concurrente en RF-002 (WebSocket).  
  - *Uso*: Pruebas de estrés y rendimiento del sistema.

- **Testcontainers**  
  - *Descripción*: Librería para pruebas de integración con contenedores Docker.  
  - *Justificación*: Verifica integración de RF-001 (registro), RF-002 (envío) y RF-043 (historial) con PostgreSQL en un entorno realista.  
  - *Uso*: Pruebas automatizadas de flujos completos.

### Control de Versiones y Colaboración

- **Git**  
  - *Descripción*: Sistema de control de versiones distribuido.  
  - *Justificación*: Gestiona el código y documentación del equipo.  
  - *Uso*: Repositorio del proyecto.

- **GitHub**  
  - *Descripción*: Plataforma para alojar repositorios Git.  
  - *Justificación*: Hospeda el código y la Wiki (este `Analisis.md`).  
  - *Uso*: Almacenamiento y documentación.

### Entorno de Desarrollo

- **Visual Studio Code (VS Code)**  
  - *Descripción*: Editor ligero y personalizable para múltiples lenguajes.  
  - *Justificación*: Soporta Dart/Flutter y Java con extensiones, útil para edición general y depuración junto a RF-001 y RF-002.  
  - *Uso*: Editor principal para código y documentación.

- **IntelliJ IDEA Ultimate**  
  - *Descripción*: IDE avanzado para Java y Spring Boot.  
  - *Justificación*: Desarrollo backend (RF-002, RF-043) y configuración de RNF-008 (logs).  
  - *Uso*: Desarrollo y depuración del backend.

- **Android Studio**  
  - *Descripción*: IDE para desarrollo Android y Flutter.  
  - *Justificación*: Emulador para RNF-001 (Android) y herramientas para RF-001, RF-034.  
  - *Uso*: Desarrollo y pruebas del frontend en Android.

### Despliegue

- **Docker**  
  - *Descripción*: Plataforma para contenedores que empaqueta aplicaciones.  
  - *Justificación*: Consistencia para PostgreSQL y Spring Boot, soportando RNF-005.  
  - *Uso*: Empaquetado del backend y base de datos.

- **Docker Compose**  
  - *Descripción*: Herramienta para definir y ejecutar aplicaciones multicontenedor.  
  - *Justificación*: Orquesta backend, base de datos y comunicaciones en local/production, alineado con RF-002 y RNF-005.  
  - *Uso*: Configuración de despliegue local.

- **Servicios en la Nube (AWS, GCP, Azure, etc.)**  
  - *Descripción*: Plataformas para hospedaje en producción.  
  - *Justificación*: Posible escalado futuro para RF-002 (WebSocket) y RNF-005 (respuesta rápida).  
  - *Uso*: Despliegue en producción (opcional).

### Accesibilidad y Usabilidad

- **WebAIM Contrast Checker**  
  - *Descripción*: Herramienta para verificar contraste de colores.  
  - *Justificación*: Cumple RNF-011 (WCAG 2.1 nivel A).  
  - *Uso*: Validación de diseño accesible.

- **TalkBack**  
  - *Descripción*: Lector de pantalla nativo de Android.  
  - *Justificación*: Verifica RNF-013 (etiquetas descriptivas) en Flutter.  
  - *Uso*: Pruebas de accesibilidad en Android.

### Documentación y Gestión

- **Draw.io**  
  - *Descripción*: Herramienta online para crear diagramas.  
  - *Justificación*: Documentación visual de arquitectura, flujos y modelos de datos (RF-001 a RF-044).  
  - *Uso*: Diagramas en la Wiki.

- **Microsoft Word**  
  - *Descripción*: Procesador de texto para documentación formal.  
  - *Justificación*: Redacción de informes y documentación externa vinculada a HU-017 (resumen diario).  
  - *Uso*: Documentos oficiales.

- **Wiki de GitHub**  
  - *Descripción*: Sección de GitHub para documentación colaborativa.  
  - *Justificación*: Almacena este `Analisis.md` y otros documentos del proyecto.  
  - *Uso*: Documentación viva del sistema.

- **Trello**  
  - *Descripción*: Herramienta de gestión de tareas con tableros Kanban.  
  - *Justificación*: Organiza HU-001 a HU-018 y seguimiento de requisitos.  
  - *Uso*: Planificación y seguimiento.

### Hardware

- **PC con Windows**  
  - *Descripción*: Equipo de desarrollo con mínimo 8GB RAM y procesador decente (ej. 2GHz).  
  - *Justificación*: Ejecuta Docker, IntelliJ, Android Studio y VS Code, compatible con RNF-003 (Windows).  
  - *Uso*: Desarrollo, pruebas y despliegue local.
