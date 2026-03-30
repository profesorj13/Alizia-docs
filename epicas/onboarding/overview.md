---
title: "Onboarding"
description: "Carga de datos iniciales y product tour para nuevos usuarios."
---

> Carga de datos iniciales y product tour para nuevos usuarios.

## Problema

Un usuario nuevo necesita completar su perfil y entender la plataforma antes de ser productivo. Sin un flujo guiado, el tiempo hasta el primer uso real es alto.

## Objetivos

- Capturar los datos necesarios del usuario al primer ingreso
- Guiar al usuario por las funcionalidades clave segun su rol

## Alcance MVP

### Incluye

- Product tour contextual segun rol (coordinador o docente)
- Carga de datos del perfil del usuario al primer login (disciplinas, experiencia, etc.)

### No incluye

- Configuracion de institucion o estructura curricular → ver [Integracion](/epicas/integracion/overview)
- Alta de usuarios → ver [Roles y accesos](/epicas/roles-y-accesos/overview). La creacion de cuentas es **manual** (desde una lista de usuarios provista por la institucion). El onboarding es lo que ocurre despues del primer login, no la creacion de la cuenta.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Datos | Formulario de carga de informacion del usuario al primer ingreso |
| Product Tour | Recorrido guiado por la plataforma adaptado al rol del usuario |

## Decisiones de cada cliente

> **Atención**
>
> - Los datos requeridos en el onboarding pueden variar por provincia
> - El contenido del product tour depende de las funcionalidades habilitadas para cada cliente

## Decisiones tecnicas

- El onboarding se dispara **post-autenticación al primer ingreso**. Los datos de la institución y la estructura curricular ya están cargados vía Integración — el onboarding solo captura datos del usuario, no de la organización.
- Los datos requeridos se definen como **configuración por organización** (mismo JSON de config). Una provincia puede pedir disciplinas y experiencia docente; otra puede no pedir nada adicional al perfil básico.
- El product tour se adapta al **rol y a los feature flags activos** de la organización. Si una org no tiene habilitado contenido, el tour no muestra esa sección.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Roles y accesos](/epicas/roles-y-accesos/overview)** — Define el rol que determina el flujo de onboarding
- **[Integracion](/epicas/integracion/overview)** — Los datos de institucion ya estan cargados cuando el usuario hace onboarding
