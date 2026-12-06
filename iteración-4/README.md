# Indice

- [Gestión de la iteración](#gestión-de-la-iteración)
  - [Definición del marco de trabajo](#definición-del-marco-de-trabajo)
    - [Roles y responsabilidades](#roles-y-responsabilidades)
  - [Planificación de la iteración](#planificación-de-la-iteración)
  - [Seguimiento de la iteración](#seguimiento-de-la-iteración)
  - [Inspección y adaptación del proceso](#inspección-y-adaptación-del-proceso)
    - [Minuta de la Retrospectiva](#minuta-de-la-retrospectiva)
- [Construir y validar posibles soluciones del MVP a través de prototipos.](#construir-y-validar-posibles-soluciones-del-mvp-a-través-de-prototipos)
  - [Prototipos finales](#prototipos-finales)
    - [Prototipos interactivos finales con feedback de las validaciones](#prototipos-interactivos-finales-con-feedback-de-las-validaciones)
    - [Historias de usuario — bocetos](#historias-de-usuario--bocetos)
    - [Lista de mejoras sugeridas de las validaciones con usuarios finales](#lista-de-mejoras-sugeridas-de-las-validaciones-con-usuarios-finales)

# Gestión de la iteración

## Definición del marco de trabajo

**Justificación general de las adaptaciones:**
Dado el contexto académico del proyecto y la dedicación *part-time* de cada integrante (10 hs en total para la iteración), el marco de trabajo SCRUM fue adaptado para priorizar la agilidad y la comunicación asincrónica. Se omitieron los incrementos de software funcional continuo en favor de iteraciones rápidas sobre prototipos gráficos de alta fidelidad. A su vez, los eventos de inspección y sincronización (como las Dailys) se espaciaron cada 2-3 días a través de grupos de WhatsApp, minimizando la sobrecarga de reuniones formales y permitiendo conciliar horarios.

### Artefactos principales

- Justificación de las adaptaciones principales del marco de trabajo al contexto del proyecto.
- Definición del calendario de eventos con justificación de su adaptación al contexto de la iteración.
- Roles y responsabilidades definidos para cada integrante del equipo.

#### Roles y responsabilidades

| Nombre | Rol | Responsabilidades principales (Iteración 4) |
|--------|-----|---------------------------------------------|
| Lucía Perrotta | Scrum Master | Gestión de ceremonias (Planning, Dailys, Retro), seguimiento de métricas (Burndown) y registro de horas. |
| Florencia Zalovich | Product Owner | Gestión del Sprint Backlog, revisión de la lista de mejoras implementadas e Informe Académico. |
| Valentina Figueroa | Equipo de desarrollo | Exportación de prototipos, grabación y edición del video demo. |
- Políticas de trabajo del equipo:

  #### Definition of Ready (DoR)
  Una tarea o historia de usuario está lista para entrar al sprint cuando cumple estas condiciones:
  - **Clara:** todas las integrantes del equipo tienen un entendimiento compartido de lo que hay que hacer.
  - **Comprobable:** existen criterios claros para determinar si la tarea está completada.
  - **Factible:** puede completarse dentro de la iteración final (acorde a las horas disponibles).
  - Tiene una responsable explícitamente asignada.

  #### Definition of Done (DoD)
  Un entregable se considera terminado cuando:
  - Fue revisado y validado por al menos otra integrante del equipo.
  - Está debidamente documentado en el README correspondiente (de la iteración o raíz).
  - Los cambios están subidos a la rama correspondiente y mergeados a la rama `main` (por tratarse del cierre del proyecto).
  - Los prototipos finales están exportados en formato PNG/JPG y enlazados correctamente.
  - Si es un entregable multimedia (video demo), el enlace o archivo es accesible para todos.

### Calendario de eventos — Iteración 4

**Período:** 08/06/2026 - 20/06/2026

| Evento | Fecha | Duración | Modalidad |
|--------|-------|----------|-----------|
| Sprint Planning | 13/06 (sáb) | 30 min | Google Meet |
| Daily Scrum #1 | 16/06 (lun) | 15 min | WhatsApp |
| Daily Scrum #2 | 18/06 (mié) | 15 min | WhatsApp |
| Daily Scrum #3 | 20/06 (vie) | 15 min | WhatsApp |
| Sprint Review | 20/06 (vie) | 30 min | Google Meet |
| Sprint Retrospective | 20/06 (vie) | 20 min | Google Meet |

#### Justificación de adaptaciones

Dado el contexto académico del equipo y la corta duración de la iteración, los Daily Scrum se realizaron de forma asincrónica por WhatsApp cada 2-3 días en lugar de diariamente, permitiendo mayor flexibilidad sin perder visibilidad del avance. Los eventos formales (Planning, Review y Retro) se concentraron en reuniones virtuales por Google Meet.

## Planificación de la iteración

### Artefactos principales

- Minuta de la sprint planning con su agenda, actividades y resultados.
- Objetivos de la iteración.
- Sprint backlog con historias de usuarios y tareas asociadas.
- Planificación de acuerdo a la capacidad del equipo.
- Técnicas de priorización y estimación utilizadas.
- Uso de métricas relevantes para la planificación como la velocidad y productividad.

### Minuta — Sprint Planning Iteración 4

**Fecha:** 13/06/2026
**Duración:** 30 minutos
**Modalidad:** Reunión virtual (Google Meet)

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Objetivo del sprint

Cerrar el proyecto consolidando los prototipos finales, documentando los resultados y generando los entregables de cierre: informe académico y video demo.

#### Capacidad del equipo

Cada integrante dispone de aproximadamente 10 horas para la iteración, totalizando **30 horas-equipo**.

#### Tareas planificadas (Sprint Backlog)

| Tarea | Responsable |
|-------|-------------|
| Actualizar DoD y DoR | Todas |
| Calendario de eventos de la iteración | Lucía Perrotta |
| Dailys y seguimiento | Lucía Perrotta |
| Burndown chart | Lucía Perrotta |
| Retrospectiva | Lucía Perrotta |
| Sprint Backlog | Florencia Zalovich |
| Lista de mejoras implementadas vs fuera de alcance | Florencia Zalovich |
| Prototipos finales exportados (PNG/JPG) | Valentina Figueroa |
| Video demo (máx. 6 min) | Valentina Figueroa |
| Informe académico (README raíz) | Todas |
| Registro de horas individuales | Todas |

#### Acuerdos

- Entrega límite: 20/06 a las 21:00 hs
- Integrar todo a main antes de la fecha límite

### Técnicas de priorización y estimación

**Priorización — MoSCoW**

Las tareas del sprint backlog se priorizaron usando la técnica MoSCoW, clasificándolas según su importancia para el cierre del proyecto:

| Prioridad | Tareas |
|-----------|--------|
| Must have | Informe académico (README raíz), registro de horas, dailys y seguimiento |
| Should have | Burndown chart, retrospectiva, lista de mejoras implementadas, prototipos finales exportados |
| Could have | Video demo (máx. 6 min) |
| Won't have | Nuevas funcionalidades o pantallas adicionales |

**Estimación — por horas**

Las tareas se estimaron directamente en horas, sin usar story points, dado que el equipo ya conocía el alcance de cada entregable por la experiencia de iteraciones anteriores. Cada integrante estimó sus propias tareas durante la sprint planning y se acordó una dedicación máxima de 10 horas por persona para la iteración.

**Velocidad y productividad**

| Iteración | Horas planificadas | Horas ejecutadas | Diferencia |
|-----------|-------------------|------------------|------------|
| Iteración 1 | 15 hs | 14.5 hs | -0.5 hs |
| Iteración 2 | 13 hs | 13 hs | 0 hs |
| Iteración 3 | 14.5 hs | 13.5 hs | -1 hs |
| Iteración 4 | 30 hs | 30 hs | 0 hs |

La velocidad del equipo se mantuvo estable a lo largo del proyecto, con desvíos menores al 7% en todas las iteraciones. En la iteración 4, la mayor carga horaria planificada se explica por la naturaleza del cierre del proyecto: la redacción del informe académico, la exportación de prototipos y la producción del video demo requirieron mayor dedicación individual.

## Seguimiento de la iteración

### Artefactos principales

- Minuta de daily scrum describiendo la coordinación del trabajo de cada integrante del equipo.
  - ¿Que logramos hacer?
  - ¿Qué planificamos hacer?
  - ¿Qué impedimentos tenemos?
- Registro y reporte de horas de cada integrante del equipo con sus actividades principales.
- Seguimiento visual de la iteración con burndown y/o burnup charts.

### Daily Scrum #1 — 16/06/2026

**Modalidad:** WhatsApp

| Integrante | ¿Qué logramos? | ¿Qué planificamos? | ¿Impedimentos? |
|---|---|---|---|
| Lucía (SM) | Armé el calendario de eventos y la minuta de la sprint planning | Arrancar con las minutas de daily y el seguimiento de horas | Ninguno |
| Florencia (PO) | Definí el sprint backlog con las historias y tareas de la iteración | Trabajar en la lista de mejoras implementadas vs fuera de alcance | Ninguno |
| Valentina (Dev) | Comencé a revisar los prototipos finales para exportarlos | Continuar con los prototipos y empezar a planificar el video | Ninguno |

![Daily Scrum #1](./imagenes/daily-scrum1.png)

### Daily Scrum #2 — 18/06/2026

**Modalidad:** WhatsApp

| Integrante | ¿Qué logramos? | ¿Qué planificamos? | ¿Impedimentos? |
|---|---|---|---|
| Lucía (SM) | Avancé en el burndown chart y el registro de horas | Preparar la retro y coordinar la llamada del viernes | Ninguno |
| Florencia (PO) | Terminé el sprint backlog y avancé en la lista de mejoras | Terminar la lista de mejoras y arrancar el informe | Ninguno |
| Valentina (Dev) | Exporté los prototipos en PNG y avancé en el guión del video | Grabar el video demo | Dificultades con la herramienta de grabación |

![Daily Scrum #2](./imagenes/daily-scrum2.png)

### Daily Scrum #3 — 20/06/2026

**Modalidad:** WhatsApp

| Integrante | ¿Qué logramos? | ¿Qué planificamos? | ¿Impedimentos? |
|---|---|---|---|
| Lucía (SM) | Terminé el burndown chart y preparé la agenda de la retro | Hacer la review y retro por Meet, integrar todo a main | Ninguno |
| Florencia (PO) | Terminé mi parte del informe académico | Revisar el informe final junto al equipo | Ninguno |
| Valentina (Dev) | Grabé y edité el video demo | Subir el video y enlazarlo en el informe | Ninguno |

![Daily Scrum #3](./imagenes/daily-scrum3.png)

### Registro de horas

| Integrante | Actividad | Horas |
|---|---|---|
| Lucía Perrotta | Calendario de eventos y Sprint Planning | 1.5 hs |
| Lucía Perrotta | Dailys, seguimiento y registro de horas | 2 hs |
| Lucía Perrotta | Burndown chart y Retrospectiva | 1.5 hs |
| Lucía Perrotta | Actualizar DoD y DoR | 1 hs |
| Lucía Perrotta | Informe académico (README raíz) | 4 hs |
| Florencia Zalovich | Sprint Backlog y planificación | 2 hs |
| Florencia Zalovich | Lista de mejoras implementadas vs fuera de alcance | 3 hs |
| Florencia Zalovich | Actualizar DoD y DoR | 1 hs |
| Florencia Zalovich | Informe académico (README raíz) | 4 hs |
| Valentina Figueroa | Prototipos finales exportados (PNG/JPG) | 2 hs |
| Valentina Figueroa | Guión, grabación y edición del video demo | 6 hs |
| Valentina Figueroa | Actualizar DoD y DoR | 1 hs |
| Valentina Figueroa | Informe académico (README raíz) | 1 hs |
| **Total** | | **30 hs** |

### Burndown Chart

![Burndown Chart](./imagenes/Burndown%20Chart%20-%20Iteracion4.png)

### Sprint Review — 20/06/2026

**Modalidad:** Reunión virtual (Google Meet)
**Duración:** 30 minutos

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Objetivos revisados vs. logrados

| Objetivo del sprint | Estado |
|--------------------|--------|
| Prototipos finales exportados (PNG/JPG) | ✅ Completado |
| Video demo (máx. 6 min) grabado y enlazado | ✅ Completado |
| Informe académico (README raíz) redactado | ✅ Completado |
| Lista de mejoras implementadas vs fuera del alcance documentada | ✅ Completado |

#### Resultado del sprint

Se completaron todos los entregables planificados para el cierre del proyecto. Los prototipos finales incorporan el feedback de las validaciones de iteración 3, el informe académico quedó documentado en el README raíz y el video demo fue grabado y enlazado correctamente. No hubo ítems sin completar al cierre de la iteración.

![Sprint Review — reunión final](./imagenes/reunion-meet.png)

## Inspección y adaptación del proceso

### Artefactos principales

- Minuta de la retrospectiva con la dinámica utilizada y sus principales resultados.
- Planificación y seguimiento de las acciones de mejora.

### Minuta de la Retrospectiva

**Fecha:** 20/06/2026
**Modalidad:** Reunión virtual (Google Meet)
**Duración:** 20 minutos
**Dinámica utilizada:** Start / Stop / Continue

#### Participantes

| Nombre | Rol |
|--------|-----|
| Lucía Perrotta | Scrum Master |
| Florencia Zalovich | Product Owner |
| Valentina Figueroa | Equipo de desarrollo |

#### Aprendizajes principales

Al llegar a esta última iteración, el equipo se sintió muy bien encaminado y mucho más cómodo con la modalidad de trabajo. La adaptación a las dailys asincrónicas y la división de tareas fluyeron de manera natural gracias a la experiencia acumulada en los sprints anteriores. Logramos cerrar los entregables finales (video e informe) sin mayores contratiempos.

#### Start — ¿Qué deberíamos empezar a hacer (Lecciones para futuros proyectos)?

- Asignar roles rotativos desde las primeras iteraciones para que todas las integrantes ganen experiencia en distintas responsabilidades.
- Investigar y probar de antemano herramientas de grabación o edición de video para evitar dificultades técnicas a último momento.

#### Stop — ¿Qué deberíamos dejar de hacer?

- Subestimar el tiempo que lleva la redacción y consolidación de documentación final, aunque en esta iteración pudimos manejarlo bien.

#### Continue — ¿Qué deberíamos seguir haciendo?

- Mantener la flexibilidad de las Dailys asincrónicas por WhatsApp, ya que demostró ser una herramienta excelente para no perder el seguimiento sin sobrecargar la agenda.
- Trabajar con un tablero ordenado y un Sprint Backlog claro desde el día 1, lo cual nos permitió llegar a esta última iteración sumamente organizadas.

#### Acciones de mejora (Lecciones aprendidas)

| Acción / Lección Aprendida | Aplicación futura |
|----------------------------|-------------------|
| Testear herramientas de grabación y edición con antelación | Evitar cuellos de botella en la generación de entregables multimedia |
| Mantener esquemas asincrónicos en equipos de estudio | Optimizar tiempos y avances cuando las agendas académicas son difíciles de coordinar |

# Construir y validar posibles soluciones del MVP a través de prototipos

## Prototipos finales

# Prototipos finales

### Prototipos interactivos finales con feedback de las validaciones

Se adjuntan capturas del recorrido completo de los prototipos interactivos finales (`.html`), navegando los tres roles de la app: cliente, taller y administrador. Incluyen los ajustes incorporados a partir de las validaciones con usuarios (ver detalle en la sección siguiente).

#### Cliente

| Pantalla | Captura |
|---|---|
| Login | ![Login](./imagenes/Login.png) |
| Recuperar contraseña | ![Recuperar contraseña](./imagenes/RecuperarContraseña.png) |
| Crear cuenta | ![Crear cuenta](./imagenes/CrearCuenta.png) |
| Panel del cliente | ![Panel del cliente](./imagenes/PanelCliente.png) |
| Editar perfil | ![Editar perfil cliente](./imagenes/ClienteEditarPerfil.png) |
| Buscar servicios | ![Buscar servicios](./imagenes/ClienteBuscarServicios.png) |
| Detalle del taller | ![Detalle del taller](./imagenes/ClienteDetalleTaller.png) |
| Detalle del taller — reseñas | ![Detalle del taller, reseñas](./imagenes/ClienteDetalleTallerResenas.png) |
| Reservar turno — elegir servicio | ![Reservar turno, paso 1](./imagenes/ClienteReservarTurnoPaso1Servicio.png) |
| Reservar turno — fecha y horario | ![Reservar turno, paso 2](./imagenes/ClienteReservarTurnoPaso2FechaHorario.png) |
| Reservar turno — resumen y confirmación | ![Reservar turno, paso 3](./imagenes/ClienteReservarTurnoPaso3Resumen.png) |
| Mis reservas | ![Mis reservas](./imagenes/ClienteMisReservas.png) |
| Mis reservas — disputar evaluación / reportar taller | ![Disputar evaluación](./imagenes/ClienteMisReservasDisputaReporte.png) |
| Evaluar taller | ![Evaluar taller](./imagenes/ClienteEvaluarTaller.png) |
| Notificaciones | ![Notificaciones cliente](./imagenes/ClienteNotificaciones.png) |

#### Taller

| Pantalla | Captura |
|---|---|
| Panel del taller | ![Panel del taller](./imagenes/PanelTaller.png) |
| Mi taller | ![Mi taller](./imagenes/TallerMiTaller.png) |
| Editar perfil del taller | ![Editar perfil taller](./imagenes/TallerEditarPerfil.png) |
| Servicios publicados | ![Servicios publicados](./imagenes/TallerServiciosPublicados.png) |
| Agenda diaria — gestionar reserva | ![Agenda diaria, reserva 1](./imagenes/TallerAgendaDiariaReserva1.png) |
| Agenda diaria — reportar cliente | ![Agenda diaria, reserva 2](./imagenes/TallerAgendaDiariaReserva2Reporte.png) |
| Agenda diaria — bloquear horarios | ![Agenda diaria, bloqueo de horarios](./imagenes/TallerAgendaDiariaBloqueoHorarios.png) |
| Notificaciones | ![Notificaciones taller](./imagenes/TallerNotificaciones.png) |
| Evaluar clientes | ![Evaluar clientes](./imagenes/TallerEvaluarClientes.png) |
| Evaluar cliente — formulario | ![Evaluar cliente, formulario](./imagenes/TallerEvaluarClienteFormulario.png) |
| Evaluaciones — listado | ![Listado de evaluaciones](./imagenes/TallerEvaluacionesListado.png) |
| Mis reseñas — disputar | ![Mis reseñas, disputar](./imagenes/TallerMisResenasDisputa.png) |

#### Administrador

| Pantalla | Captura |
|---|---|
| Panel del administrador | ![Panel del administrador](./imagenes/PanelAdmin.png) |
| Baja de usuarios | ![Baja de usuarios](./imagenes/AdminBajaUsuarios.png) |
| Baja de usuarios — confirmar | ![Confirmar baja](./imagenes/AdminBajaUsuariosConfirmar.png) |
| Baja de usuarios — resultado | ![Resultado de baja](./imagenes/AdminBajaUsuariosResultado.png) |
| Resolución de disputas | ![Resolución de disputas](./imagenes/AdminResolucionDisputas.png) |
| Resolución de disputas — resuelta | ![Disputa resuelta](./imagenes/AdminResolucionDisputasResuelta.png) |
| Gestión de reportes | ![Gestión de reportes](./imagenes/AdminGestionReportes.png) |
| Gestión de reportes — acción sobre usuario | ![Acción sobre usuario reportado](./imagenes/AdminGestionReportesAccionUsuario.png) |
| Gestión de reportes — justificación | ![Justificación del reporte](./imagenes/AdminGestionReportesJustificacion.png) |
| Gestión de reportes — resuelto | ![Reporte resuelto](./imagenes/AdminGestionReportesResuelto.png) |
| Gestión de servicios — eliminar | ![Eliminar servicio](./imagenes/AdminGestionServiciosEliminar.png) |
| Historial administrativo | ![Historial administrativo](./imagenes/AdminHistorial.png) |

### Historias de usuario — bocetos

Se muestra, para cada historia de usuario del Product Backlog, el boceto original (work item con descripción y criterios de aceptación) junto al mockup visual que le dio forma.

#### US 01 — Login de usuario

![US 01](../iteración-1/Product%20Backlog/US01.%20Login%20de%20Usuario.png)

![Login](../iteración-2/imagenes/Login.png)

#### US 02 — Recuperar contraseña

![US 02](<../iteración-1/Product Backlog/US02. Recuperar Contraseña.png>)

![Recuperar contraseña](../iteración-2/imagenes/RecuperarContrasena.png)

#### US 03 — Logout (Cerrar sesión)

![US 03](<../iteración-1/Product Backlog/US03 Logout (CerrarSesión).png>)

![Logout](../iteración-3/imagenes/Logout.png)

#### US 04 — Registro de nuevo usuario

![US 04](../iteración-1/Product%20Backlog/US04.%20Registro%20de%20nuevo%20usuario.png)

![Crear cuenta](../iteración-2/imagenes/CrearCuenta.png)

#### US 05 — Editar perfil de usuario

![US 05](../iteración-1/Product%20Backlog/US05.%20Editar%20perfil%20de%20usuario.png)

![Editar perfil](../iteración-3/imagenes/EditarPerfilTaller.png)

#### US 06 — Crear taller

![US 06](../iteración-1/Product%20Backlog/US06.%20Crear%20Taller.png)

![Registrar taller](../iteración-2/imagenes/registrar-taller.png)

#### US 06 actualizada — Perfil de taller con service oficial

![US 06 actualizada](../iteración-3/imagenes/UserStories/US6Actualizada.png)

![Registrar taller con service oficial](../iteración-3/imagenes/RegistrarTallerConServiceOficial.png)

#### US 07 — Publicar servicios del taller

![US 07](../iteración-1/Product%20Backlog/US07.%20Publicar%20servicios%20del%20taller.png)

![Publicar servicio](../iteración-2/imagenes/publicar-servicio.png)

#### US 08 — Gestionar agenda de servicios

![US 08](../iteración-1/Product%20Backlog/US08.%20Gestionar%20agenda%20de%20servicios.png)

![Agenda diaria](../iteración-3/imagenes/AgendaDiaria.png)

#### US 09 — Evaluar cliente (usuario)

![US 09](<../iteración-1/Product Backlog/US09. Evaluar Cliente (Usuario).png>)

![Evaluar cliente](../iteración-3/imagenes/EvaluarCliente.png)

#### US 10 — Buscar servicios disponibles por zona

![US 10](../iteración-1/Product%20Backlog/US10%20Buscar%20servicios%20disponibles%20por%20zona.png)

![Buscar servicios](../iteración-2/imagenes/BuscarServicios.png)

#### US 11 — Reservar servicio en taller

![US 11](../iteración-1/Product%20Backlog/US11.%20Reservar%20servicio%20en%20taller.png)

![Reservar turno](../iteración-2/imagenes/reservar-turno.png)

#### US 12 — Cancelar reserva

![US 12](../iteración-1/Product%20Backlog/US12.%20Cancelar%20Reserva.png)

![Mis reservas](../iteración-3/imagenes/MisReservas.png)

#### US 13 — Ver reputación y evaluación del taller

![US 13](../iteración-3/imagenes/UserStories/US13.png)

![Reputación del taller](../iteración-3/imagenes/ReputacionTaller.png)

#### US 14 actualizada — Evaluación acotada del taller

![US 14](../iteración-3/imagenes/UserStories/US14.png)

![US 14 actualizada](../iteración-3/imagenes/UserStories/US14Actualizada.png)

![Evaluación acotada](../iteración-3/imagenes/evaluacionTaller.png)

#### US 15 — Evaluar al cliente (por talleres)

![US 15](<../iteración-1/Product Backlog/US15. Evaluar al cliente (por talleres).png>)

![Evaluar clientes](../iteración-3/imagenes/EvaluacionDeUsuarios.png)

#### US 16 — Notificación de cancelación o modificación de taller a usuario

![US 16](../iteración-1/Product%20Backlog/U16.%20Notificaci%C3%B3n%20de%20cancelaci%C3%B3n%20de%20taller%20a%20usuario.png)

![Notificaciones](../iteración-3/imagenes/Notificaciones.png)

#### US 17 — Notificación de cancelación de usuario a taller

![US 17](../iteración-1/Product%20Backlog/US17.%20Notificaci%C3%B3n%20de%20cancelaci%C3%B3n%20de%20usuario%20a%20taller.png)

![Notificaciones](../iteración-3/imagenes/Notificaciones.png)

#### US 18 — Recordatorio 30 minutos antes del turno

![US 18](../iteración-1/Product%20Backlog/US18.%20Recordatorio%2030%20minutos%20antes%20del%20turno.png)

![Recordatorio](../iteración-3/imagenes/Recordatorio.png)

#### US 19 — Dar de baja usuarios

![US 19](../iteración-1/Product%20Backlog/US19.%20Dar%20de%20baja%20usuarios.png)

![Usuarios reportados](../iteración-3/imagenes/UsuariosReportados.png)

#### US 20 — Arbitrar discrepancias en evaluaciones

![US 20](../iteración-1/Product%20Backlog/US20.%20Arbitrar%20discrepancias%20en%20evaluaciones.png)

![Disputas de evaluaciones](../iteración-3/imagenes/DisputaDeEvaluaciones.png)

#### US 21 — Gestionar reportes de la comunidad

![US 21](../iteración-1/Product%20Backlog/US21.%20Gestionar%20reportes%20de%20la%20comunidad.png)

![Reportes de la comunidad](../iteración-3/imagenes/Reportes.png)

#### US 22 — Admin eliminar servicio

Historia nueva, incorporada en iteración 3 a partir de un pedido del cliente y sin ticket en el Product Backlog original.

![Admin eliminar servicio](../iteración-3/imagenes/admin-eliminar-servicio.png)

### Lista de mejoras sugeridas de las validaciones con usuarios finales

La validación con usuarios reales se realizó en [iteración 3](../iteración-3/README.md#usability-testing) (usability testing con 2 usuarios sobre el prototipo interactivo HTML), ya que sus resultados son los que se incorporan a los prototipos finales de esta iteración.

| # | Mejora sugerida | Prioridad | Estado | Evidencia en el prototipo final |
|---|------------------|-----------|--------|----------------------------------|
| 1 | Confirmación visual más clara al completar una reserva | Media | ✅ Implementada | ![Confirmación clara de la reserva](./imagenes/ConfirmaciónReservaClara.png) |
| 2 | Indicación más clara de horarios disponibles vs. ocupados | Media | ✅ Implementada | ![Horarios disponibles y ocupados](./imagenes/HorariosDisponibles.png) |
| 3 | Descripción de las opciones de tiempo de demora en la evaluación | Baja | ✅ Implementada | ![Descripción de los tiempos de demora](./imagenes/DescripcionDeTiempos.png) |

Las tres mejoras sugeridas por los usuarios fueron incorporadas a los prototipos interactivos finales; ninguna quedó fuera del alcance de esta iteración.



### Artefactos principales

- Prototipos interactivos finales con el feedback de las validaciones.
- Prototipos asociados como bocetos a las historias de usuario.
- Lista de mejoras sugeridas de las validaciones con usuarios finales.
  - Se explicita que mejoras fueron implementadas en los prototipos y cuales quedaron fuera del alcance del proyecto.
