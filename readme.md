## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**
Rodrigo Efraín Tufiño Cárdenas

### **0.2. Nombre del proyecto:**
ATLAS SGL — Sistema de Gestión de Laboratorios

### **0.3. Descripción breve del proyecto:**
Aplicación web que centraliza la operación de los laboratorios y del Centro de Datos de la Carrera de Computación. Reemplaza los formularios en papel, los Excel y Microsoft Forms por una fuente única de información. Permite consultar el inventario de equipos, registrar préstamos a docentes y estudiantes, solicitar y aprobar máquinas virtuales, reportar fallas escaneando un código QR y publicar los horarios de cada laboratorio con un QR siempre vigente.


### **0.4. URL del proyecto:**
[COMPLETAR: URL de despliegue o "pendiente" en la Entrega 1]

### 0.5. URL o archivo comprimido del repositorio
https://github.com/rtufino/AI4Devs-finalproject

---

## 1. Descripción general del producto

### **1.1. Objetivo:**

**Propósito.** Dar a la Coordinación de Laboratorios una fuente única y confiable de información sobre equipos, préstamos, máquinas virtuales (MV) y fallas, de modo que el funcionamiento de los laboratorios no dependa de la memoria de las personas ni de documentos dispersos.

**Problema que resuelve.** Hoy la información está repartida entre formularios impresos, hojas de Excel, Word y Microsoft Forms. Como consecuencia:
- No se sabe con rapidez quién tiene qué equipo ni existe historial de devoluciones.
- Las solicitudes de MV se descargan a Excel y se procesan a mano, sin estados ni responsable claro.
- Las fallas se reportan sin seguimiento.
- El inventario es difícil de consultar y de mantener al día.

**Valor que aporta.**
- Trazabilidad: toda acción queda registrada con responsable y fecha.
- Rapidez: una entrega de equipos se registra en pocos pasos desde el teléfono, y la pregunta "¿quién tiene el Kit Arduino 7?" se responde en segundos.
- Autoservicio: docentes y estudiantes solicitan y reportan sin trámites en papel.

**Usuarios.**
- Coordinador de laboratorios: aprueba solicitudes y administra usuarios.
- Laboratorista: opera inventario, préstamos y novedades.
- Docente y estudiante: piden MV y reportan fallas.
- Visitante: reporta fallas sin cuenta.

### **1.2. Características y funcionalidades principales:**

El MVP se limita a cinco funcionalidades imprescindibles. Cada una se redacta como historia de usuario.

**F1 · Inventario consultable.** Como laboratorista, quiero buscar un equipo por nombre, serie, código UPS, tipo o ubicación y ver su ficha con estado e historial, para saber en segundos qué equipo es, dónde está y cómo está.
- Búsqueda y filtros por estado.
- Ficha con historial de préstamos y novedades.
- Los equipos nunca se eliminan: solo cambian de estado (Operativo, En revisión, En mantenimiento, Dañado, Prestado, En bodega, Dado de baja).

**F2 · Préstamo y devolución de equipos a docentes y estudiantes.** Como laboratorista, quiero registrar la entrega de equipos a un docente o a un estudiante y su devolución ítem por ítem, para saber siempre quién tiene qué y evitar pérdidas.
- El prestatario puede ser docente o estudiante.
- Cada ítem se devuelve como conforme, con daño o no devuelto.
- Un préstamo vencido bloquea nuevos préstamos a ese usuario.
- Historial por usuario y por equipo.

**F3 · Solicitud de máquina virtual con aprobación.** Como docente o estudiante, quiero solicitar una MV eligiendo plantilla y talla, y como coordinador, aprobarla o rechazarla, para reemplazar los formularios y planillas manuales.
- Flujo de estados: Solicitada → Aprobada o Rechazada → Aprovisionada.
- Vigencia ligada al período académico.
- Cada transición registra responsable y fecha.

**F4 · Reporte de novedades por QR.** Como estudiante o visitante, quiero escanear el QR de un equipo y reportar una falla sin iniciar sesión, para que el laboratorista la atienda rápido.
- El QR abre el formulario con el equipo precargado.
- El equipo pasa a "En revisión" y se entrega un código de seguimiento (`NOV-AAAA-nnnn`).
- Solo un laboratorista puede declararlo Operativo, Dañado o En mantenimiento.

**F5 · Horarios de laboratorio con QR.** Como laboratorista, quiero editar el horario semanal de cada laboratorio y publicarlo con un QR, para que estudiantes y docentes consulten siempre la información vigente.
- Edición en grilla semanal por laboratorio y período, con carrera, asignatura, paralelo y docente.
- El sistema impide dos clases en el mismo laboratorio, día y hora, y advierte si un docente queda en dos laboratorios a la vez.
- Vista pública sin sesión, accesible por un QR único por laboratorio.

**Transversal (habilitador).** Autenticación con correo y contraseña, y tres roles (coordinador, laboratorista y usuario).

**Fuera de alcance del MVP.** Reservas de laboratorios, wiki técnica, repositorio documental, gestión de incidentes, mantenimiento, notificaciones por correo e integraciones con otros sistemas.

### **1.3. Diseño y experiencia de usuario:**
Recorrido previsto, que se documentará con imágenes:
1. Un estudiante consulta el horario de un laboratorio escaneando el QR de la puerta (F5).
2. Escanea el QR de un PC, reporta una falla y recibe su código de seguimiento (F4).
3. El laboratorista ve la novedad, busca el equipo en el inventario y cambia su estado (F1).
4. El laboratorista registra el préstamo de un equipo a un estudiante o docente y luego su devolución (F2).
5. Un docente solicita una MV y el coordinador la aprueba (F3).

### **1.4. Instrucciones de instalación:**

[BORRADOR: se completará con el código real]

Requisitos previstos: Python 3.12+, PostgreSQL 17 y Docker con Docker Compose.

1. Clonar el repositorio y copiar `.env.example` a `.env`.
2. Levantar los servicios con `docker compose up -d`.
3. Aplicar migraciones con `python manage.py migrate`.
4. Cargar datos de ejemplo (equipos, usuarios de prueba y plantillas de MV) con `python manage.py loaddata ...`.
5. Abrir `http://localhost:8000` e ingresar con las credenciales de prueba indicadas en el Readme.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.


### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.


### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

**Historia de Usuario 1**

**Historia de Usuario 2**

**Historia de Usuario 3**

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

**Ticket 1**

**Ticket 2**

**Ticket 3**

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**

