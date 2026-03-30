---
title: Generación de objetivos de clase y actividades via LLM
description: ¿Cómo generamos objetivos por clase y actividades con LLMs? ¿Qué contexto necesita la LLM?
---

**Fecha:** 2026-03-30
**Módulo:** planificación
**Urgencia:** no bloquea pero conviene definir

---

## Contexto

Alizia genera una distribución de clases a partir de los tópicos del documento de coordinación. Cada clase necesita un **objetivo** y después se generan **actividades** dentro de esa clase. Hoy la LLM recibe los tópicos y el tiempo, y acomoda "lo mejor que pueda" — pero el resultado puede ser pobre sin contexto adicional.

### El problema concreto

La LLM hoy no tiene suficiente información para generar buenos objetivos de clase:

1. **No conoce orden de precedencia** — puede meter conceptos complejos antes que simples
2. **No sabe cuánto lleva cada tema** — un profe puede querer 3 clases para un tema y 1 para otro
3. **Nivel de abstracción previo** — no le pedimos el programa de la materia, solo tenemos el diseño curricular
4. **Efecto cascada** — si el objetivo es malo, las actividades generadas a partir de ese objetivo también van a ser malas

### Preguntas abiertas

| Pregunta | Estado |
|----------|--------|
| ¿Qué contexto mínimo necesita la LLM para generar objetivos razonables? | Por definir con Alan |
| ¿Le pedimos al docente algún input antes de generar? (peso por tema, programa) | Pendiente |
| ¿Cómo se retroalimenta el sistema con uso real? | Pendiente |
| ¿Las actividades se generan a partir del objetivo? ¿Están encadenadas? | Sí, confirmado |
| ¿Validamos con un caso real antes de implementar? | José lo propuso, pendiente ejecutar |

## Alternativas

| Opción | Pros | Contras |
|--------|------|---------|
| **A. Generación simple + edición manual** — LLM genera con lo que hay, el profe ajusta | Salimos rápido. Aprendemos del uso real | Puede generar objetivos pobres y dar mala primera impresión |
| **B. Spike previo con caso real** — Testear en playground con un doc real y validar con un profe antes de implementar | Cacheamos problemas temprano | Requiere coordinación con un docente |
| **C. Enriquecer contexto pre-generación** — Pedirle más datos al docente antes de generar | Mejor calidad de output | Más fricción. Le pedimos que planifique antes de planificar |

## Supuestos clave

1. El diseño curricular solo no alcanza como contexto — la LLM necesita algo más para generar objetivos útiles
2. Los docentes van a querer ajustar los objetivos generados, no aceptarlos tal cual
3. La calidad del objetivo de clase impacta directamente en la calidad de las actividades generadas
4. Un spike con caso real nos puede ahorrar retrabajo significativo

## Dependencias

- Épica: `planificacion-docente` — generación de clases y actividades
- Épica: `documento-de-coordinacion` — fuente de tópicos que alimenta la generación
- Épica: `asistente-ia` — infra de LLM que ejecuta la generación
- Personas: **Alan** para diseño del flujo, **profe real** para validación

## Notas de reunión — Planning Alizia 30/03/2026

**José** planteó la preocupación central: *"Lo mejor que puedas, y eso da margen de error para muchas cosas. Los tópicos no están correlacionados, la LLM no sabe si hay cosas que deberían verse antes que otras, te puede meter conceptos más complejos antes que simples, y tampoco tiene en cuenta cuánto laburo lleva entender cada concepto."*

Propuso hacer un spike: *"Agarrar un ejemplo de un colegio posta, pasárselo a un playground, pedirle que genere un plan de clases y verificar con un profesor si tiene sentido."*

**Juan** coincidió en que hay que mejorar el proceso pero no sobrecomplicar para MVP: *"Hay que ser muy inteligentes en qué contexto le vamos a dar a la LLM, pero me quedaría muy por encima. No sabemos en detalle qué quiere hacer ese profe, no le estamos pidiendo el programa de la materia, nos quedamos en un nivel previo de abstracción."*

Sobre la cascada objetivo→actividades: *"Puedo generarte un objetivo medio feo, pero después lo necesito a un mejor criterio"* — confirmando que la calidad del objetivo impacta todo lo que viene después.

**Sebastián** propuso que el docente cargue un peso por tópico. Juan respondió que eso es *"pedirle que planifique antes de planificar"* y lo dejaría para post-MVP, apostando a que el sistema se retroalimente con el uso.

**Próximo paso acordado:** trabajar el flujo con **Alan** para entender qué contexto es necesario.

## Resolución

_Pendiente._

---

### Review (completar post-implementación)

**¿El supuesto era correcto?**
**¿Qué aprendimos?**
