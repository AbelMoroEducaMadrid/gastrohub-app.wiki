# Gastro & Hub - Anteproyecto TFG

Bienvenido a la documentación del proyecto "Gastro & Hub", una aplicación multiplataforma para la gestión hostelera desarrollada como Trabajo Final de Grado (TFG) del CFGS en Desarrollo de Aplicaciones [Multiplataforma/Web].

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
Este proyecto se ha desarrollado como parte de la formación del CFGS en Desarrollo de Aplicaciones [Multiplataforma/Web], en el marco del Trabajo Final de Grado (TFG). Surge como una iniciativa para aplicar los conocimientos adquiridos durante el ciclo en un caso práctico del sector hostelero, un ámbito relevante en España y con necesidades tecnológicas en evolución.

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
"Gastro & Hub" será una herramienta integral para la operativa hostelera, con foco en tiempo real y facilidad de uso.

#### Especificar requisitos que debe cumplir la aplicación
##### Características funcionales
- Registrar y enviar comandas desde dispositivos móviles al instante (WebSocket).  
- Gestionar un inventario básico (entradas y salidas de productos).  
- Asignar y visualizar turnos del personal.  
- Permitir la edición del menú digital por el dueño.  
- Soporte multiusuario con roles (dueño, camarero, cocinero).  

##### Características no funcionales
- Tiempo real: Actualización inmediata de comandas (latencia < 1s).  
- Multiplataforma: Funcionar en Android, iOS y escritorio (Flutter).  
- Escalabilidad: Diseño para un restaurante, extensible a varios (restaurant_id).  
- Usabilidad: Interfaz sencilla e intuitiva.  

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
