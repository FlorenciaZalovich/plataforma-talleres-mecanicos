# Indice

- [Gestión de la iteración](#gestión-de-la-iteración)
  - [Definición del marco de trabajo](#definición-del-marco-de-trabajo)
  - [Planificación de la iteración](#planificación-de-la-iteración)
  - [Seguimiento de la iteración](#seguimiento-de-la-iteración)
  - [Inspección y adaptación del proceso](#inspección-y-adaptación-del-proceso)
- [Construir y validar posibles soluciones del MVP a través de prototipos](#construir-y-validar-posibles-soluciones-del-mvp-a-través-de-prototipos)
  - [Historias de usuario](#historias-de-usuario)
  - [Prototipos con posibles soluciones](#prototipos-con-posibles-soluciones)
  - [Inspección y adaptación del producto](#inspección-y-adaptación-del-producto)

# Gestión de la iteración

## Definición del marco de trabajo

El equipo mantiene la misma estructura de trabajo definida en las iteraciones anteriores, con organización remota y asincrónica mediante WhatsApp y reuniones por Google Meet cuando se requiere tomar decisiones en conjunto.

### Roles

| Rol | Integrante | Responsabilidades |
|-----|------------|-------------------|
| Scrum Master | Lucía Perrotta | Facilitar los eventos SCRUM, registrar dailys, horas y retrospectivas, y eliminar impedimentos del equipo |
| Product Owner | Florencia Zalovich | Re-priorizar el Product Backlog con los nuevos requerimientos del cliente, representar la visión del producto |
| Development Team | Valentina Figueroa, Lucía Perrotta, Florencia Zalovich | Construir y actualizar los prototipos del sprint incorporando los ajustes solicitados por el cliente |

### Calendario de eventos

| Evento | Frecuencia | Medio | Duración estimada | Justificación |
|--------|------------|-------|-------------------|---------------|
| Sprint Planning | Inicio del sprint (30/05) | Google Meet + resumen por WhatsApp | 1 hora | Se realiza al inicio para alinear objetivos y distribuir tareas |
| Daily Scrum | Cada 2-3 días | WhatsApp (asincrónico) | 15 minutos | La asincronía permite que cada integrante responda según su disponibilidad horaria |
| Sprint Review | Fin del sprint (06/06) | WhatsApp | 30 minutos | Se revisan y validan los entregables realizados durante la iteración |
| Sprint Retrospective | Fin del sprint (06/06) | WhatsApp | 30 minutos | Se identifican mejoras para aplicar en la siguiente iteración |

### Definition of Ready

Una historia de usuario está lista para entrar al sprint cuando cumple estas condiciones:

- **Clara:** todos los integrantes del equipo tienen un entendimiento compartido de lo que significa.
- **Comprobable:** existe una forma de determinar si la funcionalidad funciona como se esperaba (criterios de aceptación definidos).
- **Factible:** puede completarse dentro del sprint según la Definition of Done.
- Tiene una responsable asignada y una estimación de horas.
- Tiene narrativa definida en formato "Como... quiero... para..."

### Definition of Done

Un entregable se considera terminado cuando:

- Cumple con las condiciones acordadas por el equipo para considerarse completo.
- Está documentado en el README de la iteración.
- Fue revisado por al menos otra integrante del equipo.
- Está commiteado en la rama correspondiente y mergeado a develop.
- Los prototipos están exportados en PNG/JPG y subidos al repo.

### Seguimiento de mejoras de iteración anterior

En la retrospectiva de la iteración 2 el equipo identificó las siguientes acciones de mejora, que se aplicaron durante esta iteración:

| Acción | Responsable | Estado | Observaciones |
|--------|-------------|--------|---------------|
| Realizar usability testing en la primera semana del sprint | Todas | Hecho | Se realizó el testing durante la primera semana del sprint, permitiendo incorporar el feedback antes del cierre de la iteración |
| Documentar feedback de usuarios inmediatamente | Lucía Perrotta | Hecho | El feedback fue registrado en el momento de cada sesión, evitando pérdida de información |

### Artefactos principales

- Definición del calendario de eventos con justificación de su adaptación al contexto de la iteración.
- Roles y responsabilidades definidos para cada integrante del equipo.
- Políticas de trabajo del equipo:
  - Definition of Done.
  - Definition of Ready.

## Planificación de la iteración

### Artefactos principales

- Minuta de la sprint planning con su agenda, actividades y resultados.
- Objetivos de la iteración.
- Sprint backlog con historias de usuarios y tareas asociadas.
- Planificación de acuerdo a la capacidad del equipo.
- Técnicas de priorización y estimación utilizadas.
- Uso de métricas relevantes para la planificación como la velocidad y productividad.

### Minuta — Sprint Planning

**Fecha:** 30/05/2026
**Plataforma:** Google Meet + resumen por WhatsApp
**Duración:** 1 hora

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

**Evidencia:** ![Sprint Planning](./imagenes/sprint-planning.png)

#### Objetivo del sprint

Incorporar los ajustes solicitados por el cliente actualizando los prototipos existentes y construyendo las pantallas faltantes, validando el producto con usuarios reales e incorporando su feedback al cierre de la iteración.

#### Agenda

1. Revisión de los nuevos requerimientos del cliente (25/05)
2. Re-priorización del Product Backlog
3. Selección de historias de usuario del sprint
4. Estimación de esfuerzo
5. División de tareas
6. Definición de capacidad del equipo
7. Confirmación del Sprint Goal

#### Nuevos requerimientos del cliente

El 25/05/2026, luego de la presentación del avance de la iteración 2, el cliente solicitó los siguientes cambios:

1. **Service oficial en perfil taller:** incorporar la posibilidad de indicar si el taller cuenta con service oficial y, de ser así, las marcas de automóviles con las que trabaja o se especializa.
2. **Eliminar servicios desde el modo administrador:** incorporar la capacidad de eliminar servicios publicados que incumplan las políticas o lineamientos de la aplicación.
3. **Evaluación de talleres acotada:** modificar el sistema de evaluación dentro del perfil usuario, limitándolo a:
   - Calidad del servicio.
   - Tiempo de demora, con las categorías: En tiempo, Moderado y Atrasado.

#### Velocidad del equipo

En la iteración 2 el equipo completó 13 hs de las 13 planificadas, lo que refleja una velocidad real de **13 hs por sprint**.

#### Capacidad del equipo

| Integrante | Horas disponibles |
|------------|------------------|
| Lucía Perrotta | 5 hs |
| Florencia Zalovich | 5 hs |
| Valentina Figueroa | 5 hs |
| **Total** | **15 hs** |

#### Sprint Backlog

| # | Tarea | US asociada | Responsable | Estimación | Estado |
|---|-------|-------------|-------------|------------|--------|
| 1 | Facilitación del Sprint Planning | — | Lucía Perrotta | 0.5 hs | Hecho |
| 2 | Daily Scrums y registro de horas | — | Lucía Perrotta | 1 hs | Hecho |
| 3 | Burndown chart | — | Lucía Perrotta | 0.5 hs | Hecho |
| 4 | Retrospectiva | — | Lucía Perrotta | 0.5 hs | Hecho |
| 5 | Re-priorizar Product Backlog con nuevos requerimientos | — | Florencia Zalovich | 1 hs | Hecho |
| 6 | Actualizar historias de usuario afectadas por cambios del cliente | — | Florencia Zalovich | 1.5 hs | Hecho |
| 7 | Sprint Review | — | Florencia Zalovich | 0.5 hs | Hecho |
| 8 | Prototipo: Service oficial en perfil taller | — | Valentina Figueroa | 1.5 hs | Hecho |
| 9 | Prototipo: Admin — eliminar servicio publicado | — | Valentina Figueroa | 1 hs | Hecho |
| 10 | Prototipo: Evaluación acotada de taller | — | Valentina Figueroa | 1.5 hs | Hecho |
| 11 | Usability testing y documentación de feedback | — | Todas | 2 hs | Hecho |
| 12 | Prototipo HTML: Evaluación acotada de taller | — | Lucía Perrotta | 1 hs | Hecho |
| 13 | Prototipo HTML: Admin — eliminar servicio | — | Florencia Zalovich | 1 hs | Hecho |
| 14 | Prototipo HTML: Confirmación de reserva | — | Valentina Figueroa | 1 hs | Hecho |
| **Total** | | | | **14.5 hs** | |

#### Técnica de estimación

Estimación libre en horas, basada en la disponibilidad y experiencia de cada integrante (misma técnica que iteraciones anteriores).

#### Acuerdos

- Daily Scrums cada 2–3 días, coordinadas por Lucía
- Cada integrante registra sus horas y se las envía a Lucía
- Ramas individuales subidas antes del 06/06 a las 21:00
- Merge a main a cargo de Lucía antes del 06/06 a las 21:00

## Seguimiento de la iteración

### Artefactos principales

- Minuta de daily scrum describiendo la coordinación del trabajo de cada integrante del equipo.
  - ¿Que logramos hacer?
  - ¿Qué planificamos hacer?
  - ¿Qué impedimentos tenemos?
- Registro y reporte de horas de cada integrante del equipo con sus actividades principales.
- Seguimiento visual de la iteración con burndown y/o burnup charts.

### Daily Scrum 1 — 01/06/2026

**Evidencia:** ![Daily 1](./imagenes/daily-1.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Facilité el Sprint Planning y armé el README con el marco de trabajo y la planificación | Arrancar con el prototipo HTML de la evaluación acotada | Ninguno |
| Florencia Zalovich | Participé del Sprint Planning y revisé los nuevos requerimientos del cliente | Arrancar con la re-priorización del backlog en Azure incorporando los 3 cambios | Ninguno |
| Valentina Figueroa | Participé del Sprint Planning y revisé los prototipos de la iteración anterior para tener contexto | Arrancar con los prototipos en Figma de las pantallas nuevas | Ninguno |

### Daily Scrum 2 — 03/06/2026

**Evidencia:** ![Daily 2](./imagenes/daily-2.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Avancé con el prototipo HTML de evaluación acotada y actualicé el README con la sección de prototipos | Terminar el HTML y seguir completando el README | Ninguno |
| Florencia Zalovich | Re-prioricé el backlog en Azure, avancé con prototipos en Figma y con el prototipo HTML de admin eliminar servicio | Terminar los prototipos y actualizar las historias de usuario afectadas | Ninguno |
| Valentina Figueroa | Terminé prototipos en Figma de las pantallas nuevas, arreglé las historias de usuario y avancé con pantallas HTML de múltiples US (05, 08, 09, 12, 13, 15, 16, 17) | Terminar las pantallas HTML restantes y el HTML de confirmación de reserva | Ninguno |

### Daily Scrum 3 — 05/06/2026

**Evidencia:** ![Daily 3](./imagenes/daily-3.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Terminé el README y el prototipo HTML de evaluación acotada. Hicimos el usability testing con usuarios | Completar el registro de horas y el burndown chart | Ninguno |
| Florencia Zalovich | Terminé los prototipos en Figma y el HTML de admin eliminar servicio. Hicimos el usability testing con usuarios | Preparar el Sprint Review | Ninguno |
| Valentina Figueroa | Terminé las pantallas HTML de US 03, 19, 20, 21 y el HTML de confirmación de reserva. Hicimos el usability testing con usuarios | Incorporar mejoras detectadas durante la revisión de prototipos y participar de la retrospectiva | Ninguno |

### Registro de horas

| Integrante | Actividad | Horas |
|---|---|---|
| Lucía Perrotta | Sprint Planning y coordinación | 0.5 hs |
| Lucía Perrotta | Daily Scrums y seguimiento | 1 hs |
| Lucía Perrotta | Prototipo HTML: Evaluación acotada de taller | 1 hs |
| Lucía Perrotta | Usability testing | 0.5 hs |
| Lucía Perrotta | Burndown chart | 0.5 hs |
| Lucía Perrotta | Retrospectiva | 0.5 hs |
| Florencia Zalovich | Re-priorización del Product Backlog | 0.5 hs |
| Florencia Zalovich | Actualización de historias de usuario | 1 hs |
| Florencia Zalovich | Prototipo HTML: Admin eliminar servicio | 2 hs |
| Florencia Zalovich | Usability testing | 0.5 hs |
| Florencia Zalovich | Sprint Review | 0.5 hs |
| Valentina Figueroa | Prototipos Figma: service oficial en perfil taller | 1.5 hs |
| Valentina Figueroa | Prototipos Figma: admin eliminar servicio | 1 hs |
| Valentina Figueroa | Prototipos Figma: evaluación acotada | 1 hs |
| Valentina Figueroa | Prototipo HTML: Confirmación de reserva | 1 hs |
| Valentina Figueroa | Usability testing | 0.5 hs |
| **Total** | | **13.5 hs** |

### Burndown Chart

![Burndown Chart](./imagenes/Burndown%20Chart%20-%20Iteracion3.png)

## Inspección y adaptación del proceso

### Artefactos principales

- Minuta de la retrospectiva con la dinámica utilizada y sus principales resultados.
- Planificación y seguimiento de las acciones de mejora.

### Minuta de la Retrospectiva

**Fecha:** 06/06/2026
**Plataforma:** WhatsApp
**Duración:** 30 minutos
**Dinámica utilizada:** Start / Stop / Continue

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Aprendizajes principales

El equipo logró incorporar los 3 cambios solicitados por el cliente dentro del sprint, actualizando también las historias de usuario afectadas. Realizar el usability testing antes del cierre permitió identificar mejoras y documentarlas a tiempo.

#### Start — ¿Qué deberíamos empezar a hacer?

- Revisar los prototipos entre integrantes antes de commitear, para detectar inconsistencias más temprano.

#### Stop — ¿Qué deberíamos dejar de hacer?

- Dejar la documentación del README para los últimos días del sprint.

#### Continue — ¿Qué deberíamos seguir haciendo?

- Realizar el usability testing en la primera semana del sprint.
- Mantener la coordinación asincrónica por WhatsApp, que funcionó bien durante toda la iteración.
- Documentar el feedback de usuarios de forma inmediata.
- Actualizar las historias de usuario cuando cambian los requerimientos del cliente.

#### Acciones de mejora

| Acción | Responsable | Objetivo |
|--------|-------------|----------|
| Hacer peer review de prototipos antes de commitear | Todas | Detectar inconsistencias antes del cierre del sprint |
| Completar el README de forma incremental durante el sprint | Lucía Perrotta | Evitar acumulación de documentación al final |

# Construir y validar posibles soluciones del MVP a través de prototipos

## Historias de usuario

### US 03 — Logout (Cerrar sesión)

![Logout](./imagenes/Logout.png)


### US 05 — Editar perfil del usuario

![Editar taller](./imagenes/EditarPerfilTaller.png)

![US 05](./imagenes/UserStories/US05.png)

### US 08 — Gestionar agenda de servicios

Vista semanal de la agenda del taller con las reservas del día organizadas por horario, permitiendo al taller gestionar su disponibilidad diaria.

![Agenda Diaria](./imagenes/AgendaDiaria.png)

![US 08](./imagenes/UserStories/US08.png)

### US 09 — Evaluar Cliente (Usuario)

![Evaluar cliente](./imagenes/EvaluarCliente.png)

![US 09](./imagenes/UserStories/US09.png)

### US 12 — Cancelar Reserva

![Cancelar reserva](./imagenes/MisReservas.png)

![US 12](./imagenes/UserStories/US12.png)

### US 13 — Ver reputación y evaluación del taller

Vista de la reputación general del taller con puntaje promedio, estrellas y listado de evaluaciones de clientes.

![Reputación taller](./imagenes/ReputacionTaller.png)

![US 13](./imagenes/UserStories/US13.png)

### US 14 actualizada — Evaluación acotada del taller

Pantalla de evaluación de talleres dentro del perfil de usuario. El sistema de evaluación se acota a dos criterios: calidad del servicio (1 a 5) y tiempo de demora del servicio, clasificado en las categorías En tiempo, Moderado y Atrasado.

**Criterios de aceptación:**
- Calidad del servicio: puntuación del 1 al 5
- Tiempo de demora: En tiempo / Moderado / Atrasado
- Solo se puede evaluar con reserva completada

![US 14](./imagenes/UserStories/US14.png)

![Evaluación del taller](./imagenes/UserStories/US14Actualizada.png)

![Evaluación acotada](./imagenes/evaluacionTaller.png)

### US 15 — Evaluar al cliente (por talleres)

Pantalla para que el taller evalúe el comportamiento de los clientes luego de cada servicio completado.

![Evaluar clientes](./imagenes/EvaluacionDeUsuarios.png)

![US 15](./imagenes/UserStories/US15.png)

### US 16 — Notificación de cancelación o modificación de taller a usuario

Pantalla de notificaciones del usuario donde recibe alertas cuando un taller cancela o modifica un turno reservado.

![Notificaciones usuario](./imagenes/Notificaciones.png)

![US 16](./imagenes/UserStories/US16.png)

### US 17 — Notificación de cancelación de usuario a taller

![Notificaciones de cancelación](./imagenes/Notificaciones.png)

![US 17](./imagenes/UserStories/US17.png)

### US 18 — Recordatorio 30 minutos antes del turno

Notificación automática que recibe el usuario 30 minutos antes de su turno confirmado, con los datos del taller y el servicio.

![Recordatorio](./imagenes/Recordatorio.png)

![US 18](./imagenes/UserStories/US18.png)

### US 19 — Dar de baja usuarios

Pantalla del administrador con el listado de usuarios reportados, con opción de dar de baja a aquellos que incumplan las políticas de la plataforma.

![Usuarios reportados](./imagenes/UsuariosReportados.png)

![US 19](./imagenes/UserStories/US19.png)

### US 20 — Arbitrar discrepancias en evaluaciones

Pantalla del administrador para gestionar disputas en evaluaciones, con opciones de validar o rechazar cada reclamo presentado por usuarios o talleres.

![Disputas de evaluaciones](./imagenes/DisputaDeEvaluaciones.png)

![US 20](./imagenes/UserStories/US20.png)

### US 21 — Gestionar reportes de la comunidad

Pantalla del administrador con el listado de reportes realizados por la comunidad, clasificados por prioridad, con opciones de resolver o ignorar cada uno.

![Reportes de la comunidad](./imagenes/Reportes.png)

![US 21](./imagenes/UserStories/US21.png)

### US 22 — Admin eliminar servicio

Pantalla que permite al administrador ver todos los servicios publicados y eliminar aquellos que no cumplan con las políticas y lineamientos definidos por la aplicación.

**Criterios de aceptación:**
- El administrador puede ver y eliminar servicios publicados
- Se pide confirmación antes de eliminar
- El taller recibe notificación del motivo

![Admin eliminar servicio](./imagenes/admin-eliminar-servicio.png)


## Prototipos con posibles soluciones

### Cambios solicitados por el cliente — Reunión de sponsors (25/05/2026)

Luego de la presentación de la iteración 2, el cliente solicitó los siguientes cambios:

1. Incorporar dentro del perfil de taller la posibilidad de indicar si es service oficial y las marcas con las que trabaja.
2. Incorporar en el modo administrador la capacidad de eliminar servicios que incumplan políticas.
3. Modificar el sistema de evaluación acotándolo a calidad del servicio y tiempo de demora.

### US06 actualizada — Perfil de taller con service oficial

![Registrar taller con service oficial](./imagenes/RegistrarTallerConServiceOficial.png)

![US 06 Actualizada](./imagenes/UserStories/US6Actualizada.png)

**Como** dueño de taller, **quiero** indicar si mi taller es service oficial y las marcas con las que trabajo, **para** que los usuarios encuentren talleres especializados en su marca.

**Criterios de aceptación:**
- Incluye toggle "¿Es service oficial?"
- Si se activa, aparece campo para seleccionar marcas
- Las marcas se muestran en el perfil público del taller

### Nueva US — Admin eliminar servicio

![Admin eliminar servicio](./imagenes/admin-eliminar-servicio.png)

**Como** administrador, **quiero** eliminar servicios que incumplan políticas, **para** mantener la calidad de la plataforma.

**Criterios de aceptación:**
- El administrador puede ver y eliminar servicios publicados
- Se pide confirmación antes de eliminar
- El taller recibe notificación del motivo

### US14 actualizada — Evaluación acotada de taller

![Evaluación de taller HTML](./imagenes/evaluacionTaller.png)

![US 14 Actualizada](./imagenes/UserStories/US14Actualizada.png)

### Artefactos principales

- Prototipos interactivos para ser navegados.
- Prototipos asociados como bocetos a las historias de usuario.

## Inspección y adaptación del producto

### Minuta del Sprint Review

**Fecha:** 06/06/2026
**Plataforma:** WhatsApp
**Duración:** 30 minutos

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Incremento revisado

Se revisaron los prototipos de los 3 cambios solicitados por el cliente. Todos cumplen con la Definition of Done.

#### Feedback del equipo

- Los cambios del cliente fueron incorporados correctamente.
- La evaluación acotada simplifica la experiencia del usuario.
- El flujo de admin eliminar servicio es claro e incluye confirmación.
- Durante el sprint se identificaron pantallas adicionales necesarias (agenda diaria, usuarios reportados, notificaciones y disputas de evaluación) que fueron incorporadas para cubrir mejor los flujos completos de cada perfil.

## Usability Testing

Se realizaron sesiones de usability testing con 2 usuarios reales utilizando el prototipo interactivo HTML. La sesión consistió en mostrarle el prototipo en pantalla y pedirle que completara tareas específicas navegando las pantallas como si fuera una app real. Se observó el comportamiento sin intervenir, registrando dificultades y comentarios espontáneos.

![Usability Testing](./imagenes/usability.png)

#### Usuario

| Usuario | Perfil | Edad aproximada |
|---------|--------|-----------------|
| Usuario 1 | Adulto con experiencia básica en apps móviles | 57 años |
| Usuario 2 | Adulta con experiencia ocasional en apps móviles | 55 años |

#### Tareas propuestas

| # | Tarea |
|---|-------|
| 1 | Registrate en la app como usuario |
| 2 | Buscá un taller mecánico cerca tuyo y reservá un turno |
| 3 | Accedé como administrador y eliminá un servicio |
| 4 | Evaluá la calidad del servicio de un taller |

#### Resultados

| Tarea | Usuario 1 | Usuario 2 |
|-------|-----------|-----------|
| Registrarse como usuario | ✅ Sin dificultad | ✅ Sin dificultad |
| Buscar taller y reservar turno | ⚠️ Tuvo dudas al seleccionar el horario disponible | ✅ Sin dificultad |
| Acceder como admin y eliminar servicio | ✅ Completó sin dificultad | ✅ Sin dificultad |
| Evaluar la calidad del servicio de un taller | — | ✅ Sin dificultad |

#### Feedback recibido

| Usuario | Comentario |
|---------|------------|
| Usuario 1 | La app es clara y fácil de entender. Sugirió agregar una confirmación visual más visible al completar la reserva. |
| Usuario 2 | La pantalla de evaluación le resultó clara y fácil de usar. Sugirió agregar una descripción más detallada para diferenciar "Moderado" de "Atrasado". |

#### Priorización de cambios

| # | Cambio propuesto | Prioridad |
|---|-----------------|-----------|
| 1 | Mejorar la confirmación visual al completar una reserva | Media |
| 2 | Agregar indicación más clara de los horarios disponibles vs ocupados | Media |
| 3 | Agregar descripción en las opciones de tiempo de demora de la evaluación | Baja |

### Artefactos principales

- Minutas de sprint review.
- Evidencia de los usability testing con usuarios finales.
  - Descripción de las tareas propuestas a los usuarios finales.
  - Cobertura obtenida de validación de los usuarios de la aplicación.
- Feedback recibido de los usuarios finales con la priorización de las propuestas de cambio.