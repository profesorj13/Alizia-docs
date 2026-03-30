---
title: "Alizia"
description: "Sistema de asistencia en la planificacion y dictado de clases."
---

> Sistema de asistencia en la **planificacion** y **dictado** de clases. Todo alineado al diseño curricular.

## El problema

La implementación de políticas educativas sigue un flujo descendente que se rompe en cada eslabón:

```
Ministerio → Instituciones → Docentes → Aula
```

El ministerio define lineamientos curriculares, pero la bajada a instituciones llega fragmentada y sin herramientas unificadas. El control de calidad es costoso y poco visible. Los docentes terminan eligiendo herramientas desalineadas con los objetivos ministeriales. El resultado: calidad educativa inconsistente y desconectada de lo que se definió arriba.

## La solución

Alizia es la **unificadora de procesos**. Todo lo que ocurre en la plataforma — desde el documento de coordinación hasta la actividad en el aula — está alineado al diseño curricular de la provincia. Se desarrolla de manera personalizada para cada ministerio, adaptando estructura, nomenclatura y flujos a lo que cada provincia requiere.

Sobre esa base alineada, se habilitan **[módulos](/producto/modularizacion)** que extienden las capacidades del sistema.

## Arquitectura modular

La plataforma se compone de un **core** (infraestructura base) y **módulos activables** por cliente:

**Core** — Lo que hace funcionar la plataforma:

| Componente | Descripción |
|------------|-------------|
| Importación de datos y estructura curricular | Carga y estructuración de los insumos base |
| Roles, onboarding, dashboard | Infraestructura de usuarios y visualización |
| Asistente IA | Motor transversal de generación y asistencia |
| Cosmos | Personalización por cliente (identidad visual, feature flags, nomenclatura) |

**Módulos** — Capacidades activables según las necesidades del ministerio:

| # | Módulo | Descripción |
|---|--------|-------------|
| 1 | **Planificación** | [Doc. coordinación](/epicas/documento-de-coordinacion/overview) + [Planificación docente](/epicas/planificacion-docente/overview) con asistencia de IA y feedback post-dictado |
| 2 | **[Aprendizaje adaptativo](/epicas/aprendizaje-adaptativo/overview)** | Disponibilizar actividades para los alumnos, seguimiento del progreso y adaptación del recorrido |
| 3 | **[Inclusión](/epicas/inclusion/overview)** | Módulo 2 con consideraciones para alumnos con desafíos |
| 4 | **[Contenido educativo](/epicas/contenido/overview)** | Generación de recursos didácticos a partir de fuentes oficiales |
| 5+ | **Ecosistema de terceros** | Herramientas externas que se integran en la infraestructura de Alizia |

Los módulos se potencian entre sí y permiten que terceros construyan soluciones sobre la plataforma. Ver **[Modularización](/producto/modularizacion)** para el detalle completo.

## Epicas

### Core

| Epica | Descripcion | Estado |
|-------|-------------|--------|
| **[Roles y accesos](/epicas/roles-y-accesos/overview)** | Autenticacion, roles, permisos y asignacion organizacional | <!-- TODO: definir estado --> |
| **[Onboarding](/epicas/onboarding/overview)** | Carga de datos iniciales y product tour | <!-- TODO: definir estado --> |
| **[Integracion](/epicas/integracion/overview)** | Importacion de datos y estructura curricular | <!-- TODO: definir estado --> |
| **[Asistente IA](/epicas/asistente-ia/overview)** | Motor de generacion, edicion y asistencia transversal | <!-- TODO: definir estado --> |
| **[Dashboard](/epicas/dashboard/overview)** | Estado de documentos, cursos y notificaciones | <!-- TODO: definir estado --> |
| **[Cosmos](/epicas/cosmos/overview)** | Personalización por cliente: identidad visual, feature flags, nomenclatura | <!-- TODO: definir estado --> |
| **[WhatsApp](/epicas/whatsapp/overview)** | Comportamiento y conexion del canal WhatsApp | <!-- TODO: definir estado --> |

### Módulos

| Epica | Descripcion | Estado |
|-------|-------------|--------|
| **[Documento de coordinacion](/epicas/documento-de-coordinacion/overview)** | Asistente de creacion, editor y flujo de estados | <!-- TODO: definir estado --> |
| **[Planificacion docente](/epicas/planificacion-docente/overview)** | Plan de clase, momentos didacticos e incorporacion de fuentes | <!-- TODO: definir estado --> |
| **[Contenido](/epicas/contenido/overview)** | Biblioteca y creacion de contenido educativo | <!-- TODO: definir estado --> |
| **[Aprendizaje adaptativo](/epicas/aprendizaje-adaptativo/overview)** | Disponibilizar actividades, seguimiento del progreso y adaptación de propuestas | Horizonte |
| **[Inclusión](/epicas/inclusion/overview)** | Adaptaciones para alumnos con desafíos | Horizonte |

## Convenciones de documentacion

| Archivo | Contenido |
|---------|-----------|
| `overview.md` | Vision general de la epica |
| `spec.md` | Especificacion funcional detallada |
| `historias.md` | Historias de usuario y tickets |
| `decisiones.md` | Decisiones de diseno/producto |

## Arquitectura tecnica

| Decisión | Elección | Motivo |
|----------|----------|--------|
| **Deploy** | Railway (monolito) | Evita overhead de Cloud Functions para procesos de larga duración (generación IA, streaming). Deploys rápidos, sin Terraform |
| **Base de datos** | Migraciones incrementales | No DER completo upfront — las tablas se crean a medida que se desarrollan las funcionalidades. Lección de TUNI |
| **Config por org** | JSON en tabla organizaciones | Nombres de niveles, feature flags, profundidad de tópicos. Mismo patrón que TUNI |
| **Tópicos** | Tabla auto-referencial | Jerarquía dinámica con profundidad pre-computada. Soporta N niveles sin cambio de schema |
| **Secciones IA** | JSON Schema + prompt por sección | Cada provincia customiza formato y generación sin cambios de código |

## Referencias rapidas

<!-- TODO: agregar links reales -->

- **Figma:** pendiente
- **Tickets:** pendiente
- **Repositorio:** pendiente

---
*Ultima actualizacion: 2026-03-13*
