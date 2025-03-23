# Gastro & Hub

Bienvenido a la documentación del proyecto "Gastro & Hub", una aplicación multiplataforma para la gestión hostelera desarrollada como Trabajo Final de Grado (TFG) del CFGS Desarrollo de Aplicaciones Multiplataforma (DAM).

## Índice de contenidos
1. [Resumen](#resumen)  
2. [Introducción](#introducción)  
3. [Justificación del proyecto y objetivos](#justificación-del-proyecto-y-objetivos)  
4. [Análisis](#análisis)  
5. Diseño (pendiente)  
6. Desarrollo (pendiente)  
7. Conclusiones (pendiente)  
8. Bibliografía (pendiente)  

## Resumen
"Gastro & Hub" es una aplicación multiplataforma diseñada para optimizar la gestión operativa de bares y restaurantes. En un contexto donde la eficiencia y la coordinación en tiempo real son clave para el sector hostelero, este proyecto aborda el problema de la comunicación lenta y los procesos manuales entre camareros, cocineros y gerentes. La solución propuesta integra comandas en tiempo real mediante WebSocket, gestión básica de inventario y turnos, y un diseño escalable para adaptarse a distintos tipos de negocios. Desarrollada con tecnologías modernas como Spring Boot, Flutter y Docker, busca ofrecer una herramienta accesible y práctica para mejorar la experiencia operativa y la satisfacción del cliente.

## Introducción
Este proyecto se ha desarrollado como parte de la formación del CFGS en Desarrollo de Aplicaciones Multiplataforma, en el marco del Trabajo Final de Grado (TFG). Surge como una iniciativa para aplicar los conocimientos adquiridos durante el ciclo en un caso práctico del sector hostelero, un ámbito relevante en España y con necesidades tecnológicas en evolución.

### Módulos implicados en el desarrollo del proyecto
- **Programación**: Desarrollo del backend con Java y Spring Boot, y del frontend con Dart/Flutter.  
- **Bases de Datos**: Diseño y uso de PostgreSQL para gestionar datos de comandas, inventario y usuarios.  
- **Sistemas Informáticos**: Configuración de Docker para despliegue local.  
- **Desarrollo de Interfaces**: Creación de una interfaz intuitiva en Flutter para múltiples plataformas.  
- **Gestión de Proyectos**: Planificación y documentación del TFG.

### Introducción a la solución objeto de este proyecto
"Gastro & Hub" es una aplicación que centraliza la gestión de bares y restaurantes en un "hub" tecnológico, permitiendo a los dueños y empleados coordinar tareas en tiempo real. Combina un backend robusto (Spring Boot con REST y WebSocket) con un frontend flexible (Flutter) y una base de datos eficiente (PostgreSQL), todo desplegado mediante Docker.

## Justificación del proyecto y objetivos
### Estado del arte
El mercado hostelero cuenta con soluciones como Toast POS, OpenTable o Square, que ofrecen gestión de comandas, reservas o pagos. Sin embargo, muchas son sistemas propietarios caros, enfocados en grandes cadenas o con limitaciones en tiempo real y personalización. En España, los bares y restaurantes pequeños suelen depender de procesos manuales o software genérico, lo que genera retrasos y errores. "Gastro & Hub" busca llenar este hueco con una app gratuita, escalable y adaptada a las necesidades locales, usando tecnologías abiertas y modernas.

### Objetivos del proyecto
Desarrollar una aplicación multiplataforma para:  
- Facilitar la gestión de comandas en tiempo real entre camareros y cocina.  
- Controlar inventario básico y turnos del personal.  
- Ofrecer una solución accesible y escalable para bares y restaurantes pequeños o medianos.  
- Aplicar tecnologías actuales (Spring Boot, Flutter, WebSocket, Docker) en un caso práctico del CFGS.

## Análisis

### ¿Qué hará la aplicación?
"Gastro & Hub" será una herramienta integral para la operativa hostelera, con foco en tiempo real y facilidad de uso. Permitirá a bares y restaurantes gestionar comandas, inventario, turnos y menús de manera eficiente, centralizando la operativa en una solución tecnológica accesible y escalable.

### Requisitos que debe cumplir la aplicación

#### Requisitos Funcionales

##### Gestión de Comandas
El sistema debe permitir la gestión eficiente de las comandas en un restaurante, desde su registro hasta su finalización, incluyendo notificaciones y modificaciones en tiempo real.

- **RF-001**: Registrar y enviar comandas desde dispositivos móviles a la cocina en tiempo real usando WebSocket.  
  - *Descripción*: El camarero podrá registrar una comanda desde su dispositivo móvil, seleccionando ítems del menú, y enviarla instantáneamente a la cocina.  
  - *Datos*: Ítems seleccionados, mesa, timestamp, notas opcionales (ej. "sin sal").  

- **RF-002**: Notificar a la cocina automáticamente cuando se registra una nueva comanda.  
  - *Descripción*: Al enviar una comanda, el sistema notificará al cocinero mediante WebSocket y, opcionalmente, notificaciones push en el frontend.  
  - *Datos*: ID de comanda, ítems, timestamp.  

- **RF-003**: Recuperar comandas filtradas por estado (pendiente, en preparación, completada) desde la base de datos.  
  - *Descripción*: El sistema permitirá consultar comandas según su estado actual, con filtros opcionales por mesa o fecha.  
  - *Criterios*: Estado, mesa (opcional), rango de fechas (opcional).  

- **RF-004**: Permitir al cocinero marcar una comanda como "en preparación" o "completada" desde la interfaz.  
  - *Descripción*: El cocinero podrá actualizar el estado de una comanda para reflejar su progreso.  
  - *Datos*: ID de comanda, nuevo estado, timestamp.  

- **RF-005**: Añadir notas personalizadas a las comandas.  
  - *Descripción*: El camarero podrá incluir notas específicas (ej. "rápido", "sin gluten") al registrar o modificar una comanda.  
  - *Datos*: ID de comanda, texto de la nota.  

- **RF-006**: Permitir al camarero cancelar una comanda antes de que la cocina la procese, con motivo registrado.  
  - *Descripción*: El camarero podrá eliminar una comanda pendiente, indicando un motivo (ej. "error del cliente"), con confirmación expresa.  
  - *Datos*: ID de comanda, motivo de cancelación.  

- **RF-007**: Mostrar el tiempo estimado de preparación de una comanda basado en ítems seleccionados.  
  - *Descripción*: El sistema calculará y mostrará un tiempo estimado (ej. 15 min) según los ítems de la comanda.  
  - *Datos*: ID de comanda, tiempo estimado (calculado).  

- **RF-008**: Implementar un sistema de prioridades para comandas urgentes.  
  - *Descripción*: El camarero podrá marcar una comanda como "urgente" para priorizarla en la cocina.  
  - *Datos*: ID de comanda, indicador de prioridad.  

- **RF-009**: Generar un resumen diario de comandas completadas para el dueño.  
  - *Descripción*: El sistema mostrará un informe diario con número de comandas, ítems más pedidos y total de ingresos estimados.  
  - *Datos*: Fecha, total comandas, ítems más frecuentes.  

##### Gestión de Inventario
El sistema debe permitir la gestión básica del inventario del restaurante, actualizando existencias y alertando sobre niveles bajos.

- **RF-010**: Gestionar un inventario básico, permitiendo añadir y restar existencias de productos tras cada comanda.  
  - *Descripción*: El sistema registrará entradas (reabastecimiento) y salidas (consumo por comandas) de productos en el inventario.  
  - *Datos*: ID de producto, cantidad, tipo de operación (entrada/salida).  

- **RF-011**: Actualizar el stock del inventario automáticamente al completar una comanda.  
  - *Descripción*: Al marcar una comanda como completada, el sistema restará los ítems usados del inventario.  
  - *Datos*: ID de comanda, ítems consumidos, cantidades.  

- **RF-012**: Permitir al dueño ver el estado actual del inventario en una pantalla dedicada.  
  - *Descripción*: El dueño podrá consultar el stock actual, filtrando por productos agotados o bajos.  
  - *Criterios*: Estado (todos, bajo, agotado), nombre del producto (opcional).  

- **RF-013**: Enviar alertas al dueño cuando el inventario de un ítem esté por debajo de un umbral definido.  
  - *Descripción*: El sistema notificará al dueño (vía interfaz o push) si un producto cae por debajo de un nivel mínimo establecido.  
  - *Datos*: ID de producto, stock actual, umbral mínimo.  

##### Gestión de Turnos
El sistema debe permitir la asignación y visualización de turnos del personal del restaurante.

- **RF-014**: Asignar y visualizar turnos del personal en un calendario o lista editable.  
  - *Descripción*: El gerente podrá crear y consultar turnos para camareros y cocineros en un formato visual (calendario o lista).  
  - *Datos*: ID de usuario, fecha, hora inicio, hora fin.  

- **RF-015**: Permitir al gerente modificar o eliminar turnos existentes.  
  - *Descripción*: El sistema habilitará la edición o baja de turnos, con confirmación para eliminaciones.  
  - *Datos*: ID de turno, nuevos datos o confirmación de baja.  

- **RF-016**: Mostrar una vista semanal de turnos asignados por empleado.  
  - *Descripción*: El sistema generará un resumen semanal de turnos por usuario para facilitar la planificación.  
  - *Datos*: Semana, ID de usuario, lista de turnos.  

##### Gestión de Menú
El sistema debe permitir la gestión dinámica del menú digital del restaurante.

- **RF-017**: Permitir al dueño editar el menú digital (añadir, modificar o eliminar ítems) desde una interfaz gráfica.  
  - *Descripción*: El dueño podrá gestionar los ítems del menú, incluyendo nombre, precio y categoría.  
  - *Datos*: ID de ítem, nombre, precio, categoría, acción (alta/modificación/baja).  

- **RF-018**: Implementar un sistema de categorías en el menú para facilitar la navegación.  
  - *Descripción*: El menú se organizará en categorías (ej. entrantes, bebidas) visibles en la interfaz de registro de comandas.  
  - *Datos*: ID de categoría, nombre, ítems asociados.  

- **RF-019**: Mostrar una lista desplegable de ítems del menú en la pantalla de registro de comandas.  
  - *Descripción*: El camarero verá los ítems organizados por categoría en un desplegable al crear una comanda.  
  - *Datos*: Lista de ítems activos, categorías.  

##### Gestión de Usuarios
El sistema debe gestionar los usuarios del restaurante con roles diferenciados.

- **RF-020**: Soportar múltiples usuarios con roles diferenciados (dueño, camarero, cocinero) mediante autenticación.  
  - *Descripción*: El sistema permitirá el acceso según roles, con permisos específicos (ej. solo el dueño edita el menú).  
  - *Datos*: ID de usuario, nombre, rol, credenciales.  

- **RF-021**: Diseñar una pantalla de login con campos para usuario y contraseña, y botón de acceso.  
  - *Descripción*: Los usuarios iniciarán sesión con credenciales únicas para acceder al sistema.  
  - *Datos*: Nombre de usuario, contraseña.  

- **RF-022**: Permitir al dueño registrar nuevos usuarios para su equipo.  
  - *Descripción*: El dueño podrá crear cuentas para camareros y cocineros desde la interfaz.  
  - *Datos*: Nombre, rol, usuario, contraseña inicial.  

- **RF-023**: Habilitar la modificación o eliminación de cuentas de usuario por el dueño.  
  - *Descripción*: El dueño podrá editar datos de usuarios o darlos de baja, con confirmación para eliminaciones.  
  - *Datos*: ID de usuario, nuevos datos o confirmación de baja.  

##### Gestión Operativa
El sistema debe incluir funcionalidades operativas adicionales para su correcto funcionamiento.

- **RF-024**: Registrar un historial de cambios en una tabla de la base de datos para auditoría del dueño.  
  - *Descripción*: El sistema almacenará un log de todas las acciones clave (creación de comanda, cambio de estado, modificación de inventario, etc.), indicando quién las realizó y cuándo, para que el dueño pueda consultarlo.  
  - *Datos*: ID de acción, tipo de acción (ej. "crear comanda"), ID de usuario, timestamp, detalles (ej. ID de comanda afectada).  

#### Requisitos No Funcionales

- **RNF-001**: Funcionar en múltiples plataformas (Android, iOS, Windows y Linux) usando Flutter con diseño responsive.  
  - *Descripción*: La interfaz debe adaptarse a distintos dispositivos sin pérdida de funcionalidad.  

- **RNF-002**: Implementar índices en la base de datos para optimizar consultas frecuentes (ej. por restaurante o estado).  
  - *Descripción*: Las consultas de comandas e inventario deben ser eficientes.  

- **RNF-003**: Asegurar la integridad referencial entre tablas mediante claves foráneas.  
  - *Descripción*: Los datos (ej. comandas y usuarios) deben mantenerse consistentes.  

- **RNF-004**: Garantizar que la autenticación use cifrado seguro (ej. JWT o contraseñas hasheadas).  
  - *Descripción*: Los datos de acceso deben estar protegidos contra accesos no autorizados.  

- **RNF-005**: Implementar logs en el backend para rastrear errores y acciones clave (ej. login fallido, comanda enviada).  
  - *Descripción*: El sistema debe registrar eventos para depuración y auditoría.  

#### Historias de Usuario
A continuación, se presentan las historias de usuario que describen las necesidades de los usuarios de "Gastro & Hub", vinculadas a los requisitos definidos.

- **HU-001**: "Como camarero, quiero registrar una comanda desde mi móvil, para que la cocina la prepare rápidamente."  
  - *Requisitos*: RF-001, RF-002, RF-005, RF-019, RF-024.  

- **HU-002**: "Como cocinero, quiero ver las comandas pendientes en una lista, para priorizar mi trabajo en la cocina."  
  - *Requisitos*: RF-003, RF-004, RNF-002, RF-024.  

- **HU-003**: "Como dueño, quiero editar el menú digital desde mi dispositivo, para mantenerlo actualizado con los platos disponibles."  
  - *Requisitos*: RF-017, RF-018, RF-024.  

- **HU-004**: "Como gerente, quiero asignar turnos al personal en un calendario, para organizar el horario semanal."  
  - *Requisitos*: RF-014, RF-015, RF-016, RF-024.  

- **HU-005**: "Como camarero, quiero añadir notas a una comanda, para especificar preferencias del cliente como 'sin sal'."  
  - *Requisitos*: RF-005, RF-024.  

- **HU-006**: "Como cocinero, quiero marcar una comanda como completada, para que el camarero sepa que está lista."  
  - *Requisitos*: RF-004, RF-002, RF-024.  

- **HU-007**: "Como dueño, quiero ver un resumen diario de comandas, para analizar el rendimiento del restaurante."  
  - *Requisitos*: RF-009, RF-024.  

- **HU-008**: "Como gerente, quiero recibir alertas cuando el inventario esté bajo, para reabastecer a tiempo."  
  - *Requisitos*: RF-012, RF-013, RF-024.  

- **HU-009**: "Como camarero, quiero cancelar una comanda antes de que la cocina la procese, para corregir errores."  
  - *Requisitos*: RF-006, RF-024.  

- **HU-010**: "Como gerente, quiero registrar nuevos usuarios para mi equipo, para controlar el acceso al sistema."  
  - *Requisitos*: RF-020, RF-022, RF-023, RNF-004, RF-024.  

- **HU-011**: "Como cocinero, quiero recibir notificaciones push de nuevas comandas, para no perderme ninguna."  
  - *Requisitos*: RF-002, RF-024.  

- **HU-012**: "Como camarero, quiero ver el tiempo estimado de preparación de una comanda, para informar al cliente."  
  - *Requisitos*: RF-007, RF-024.  

- **HU-013**: "Como gerente, quiero priorizar comandas urgentes, para atender pedidos especiales rápidamente."  
  - *Requisitos*: RF-008, RF-024.  

### Matriz de trazabilidad

### Matriz de trazabilidad

| Historia de Usuario | Requisitos Funcionales Relacionados          | Requisitos No Funcionales Relacionados |
|---------------------|---------------------------------------------|----------------------------------------|
| **HU-001**: "Como camarero, quiero registrar una comanda desde mi móvil, para que la cocina la prepare rápidamente." | RF-001, RF-002, RF-005, RF-019, RF-024      | RNF-001                                |
| **HU-002**: "Como cocinero, quiero ver las comandas pendientes en una lista, para priorizar mi trabajo en la cocina." | RF-003, RF-004, RF-024                      | RNF-002                                |
| **HU-003**: "Como dueño, quiero editar el menú digital desde mi dispositivo, para mantenerlo actualizado con los platos disponibles." | RF-017, RF-018, RF-024                      | RNF-001                                |
| **HU-004**: "Como gerente, quiero asignar turnos al personal en un calendario, para organizar el horario semanal." | RF-014, RF-015, RF-016, RF-024              | RNF-001                                |
| **HU-005**: "Como camarero, quiero añadir notas a una comanda, para especificar preferencias del cliente como 'sin sal'." | RF-005, RF-024                              | RNF-001                                |
| **HU-006**: "Como cocinero, quiero marcar una comanda como completada, para que el camarero sepa que está lista." | RF-004, RF-002, RF-024                      | RNF-001                                |
| **HU-007**: "Como dueño, quiero ver un resumen diario de comandas, para analizar el rendimiento del restaurante." | RF-009, RF-024                              | RNF-002                                |
| **HU-008**: "Como gerente, quiero recibir alertas cuando el inventario esté bajo, para reabastecer a tiempo." | RF-012, RF-013, RF-024                      | RNF-001                                |
| **HU-009**: "Como camarero, quiero cancelar una comanda antes de que la cocina la procese, para corregir errores." | RF-006, RF-024                              | RNF-001                                |
| **HU-010**: "Como gerente, quiero registrar nuevos usuarios para mi equipo, para controlar el acceso al sistema." | RF-020, RF-022, RF-023, RF-024              | RNF-004                                |
| **HU-011**: "Como cocinero, quiero recibir notificaciones push de nuevas comandas, para no perderme ninguna." | RF-002, RF-024                              | RNF-001                                |
| **HU-012**: "Como camarero, quiero ver el tiempo estimado de preparación de una comanda, para informar al cliente." | RF-007, RF-024                              | RNF-001                                |
| **HU-013**: "Como gerente, quiero priorizar comandas urgentes, para atender pedidos especiales rápidamente." | RF-008, RF-024                              | RNF-001                                |


##### Recursos necesarios
- **Software**: IntelliJ Ultimate (backend), Android Studio (frontend), Docker Desktop, Git, Draw.io.  
- **Hardware**: PC con Windows (mínimo 8GB RAM, para desarrollo y Docker).  

##### Tecnologías necesarias
- **Desarrollo**: Java/Spring Boot (backend), Dart/Flutter (frontend).  
- **Base de datos**: PostgreSQL.  
- **Comunicaciones**: REST y WebSocket (tiempo real).  
- **Despliegue**: Docker y Docker Compose.

#### Planificación de realización del proyecto (Cronograma)
- **Marzo 2025**:  
  - 23-27: Análisis y diseño inicial, setup básico.  
  - 27: Reunión con tutor.  
  - 30: Entrega del anteproyecto.  
- **Abril 2025**:  
  - Desarrollo backend (API REST, WebSocket).  
  - Desarrollo frontend (pantallas principales).  
- **Mayo 2025**:  
  - 1-6: Integración y pruebas, entrega parcial.  
  - 7-31: Refinamiento, documentación final.  
- **Junio 2025**:  
  - 1-15: Preparación entrega final (15/06).  
