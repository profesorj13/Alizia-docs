---
title: "Documento de coordinacion"
description: "Creacion asistida, edicion colaborativa y gestion de estados de documentos de coordinacion areal."
---

> Creacion asistida, edicion colaborativa y gestion de estados de documentos de coordinacion areal.

## Problema

Los equipos de docentes necesitan documentos complejos (como el itinerario del area) que deben alinear multiples personas en el trabajo a realizarse en un plazo futuro dado. Este proceso es manual, lento y dificil de articular entre roles.

## Objetivos

- Generar una primera version del documento, que siga los lineamientos correspondientes y las mejores prácticas. 
- Permitir la edicion colaborativa entre roles (por ej:coordinadores y docentes).
- Asegurar que el documento resultante sea la base sobre la cual se planifica el clase a clase

## Alcance MVP

### Incluye

- Generacion asistida del documento basado en un "topic", que incluya los elementos que la provincia quiera, por ej: Eje problematico y estrategia metodologica.
- Calculo automatico de cantidad de clases por disciplina segun grilla horaria
- Seleccion de "sub-topic", donde habra multiples disponibles para cada disciplina, que pueden repetirse o no en otras disciplinas. (configurable segun provincia)
- Generacion de un cronograma de clases tentativo, con objetivo por clase para cada disciplina
- Edicion directa y asistida por IA del documento
- Publicacion del documento para que todos los roles puedan acceder.

### No incluye

- Planificacion del clase a clase detallado → ver [Planificacion docente](/epicas/planificacion-docente/overview)
- Creacion de recursos didacticos → ver [Contenido](/epicas/contenido/overview)

## Principios de diseno

- **Propuesta primero:** Alizia genera una primera version; el equipo edita y valida.
- **Alineacion vertical:** Todo lo que se planifica debe poder trazarse hasta los lineamientos provinciales.
- **Colaboracion entre roles:** Coordinadores definen el marco, docentes validan y ajustan el cronograma.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Wizard de creacion | Flujo guiado de 3 pasos: 1) seleccionar topics, 2) definir periodo + cantidad de clases por materia, 3) asignar topics a materias |
| Generacion asistida | Genera elementos del documento: eje problematico, estrategia metodologica y cronograma a partir del tema y documentacion base (diseño curricular, etc) |
| Editor de documento | Edicion directa y asistida por IA de cada seccion del documento |
| Flujo de estados | Gestion del ciclo de vida: pendiente, en progreso, publicado |

## Decisiones de cada cliente.

> **Atención**
>
> - Las estrategias metodologicas disponibles (proyecto, taller, ateneo, laboratorio). Ademas requieren validacion con cada equipo pedagogico provincial
> - El nivel de edicion que tiene el docente sobre el documento del coordinador es decisión de cada provincia.

## Decisiones tecnicas

- El **periodo** del documento (cuatrimestre, bimestre, semestre) es un nombre libre con rango de fechas custom — no se asume una duración fija ni un calendario predeterminado. El coordinador define inicio y fin.
- Cada sección del documento se define mediante un **JSON Schema** que especifica: estructura del output, prompt de generación y opciones disponibles. Esto permite que cada provincia customice qué secciones tiene y cómo se generan, sin cambios de código.
- El documento tiene estados: **pendiente → en progreso → publicado**. Un documento en estado publicado no puede editarse directamente — debe coordinarse con el equipo técnico si se requiere un flujo de "despublicar" o volver a estado previo. 
- **Clases coordinadas entre docentes** es un feature flag por organización. Si dos materias coinciden en horario, las modificaciones de un docente son visibles para el otro. Esto se destaca como diferenciador clave del producto — ninguna plataforma del mercado lo ofrece.
- El cálculo de clases por disciplina se basa en la grilla horaria importada. El coordinador puede sobreescribir manualmente (±) para contemplar feriados, días institucionales o situaciones no previstas por el sistema.
- La selección de sub-topics para el documento respeta la **profundidad configurada por organización**. Si la org define que se seleccionan hasta nivel 2, solo se muestran esos niveles — se diseñaran UI/UX para cada caso y el sistema se adaptará dinamicamente.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Integracion](/epicas/integracion/overview)** — Provee diseño curricular y estructura que alimentan la generacion
- **[Planificacion docente](/epicas/planificacion-docente/overview)** — Consume el documento como insumo para el clase a clase
- **[Asistente IA](/epicas/asistente-ia/overview)** — Motor de generacion y edicion del documento
