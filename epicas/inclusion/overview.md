---
title: "Inclusión"
description: "Sistema para facilitar la inclusión educativa: valija adaptativa, plataforma digital e IA pedagógica."
---

> Sistema para facilitar la inclusión educativa: valija adaptativa, plataforma digital e IA pedagógica.

## Problema

La educación inclusiva es un derecho garantizado por la Ley de Educación Nacional N.º 26.206 y la Ley N.º 27.306 (DEA). Sin embargo, las escuelas enfrentan dificultades concretas para llevar estos principios a la práctica:

- Los docentes **no son psicopedagogos** ni especialistas en tecnología adaptativa
- **Carecen de herramientas prácticas** para adaptar contenidos y dinámicas
- La mayoría de los estudiantes **no han utilizado previamente** dispositivos accesibles en contextos escolares
- Los docentes **no tienen acompañamiento técnico** especializado disponible

En 2021, el 61,86% de los estudiantes con discapacidad estaban escolarizados en escuelas comunes. La inclusión es un hecho — lo que falta son herramientas para hacerla efectiva.

### Perfiles educativos atendidos

| Perfil | Ejemplos |
|--------|----------|
| **DEA** | Dislexia, disgrafía, disortografía, discalculia |
| **Discapacidad intelectual** | Alta prevalencia (63,87% en escuelas especiales) |
| **TEA** | Trastorno del espectro autista |
| **Altas capacidades** | Necesitan desafío adicional |
| **Altas necesidades de apoyo** | Dos o más discapacidades asociadas |
| **Discapacidad visual** | Baja visión, ceguera |
| **Discapacidad auditiva** | Hipoacusia, sordera |
| **TDAH** | Atención, organización, regulación |

### Necesidades educativas concretas

- Acceso a la información (lectura, consignas, materiales)
- Comprensión y procesamiento de la información
- Escritura y producción de respuestas
- Atención, organización y gestión del tiempo
- Regulación emocional y conductual
- Comunicación e interacción social
- Uso de materiales y herramientas en el aula
- Autonomía y participación en las actividades escolares

> **Atención**
>
> Estas dificultades no afectan únicamente a estudiantes con diagnóstico o discapacidad, sino también a muchos otros cuyas trayectorias están atravesadas por factores socioambientales, emocionales o contextuales.

## La solución: un ecosistema de inclusión

El sistema articula cuatro pilares:

| Pilar | Descripción |
|-------|-------------|
| **[Valija inclusiva](./valija)** | Kit físico de dispositivos adaptativos organizados en 3 rampas temáticas |
| **Capacitación docente** | Formación en uso pedagógico de recursos, estrategias de participación, diseño accesible |
| **Plataforma digital** | Registro de uso, gestión de activos, contenidos pedagógicos, marketplace de recursos |
| **IA pedagógica (Alizia)** | Asistencia para conocer, planificar, usar y registrar el uso de dispositivos |

### Las tres rampas

Los dispositivos de la valija se organizan en tres rampas temáticas:

| Rampa | Enfoque | Ejemplos |
|-------|---------|----------|
| **Digital** | Acceso a tecnología para alumnos con limitaciones motoras o sensoriales | Tablet, mouse trackball, teclado CLEVY, pulsador USB |
| **Didáctico-pedagógica** | Apoyo a lectura, escritura y motricidad fina | Pen reader, regla lupa, pinzas de escritura, tijeras adaptadas |
| **Autorregulación sensorial** | Regulación emocional, concentración y descarga motora | Elástico para silla, time timer, pelota antiestrés, auriculares cancelación ruido |

Ver detalle completo en **[Valija inclusiva](./valija)**.

## Propuesta de valor

> "Un docente sin formación en psicopedagogía ni tecnología adaptativa puede, con la guía de Alizia, integrar dispositivos de inclusión en su clase de forma práctica, ágil y efectiva."

El sistema es:
- **Práctico**: se usa desde el celular, en el aula
- **Fácil**: conversación guiada, no requiere formación previa
- **Escalable**: funciona con cualquier asignatura y tipo de necesidad
- **Dinámico**: aprende de cada experiencia y mejora sus recomendaciones

## Cuatro caminos de entrada

```
Usuario pide ayuda a Alizia
         |
    ┌────┼─────────────┬──────────────────┐
    │    │             │                  │
    v    v             v                  v
 Escaneo  Planificación  Asistencia     Onboarding
 de QR    de clase        en clase       de valija
```

| Camino | Descripción | Dispositivo principal |
|--------|-------------|----------------------|
| **Escaneo QR** | Escanear QR del dispositivo físico → ficha + uso | Celular (cámara nativa) |
| **Planificación** | Relevar actividad + necesidad del alumno → recomendación de dispositivo | Computadora o celular |
| **Asistencia en clase** | Chat rápido: "el alumno no puede usar la tijera" → recomendación directa | Celular en el aula |
| **Onboarding** | Explorar las 3 rampas, conocer dispositivos disponibles | Computadora o celular |

Ver flujos detallados en **[Especificación funcional](./spec)**.

## Alcance MVP

### Incluye

- Entrada al módulo de inclusión desde Alizia
- Onboarding de valija: 3 rampas con descripción y fichas de dispositivos
- Modo planificador: conversación guiada (actividad → alumno → recomendación)
- Fichas de alumnos con perfil de inclusión precargado
- Output de recomendación: dispositivo + justificación pedagógica
- Escaneo QR: link desde QR físico que abre ficha de dispositivo
- Mobile-first
- Feedback post-actividad


### No incluye (MVP)

- Matriz de recomendación codificada (se delega a la IA con contexto)
- Dashboard de métricas para el ministerio
- Red de experiencias colaborativas entre docentes

## Principios de diseño

- **Complemento, no etiqueta:** El sistema asiste al docente con información útil, no clasifica ni estigmatiza alumnos.
- **El docente decide:** Las adaptaciones propuestas son sugerencias; el docente conoce al alumno.
- **Memoria acumulativa:** Lo que se aprende sobre un alumno persiste y mejora las propuestas futuras.
- **No patologizante:** El relevamiento de necesidades usa descriptores funcionales, no diagnósticos clínicos.

## Sub-épicas

| Componente | Descripción |
|------------|-------------|
| Onboarding de valija | Exploración guiada de las 3 rampas y sus dispositivos |
| Modo planificador | Conversación guiada: actividad + alumno → recomendación de dispositivo |
| Asistencia en clase | Chat rápido para resolver dudas sobre dispositivos en tiempo real |
| Escaneo QR | Acceso directo a ficha de dispositivo desde QR físico |
| Ficha de inclusión del alumno | Registro de necesidades, condiciones y adaptaciones por alumno |
| Feedback post-actividad | Registro de cómo le fue al alumno con el dispositivo (futuro) |

## Relación con aprendizaje adaptativo

Este módulo **extiende** el módulo de [Aprendizaje adaptativo](/epicas/aprendizaje-adaptativo/overview). Requiere que aprendizaje adaptativo esté habilitado — inclusión no puede operar sin datos de progreso del alumno.

## Integración con el módulo de planificación

Desde el módulo de planificación existente, si tenemos perfiles con inclusión, el sistema automáticamente me muestra las adaptaciones. Ademas, se permite acceder a la sección de inclusión desde la planificación.

## Integración con ministerios

Los contenidos pedagógicos del sistema se adaptan en conjunto con cada jurisdicción:

- Relevamiento inicial con equipos técnicos del ministerio
- Adecuación de contenidos a los diseños curriculares provinciales
- Configuración personalizada de la plataforma
- Capacitación docente alineada a la jurisdicción
- Seguimiento y ajustes periódicos

## Datos y estadísticas para el ministerio

El sistema genera información estratégica:

- ¿Cuántos estudiantes participan en procesos de inclusión?
- ¿Qué tipos de necesidades aparecen con mayor frecuencia?
- ¿Qué regiones requieren mayor apoyo?
- ¿Qué recursos son más utilizados?
- ¿Qué piensan los docentes de dichos recursos?
- ¿Dónde se requiere mayor capacitación docente?

## Referencias

- [Especificación funcional](./spec)
- [Valija inclusiva](./valija)
- [Historias de usuario](./historias) (pendiente)

### Material fuente

Los documentos base están en `epicas/inclusion/inputs/`:
- Programa de Inclusión con Dispositivos Adaptados en el Aula (documento gubernamental)
- Listado de productos: Kit DEA, Valija Discapacidad, Matriz de Necesidades

### Épicas relacionadas

- **[Aprendizaje adaptativo](/epicas/aprendizaje-adaptativo/overview)** — Base de datos de progreso sobre la que opera inclusión
- **[Planificación docente](/epicas/planificacion-docente/overview)** — Las adaptaciones se manifiestan en la planificación de clase
- **[Asistente IA](/epicas/asistente-ia/overview)** — Genera propuestas adaptadas según perfil de inclusión
- **[Modularización](/producto/modularizacion)** — Módulo activable por cliente, requiere aprendizaje adaptativo habilitado

---
*Última actualización: 2026-03-27*
