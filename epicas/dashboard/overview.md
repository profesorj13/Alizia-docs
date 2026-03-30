---
title: "Dashboard"
description: "Vista consolidada del estado de documentos, cursos y notificaciones."
---

> Vista consolidada del estado de documentos, cursos y notificaciones.

## Problema

Coordinadores y docentes no tienen un lugar unico donde ver el estado de sus documentos, planificaciones y cursos. La informacion esta dispersa y no hay visibilidad del progreso general.

## Objetivos

- Dar visibilidad rapida del estado de documentos de coordinacion y planificaciones
- Centralizar el acceso a cursos asignados
- Notificar cambios relevantes (publicaciones, actualizaciones, plazos)

## Alcance MVP

### Incluye

- Vista de estado de documentos de coordinacion (pendiente, en progreso, publicado)
- Progreso de planificacion por documento publicado (cuantos docentes planificaron)
- Vista de cursos asignados al usuario
- Widget "Requiere atencion" con alertas automaticas
- Sistema de notificaciones

### No incluye

- Metricas de uso o analytics del docente → horizonte
- Reportes de progreso de alumnos → horizonte

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Estado de documentos | Visualizacion del estado de documentos y planificaciones |
| Progreso de planificacion | Por documento publicado: cuantos docentes ya planificaron, con barra de progreso y detalle por materia |
| Cursos | Listado y acceso a cursos asignados |
| Requiere atencion | Alertas proactivas con heuristicas configurables por org: documentos sin publicar hace mas de N dias (default 7), docentes sin planificar a menos de N dias del inicio (default 14), documentos completos pero no publicados |
| Notificaciones | Alertas sobre publicaciones, cambios y plazos |

## Decisiones de cada cliente

> **Atención**
>
> - Que informacion se muestra en el dashboard puede variar segun el rol y la provincia

## Decisiones tecnicas

- Lo que ve cada usuario en el dashboard depende de su **rol y la configuración de la organización**. Un coordinador ve el estado de sus documentos y los cursos del área; un docente ve sus planificaciones y las clases próximas.
- Las notificaciones cubren eventos clave: publicación de un documento de coordinación (el docente ya puede planificar), modificaciones en clases coordinadas, y plazos próximos. El alcance exacto de notificaciones se define con el primer cliente.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Documento de coordinacion](/epicas/documento-de-coordinacion/overview)** — Los documentos se visualizan en el dashboard
- **[Planificacion docente](/epicas/planificacion-docente/overview)** — Las planificaciones se visualizan en el dashboard
- **[Roles y accesos](/epicas/roles-y-accesos/overview)** — El rol define que ve cada usuario
