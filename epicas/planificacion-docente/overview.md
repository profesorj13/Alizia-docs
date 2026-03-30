---
title: "Planificacion docente"
description: "Planificacion del clase a clase por momentos, con asistencia de IA y feedback post-dictado."
---

> Planificacion del clase a clase por momentos, con asistencia de IA y feedback post-dictado.

## Problema

Los docentes planifican sus clases sin una conexion clara con lo acordado a nivel area, ni con lo que están dictando en clases los otros docentes. Re-planificar en base a lo que ocurrio en clases anteriores es algo que depende 100 del docente, de su energía y su memoria. Falta un sistema que alinie, proponga, recuerde y aprenda del dia a dia del aula.

## Objetivos

- Que cada clase planificada este alineada con el documento de coordinacion del area
- Que cada clase sea coherente con lo que se está dictando en otras disciplinas
- Generar una propuesta inicial de actividades por momento (apertura, desarrollo, cierre)
- Incorporar el feedback de clases anteriores para mejorar las propuestas futuras
- Permitir personalizacion del docente sin perder la alineacion curricular

## Alcance MVP

### Incluye

- Visualizacion del cronograma de clases heredado del documento de coordinacion
- Edicion del objetivo de clase
- Seleccion de actividades por momento (apertura, desarrollo, cierre) con recomendaciones de IA
- Personalizacion: el docente puede anclar la clase a un recurso (cancion, lectura, etc.) o a un comentario personalizado.
- Generacion de la propuesta detallada de clase
- Edicion directa y asistida por IA de la propuesta
- Gestion de estados de las planificaciones: **pendiente → en proceso → publicada**
- Bitacora de cotejo: el docente reporta como fue la clase (soporta audio)
- Recolección de datos: Alizia pregunta activamente por informacion faltante o alumnos con un caso que merezca seguimiento
- Repropuesta: En base a la bitácora proponemos cambios a las siguientes clases ya planificadas (proceso o publicadas) y tendremos eso en cuenta para la generación de las pendientes.

### No incluye

- Informe de proceso (resumen de progreso del alumno por area) → horizonte
- Trayectorias de refuerzo personalizadas → horizonte
- Creacion de recursos didacticos → ver [Contenido](/epicas/contenido/overview)

## Principios de diseno

- **Del area al aula:** La planificacion individual nace del acuerdo colectivo.
- **IA que aprende del aula:** Las propuestas mejoran con el feedback real del docente.
- **Voz del docente:** La bitacora acepta audio libre, sin formato rigido.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Plan de clase | Seleccion de actividades por momento y generacion de la propuesta detallada |
| Momentos didacticos | Configuracion de los tipos de actividad por momento (apertura, desarrollo, cierre) |
| Incorporacion de fuentes | Anclaje de la clase a un recurso o fuente especifica |
| Edición del documento | Permitir que el docente edite directamente o a través de asistente el doc, gestión de su estado |
| Bitacora | Recolección del resultado de una clase, guiado y simple para el docente |
| Repropuesta | Sugerencias de cambios para clases futuras ya planificadas (Proactividad del sistema) |

## Decisiones de cada cliente

> **Atención**
>
> - Los tipos de actividad disponibles por momento se definen con cada equipo pedagogico provincial
> - El formato y profundidad de la bitacora de cotejo requiere validacion

## Decisiones tecnicas

- Se asume **un docente por materia por curso**. Si excepcionalmente hay dos, opera first-come-first-serve: el primero en planificar escribe, el segundo ve los cambios. El documento de coordinación es la referencia compartida.
- La planificación debe poder **exportarse como PDF** para impresión y para integración con plataformas provinciales existentes donde los docentes reportan sus planificaciones. El formato de exportación será un template configurable.
- Los **momentos didácticos** (apertura, desarrollo, cierre) son fijos como estructura, pero los tipos de actividad dentro de cada momento son configurables por organización. Cada provincia define su catálogo de actividades.
- Cuando existe el feature flag de **clases coordinadas**, la planificación muestra un indicador de clase compartida y las modificaciones se sincronizan entre los docentes involucrados.
- La bitácora soporta **audio libre** — el docente graba lo que pasó y el sistema lo procesa. No se fuerza un formato rígido porque la adopción depende de que sea natural y rápido.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Documento de coordinacion](/epicas/documento-de-coordinacion/overview)** — Provee el cronograma y objetivos de clase
- **[Contenido](/epicas/contenido/overview)** — Recursos disponibles para incorporar en la planificacion
- **[Asistente IA](/epicas/asistente-ia/overview)** — Genera propuestas y procesa feedback

### Notas
- El informe de proceso y las trayectorias de refuerzo estan en horizonte, pendientes de priorizacion