# PROJECT_CONTEXT.md

# Sistema de Gestión para Cuarteles de Bomberos Voluntarios

# Objetivo del Proyecto

Desarrollar un sistema web de gestión operativa y administrativa para cuarteles de bomberos voluntarios.

El sistema busca digitalizar procesos internos, centralizar información y reemplazar tareas manuales relacionadas con:

* Gestión de personal
* Gestión de servicios
* Presentismo
* Constancias
* Administración interna
* Seguimiento operativo

---

# Estado Actual del Proyecto

Actualmente el sistema se encuentra en etapa inicial de arquitectura y desarrollo del MVP.

La prioridad NO es escalar rápidamente.

La prioridad es:

* Validar procesos reales
* Diseñar correctamente el dominio
* Construir una arquitectura mantenible
* Reducir complejidad innecesaria
* Obtener feedback operativo real

---

# Arquitectura Inicial

## Single Tenant

El sistema NO comenzará como multi-tenant.

Inicialmente estará diseñado para un único cuartel de bomberos.

Esta decisión fue tomada para:

* Reducir complejidad
* Simplificar permisos
* Simplificar arquitectura
* Acelerar el desarrollo
* Validar reglas de negocio reales

---

# Consideraciones Futuras

Aunque el sistema comenzará como single tenant, la arquitectura debe mantenerse desacoplada y preparada para una futura migración a multi-tenant.

Por esta razón:

* No hardcodear datos institucionales
* Mantener separación de módulos
* Diseñar dominio limpio
* Evitar dependencias innecesarias

---

# Stack Tecnológico

## Frontend

* Astro
* React
* TailwindCSS

---

## Backend

* Node.js
* NestJS

---

## Base de Datos

* PostgreSQL

---

## ORM

* Prisma ORM

---

## Autenticación

Inicialmente:

* Firebase Auth

Posible migración futura:

* JWT + Refresh Tokens propios

---

## Generación PDF

* Puppeteer

---

## Tiempo Real (futuro)

* Socket.IO
* WebSockets

---

# Arquitectura del Proyecto

## Monorepo

El proyecto utilizará arquitectura monorepo.

Estructura:

```text
/apps
   /web      → Frontend Astro
   /api      → Backend NestJS

/packages
   /shared-types
   /ui

/docs
```

---

# Deploy Inicial

## Frontend

* Vercel

---

## Backend

* Render

---

## Base de Datos

* Supabase PostgreSQL

---

# Roles del Sistema

---

# 1. Administrador del Cuartel

Responsable administrativo del sistema.

## Puede

* Crear usuarios
* Asignar roles
* Desactivar usuarios
* Gestionar configuraciones
* Administrar accesos

---

# 2. Cuartelero

Usuario operativo.

## Puede

* Registrar servicios
* Generar constancias
* Registrar presentismo
* Consultar información operativa

---

# 3. Ayudantía / Personal

Usuario administrativo interno.

## Puede

* Gestionar personal
* Consultar servicios
* Gestionar constancias
* Administrar documentación

---

# Reglas Importantes

## Regla 1

Los usuarios son independientes de los componentes.

---

## Regla 2

Un componente puede existir sin acceso al sistema.

---

## Regla 3

Los servicios NO deben eliminarse físicamente.

Usar soft delete.

---

## Regla 4

Toda acción importante debe quedar auditada.

---

## Regla 5

Las constancias deben mantener historial de estados.

---

# MVP — Funcionalidades Iniciales

---

# 1. Autenticación

## Incluye

* Login
* Logout
* Recuperar contraseña
* Gestión de sesión

---

# 2. Roles y Usuarios

## Incluye

* Crear usuarios
* Asignar roles
* Desactivar usuarios

---

# 3. Gestión de Personal

## Incluye

* Alta de componentes
* Edición
* Estado del componente
* Jerarquías

---

# Datos mínimos del componente

* Nombre
* Apellido
* DNI
* Jerarquía
* Estado
* Fecha ingreso
* Legajo

---

# 4. Gestión de Servicios

## Incluye

* Crear servicios
* Número Histórico (N.H.): Identificador único incremental permanente del servicio (no se puede editar) ademas debo colocar yo cual corresponde al primero de todos por ahi arranco en el parte 203 y el nh es 23592 entonces si no se tiene un numero historico se debe pedir el nh correspondiente al primer parte cargado.
* Número de parte: Secuencial que se reinicia a 0 todos los años (ej. parte 120/2026).
* Campos administrativos basados en spreadsheet (Nroparte, N.H., DIA, MES, CATEGORIA, A CARGO, ESTADO, FIRMA, IMPRESO, MES archivo, gib).
* Participantes (Bomberos que asistieron).
* Responsable (Bombero a cargo del servicio).
* Soft delete (sin borrado físico).

---

# Datos mínimos del servicio

* N.H. (Número Histórico)
* NroParte (Anual)
* Fecha (Día, Mes y Año derivados de un campo Date)
* Hora
* Categoria (Incendio, Rescate, etc.)
* A Cargo (Responsable - Relación con Componente)
* Estado (Abierto, Cerrado)
* Firma (Firmado por responsable - Booleano)
* Impreso (Booleano)
* Mes Archivo (Mes y año del archivo físico)
* Gib (Campo de texto libre)
* Descripción
* Participantes (Listado con presentismo en el servicio)

---

# 5. Presentismo y Guardias

## Incluye

### A. Presentismo en Servicios
* Registro del presentismo por cada servicio operativo usando los códigos iniciales.
* Filtro mensual de servicios (ej. todos los servicios de Enero) mostrando el listado de personal y sus presentes.
* Cálculo de puntaje mensual en base al presentismo de servicios.

### B. Gestión de Guardias Rotativas
* Grupos de Guardia (ej. Guardia 2) asignados al personal.
* Guardias rotativas automáticas cada 6 días (ej. Sábado -> Viernes -> Jueves...).
* Asignaciones excepcionales (guardias específicas por trabajo o personales), con distinción de turno Diurno o Nocturno.
* Control y registro del presentismo en las guardias.
* **Política de Retención de Datos:** Guardar la información únicamente del mes actual y el mes anterior. Proceso de purga automática tras 60 días, con opción de descarga de reporte consolidado en PDF antes del borrado.

---

# Códigos iniciales de Presentismo

PRESENTES:
* 01: Presente
* 02: Presente en Primera Dotación
* 03: Presente en otra dotación
* 04: Presente en el cuartel
* 05: En comisión

AUSENTES:
* 06: Ausente licenciado
* 07: Ausente enfermo
* 08: Ausente cumpliendo castigo
* 09: Ausente con aviso
* 10: Ausente sin aviso

---

# 6. Constancias PDF Simples

## Incluye

* Generación PDF
* Descarga PDF
* Estado básico

---

# Estados MVP

* Creada
* Impresa
* Archivada

---

# Entidades Core Iniciales

```text
Usuario
Rol
Componente
Jerarquia
GrupoGuardia
GuardiaProgramada
PresentismoGuardia
Servicio
ParticipanteServicio
CodigoPresentismo
Constancia
HistorialConstancia
Auditoria
```

---

# Convenciones Técnicas

## Backend

Usar estructura NestJS modular.

Ejemplo:

```text
service.module.ts
service.service.ts
service.controller.ts
```

---

# Base de Datos

Usar snake_case:

```text
created_at
updated_at
deleted_at
```

---

# Frontend

Usar PascalCase:

```text
ServiceCard.tsx
PersonalTable.tsx
```

---

# Prioridades del Proyecto

Orden de prioridad:

1. Dominio
2. Reglas de negocio
3. Arquitectura
4. Permisos
5. Datos
6. Procesos
7. UI

---

# Objetivo del MVP

El objetivo NO es construir un sistema perfecto.

El objetivo es:

* Validar procesos reales
* Detectar reglas institucionales
* Obtener feedback operativo
* Construir una base sólida y mantenible

---

# Roadmap Inicial

## Sprint 1

* Configuración monorepo
* NestJS
* Astro
* Prisma
* PostgreSQL
* Firebase Auth

---

## Sprint 2

* Login
* Roles
* Usuarios
* Guards
* Middleware auth

---

## Sprint 3

* Gestión de personal
* CRUD componentes
* Jerarquías

---

## Sprint 4 (Servicios y Campos Administrativos)

* Gestión de servicios con N.H., NroParte anual y campos del spreadsheet.
* Participaciones en servicios.
* Historial de cambios y auditoría.

---

## Sprint 5 (Presentismo y Puntajes)

* Carga de presentismo por servicio operativo.
* Filtros mensuales de servicios.
* Módulo de cálculo del puntaje mensual.

---

## Sprint 6 (Gestión de Guardias)

* Grupos de guardias y lógica rotativa (cada 6 días).
* Excepciones y turnos diurnos/nocturnos.
* Registro de presentismo de guardias.
* Tarea de purga automatizada (retención de 60 días) y reportes.

---

## Sprint 7 (Constancias PDF)

* Generación de constancias oficiales usando Puppeteer.
* Historial de estados (Creada, Impresa, Archivada).
* Descargas de reportes e historial en PDF.

---

# MVP 2.0 — Funcionalidades Futuras

* Sistema avanzado de puntajes
* Gestión avanzada de licencias
* Monitor de servicios en tiempo real
* Dashboard y métricas
* Auditoría completa
* Sistema multi-tenant
* Roles y permisos avanzados
* Notificaciones
* Aplicación mobile
* Integraciones externas

---

# Consideraciones Arquitectónicas

* Mantener módulos desacoplados
* Evitar lógica hardcodeada
* No mezclar lógica de negocio con infraestructura
* Preparar arquitectura para crecimiento futuro
* Mantener tipado fuerte con TypeScript
* Priorizar mantenibilidad sobre rapidez

---

# Filosofía de Desarrollo

El sistema debe priorizar:

* Claridad
* Mantenibilidad
* Escalabilidad futura
* Arquitectura limpia
* Modularidad
* Tipado fuerte
* Separación de responsabilidades

---

# Estado Actual

Actualmente se comenzará:

* Modelado
* Arquitectura
* Diseño técnico
* Desarrollo del MVP

---

# INFORMACIÓN REQUERIDA (Pendiente de completar por el usuario)

Por favor, completa las siguientes secciones para poder avanzar con la lógica específica en el desarrollo:

## 1. Fórmula del Puntaje Mensual
Escribe aquí cómo se calcula el puntaje mensual de un bombero según su asistencia a servicios y códigos de presentismo:
*(Ejemplo: Asistencia al 100% de los servicios obligatorios = 10 puntos. Cada "Presente en primera dotación (02)" suma 1 punto. "Ausente sin aviso (10)" resta 2 puntos, etc.)*
> **RESPUESTA DEL USUARIO:**
> Para el puntaje mensual tenemos varios factores por lo que no puedo producirlo acá pero puedo utilizar herramientas que me ayudena  facilitar este trabajo, ej guardias, si asistio a todas las guardias son 20 puntos sino (20/cantidad de guardias del mes) * (Cantidad de guardias asistidas).
Luego servicios tambien son 20 puntos, si hubo 150 servicios en el mes (20/150)* cantidad de servicios asistidos. los codigos de asistencia son del 01 al 05 para tener en cuenta en el puntaje

## 2. Definición del campo "gib"
Explica brevemente qué representa este campo en tu spreadsheet actual para saber cómo estructurarlo o validarlo:
*(Ejemplo: Grupo de guardia de incendio y búsqueda, observaciones específicas, etc.)*
> **RESPUESTA DEL USUARIO:**
> Analicemos varios campos. Empezando por firma tiene los valores Firmar y ARchivo
El campo impreso es una fecha
El campo mes archivo es el mes
El campo gib es una fecha
Campo estado son 4 (Faltante, Cerrado, Personal, Capacitacion)

## 3. Reglas Especiales de Guardias
Si existen condiciones específicas para que una persona rote de forma distinta o cómo se determinan las guardias diurnas/nocturnas por trabajo, indícalo aquí:
> **RESPUESTA DEL USUARIO:**
> La persona elige cuando quiere tener guardia ese mes por una cuestion de su laboral u otros, por lo que pueden tener distitnas cantidad de guardias todas las personas, ademas por mas que pertenezcas a un grupo de guardia podes cambiar por algun motivo asi que yo por jeemplo puedo cambiar con otra persona que me cubra y yo cubrirlo a el en otra fecha dentro del mismo mes
