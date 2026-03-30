---
title: "WhatsApp"
description: "Canal de WhatsApp para interaccion con Alizia fuera de la plataforma."
---

> Canal de WhatsApp para interaccion con Alizia fuera de la plataforma.

## Problema

<!-- TODO: pendiente de definicion con mas contexto -->

## Objetivos

<!-- TODO -->

## Alcance MVP

<!-- TODO -->

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Comportamiento | Definicion de que puede hacer Alizia via WhatsApp y sus limites |
| Conexion | Integracion tecnica con la API de WhatsApp |

## Decisiones tecnicas

- WhatsApp requiere una **capa de autenticación secundaria**: vincular número de teléfono con el usuario de la plataforma, y definir permisos de qué puede hacer desde el canal vs. qué requiere entrar a la plataforma.
- El canal se piensa como **cross-producto** — la experiencia de integración con WhatsApp aplica tanto a Alizia como a TUNI y futuros productos. Aprender a operar bien el canal acá nos da un impulso para toda la empresa.
- El comportamiento inicial apunta a **efecto wow + casos básicos**: el docente pregunta algo rápido, recibe un resumen, o dispara un proceso que queda listo en la plataforma. No se busca replicar toda la funcionalidad del producto en WhatsApp.

## Decisiones de cada cliente

> **Atención**
>
> - Pendiente definir el alcance funcional del canal

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Asistente IA](/epicas/asistente-ia/overview)** — El comportamiento del canal se basa en el asistente IA
