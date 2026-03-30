---
title: "Modularización"
description: "Arquitectura modular de Alizia: core curricular, módulos activables y ecosistema de terceros."
---

> Cada ministerio habilita los módulos que quiere.

## El problema

La implementación de políticas educativas sigue un flujo descendente que se rompe en cada eslabón:

```
Ministerio → Instituciones → Docentes → Aula
```

- El ministerio define lineamientos curriculares
- La bajada a instituciones llega fragmentada y sin herramientas unificadas
- El control de calidad es costoso y poco visible
- Los docentes eligen herramientas que pueden estar desalineadas con los objetivos ministeriales
- El resultado: calidad educativa inconsistente y desconectada de lo que se definió arriba

No hay un sistema que garantice **alineación de punta a punta**.

## La solución: alineación curricular como base

Alizia resuelve esto siendo la **unificadora de procesos**. Todo lo que ocurre en la plataforma — desde el documento de coordinación hasta la actividad en el aula — está alineado al diseño curricular de la provincia.

Se desarrolla de manera **personalizada para cada ministerio**, adaptando estructura, nomenclatura y flujos a lo que cada provincia requiere (ver [Cosmos](/epicas/cosmos/overview)).

Sobre esa base alineada, se habilitan **módulos**.

## Qué es un módulo

Un módulo es una **unidad funcional activable por cliente** que opera sobre el core curricular. Cada ministerio habilita los módulos que necesita según su contexto y prioridades.

Características:

| Propiedad | Descripción |
|-----------|-------------|
| **Activable** | Se enciende o apaga por organización |
| **Alineado** | Consume y respeta la estructura curricular como fuente de verdad |
| **Componible** | Los módulos pueden interactuar entre sí |
| **Personalizable** | El comportamiento interno se adapta al cliente (ver [Cosmos](/epicas/cosmos/overview)) |

## Catálogo de módulos

### Módulos propios

| # | Módulo | Descripción | Épica | Estado |
|---|--------|-------------|-------|--------|
| 1 | **Planificación** | Documento de coordinación + planificación clase a clase con asistencia de IA y feedback post-dictado | [Doc. coordinación](/epicas/documento-de-coordinacion/overview), [Planificación docente](/epicas/planificacion-docente/overview) | En desarrollo |
| 2 | **Aprendizaje adaptativo** | Disponibilizar actividades para los alumnos, permitiendo un seguimiento del progreso y adaptación del recorrido según datos reales | [Ver épica](/epicas/aprendizaje-adaptativo/overview) | Horizonte |
| 3 | **Inclusión** | Módulo 2 con consideraciones específicas para alumnos con desafíos | [Ver épica](/epicas/inclusion/overview) | Horizonte |
| 4 | **Contenido educativo** | Generación de recursos didácticos (imágenes, videos, actividades, guías) a partir de fuentes oficiales | [Ver épica](/epicas/contenido/overview) | En desarrollo |

### Ecosistema de terceros (módulos 5, 6, 7...)

Alizia permite que **herramientas externas participen del ecosistema**, incorporándose dentro de la misma infraestructura.

**Ejemplo:** un tercero desarrolla un módulo de lecto-escritura basado en juegos. Si se habilita:

- Alizia puede **incluirlo en la planificación docente** como actividad recomendada
- El módulo de **aprendizaje adaptativo** puede asignarlo según el nivel del alumno
- Los datos de uso alimentan el **seguimiento** del alumno

Esto transforma a Alizia de producto a **infraestructura para ministerios**: el core curricular y la infraestructura de módulos permiten que otros construyan soluciones que se benefician de la alineación y los datos del sistema.

#### Requisitos para módulos de terceros

<!-- TODO: definir requisitos técnicos y de calidad para módulos externos -->

- Alineación con la estructura curricular del cliente
- Respetar los permisos y roles del sistema
- Reportar datos al módulo de seguimiento (si está habilitado)
- Cumplir estándares de accesibilidad e inclusión
- Definir protocolo de relación con los módulos base

## Composición entre módulos

Los módulos no son islas — se potencian entre sí:

```
Planificación ←→ Contenido
    ↕                ↕
A. adaptativo ←→ Inclusión
    ↑                ↑
  Ecosistema de terceros
```

| Si habilitás... | + esto... | Entonces... |
|-----------------|-----------|-------------|
| Planificación | Contenido | Los recursos creados aparecen como opciones en las clases, durante la planificacion te permito crear contenidos |
| Planificación | Aprendizaje adaptativo | Las clases de cada alumno se basan en el trabajo del aula. La bitácora alimenta el perfil del alumno; las propuestas de clases para cada alumno se adaptan |
| Aprendizaje Adaptativo | Inclusión | Se activan adaptaciones específicas para alumnos con desafíos documentados |
| Aprendizaje Adaptativo | Módulo tercero (ej: lecto-escritura) | Alizia puede asignar actividades del módulo según el nivel del alumno |
| Planificación | Módulo tercero | Alizia puede recomendar actividades del modulo como actividad dentro de una clase |

## Core vs. módulos

No todo en Alizia es un módulo. El **core** son las épicas que hacen funcionar la plataforma base:

| Componente del core | Épica | Por qué es core |
|---------------------|-------|-----------------|
| Autenticación, roles y permisos | [Roles y accesos](/epicas/roles-y-accesos/overview) | Sin esto no hay usuarios |
| Carga inicial y configuración | [Onboarding](/epicas/onboarding/overview) | Sin esto no hay datos |
| Importación y estructura curricular | [Integración](/epicas/integracion/overview) | Sin esto no hay alineación |
| Motor de IA | [Asistente IA](/epicas/asistente-ia/overview) | Transversal a todos los módulos |
| Visualización y estado | [Dashboard](/epicas/dashboard/overview) | Visibilidad del sistema |
| Personalización por cliente | [Cosmos](/epicas/cosmos/overview) | Gestiona la identidad y configuración por organización |
| Canal de comunicación | [WhatsApp](/epicas/whatsapp/overview) | Adopción y engagement |

## Habilitación por cliente

Cada organización (ministerio/provincia) define qué módulos tiene activos. Esta configuración vive en [Cosmos](/epicas/cosmos/overview) como feature flags.

<!-- TODO: definir si la habilitación es binaria (on/off) o tiene niveles de granularidad por módulo -->

---
*Última actualización: 2026-03-27*
