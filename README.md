[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/kZjLLW-4)
# Mini proyecto ISA1

El objetivo del proyecto es aprender prácticas de gestión ágil mediante su aplicación en el prototipado de un producto.

# Indice

- [Prácticas de ingeniería de software ágil](#prácticas-de-ingeniería-de-software-ágil)
- [Integrantes del equipo](#integrantes-del-equipo)
- [Iteraciones y esfuerzo](#iteraciones-y-esfuerzo)
- [Mejoras y ajustes principales a los entregables de cada iteración](#mejoras-y-ajustes-principales-a-los-entregables-de-cada-iteración)
- [Reflexiones y aprendizajes finales de los resultados del proyecto](#reflexiones-y-aprendizajes-finales-de-los-resultados-del-proyecto)
  - [Informe académico](#informe-académico)
  - [Video demo](#video-demo)

# Prácticas de ingeniería de software ágil

Para el desarrollo del proyecto se deberá utilizar el marco de trabajo SCRUM. El equipo deberá adaptar y aplicar los roles, eventos y artefactos principales del marco de acuerdo al contexto y características del proyecto.

- **Roles**: Product Owner, Scrum Master, Development team.
- **Eventos**: Daily Scrum, Sprint Planning, Sprint Review, Sprint Retrospective.
- **Artefactos**: Product Backlog, Sprint Backlog, Increment.

# Integrantes del equipo

| Nombre | Número de estudiante | Rol |
|--------|---------------------|-----|
| Florencia Zalovich | 244540 | Product Owner |
| Lucía Perrotta | 282347 | Scrum Master |
| Valentina Figueroa | 281715 | Development Team |

# Iteraciones y esfuerzo

La ejecución del proyecto tiene 4 iteraciones de dos semanas de duración con la confección final de un informe académico que resuma los resultados y aprendizajes del proyecto. En cada iteración se aplican los mismos eventos de gestión ágil que el equipo deberá inspeccionar y adaptar.

El esfuerzo esperado del equipo durante el proyecto es: 5 horas-persona / semana.

Las siguientes carpetas deberán tener la entrega de cada iteración siguiendo la rúbrica propuesta en la letra del obligatorio y cada README:

- [Iteración 1](./iteración-1/README.md)
- [Iteración 2](./iteración-2/README.md)
- [Iteración 3](./iteración-3/README.md)
- [Iteración 4](./iteración-4/README.md)

# Mejoras y ajustes principales a los entregables de cada iteración

- **Iteración 2:** Se agregó navegación interactiva entre pantallas HTML y botón de cerrar sesión en la pantalla de búsqueda de servicios. Se corrigieron los nombres de las imágenes para que coincidan con las referencias del README.
- **Iteración 3:** Se incorporaron los 3 cambios solicitados por el cliente: service oficial en perfil taller, admin eliminar servicio y evaluación acotada. Se completaron prototipos de todas las historias de usuario del backlog, incluyendo pantallas de agenda diaria, notificaciones, disputas de evaluaciones y gestión de reportes.

# Reflexiones y aprendizajes finales de los resultados del proyecto

## Informe académico

### Descripción del proyecto

AutoService es una aplicación móvil que conecta a personas que necesitan servicios automotrices con talleres, gomerías y mecánicas que los ofrecen. El proyecto fue desarrollado durante 4 iteraciones de dos semanas cada una, aplicando el marco de trabajo SCRUM para gestionar el proceso de ideación, prototipado y validación del producto.

### El problema identificado

En Uruguay, encontrar un taller mecánico confiable y reservar un turno de forma rápida y transparente es una tarea difícil para la mayoría de los conductores. No existe una plataforma centralizada que permita buscar talleres por zona, comparar servicios, ver evaluaciones de otros usuarios y reservar un turno de forma digital.

Los talleres, por su parte, no cuentan con herramientas digitales para gestionar su agenda, publicar sus servicios y comunicarse con sus clientes de forma eficiente.

### Propuesta de valor

AutoService resuelve este problema conectando a usuarios y talleres en una sola plataforma móvil que permite:

- **Para usuarios:** buscar talleres cercanos, filtrar por tipo de servicio, ver evaluaciones y reservar turnos en pocos pasos.
- **Para talleres:** publicar servicios, gestionar la agenda diaria y recibir evaluaciones de clientes.
- **Para administradores:** moderar la plataforma, gestionar reportes y arbitrar disputas de evaluaciones.

### Marco de trabajo ágil aplicado

El equipo aplicó SCRUM durante las 4 iteraciones del proyecto, adaptando el marco al contexto académico y de trabajo remoto:

**Adaptaciones principales:**
- **Daily Scrum asincrónico:** los daily scrums se realizaron por WhatsApp cada 2-3 días en lugar de diariamente, permitiendo adaptarse a los horarios de cada integrante.
- **Sprint Reviews por WhatsApp:** las revisiones se realizaron de forma asincrónica dado que el entregable principal era prototipos y no software funcionando.
- **Roles flexibles en prototipado:** en el desarrollo de prototipos, todas las integrantes participaron en la construcción independientemente de su rol formal.

**Velocidad del equipo:**

| Iteración | Horas planificadas | Horas ejecutadas |
|-----------|-------------------|------------------|
| Iteración 1 | 15 hs | 14.5 hs |
| Iteración 2 | 13 hs | 13 hs |
| Iteración 3 | 14.5 hs | 13.5 hs |
| Iteración 4 | 30 hs | 30 hs |

### Resultados por iteración

**Iteración 1 — Descubrimiento**
- Story Map definido
- Product Backlog con 21 historias de usuario organizadas en épicas
- Análisis de competidores (Shifter, Yango Services)
- Identificación de interesados y escenarios de uso

**Iteración 2 — Primeros prototipos**
- 8 prototipos estáticos de las pantallas principales del MVP
- Frontend HTML interactivo con navegación entre pantallas
- Usability testing con 2 usuarios reales

**Iteración 3 — Ajustes y nuevas pantallas**
- 3 cambios de requerimientos del cliente incorporados
- 20+ prototipos de historias de usuario
- Usability testing con 2 usuarios reales
- Re-priorización del Product Backlog

**Iteración 4 — Cierre**
- Informe académico final
- Video demo del producto

### Validación con usuarios

| Iteración | Usuarios | Hallazgos principales |
|-----------|----------|-----------------------|
| Iteración 2 | 2 usuarios (25 y 52 años) | App intuitiva; dificultades en selector de horario y navegación entre registrar taller y publicar servicio |
| Iteración 3 | 2 usuarios (57 y 55 años) | Evaluación acotada clara; sugerencia de mejor diferenciación entre opciones de tiempo de demora |

### Mejoras implementadas vs fuera del alcance

| Mejora | Estado |
|--------|--------|
| Confirmación visual al completar reserva | ✅ Incorporado en iteración 3 |
| Evaluación acotada más simple | ✅ Incorporado en iteración 3 |
| Indicación clara de horarios disponibles vs ocupados | ✅ Incorporado en iteración 4 |
| Descripción en opciones de tiempo de demora | ✅ Incorporado en iteración 4 |
| Tutorial o onboarding para usuarios nuevos | ❌ Fuera del alcance |

### Lecciones aprendidas

**Sobre el proceso ágil:**
- La asincronía funciona: coordinar por WhatsApp permitió adaptarse a los horarios sin perder fluidez.
- El usability testing temprano es clave: realizarlo en la primera semana del sprint permitió incorporar feedback antes del cierre.
- La re-priorización del backlog es constante: los cambios del cliente en iteración 3 demostraron la importancia de mantener el backlog actualizado.

**Sobre el producto:**
- La simplicidad importa: los usuarios valoraron interfaces limpias y flujos directos.
- El rango etario es un desafío: usuarios mayores tuvieron más dificultades con elementos interactivos.
- La confianza es el diferencial: las evaluaciones y reputación de talleres fueron destacadas como factor clave de decisión.

**Sobre el trabajo en equipo:**
- La división de roles fue efectiva: tener roles claros permitió distribuir el trabajo de forma organizada.
- Documentar en el momento evita pérdidas: registrar horas y feedback de forma inmediata fue una mejora concreta entre iteraciones.
- El peer review mejora la calidad: revisar el trabajo de otras integrantes antes de commitear detectó inconsistencias a tiempo.

### Artefactos principales

- Informe académico resumiendo resultados principales del proyecto.
- Reflexiones y aprendizajes del proyecto.

## Video demo

[▶️ Ver video demo de AutoService](https://youtu.be/JH9e6SHwccY)

### Artefactos principales

- Video de 6 minutos demostrando el flujo de la aplicación y explicando la propuesta de valor.
