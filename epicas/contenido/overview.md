---
title: "Contenido"
description: "Biblioteca de recursos didacticos y herramientas de creacion basadas en fuentes oficiales."
---

> Biblioteca de recursos didacticos y herramientas de creacion basadas en fuentes oficiales.

## Problema

Los docentes necesitan recursos didacticos (fichas de catedra, guias de lectura, imagenes, videos, etc.) adaptados a su contexto curricular. Crearlos desde cero es lento y recurrir a fuentes no curadas genera inconsistencias.

## Objetivos

- Permitir la creacion de recursos a partir de fuentes oficiales validadas por el ministerio
- Ofrecer tipos de recurso predefinidos (ficha de catedra, guia de lectura, entre otros) y también "Creación libre" donde el usuario define los lineamientos de lo que quiere.
- Que los recursos creados sean utilizables dentro de las planificaciones de clase, para ser entregados antes, durante o pos clase. 

## Alcance MVP

### Incluye

- Creacion de recursos a partir de fuentes oficiales provistas por el cliente
- Tipos de recurso predefinidos (ficha de catedra, guia de lectura, mas a definir con el ministerio)
- Edicion directa y asistida por IA del recurso generado
- Permitir la exportación para impresion 
- Disponibilizar para uso del recurso en clase (Planificacion)

### No incluye

- Subida de fuentes propias del docente → decision pendiente por provincia
- Biblioteca compartida entre docentes → horizonte

## Principios de diseno

- **Fuentes curadas:** Los recursos se generan desde fuentes oficiales, no desde internet abierto.
- **Listo para el aula:** El recurso generado debe ser usable directamente con los alumnos, incluyendo la información del aula.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Biblioteca | Repositorio de recursos creados por el docente |
| Creacion de contenido | Generacion asistida de recursos a partir de fuentes y tipo seleccionado |

## Decisiones de cada cliente

> **Atención**
>
> - Los tipos de recurso disponibles se definen con cada equipo pedagogico provincial
> - Si se permite o no que el docente suba fuentes propias es decision de cada provincia

## Decisiones tecnicas

- Cada organización **habilita qué tipos de recurso** tiene disponibles. No todos los clientes ven los mismos tipos — se activan según acuerdo con el equipo pedagógico provincial. Un tipo de recurso puede existir en el sistema y no estar habilitado para una organización.
- El concepto de **biblioteca** es central: los recursos creados se almacenan a nivel organización. Todos los docentes de la misma organización pueden explorar y reutilizar recursos existentes antes de generar uno nuevo. Esto reduce costos de generación y promueve consistencia.
- [!] El filtro por materia opera como **restricción soft** (UX, no permisos). Un docente de matemáticas no ve recursos de ciencias naturales por default, pero a nivel permiso el acceso es por organización.
- [!] Cada tipo de recurso tiene un **prompt y un JSON Schema** que define la estructura del output. Esto permite que una misma funcionalidad (ej: guía de lectura) genere resultados con formatos distintos según la provincia, modificando solo la configuración.
- [!] Arrancar simple: en el MVP, si un segundo cliente necesita una variante de un tipo existente, se **duplica y adapta** en vez de sobre-ingenierizar un sistema de templates parametrizables. La genericidad se construye cuando aparezca el patrón real.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Planificacion docente](/epicas/planificacion-docente/overview)** — Los recursos se pueden incorporar en las clases
- **[Asistente IA](/epicas/asistente-ia/overview)** — Motor de generacion y edicion de contenido
- **[Integracion](/epicas/integracion/overview)** — Provee las fuentes oficiales del diseño curricular
