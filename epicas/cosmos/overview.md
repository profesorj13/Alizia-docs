---
title: "Cosmos"
description: "Personalización de la plataforma por cliente: identidad visual, funcionalidades y módulos habilitados."
---

> Personalización de la plataforma por cliente: identidad visual, funcionalidades y módulos habilitados.

## Problema

Cada ministerio provincial tiene su propia identidad, nomenclatura, estructura curricular y prioridades. Un sistema one-size-fits-all genera fricción y rechazo. Alizia necesita sentirse "propia" de cada cliente.

## Objetivos

- Permitir que cada organización tenga su identidad visual (colores, logos, nombre de la plataforma)
- Habilitar o deshabilitar funcionalidades y [módulos](/producto/modularizacion) por cliente
- Adaptar la nomenclatura del sistema a los términos de cada provincia
- Configurar el comportamiento del asistente IA según el contexto del cliente

## Alcance MVP

### Incluye

- Identidad visual por organización (logo, colores, nombre)
- Feature flags para módulos y funcionalidades
- Nomenclatura configurable (ej: "itinerario del área" vs "documento de coordinación")
- Configuración de tipos de recurso, actividades y secciones de documentos por organización
- Prompts y JSON Schemas por organización para las generaciones de IA

### No incluye

- Panel de autogestión para el cliente → el equipo de Alizia configura manualmente
- Marketplace de módulos de terceros → horizonte

## Principios de diseño

- **Configuración, no código:** Los cambios por cliente se resuelven con configuración (JSON, feature flags), no con branches o deploys separados.
- **Defaults sensatos:** Una organización nueva arranca con una configuración base funcional.
- **El cliente se ve reflejado:** Colores, logos y terminología deben hacer que la plataforma se sienta propia del ministerio.

## Sub-épicas

| Componente | Descripción |
|------------|-------------|
| Identidad visual | Colores, logos y nombre de la plataforma por organización |
| Feature flags | Habilitación de módulos y funcionalidades por cliente |
| Nomenclatura | Términos configurables (nombres de documentos, niveles curriculares) |
| Configuración de IA | Prompts, JSON Schemas y comportamiento del asistente por organización |

## Decisiones técnicas

- La configuración por organización se almacena en **JSON en la tabla de organizaciones**. Mismo patrón que TUNI.
- Los feature flags son **binarios por módulo** en el MVP. No hay niveles intermedios.
- Cada tipo de recurso, tipo de actividad y sección de documento tiene un **prompt + JSON Schema por organización**, lo que permite customización sin cambios de código.

## Referencias

- [Especificación funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Épicas relacionadas

- **[Modularización](/producto/modularizacion)** — Cosmos gestiona qué módulos están activos por cliente
- **[Asistente IA](/epicas/asistente-ia/overview)** — El comportamiento del asistente se configura por organización
- **[Integración](/epicas/integracion/overview)** — La estructura curricular importada define la nomenclatura base

---
*Última actualización: 2026-03-27*
