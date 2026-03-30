---
title: "Roles y accesos"
description: "Autenticacion, roles, permisos y asignacion organizacional de usuarios."
---

> Autenticacion, roles, permisos y asignacion organizacional de usuarios.

## Problema

La plataforma opera con multiples roles (coordinador, docente, y potencialmente directivos) que tienen permisos distintos sobre los mismos documentos y cursos. Se necesita un sistema que controle quien puede crear, editar y visualizar cada recurso o informes.

## Objetivos

- Autenticar usuarios de forma segura
- Definir roles con permisos diferenciados (coordinador crea documentos, docente planifica clases)
- Asignar usuarios a instituciones, areas y cursos

## Alcance MVP

### Incluye

- Autenticacion de usuarios
- Roles de coordinador y docente con permisos diferenciados
- Asignacion de usuarios a instituciones y cursos

### No incluye

- Roles de directivos o supervisores → horizonte
- Gestion de multiples instituciones por usuario → por definir

## Principios de diseno

- **Rol define el flujo:** La experiencia del usuario cambia segun su rol desde el inicio.
- **Asignacion clara:** Cada usuario sabe a que cursos e instituciones tiene acceso.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Autenticacion | Login y gestion de sesion |
| Roles y permisos | Definicion de roles y que puede hacer cada uno |
| Asignacion organizacional | Vinculacion de usuarios a instituciones, areas y cursos |

## Decisiones de cada cliente

> **Atención**
>
> - Los roles adicionales a coordinador y docente dependen de cada provincia
> - El modelo de permisos sobre el documento de coordinacion (quien edita, quien solo visualiza) es decision de cada cliente

## Decisiones tecnicas

- Un usuario puede tener **múltiples roles dentro de una misma organización**. Un docente puede dar dos materias y coordinador de un área — no hay restricción. Idealmente la experiencia no necesita "Escoger un rol" para el usuario.
- En el MVP, si un usuario trabaja en **dos instituciones distintas**, tiene dos cuentas separadas (un usuario por organización). Soporte multi-organización por usuario es horizonte.
- En el MVP, la autenticación es **email + contraseña vía JWT**. Soporte para otros proveedores (Google Workspace del ministerio, cuentas institucionales) queda como horizonte.
- Los permisos sobre el documento de coordinación (quién edita, quién solo visualiza) son **configurables por organización**. No se hardcodea que "el coordinador edita y el docente solo ve" porque hay provincias donde el docente también interviene.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Onboarding](/epicas/onboarding/overview)** — Flujo post-autenticacion para nuevos usuarios
- **[Documento de coordinacion](/epicas/documento-de-coordinacion/overview)** — Permisos de edicion y visualizacion del documento
- **[Planificacion docente](/epicas/planificacion-docente/overview)** — Acceso del docente a sus cursos y clases
