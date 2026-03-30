---
title: "Aprendizaje adaptativo"
description: "Disponibilizar actividades para los alumnos, permitiendo un seguimiento del progreso y adaptación del recorrido según datos reales."
---

> Disponibilizar actividades para los alumnos, permitiendo un seguimiento del progreso y adaptación del recorrido según datos reales.

## Problema

El docente tiene información valiosa sobre cómo le fue a cada alumno en cada clase, pero esa información vive en su cabeza o en notas dispersas. No hay un sistema que acumule esos datos, detecte patrones y proponga ajustes al recorrido educativo en base a evidencia real.

## Objetivos

- Disponibilizar actividades para los alumnos dentro de la plataforma
- Construir un perfil de progreso por alumno a partir de los datos que ya genera el docente (bitácora, actividades, evaluaciones)
- Detectar patrones: alumnos que se quedan atrás, temas que cuestan más de lo esperado, actividades que funcionan mejor
- Adaptar las propuestas futuras de Alizia al estado real del grupo y de cada alumno
- Habilitar que módulos de terceros contribuyan y consuman datos de seguimiento

## Alcance MVP

<!-- TODO: definir alcance MVP cuando se priorice esta épica -->

### Incluye (propuesta)

- Perfil de alumno con historial de observaciones del docente (derivado de bitácora)
- Actividades disponibilizadas para los alumnos desde la planificación
- Indicadores de progreso por área/disciplina
- Señales para el asistente IA: al proponer actividades, considerar el historial del grupo
- Dashboard de seguimiento para el docente

### No incluye (propuesta)

- Evaluaciones formales dentro de la plataforma → horizonte
- Acceso del alumno a su propio perfil → horizonte
- Reportes para padres/tutores → horizonte

## Principios de diseño

- **Datos que ya existen:** El seguimiento se alimenta de lo que el docente ya hace (bitácora, planificación), no de carga adicional.
- **Propuesta, no diagnóstico:** Alizia señala patrones y sugiere; el docente interpreta y decide.
- **Privacidad del alumno:** Los datos de seguimiento son sensibles y requieren controles de acceso estrictos.

## Sub-épicas

| Componente | Descripción |
|------------|-------------|
| Actividades para alumnos | Disponibilizar actividades planificadas para que los alumnos las realicen |
| Perfil de alumno | Historial acumulado de observaciones, desempeño y preferencias |
| Indicadores de progreso | Métricas por alumno, por grupo, por área |
| Adaptación de propuestas | El asistente IA usa datos de seguimiento para personalizar recomendaciones |
| Integración con terceros | API para que módulos externos reporten y consuman datos de seguimiento |

## Decisiones técnicas

<!-- TODO: definir cuando se priorice -->

## Referencias

- [Especificación funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Épicas relacionadas

- **[Planificación docente](/epicas/planificacion-docente/overview)** — La bitácora alimenta el perfil del alumno
- **[Inclusión](/epicas/inclusion/overview)** — Extiende el aprendizaje adaptativo con consideraciones para alumnos con desafíos
- **[Asistente IA](/epicas/asistente-ia/overview)** — Consume datos de seguimiento para adaptar propuestas
- **[Modularización](/producto/modularizacion)** — Módulo activable por cliente

---
*Última actualización: 2026-03-27*
