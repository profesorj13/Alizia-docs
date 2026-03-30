---
title: "Integracion"
description: "Importacion de datos y configuracion de la estructura curricular de cada provincia."
---

> Importacion de datos y configuracion de la estructura curricular de cada provincia.

## Problema

Cada provincia tiene su propio diseño curricular, terminologia y estructura de conocimientos. El sistema necesita incorporar estos datos como base para que todo lo que Alizia genere este alineado con la realidad de cada jurisdiccion.

## Objetivos

- Importar diseños curriculares, NAPs y fuentes oficiales de cada provincia
- Modelar la estructura curricular provincial (areas, disciplinas, topicos, sub-topicos, actividades, tipos de contenidos a crear)
- Que estos datos sean la fuente de verdad para la generacion de documentos y las respuesta del asistente IA.
## Alcance MVP

### Incluye

- Importacion de diseño curricular y fuentes oficiales
- Configuracion de la estructura curricular (jerarquia de conocimientos, topicos, etc)
- Customizaciones por institución: Grillas horarias por institucion, alta de docentes, etc

### No incluye

- Gestion de usuarios e instituciones → ver [Roles y accesos](/epicas/roles-y-accesos/overview)
- Carga de datos del docente o alumnos → ver [Onboarding](/epicas/onboarding/overview)

** Aclaración: Si se incluye el impacto y presencia de esos datos por institución, no la carga.

## Principios de diseno

- **Provincial first:** Cada implementacion respeta la estructura y terminologia de la provincia.
- **Fuente de verdad unica:** Los datos importados alimentan toda la plataforma.

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| Importacion de datos | Carga de diseño curricular, NAPs, fuentes oficiales y grillas horarias |
| Estructura curricular | Modelado de la jerarquia de conocimientos segun la provincia |
| Actividades didacticas | Catalogo de actividades por momento de clase (apertura, desarrollo, cierre). Cada organizacion puede usar las recomendadas, quitar o sumar nuevas |

## Decisiones del cliente

> **Atención**
>
> - La granularidad de la estructura curricular varia (Neuquen usa conocimientos y saberes + categorias; otras provincias pueden diferir)

## Decisiones tecnicas

- La configuración de cada organización se almacena en un **JSON de configuración** a nivel organización — mismo patrón que usamos en TUNI. Este JSON contiene: nombres de niveles de tópicos, profundidad máxima permitida, feature flags (clases coordinadas, subida de fuentes propias, etc.) y cualquier parametrización provincial.
- Los tópicos se modelan en una **tabla única auto-referencial** (foreign key que apunta a sí misma). La profundidad de cada nodo se **pre-computa y almacena** para evitar recursiones costosas en queries. Si se mueve un tópico, se re-computa solo la rama afectada.
- Cada organización define la **profundidad máxima** de su jerarquía de tópicos y los **nombres por nivel** (ej: nivel 1 = "Conocimientos y saberes", nivel 2 = "Núcleos problemáticos", nivel 3 = "Categorías"). El frontend renderiza dinámicamente según esta configuración.
- El setup inicial de cada provincia (estructura curricular, grillas, docentes) se realiza **manualmente por el equipo de implementación** — no hay backoffice de auto-servicio en el MVP. Esto es deliberado: lo que vendemos es que hacemos el setup del diseño curricular.
- Las migraciones de base de datos se hacen **incrementalmente** a medida que se desarrollan las funcionalidades — no se crea el DER completo upfront. Lección aprendida de TUNI: un schema gigante genera redefiniciones constantes y deuda de mantenimiento.
- Un área puede contener **una o más disciplinas**. Si la provincia no organiza por áreas, el coordinador crea un documento con las materias que correspondan. No se fuerza la existencia de áreas como concepto obligatorio.
- Las **actividades didácticas** se organizan en 3 momentos fijos de clase: apertura, desarrollo y cierre. Cada momento tiene un catálogo de actividades configurable por organización. Apertura y cierre admiten **1 actividad**; desarrollo admite **1 a N** (configurable por org, default 3). Se provee un seed con actividades recomendadas que cada cliente puede ajustar.

## Referencias

- [Especificacion funcional](./spec) (pendiente)
- [Historias de usuario](./historias) (pendiente)

### Epicas relacionadas

- **[Documento de coordinacion](/epicas/documento-de-coordinacion/overview)** — Consume la estructura curricular para generar documentos
- **[Planificacion docente](/epicas/planificacion-docente/overview)** — Usa los datos importados como contexto para la planificacion
