# Indice

- [Gestión de la iteración](#gestión-de-la-iteración)
  - [Definición del marco de trabajo](#definición-del-marco-de-trabajo)
  - [Planificación de la iteración](#planificación-de-la-iteración)
  - [Seguimiento de la iteración](#seguimiento-de-la-iteración)
  - [Inspección y adaptación del proceso](#inspección-y-adaptación-del-proceso)
- [Construir y validar posibles soluciones del MVP a través de prototipos](#construir-y-validar-posibles-soluciones-del-mvp-a-través-de-prototipos)
  - [Prototipos con posibles soluciones](#prototipos-con-posibles-soluciones)
  - [Inspección y adaptación del producto](#inspección-y-adaptación-del-producto)

# Gestión de la iteración

## Definición del marco de trabajo

El equipo mantiene la misma estructura de trabajo definida en la iteración 1, 
con organización remota y asincrónica mediante WhatsApp y reuniones por Google Meet 
cuando se requiere tomar decisiones en conjunto.

### Roles

| Rol | Integrante | Responsabilidades |
|-----|------------|-------------------|
| Scrum Master | Lucía Perrotta | Facilitar los eventos SCRUM, registrar dailys, horas y retrospectivas, y eliminar impedimentos del equipo |
| Product Owner | Florencia Zalovich | Definir y priorizar el Product Backlog, representar la visión del producto y del cliente |
| Development Team | Valentina Figueroa, Lucía Perrotta, Florencia Zalovich | Construir los prototipos del sprint asociados a las historias de usuario priorizadas |

### Calendario de eventos

| Evento | Frecuencia | Medio | Duración estimada | Justificación |
|--------|------------|-------|-------------------|---------------|
| Sprint Planning | Inicio del sprint (15/05) | Google Meet + resumen por WhatsApp | 1 hora | Se realiza al inicio para alinear objetivos y distribuir tareas |
| Daily Scrum | Cada 2-3 días | WhatsApp (asincrónico) | 15 minutos | La asincronía permite que cada integrante responda según su disponibilidad horaria |
| Sprint Review | Fin del sprint (23/05) | WhatsApp | 30 minutos | Se revisan y validan los entregables realizados durante la iteración |
| Sprint Retrospective | Fin del sprint (23/05) | WhatsApp | 30 minutos | Se identifican mejoras para aplicar en la siguiente iteración |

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

## Planificación de la iteración

_[Sprint Backlog para cumplir con el objetivo de la iteración. Debe contener las historias de usuario priorizadas y las tareas planificadas basadas en la capacidad y velocidad disponible del equipo.]_

### Artefactos principales

- Minuta de la sprint planning con su agenda, actividades y resultados.
- Objetivos de la iteración.
- Sprint backlog con historias de usuarios y tareas asociadas.
- Planificación de acuerdo a la capacidad del equipo.
- Técnicas de priorización y estimación utilizadas.
- Uso de métricas relevantes para la planificación como la velocidad y productividad.

### Minuta — Sprint Planning

**Fecha:** 15/05/2026  
**Hora:** 18:00 hs  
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

Construir prototipos interactivos de las pantallas principales del MVP de la aplicación de servicios para automóviles, cubriendo los flujos de autenticación (login, registro, recuperar contraseña), gestión del taller (crear taller, publicar servicios) y experiencia del usuario (búsqueda de servicios por zona, reserva de turno), para ser validados con usuarios reales al cierre de la iteración.

#### Agenda

1. Revisión de la velocidad del equipo (iteración 1)
2. Selección de historias de usuario del Product Backlog
3. Estimación de esfuerzo
4. División de tareas
5. Definición de capacidad del equipo
6. Confirmación del Sprint Goal

#### Velocidad del equipo

En la iteración 1 el equipo completó 14.5 hs de las 15 planificadas, lo que refleja una velocidad real de **14.5 hs por sprint**.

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
| 5 | Prototipo: Login y Recuperar contraseña | US 01, US 02 | Florencia Zalovich | 2 hs | Hecho |
| 6 | Prototipo: Registro de nuevo usuario | US 04 | Florencia Zalovich | 1.5 hs | Hecho |
| 7 | Prototipo: Buscar servicios por zona | US 10 | Valentina Figueroa | 2 hs | Hecho |
| 8 | Prototipo: Reservar servicio en taller | US 11 | Valentina Figueroa | 2 hs | Hecho |
| 9 | Prototipo: Crear taller y publicar servicios | US 06, US 07 | Lucía Perrotta | 1.5 hs | Hecho |
| 10 | Exportar prototipos a PNG/JPG y subir al repo | — | Todas | 1 hs | Hecho |
| **Total** | | | | **13 hs** | |

#### Técnica de estimación

Estimación libre en horas, basada en la disponibilidad y experiencia de cada integrante (misma técnica que iteración 1).

#### Acuerdos

- Todas crean cuenta en Figma y se unen al archivo compartido
- Daily Scrums cada 2–3 días, coordinadas por Lucía
- Cada integrante registra sus horas y se las envía a Lucía
- Ramas individuales subidas antes del 23/05 a las 21:00
- Merge a main a cargo de Lucía antes del 23/05 a las 21:00

## Seguimiento de la iteración

_[Existe evidencia sobre el registro de actividades y horas de cada integrante del equipo con el seguimiento general de cada iteración del proyecto sobre lo planificado inicialmente.]_

### Artefactos principales

- Minuta de daily scrum describiendo la coordinación del trabajo de cada integrante del equipo.
  - ¿Que logramos hacer?
  - ¿Qué planificamos hacer?
  - ¿Qué impedimentos tenemos?
- Registro y reporte de horas de cada integrante del equipo con sus actividades principales.
- Seguimiento visual de la iteración con burndown y/o burnup charts.

### Daily Scrum 1 — 17/05/2026

**Evidencia:** ![Daily 1](./imagenes/daily-1.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Armé el marco de trabajo, la planificación y la minuta del sprint planning en el README. Desarrollé los prototipos de Registrar taller y Publicar servicio | Exportar mis pantallas en PNG y subirlas al repo | Sin impedimentos |
| Florencia Zalovich | Desarrollé los prototipos de Login, Recuperar contraseña y Crear cuenta | Exportar sus pantallas en PNG y subirlas al repo | Sin impedimentos |
| Valentina Figueroa | Desarrolló los prototipos de Buscar servicios, Detalle del taller y Reservar turno | Exportar sus pantallas en PNG y subirlas al repo | Sin impedimentos |

### Daily Scrum 2 — 20/05/2026

**Evidencia:** ![Daily 2](./imagenes/daily-2.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Exporté las pantallas en PNG y las subí al repo. Actualicé el README con los prototipos | Preparar la retrospectiva y completar el seguimiento final | Sin impedimentos |
| Florencia Zalovich | Exportó sus pantallas en PNG y las subió al repo | Participar en el Sprint Review del 23/05 | Sin impedimentos |
| Valentina Figueroa | Exportó sus pantallas en PNG y las subió al repo | Participar en el Sprint Review del 23/05 | Sin impedimentos |

### Daily Scrum 3 — 22/05/2026

**Evidencia:** ![Daily 3](./imagenes/daily-3.png)

| Integrante | ¿Qué hice? | ¿Qué voy a hacer? | ¿Impedimentos? |
|---|---|---|---|
| Lucía Perrotta | Preparé la retrospectiva y completé el seguimiento final | Hacer el merge a main y cerrar la iteración | Sin impedimentos |
| Florencia Zalovich | Revisé el README final y participé en el Sprint Review | Participar en la retrospectiva | Sin impedimentos |
| Valentina Figueroa | Revisó el README final y participó en el Sprint Review | Participar en la retrospectiva | Sin impedimentos |

### Registro de horas

| Integrante | Actividad | Horas |
|---|---|---|
| Lucía Perrotta | Marco de trabajo y sprint planning (README) | 1.5 hs |
| Lucía Perrotta | Prototipos: Registrar taller y Publicar servicio | 1.5 hs |
| Lucía Perrotta | Subir imágenes y actualizar README | 0.5 hs |
| Lucía Perrotta | Daily Scrums y seguimiento | 1 hs |
| Lucía Perrotta | Retrospectiva y Sprint Review | 0.5 hs |
| Florencia Zalovich | Sprint Planning | 0.5 hs |
| Florencia Zalovich | Prototipos: Login, Recuperar contraseña y Registro | 3 hs |
| Florencia Zalovich | Subir imágenes al repo | 0.5 hs |
| Florencia Zalovich | Sprint Review | 0.5 hs |
| Valentina Figueroa | Prototipos: Buscar servicios, Detalle del taller y Reservar turno | 2.5 hs |
| Valentina Figueroa | Subir imágenes al repo | 0.5 hs |
| Valentina Figueroa | Sprint Review | 0.5 hs |
| **Total** | | **13 hs** |

### Burndown Chart

![Burndown Chart](./imagenes/burndown.png)

## Inspección y adaptación del proceso

_[Existe evidencia sobre la inspección del proceso con aprendizajes principales y acciones de mejora implementadas durante el desarrollo del proyecto.]_

### Artefactos principales

- Minuta de la retrospectiva con la dinámica utilizada y sus principales resultados.
- Planificación y seguimiento de las acciones de mejora.

### Minuta de la Retrospectiva

**Fecha:** 23/05/2026  
**Hora:** 19:00 hs  
**Plataforma:** Google Meet + resumen por WhatsApp  
**Duración:** 30 minutos  
**Dinámica utilizada:** Start / Stop / Continue

**Evidencia:** ![Retrospectiva](./imagenes/meet-reunion2.png)

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Aprendizajes principales

El equipo logró construir todos los prototipos planificados dentro del sprint, mejorando la coordinación respecto a la iteración anterior gracias a la definición de checkpoints intermedios acordada en la retro previa.

#### Start — ¿Qué deberíamos empezar a hacer?
- Realizar el usability testing más temprano en el sprint para tener tiempo de incorporar el feedback.
- Documentar el feedback de usuarios en el momento en que se recibe.

#### Stop — ¿Qué deberíamos dejar de hacer?
- Dejar tareas de documentación para el último día del sprint.

#### Continue — ¿Qué deberíamos seguir haciendo?
- Mantener la división clara de responsabilidades entre integrantes.
- Usar WhatsApp para coordinación diaria y Google Meet para decisiones importantes.
- Registrar horas a medida que se completan las tareas.

#### Acciones de mejora

| Acción | Responsable | Objetivo |
|--------|-------------|----------|
| Realizar usability testing en la primera semana del sprint | Todas | Tener tiempo para incorporar feedback |
| Documentar feedback de usuarios inmediatamente | Lucía Perrotta | Evitar pérdida de información |

# Construir y validar posibles soluciones del MVP a través de prototipos

## Prototipos con posibles soluciones

Los prototipos fueron desarrollados con el objetivo de validar el flujo principal de la aplicación, cubriendo la autenticación de usuarios, la gestión del taller y la búsqueda y reserva de servicios.

🔗 **[Ver prototipo interactivo publicado](https://smudge-lizard-82782128.figma.site/)**

### US 01 — Login de usuario
Pantalla de inicio de sesión con usuario y contraseña, con acceso rápido a recuperar contraseña y registro.
![Login](./imagenes/Login.png)

### US 02 — Recuperar contraseña
Pantalla para restablecer la contraseña mediante el envío de un enlace al email registrado.
![Recuperar contraseña](./imagenes/RecuperarContrasena.png)

### US 04 — Registro de nuevo usuario
Formulario de creación de cuenta con selección de perfil (Usuario o Taller).
![Registro](./imagenes/CrearCuenta.png)

### US 06 — Registrar taller
Formulario para registrar un taller con nombre, ubicación, teléfono y horarios de atención.
![Registrar taller](./imagenes/registrar-taller.png)

### US 07 — Publicar servicio
Pantalla para publicar un servicio indicando tipo, descripción, costo, demora y disponibilidad.
![Publicar servicio](./imagenes/publicar-servicio.png)

### US 10 — Buscar servicios por zona
Pantalla de búsqueda de talleres cercanos con filtros por tipo de servicio y resultados con rating.
![Buscar servicios](./imagenes/BuscarServicios.png)

### Detalle del taller
Vista detallada de un taller con sus servicios disponibles, costos, demoras y botón para reservar.
![Detalle taller](./imagenes/detalle-taller.png)

### US 11 — Reservar turno
Pantalla para seleccionar servicio, fecha y horario disponible para confirmar una reserva.
![Reservar turno](./imagenes/reservar-turno.png)

## Prototipo interactivo en HTML

Además de los prototipos estáticos en Figma, se desarrollaron prototipos interactivos en HTML/CSS que permiten navegar la aplicación haciendo clic en los botones y elementos de la interfaz, simulando el comportamiento real de la app.

### Archivos

| Archivo | Pantallas que incluye |
|---------|----------------------|
| `autoservice.html` | Login, Recuperar contraseña |
| `registro-usuario.html` | Registro de nuevo usuario o taller |
| `buscarServicios.html` | Búsqueda de talleres con filtros por tipo de servicio |
| `detalleDelTaller.html` | Detalle del taller con sus servicios disponibles |
| `reservarTurno.html` | Selección de servicio, fecha y horario |

### Cómo usarlo

Abrir `autoservice.html` en un navegador web y navegar entre pantallas usando los botones de la interfaz. No requiere servidor ni instalación.

### Flujo de navegación

```
autoservice.html (Login)
├── → registro-usuario.html   (botón "Registrate")
│        └── → buscarServicios.html   (botón "Crear cuenta")
└── → buscarServicios.html   (botón "Iniciar sesión")
          └── → detalleDelTaller.html   (click en tarjeta de taller)
                    └── → reservarTurno.html   (botón "Reservar turno")
```

## Inspección y adaptación del producto

_[Existe evidencia de instancias de inspección y validación del producto con usuarios y la recolección de su feedback con ajustes finales a los prototipos.]_

### Artefactos principales

- Minutas de sprint review.
- Evidencia de los usability testing con usuarios finales.
  - Descripción de las tareas propuestas a los usuarios finales.
  - Cobertura obtenida de validación de los usuarios de la aplicación.
- Feedback recibido de los usuarios finales con la priorización de las propuestas de cambio.

### Minuta del Sprint Review

**Fecha:** 23/05/2026  
**Hora:** 18:00 hs  
**Plataforma:** WhatsApp  
**Duración:** 30 minutos  

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Incremento revisado

Se revisaron los 8 prototipos desarrollados durante el sprint, cubriendo los flujos de autenticación, gestión del taller y experiencia del usuario. Todos los prototipos fueron validados y cumplen con la Definition of Done.

#### Feedback del equipo

- Los prototipos cubren el flujo principal del MVP de forma clara y coherente.
- Se identificó que falta la pantalla de confirmación de reserva como mejora para la próxima iteración.

## Usability Testing

Se realizó una sesión de usability testing con dos usuarios reales utilizando el prototipo interactivo desarrollado en Figma. La sesión consistió en mostrarle el prototipo a cada usuario en una pantalla y pedirle que intentara completar tareas específicas navegando las pantallas, como si fuera una app real. Durante la sesión se observó el comportamiento del usuario sin intervenir, registrando dificultades, dudas y comentarios espontáneos. Al finalizar se les preguntó su opinión general sobre la experiencia.

#### Usuarios

| Usuario | Perfil | Edad aproximada |
|---------|--------|-----------------|
| Usuario 1 | Joven con experiencia en apps móviles | 25 años |
| Usuario 2 | Adulto con poca experiencia en apps móviles | 52 años |

#### Tareas propuestas

| # | Tarea |
|---|-------|
| 1 | Registrate en la app como usuario |
| 2 | Buscá un taller mecánico cerca tuyo y reservá un turno |
| 3 | Registrá tu taller y publicá un servicio |

#### Resultados

| Tarea | Usuario 1 | Usuario 2 |
|-------|-----------|-----------|
| Registrarse como usuario | ✅ Sin dificultad | ✅ Completó con ayuda mínima |
| Buscar taller y reservar turno | ✅ Sin dificultad | ⚠️ Tuvo dudas al seleccionar el horario |
| Registrar taller y publicar servicio | ✅ Sin dificultad | ⚠️ No encontró fácilmente dónde publicar el servicio |

#### Feedback recibido

| Usuario | Comentario |
|---------|------------|
| Usuario 1 | La app es intuitiva y fácil de navegar. Le gustó poder filtrar por tipo de servicio. |
| Usuario 2 | Le costó entender la diferencia entre "Registrar taller" y "Publicar servicio". Sugirió un tutorial inicial para usuarios nuevos. |

#### Priorización de cambios

| # | Cambio propuesto | Prioridad |
|---|-----------------|-----------|
| 1 | Agregar pantalla de confirmación de reserva | Alta |
| 2 | Agregar tutorial o onboarding para usuarios nuevos | Media |
| 3 | Mejorar la navegación entre Registrar taller y Publicar servicio | Media |