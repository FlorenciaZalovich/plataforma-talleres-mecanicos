# Indice

- [Gestión de la iteración](#gestión-de-la-iteración)
  - [Definición del marco de trabajo](#definición-del-marco-de-trabajo)
  - [Planificación de la iteración](#planificación-de-la-iteración)
  - [Seguimiento de la iteración](#seguimiento-de-la-iteración)
  - [Inspección y adaptación del proceso](#inspección-y-adaptación-del-proceso)
- [Identificar y definir el problema a resolver](#identificar-y-definir-el-problema-a-resolver)
  - [Identificación del problema a resolver](#identificación-del-problema-a-resolver)
  - [Definición del problema/solución](#definición-del-problema/solución)

# Gestión de la iteración

## Definición del marco de trabajo

El equipo está integrado por tres estudiantes del mismo curso (turno noche, miércoles), quienes optaron por organizarse de forma remota y asincrónica mediante WhatsApp. Esta decisión surge debido a la dificultad de coordinar encuentros presenciales fuera del horario de clase.

Como adaptación del marco de trabajo SCRUM, se mantiene la estructura y frecuencia de los eventos, pero ajustándolos a una dinámica asincrónica, lo que permite a los integrantes participar y avanzar en las tareas sin necesidad de coincidir en tiempo real.

### Roles

| Rol | Integrante | Responsabilidades |
|---|---|---|
| Scrum Master | Lucía Perrotta | Facilitar los eventos SCRUM, registrar dailys, horas y retrospectivas, y eliminar impedimentos del equipo |
| Product Owner | Florencia Zalovich | Definir y priorizar el Product Backlog, representar la visión del producto y del cliente |
| Development Team | Valentina Figueroa, Lucía Perrotta, Florencia Zalovich | Construir los entregables del sprint: historias de usuario, criterios de aceptación, story map, análisis de competidores e interesados |

### Calendario de eventos

| Evento | Frecuencia | Medio | Duración estimada | Justificación |
|---|---|---|---|---|
| Sprint Planning | Inicio del sprint (03/05) | WhatsApp | 1 hora | Se realiza al inicio para alinear objetivos y distribuir tareas |
| Daily Scrum | Cada 2-3 días | WhatsApp (asincrónico) | 15 minutos | La asincronía permite que cada integrante responda según su disponibilidad horaria |
| Sprint Review | Fin del sprint (09/05) | WhatsApp | 30 minutos | Se revisan y validan los entregables realizados durante la iteración |
| Sprint Retrospective | Fin del sprint (09/05) | WhatsApp | 30 minutos | Se identifican mejoras para aplicar en la siguiente iteración |

### Definition of Ready

Una historia de usuario está lista para entrar al sprint cuando cumple estas condiciones:

- **Clara:** todos los integrantes del equipo tienen un entendimiento compartido de lo que significa.
- **Comprobable:** existe una forma de determinar si la funcionalidad funciona como se esperaba (criterios de aceptación definidos).
- **Factible:** puede completarse dentro del sprint según la Definition of Done.
- Tiene una responsable asignada y una estimación de horas.

### Definition of Done

Un entregable se considera terminado cuando:

- Cumple con las condiciones acordadas por el equipo para considerarse completo.
- Está documentado en el README de la iteración.
- Fue revisado por al menos otra integrante del equipo.
- Está commiteado en la rama correspondiente y mergeado a develop.

### Artefactos principales

- Definición del calendario de eventos con justificación de su adaptación al contexto de la iteración.
- Roles y responsabilidades definidos para cada integrante del equipo.
- Políticas de trabajo del equipo:
  - Definition of Done.
  - Definition of Ready.

## Planificación de la iteración

La planificación de la iteración se realizó durante la Sprint Planning del 03/05 donde el equipo definió el objetivo del sprint, distribuyó las tareas y estimó el esfuerzo necesario. Se utilizó estimación libre en horas según la disponibilidad y experiencia de cada integrante. La capacidad total del equipo para esta iteración es de 15 horas, distribuidas en 5 horas por persona.

### Minuta del Sprint Planning

- **Fecha:** 03/05/2026
- **Duración:** 1 hora
- **Participantes:** Lucía Perrotta, Florencia Zalovich, Valentina Figueroa
- **Medio:** WhatsApp
- **Evidencia:** ![Sprint Planning](./imagenes/sprint-planning.png)
### Notas adicionales

El equipo realizó dos llamadas grupales por Meet durante el sprint:

- **Sábado 03/05:** Se tomaron las decisiones principales sobre la organización del proyecto: definición de roles, distribución de tareas y forma de trabajo. Se discutieron ideas iniciales sobre el producto y se alinearon expectativas para la iteración.

- **Miércoles 06/05:** Se revisó el avance de cada integrante, se tomaron decisiones sobre el producto en conjunto y se resolvieron dudas entre las tres. Se ajustaron tareas según el progreso real del equipo.

Durante toda la semana el equipo se mantuvo en contacto continuo por WhatsApp para consultas y revisión del trabajo de cada integrante.

### Sprint Goal

Identificar el problema a resolver, definir los usuarios principales de la aplicación y construir el Product Backlog inicial con sus historias de usuario priorizadas.

### Técnica de estimación

Estimación libre en horas: cada integrante estimó el tiempo necesario para sus tareas según su disponibilidad y experiencia.

### Capacidad del equipo

| Integrante | Horas disponibles |
|---|---|
| Lucía Perrotta | 5 hs |
| Florencia Zalovich | 5 hs |
| Valentina Figueroa | 5 hs |
| **Total** | **15 hs** |

### Sprint Backlog

| # | Tarea | Responsable | Estimación | Estado |
|---|---|---|---|---|
| 1 | Definición del marco de trabajo SCRUM | Lucía Perrotta | 2 hs | Hecho |
| 2 | Facilitación del Sprint Planning | Lucía Perrotta | 0.5 hs | Hecho |
| 3 | Daily Scrums y registro de horas | Lucía Perrotta | 1 hs | Hecho |
| 4 | Retrospectiva | Lucía Perrotta | 0.5 hs | Hecho |
| 5 | Burndown chart | Lucía Perrotta | 0.5 hs | Hecho |
| 6 | Identificación de interesados | Florencia Zalovich | 1.5 hs | Hecho |
| 7 | Análisis de competidores | Florencia Zalovich | 2 hs | Hecho |
| 8 | Story Map | Florencia Zalovich | 1.5 hs | Hecho |
| 9 | Historias de usuario y criterios de aceptación | Valentina Figueroa | 3 hs | Hecho |
| 10 | Product Backlog | Valentina Figueroa | 2 hs | Hecho |
| **Total** | | | **14.5 hs** | |

### Artefactos principales

- Minuta de la sprint planning con su agenda, actividades y resultados.
- Objetivos de la iteración.
- Sprint backlog con historias de usuarios y tareas asociadas.
- Planificación de acuerdo a la capacidad del equipo.
- Técnicas de priorización y estimación utilizadas.

## Seguimiento de la iteración

Existe evidencia sobre el registro de actividades y horas de cada integrante del equipo con el seguimiento general de cada iteración del proyecto sobre lo planificado inicialmente.

### Daily Scrum 1 — 05/05/2026

**Evidencia:** ![Daily 1](./imagenes/daily-1.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Armé el marco de trabajo SCRUM y la planificación en el README | Completar el seguimiento y subir cambios a GitHub | Sin impedimentos |
| Florencia Zalovich | Empecé a investigar aplicaciones similares para el análisis de competidores | Terminar el análisis y arrancar con los interesados | Sin impedimentos |
| Valentina Figueroa | Empecé a definir las épicas del producto | Escribir las features e historias de usuario con criterios de aceptación | Sin impedimentos |

### Daily Scrum 2 — 07/05/2026

**Evidencia:** ![Daily 2](./imagenes/daily-2.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Subí el README con el burndown y la daily 1 | Preparar la retrospectiva y completar el seguimiento | Sin impedimentos |
| Florencia Zalovich | Terminé el análisis de competidores e interesados | Voy a subir todo a mi rama de GitHub | Sin impedimentos |
| Valentina Figueroa | Avancé con las historias de usuario y criterios de aceptación | Voy a terminar el product backlog | Sin impedimentos |

### Daily Scrum 3 — 09/05/2026

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Completé el README con todas las secciones de gestión | Mergear todo a main antes de las 21:00 | Sin impedimentos |
| Florencia Zalovich | Terminé los interesados y sus funcionalidades y mergeé a develop | Revisar el README final | Sin impedimentos |
| Valentina Figueroa | Terminé las historias de usuario, el product backlog y mergeé a develop | Revisar el README final | Sin impedimentos |

### Registro de horas

| Integrante | Actividad | Horas |
|---|---|---|
| Lucía Perrotta | Marco de trabajo SCRUM | 2 hs |
| Lucía Perrotta | Sprint Planning y coordinación | 0.5 hs |
| Lucía Perrotta | Daily Scrums y seguimiento | 1 hs |
| Lucía Perrotta | Burndown chart | 0.5 hs |
| Lucía Perrotta | Retrospectiva | 0.5 hs |
| Florencia Zalovich | Identificación de interesados | 1.5 hs |
| Florencia Zalovich | Análisis de competidores | 2 hs |
| Florencia Zalovich | Story map | 1.5 hs |
| Valentina Figueroa | Historias de usuario y criterios de aceptación | 3 hs |
| Valentina Figueroa | Product Backlog | 2 hs |
| **Total** | | **14.5 hs** |

### Burndown Chart

![Burndown Chart](./imagenes/burndown.png)

### Artefactos principales

- Minuta de daily scrum describiendo la coordinación del trabajo de cada integrante del equipo.
  - ¿Que logramos hacer?
  - ¿Qué planificamos hacer?
  - ¿Qué impedimentos tenemos?
- Registro y reporte de horas de cada integrante del equipo con sus actividades principales.
- Seguimiento visual de la iteración con burndown y/o burnup charts.

## Inspección y adaptación del proceso

Durante la iteración el equipo realizó instancias de revisión y reflexión sobre la forma de trabajo utilizada, identificando aspectos positivos, dificultades encontradas y oportunidades de mejora para aplicar en los siguientes sprints. La inspección del proceso se realizó principalmente durante la Sprint Retrospective y mediante el seguimiento continuo realizado en los Daily Scrum asincrónicos por WhatsApp.

### Minuta de la Retrospectiva

- **Fecha:** 09/05/2026
- **Duración:** 30 minutos
- **Participantes:** Lucía Perrotta, Florencia Zalovich, Valentina Figueroa
- **Medio:** WhatsApp
- **Dinámica utilizada:** Start / Stop / Continue

### Aprendizajes principales

El equipo identificó que la comunicación asincrónica permitió mantener el avance constante del sprint sin depender de reuniones presenciales, facilitando la coordinación entre integrantes con distintos horarios.

También se observó que algunas tareas fueron estimadas de manera demasiado general, dificultando el seguimiento detallado del progreso durante la iteración. Además, se detectó que ciertos avances no se comunicaban hasta estar finalizados, generando menor visibilidad del estado real del sprint.

A partir de esta inspección se concluyó la necesidad de mejorar la planificación intermedia y fomentar una comunicación más frecuente sobre bloqueos y avances parciales.

### Resultados de la retrospectiva

#### Start — ¿Qué deberíamos empezar a hacer?
- Definir fechas intermedias de entrega dentro del sprint.
- Realizar estimaciones más detalladas para tareas grandes.
- Comunicar avances parciales aunque las tareas no estén terminadas.

#### Stop — ¿Qué deberíamos dejar de hacer?
- Concentrar tareas importantes sobre el final de la iteración.
- Esperar demasiado tiempo para comunicar dudas o impedimentos.

#### Continue — ¿Qué deberíamos seguir haciendo?
- Mantener la organización asincrónica mediante WhatsApp.
- Conservar la división clara de responsabilidades.
- Registrar el seguimiento del sprint y las horas trabajadas.

### Acciones de mejora

| Acción | Responsable | Objetivo |
|---|---|---|
| Definir checkpoints intermedios durante el sprint | Lucía Perrotta | Mejorar el seguimiento del progreso |
| Informar bloqueos o dudas apenas aparezcan | Todas | Reducir demoras y dependencias |
| Dividir tareas grandes en actividades más pequeñas | Florencia Zalovich y Valentina Figueroa | Mejorar la estimación y control del sprint |

### Seguimiento de mejoras

Las acciones identificadas serán aplicadas y evaluadas durante la siguiente iteración para verificar su impacto en la coordinación del equipo y el cumplimiento de los objetivos del sprint.

### Artefactos principales

- Minuta de la retrospectiva con la dinámica utilizada y sus principales resultados.
- Planificación y seguimiento de acciones de mejora implementadas durante la iteración.

# Identificar y definir el problema a resolver

## Identificación del problema a resolver

_[Entendimiento claro del problema del negocio a resolver con la identificación de los usuarios y escenarios principales con su valor de negocio asociado. Existe a su vez evidencia que se analiza y compara aplicaciones similares existentes del mercado.]_

### Descripción del problema

Las personas que poseen un automóvil en Uruguay frecuentemente enfrentan dificultades para encontrar talleres mecánicos, gomerías o chapistas de confianza de forma rápida y sencilla. La búsqueda suele realizarse a través de recomendaciones informales o búsquedas genéricas en internet, sin información clara sobre disponibilidad, costos ni calidad del servicio.

Por otro lado, los talleres y gomerías no cuentan con una plataforma centralizada para publicar sus servicios, gestionar su agenda y captar nuevos clientes de forma eficiente.

### Identificación de interesados

| Interesado | Perfil | Necesidades principales | Valor esperado |
|---|---|---|---|
| Usuario con automóvil | Persona que tiene un auto y necesita un servicio | Encontrar talleres cercanos, ver disponibilidad y reservar fácilmente | Ahorro de tiempo y acceso a servicios confiables |
| Dueño/administrador de taller | Responsable de un taller o gomería | Publicar servicios, gestionar agenda y captar clientes | Mayor visibilidad y gestión eficiente |
| Administrador de la app | Administrador interno de la plataforma | Moderar usuarios, gestionar reportes y arbitrar evaluaciones | Plataforma segura y confiable |
### Escenarios de uso principales

**Escenario 1 — Usuario con automóvil**
Juan tiene 45 años y maneja todos los días para ir al trabajo. Una mañana se le pincha una goma camino a la oficina. No conoce gomerías cercanas y necesita una solución rápida. Con la app puede buscar gomerías disponibles cerca de su ubicación, ver precios y horarios, y reservar un turno en minutos desde el celular sin tener que llamar a nadie.

**Escenario 2 — Dueño de taller**
Carlos es dueño de un taller mecánico en Pocitos. Hoy gestiona sus turnos por teléfono y a veces pierde clientes porque no puede atender todas las llamadas. Con la app puede publicar sus servicios con precios y disponibilidad, recibir reservas automáticamente y gestionar su agenda desde el celular, sin perder clientes por falta de respuesta.

**Escenario 3 — Usuario mayor**
María tiene 65 años y no está acostumbrada a usar aplicaciones. Necesita un chapista para reparar un golpe en su auto pero no sabe a quién llamar. La app está diseñada para ser simple e intuitiva, con botones grandes y pocos pasos, para que cualquier persona pueda encontrar y reservar un servicio sin dificultad.
### Lista de funcionalidades por interesado

#### Usuario con automóvil
- Registrarse e iniciar sesión
- Buscar talleres por zona
- Ver servicios disponibles con costos y demoras
- Reservar un servicio
- Evaluar al taller
- Recibir notificaciones de confirmación y recordatorios

#### Perfil taller
- Registrar el taller con nombre, ubicación y horarios
- Publicar servicios con tipo, costo y demora
- Gestionar agenda de disponibilidad
- Evaluar a los clientes
- Recibir notificaciones de cancelaciones

#### Administrador
- Dar de baja usuarios por incumplimiento
- Arbitrar discrepancias en evaluaciones
- Gestionar reportes de la comunidad

### Análisis de competidores

| Característica | Shifter | Yango Services | Nuestra app |
|---|---|---|---|
| Búsqueda por zona | ✅ | ✅ | ✅ |
| Reserva de turno | ✅ | ✅ | ✅ |
| Evaluaciones | ✅ | ✅ | ✅ |
| Gestión de agenda del taller | ❌ | ❌ | ✅ |
| Notificaciones | ✅ | ✅ | ✅ |
| Perfiles diferenciados | ❌ | ❌ | ✅ |
| Mercado uruguayo | ❌ | ❌ | ✅ |

**Oportunidad detectada:** ninguna aplicación relevante en el mercado uruguayo ofrece gestión de agenda del taller, perfiles diferenciados para usuario y taller, y evaluaciones cruzadas entre ambas partes.

### Artefactos principales

- Identificación de interesados con sus perfiles asociados.
- Lista de funcionalidades por cada interesado.
- Análisis y estudio de competidores.

## Definición del problema/solución

_[Existe un Product Backlog definido con su jerarquía de épicas e historias de usuario con sus criterios de aceptación asociados. Existe una priorización de los prototipos principales que se buscarán idear, construir y validar como parte del ciclo de descubrimiento.]_

### Artefactos principales

- Product backlog con épicas e historias de usuario para prototipar.
- Historias de usuario cumpliendo el Definition of Ready con sus criterios de aceptación.
- Propuesta de valor diferenciadora de la competencia.
- Story map del roadmap inicial del proyecto.

### Propuesta de valor diferenciadora

A diferencia de los competidores existentes, nuestra app está diseñada específicamente para el mercado uruguayo, combinando la búsqueda de talleres por zona con reserva de turnos, evaluaciones bidireccionales (usuario evalúa taller y taller evalúa usuario) y notificaciones en tiempo real. No existe hoy en Uruguay una solución móvil que integre estos tres aspectos para el segmento de mecánica, gomería y chapista.

### Story Map

El Story Map organiza el flujo principal de la aplicación dividido en actividades y tareas por tipo de usuario:

![Story Map](./imagenes/story-map.png)


### Product Backlog

#### Vista general del Product Backlog

![Product Backlog Parte 1](./Product%20Backlog/Product%20Backlog-Parte1.png)
![Product Backlog Parte 2](./Product%20Backlog/Product%20Backlog-Parte2.png)
![Product Backlog Parte 3](./Product%20Backlog/Product%20Backlog-Parte3.png)

---

#### Épicas

![E2 Perfil Taller](./Product%20Backlog/E2%20Perfil%20Taller.png)
![E3 Perfil Usuario](./Product%20Backlog/E3%20Perfil%20Usuario.png)
![E4 Evaluaciones](./Product%20Backlog/E4%20Evaluaciones.png)
![E5 Notificaciones](./Product%20Backlog/E5%20Notificaciones.png)
![E6 Administración](./Product%20Backlog/E6%20Administraci%C3%B3n.png)

---

#### Features

![F1.1 Login y Autenticación](./Product%20Backlog/F1.1%20Login%20y%20Autenticaci%C3%B3n.png)
![F1.2 Registro y Perfil de Usuario](./Product%20Backlog/F1.2%20Registro%20y%20Perfil%20de%20Usuario.png)
![F2.1 Gestión del Taller](./Product%20Backlog/F2.1%20Gesti%C3%B3n%20del%20Taller.png)
![F2.2 Publicación de Servicios](./Product%20Backlog/F2.2%20Publicaci%C3%B3n%20de%20Servicios.png)
![F2.3 Gestión de Agenda](./Product%20Backlog/F2.3%20Gesti%C3%B3n%20de%20Agenda.png)
![F2.4 Evaluación de Clientes](./Product%20Backlog/F2.4%20Evaluaci%C3%B3n%20de%20Clientes.png)
![F3.1 Búsqueda de Servicios](./Product%20Backlog/F3.1%20B%C3%BAsqueda%20de%20Servicios.png)
![F3.2 Reserva de Servicios](./Product%20Backlog/F3.2%20Reserva%20de%20Servicios.png)
![F3.3 Reputación y Evaluación del taller](./Product%20Backlog/F3.3%20Reputaci%C3%B3n%20y%20Evaluaci%C3%B3n%20del%20taller.png)
![F4.1 Evaluación de talleres por usuario](./Product%20Backlog/F4.1%20Evaluaci%C3%B3n%20de%20talleres%20por%20usuario.png)
![F4.2 Evaluación de clientes por taller](./Product%20Backlog/F4.2%20Evaluaci%C3%B3n%20de%20clientes%20por%20taller.png)
![F5.1 Notificaciones de Cancelación o Modificación](./Product%20Backlog/F5.1%20Notificaciones%20de%20Cancelaci%C3%B3n%20o%20Modificaci%C3%B3n.png)
![F5.1 Recordatorio Pre-Turno](./Product%20Backlog/F5.1%20Recordatorio%20Pre-Turno.png)
![F6.1 Gestión de Usuarios](./Product%20Backlog/F6.1%20Gesti%C3%B3n%20de%20Usuarios.png)
![F6.2 Arbitración y Reportes](./Product%20Backlog/F6.2%20Arbitraci%C3%B3n%20y%20Reportes.png)

---

#### Historias de usuario

![US01 Login de Usuario](./Product%20Backlog/US01.%20Login%20de%20Usuario.png)
![US03 Logout](./Product%20Backlog/US03%20Logout%20%28CerrarSesi%C3%B3n%29.png)
![US04 Registro de nuevo usuario](./Product%20Backlog/US04.%20Registro%20de%20nuevo%20usuario.png)
![US05 Editar perfil de usuario](./Product%20Backlog/US05.%20Editar%20perfil%20de%20usuario.png)
![US06 Crear Taller](./Product%20Backlog/US06.%20Crear%20Taller.png)
![US07 Publicar servicios del taller](./Product%20Backlog/US07.%20Publicar%20servicios%20del%20taller.png)
![US08 Gestionar agenda de servicios](./Product%20Backlog/US08.%20Gestionar%20agenda%20de%20servicios.png)
![US09 Evaluar Cliente](./Product%20Backlog/US09.%20Evaluar%20Cliente%20%28Usuario%29.png)
![US10 Buscar servicios disponibles por zona](./Product%20Backlog/US10%20Buscar%20servicios%20disponibles%20por%20zona.png)
![US11 Reservar servicio en taller](./Product%20Backlog/US11.%20Reservar%20servicio%20en%20taller.png)
![US12 Cancelar Reserva](./Product%20Backlog/US12.%20Cancelar%20Reserva.png)
![US14 Evaluar el taller](./Product%20Backlog/US14.%20Evaluar%20el%20taller.png)
![US15 Evaluar al cliente por talleres](./Product%20Backlog/US15.%20Evaluar%20al%20cliente%20%28por%20talleres%29.png)
![U16 Notificación de cancelación de taller a usuario](./Product%20Backlog/U16.%20Notificaci%C3%B3n%20de%20cancelaci%C3%B3n%20de%20taller%20a%20usuario.png)
![US17 Notificación de cancelación de usuario a taller](./Product%20Backlog/US17.%20Notificaci%C3%B3n%20de%20cancelaci%C3%B3n%20de%20usuario%20a%20taller.png)
![US18 Recordatorio 30 minutos antes del turno](./Product%20Backlog/US18.%20Recordatorio%2030%20minutos%20antes%20del%20turno.png)
![US19 Dar de baja usuarios](./Product%20Backlog/US19.%20Dar%20de%20baja%20usuarios.png)
![US20 Arbitrar discrepancias en evaluaciones](./Product%20Backlog/US20.%20Arbitrar%20discrepancias%20en%20evaluaciones.png)
![US21 Gestionar reportes de la comunidad](./Product%20Backlog/US21.%20Gestionar%20reportes%20de%20la%20comunidad.png)

