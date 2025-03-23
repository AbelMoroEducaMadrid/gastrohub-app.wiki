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

#### Características funcionales
- **RF-001**: Registrar y enviar comandas desde dispositivos móviles a la cocina en tiempo real usando WebSocket.  
- **RF-002**: Gestionar un inventario básico, permitiendo añadir y restar existencias de productos tras cada comanda.  
- **RF-003**: Asignar y visualizar turnos del personal en un calendario o lista editable.  
- **RF-004**: Permitir al dueño editar el menú digital (añadir, modificar o eliminar ítems) desde una interfaz gráfica.  
- **RF-005**: Soportar múltiples usuarios con roles diferenciados (dueño, camarero, cocinero) mediante autenticación.  
- **RF-006**: Crear, leer, actualizar y eliminar comandas, inventario y turnos mediante una API REST.  
- **RF-007**: Notificar a la cocina automáticamente cuando se registra una nueva comanda.  
- **RF-008**: Recuperar comandas filtradas por estado (pendiente, en preparación, completada) desde la base de datos.  
- **RF-009**: Actualizar el stock del inventario automáticamente al completar una comanda.  
- **RF-010**: Diseñar una pantalla de login con campos para usuario y contraseña, y botón de acceso.  
- **RF-011**: Mostrar una lista desplegable de ítems del menú en la pantalla de registro de comandas.  
- **RF-012**: Configurar un entorno Docker con contenedores para el backend, la base de datos y, opcionalmente, el frontend.  
- **RF-013**: Documentar el anteproyecto con análisis, diseño y cronograma en la Wiki de GitHub.  
- **RF-014**: Mantener un historial de cambios en el repositorio principal y la Wiki usando Git.  
- **RF-015**: Permitir al cocinero marcar una comanda como "en preparación" o "completada" desde la interfaz.  
- **RF-016**: Generar un resumen diario de comandas completadas para el dueño (número, ítems más pedidos, etc.).  
- **RF-017**: Añadir notas personalizadas a las comandas (ej. "sin sal", "rápido").  
- **RF-018**: Permitir al dueño ver el estado actual del inventario (stock bajo, agotado) en una pantalla dedicada.  
- **RF-019**: Enviar alertas al dueño cuando el inventario de un ítem esté por debajo de un umbral definido.  
- **RF-020**: Crear una API para exportar datos de comandas e inventario en formato CSV o JSON.  
- **RF-021**: Diseñar una pantalla de registro de usuarios para el dueño (crear cuentas para camareros y cocineros).  
- **RF-022**: Permitir al camarero cancelar una comanda antes de que la cocina la procese, con motivo registrado.  
- **RF-023**: Implementar un sistema de categorías en el menú (entrantes, principales, bebidas) para facilitar la navegación.  
- **RF-024**: Mostrar el tiempo estimado de preparación de una comanda basado en ítems seleccionados.  
- **RF-025**: Configurar notificaciones push en el frontend para alertar al cocinero de nuevas comandas.  
- **RF-026**: Permitir al dueño definir horarios de apertura y cierre del restaurante para limitar comandas fuera de turno.  
- **RF-027**: Implementar un sistema de prioridades para comandas urgentes (ej. marcadas como "rápido").  
- **RF-028**: Diseñar una pantalla de estadísticas para el dueño (comandas por día, ítems más vendidos).  

#### Características no funcionales
- **RNF-001**: Garantizar una latencia inferior a 1 segundo para las actualizaciones en tiempo real de comandas vía WebSocket.  
- **RNF-002**: Responder a solicitudes REST en menos de 500 ms bajo carga normal en el backend.  
- **RNF-003**: Funcionar en múltiples plataformas (Android, iOS y escritorio) usando Flutter con diseño responsive.  
- **RNF-004**: Diseñar la base de datos para soportar al menos 1000 comandas diarias sin degradación notable del rendimiento.  
- **RNF-005**: Implementar índices en la base de datos para optimizar consultas frecuentes (ej. por restaurante o estado).  
- **RNF-006**: Asegurar la integridad referencial entre tablas mediante claves foráneas.  
- **RNF-007**: Iniciar el sistema completo (Docker) en menos de 2 minutos en un PC estándar.  
- **RNF-008**: Limitar el uso de RAM de los contenedores Docker a menos de 2 GB en ejecución.  
- **RNF-009**: Cargar las pantallas del frontend en menos de 1 segundo en dispositivos estándar.  
- **RNF-010**: Seguir el estándar Material Design en la interfaz para consistencia visual y usabilidad intuitiva.  
- **RNF-011**: Escalar el diseño para un restaurante, con posibilidad de extenderlo a múltiples restaurantes usando `restaurant_id`.  
- **RNF-012**: Mantener el código limpio y documentado con Javadoc (backend) y DartDoc (frontend).  
- **RNF-013**: Hacer la documentación clara y accesible en la Wiki pública para el tutor.  
- **RNF-014**: Separar el desarrollo y la documentación en ramas específicas (`dev`, `wiki-dev`) en Git.  
- **RNF-015**: Cumplir los plazos establecidos en el cronograma del proyecto (anteproyecto 30/03, final 15/06).  
- **RNF-016**: Garantizar que la autenticación use cifrado seguro (ej. JWT o contraseñas hasheadas).  
- **RNF-017**: Soportar al menos 50 usuarios concurrentes sin pérdida de rendimiento.  
- **RNF-018**: Permitir actualizaciones del sistema sin tiempo de inactividad mayor a 5 minutos (despliegue continuo).  
- **RNF-019**: Asegurar que la interfaz sea usable en pantallas pequeñas (mínimo 4 pulgadas).  
- **RNF-020**: Implementar logs en el backend para rastrear errores y acciones clave (ej. login fallido, comanda enviada).  
- **RNF-021**: Garantizar compatibilidad con PostgreSQL 15 o superior.  
- **RNF-022**: Hacer el sistema operable offline para funciones básicas (ej. registrar comandas localmente) con sincronización posterior.  
- **RNF-023**: Usar pruebas unitarias para cubrir al menos el 70% del código crítico (backend y frontend).  

### Historias de usuario
A continuación, se presentan las historias de usuario que describen las necesidades de los usuarios de "Gastro & Hub". Cada una está vinculada a requisitos específicos.

- **HU-001**: "Como camarero, quiero registrar una comanda desde mi móvil, para que la cocina la prepare rápidamente."  
  - Requisitos: RF-001, RF-007, RF-011, RF-017, RNF-001, RNF-009.  
- **HU-002**: "Como cocinero, quiero ver las comandas pendientes en una lista, para priorizar mi trabajo en la cocina."  
  - Requisitos: RF-008, RF-015, RNF-004, RNF-005.  
- **HU-003**: "Como dueño, quiero editar el menú digital desde mi dispositivo, para mantenerlo actualizado con los platos disponibles."  
  - Requisitos: RF-004, RF-006, RF-023, RNF-010.  
- **HU-004**: "Como gerente, quiero asignar turnos al personal en un calendario, para organizar el horario semanal."  
  - Requisitos: RF-003, RNF-010.  
- **HU-005**: "Como camarero, quiero añadir notas a una comanda, para especificar preferencias del cliente como 'sin sal'."  
  - Requisitos: RF-017, RNF-009.  
- **HU-006**: "Como cocinero, quiero marcar una comanda como completada, para que el camarero sepa que está lista."  
  - Requisitos: RF-015, RF-007, RNF-001.  
- **HU-007**: "Como dueño, quiero ver un resumen diario de comandas, para analizar el rendimiento del restaurante."  
  - Requisitos: RF-016, RF-028, RNF-004.  
- **HU-008**: "Como gerente, quiero recibir alertas cuando el inventario esté bajo, para reabastecer a tiempo."  
  - Requisitos: RF-018, RF-019, RNF-009.  
- **HU-009**: "Como camarero, quiero cancelar una comanda antes de que la cocina la procese, para corregir errores."  
  - Requisitos: RF-022, RNF-009.  
- **HU-010**: "Como dueño, quiero exportar datos de comandas e inventario, para llevar un registro externo."  
  - Requisitos: RF-020, RNF-004.  
- **HU-011**: "Como gerente, quiero registrar nuevos usuarios para mi equipo, para controlar el acceso al sistema."  
  - Requisitos: RF-005, RF-021, RNF-016.  
- **HU-012**: "Como cocinero, quiero recibir notificaciones push de nuevas comandas, para no perderme ninguna."  
  - Requisitos: RF-025, RNF-001, RNF-009.  
- **HU-013**: "Como camarero, quiero ver el tiempo estimado de preparación de una comanda, para informar al cliente."  
  - Requisitos: RF-024, RNF-009.  
- **HU-014**: "Como dueño, quiero limitar las comandas fuera del horario de apertura, para evitar errores operativos."  
  - Requisitos: RF-026, RNF-010.  
- **HU-015**: "Como gerente, quiero priorizar comandas urgentes, para atender pedidos especiales rápidamente."  
  - Requisitos: RF-027, RNF-001.

### Matriz de trazabilidad
## Matriz de Trazabilidad

| Historia de Usuario | Requisitos Funcionales Relacionados              | Requisitos No Funcionales Relacionados       |
|---------------------|-------------------------------------------------|----------------------------------------------|
| **HU-001**          | RF-001, RF-007, RF-011, RF-017                  | RNF-001, RNF-009                             |
| **HU-002**          | RF-008, RF-015                                  | RNF-004, RNF-005                             |
| **HU-003**          | RF-004, RF-006, RF-023                          | RNF-010                                      |
| **HU-004**          | RF-003                                          | RNF-010                                      |
| **HU-005**          | RF-017                                          | RNF-009                                      |
| **HU-006**          | RF-015, RF-007                                  | RNF-001                                      |
| **HU-007**          | RF-016, RF-028                                  | RNF-004                                      |
| **HU-008**          | RF-018, RF-019                                  | RNF-009                                      |
| **HU-009**          | RF-022                                          | RNF-009                                      |
| **HU-010**          | RF-020                                          | RNF-004                                      |
| **HU-011**          | RF-005, RF-021                                  | RNF-016                                      |
| **HU-012**          | RF-025                                          | RNF-001, RNF-009                             |
| **HU-013**          | RF-024                                          | RNF-009                                      |
| **HU-014**          | RF-026                                          | RNF-010                                      |
| **HU-015**          | RF-027                                          | RNF-001                                      |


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
