---
title: "Asistente IA"
description: "Asistente de inteligencia artificial que genera, edita y aprende del uso de la plataforma."
---

> Asistente de inteligencia artificial que genera, edita y aprende del uso de la plataforma.

## Problema

Los docentes y coordinadores necesitan producir documentos y planificaciones alineadas curricularmente, pero el proceso es lento y requiere expertise. Un asistente generico no conoce el contexto provincial ni el historial del aula.

## Objetivos

- Generar primeras versiones de documentos y planificaciones basadas en el diseño curricular
- Permitir ediciones masivas o puntuales por instruccion natural del usuario
- Incorporar el historial de clases (bitacora) para mejorar las recomendaciones futuras
- Mantener todas las generaciones alineadas con las fuentes oficiales de la provincia

## Alcance MVP

### Incluye

- Generacion de documentos de coordinacion
- Recomendación de actividades para cada momento de una clase
- Edicion asistida: el usuario da instrucciones en lenguaje natural y Alizia modifica el documento
- Procesamiento de feedback post-clase (bitacora de cotejo) para ajustar futuras propuestas


## Principios de diseno

- **Curada y validada:** Las generaciones se basan en fuentes oficiales y criterio pedagogico colectivo.
- **Propuesta, no imposicion:** Alizia propone; el docente decide.
- **Memoria del aula:** El feedback de clases anteriores informa las recomendaciones.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Modificacion de contenido | Edicion asistida de documentos y planificaciones por instruccion natural |
| Asistencia de navegacion | Widget flotante global accesible desde todas las pantallas. Alizia conoce la pantalla actual y los datos visibles. Incluye triggers proactivos (primera visita, inactividad en wizard, pantalla vacia, documento recien publicado) y modo reactivo (el usuario pregunta). Principio: lo proactivo es infrecuente y dismissable; lo reactivo siempre disponible |
| Customizacion por cliente | Adaptacion del comportamiento del asistente segun la provincia o institucion |

## Decisiones del cliente

> **Atención**
>
> - La customizacion por cliente (tono, limites, fuentes permitidas) requiere definicion por provincia

## Decisiones tecnicas

- El asistente opera como una **LLM con tools** (function calling). Puede leer y modificar el documento que el usuario está editando, recomendar actividades, consultar la estructura curricular, y acceder a la bitácora de clases anteriores.
- Cada sección generada por IA se define con un **prompt + JSON Schema** por organización. El prompt incorpora variables contextuales (tópicos seleccionados, disciplina, grilla horaria) y el schema fuerza el formato del output. Esto permite customización por provincia sin cambios de código.
- El **planificador de clases** recibe todos los temas asignados al documento, las disciplinas involucradas y la cantidad de clases disponibles, y distribuye el contenido en el tiempo. Si hay mucho tiempo, lo esparce; si hay poco, lo compacta.
- La generación de secciones del documento de coordinación (eje problemático, estrategia metodológica, criterios de evaluación) arranca con un prompt simple. Se prevé que habrá **mucho prueba y error** — la sofisticación vendrá con el uso real, no con sobre-ingeniería anticipada.
- El asistente de chat permite al usuario pedir modificaciones en lenguaje natural ("cambiá la actividad del cierre por algo más dinámico") y el sistema modifica la sección correspondiente. Internamente es un chat con tools que opera sobre el documento activo.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Documento de coordinacion](/epicas/documento-de-coordinacion/overview)** — Alizia genera y edita el documento
- **[Planificacion docente](/epicas/planificacion-docente/overview)** — Alizia propone actividades y procesa la bitacora
- **[Contenido](/epicas/contenido/overview)** — Alizia genera recursos didacticos
