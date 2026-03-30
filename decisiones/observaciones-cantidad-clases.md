---
title: Observaciones al modificar cantidad de clases
description: ¿Le pedimos al coordinador una justificación u observaciones cuando ajusta la cantidad de clases?
---

**Fecha:** 2026-03-30
**Módulo:** planificación
**Urgencia:** no bloquea pero conviene definir

---

## Contexto

Cuando el coordinador recibe el cronograma precalculado (fechas, feriados, cantidad de clases por materia), puede ajustar manualmente la cantidad de clases. La pregunta es si ese ajuste requiere algún tipo de registro o justificación.

El caso frecuente: un colegio tiene jornadas institucionales, feriados locales o eventos que reducen la cantidad de clases reales de una materia. El coordinador necesita poder ajustar ese número.

## Alternativas

| Opción | Pros | Contras |
|--------|------|---------|
| **A. Campo "Observaciones" opcional** — texto libre que el coordinador puede llenar o dejar vacío | Simple (un string más en la tabla). Permite trackear motivos sin fricción. No bloquea al usuario | No garantiza que se llene. Datos inconsistentes |
| **B. Sin justificación** — solo se guarda el número modificado | Mínima fricción. Más rápido de implementar | Perdemos contexto del por qué. Difícil analizar patrones |
| **C. Justificación obligatoria** | Datos completos. Útil para auditoría | Agrega fricción innecesaria en MVP |

## Supuestos clave

1. Los coordinadores van a modificar la cantidad de clases con relativa frecuencia (feriados, jornadas institucionales, etc.)
2. Un campo opcional es suficiente para captar los casos donde sí hay una razón relevante
3. Con datos de uso real podemos decidir después si conviene hacer algo más sofisticado

## Dependencias

- Épica: `documento-de-coordinacion` — vista de cronograma/timeline
- Modelo de datos: columna adicional en la tabla de instancia del documento de coordinación

## Notas de reunión — Planning Alizia 30/03/2026

**José** planteó la pregunta al discutir la experiencia del coordinador ajustando el timeline: *"¿Queremos que acá el coordinador ponga una justificación? ¿Cómo queremos que sea la experiencia?"*

**Juan** dijo que no le pediría justificación obligatoria — *"si te voy a pedir justificación directamente te agarre"*. Prefiere que la fuente de modificación sea el cronograma del colegio, y si se pide algo, que sea simple.

**Sebastián** propuso un campo "observaciones" opcional: *"Podés poner un coso que diga observaciones, se guarda como string en la tabla, una columna más y listo. Pueden ponerlo vacío, lo pones como opcional. No creo que restaría de alguna manera."*

**Juan** coincidió: *"Si hay algo simple le podemos preguntar, no problema, para tener trackeo y después decir 'che mirá estamos teniendo un montón de veces este caso'."*

**Consenso general:** inclinación hacia la opción A, pero sin definición final. Juan lo anotó como pendiente que *"no limita el desarrollo de lo más mínimo"*.

## Resolución

_Pendiente._

---

### Review (completar post-implementación)

**¿El supuesto era correcto?**
**¿Qué aprendimos?**
