# Guidelines de documentacion de producto

Guia de estructura, convenciones y templates para documentar un producto digital. Basado en las practicas consolidadas del proyecto TUNI.

---

## Estructura general del sitio

La documentacion se organiza en 3 niveles:

```
docs/
├── index.md                    # Landing: vision del producto + tabla con Target Group	Needs	Product		Business Goal + mapa de epicas 
├── identity.md                 # Identidad del agente/personaje central (si aplica)
├── producto/
│   ├── roadmap.md              # Estado de epicas + sprint activo + criterios de priorizacion
│   └── metricas.md             # North star metric + framework de metricas en capas
├── epicas/
│   ├── {nombre-epica}/
│   │   ├── overview.md         # Vision general de la epica
│   │   ├── spec.md             # Especificacion funcional detallada
│   │   ├── historias.md        # Historias de usuario y tickets
│   │   ├── decisiones.md       # Decisiones de diseno/producto (opcional)
│   │   └── {subtema}.md        # Paginas especializadas segun la epica
│   └── ...
├── integraciones/
│   ├── overview.md             # Vision general de integraciones
│   └── {sistema}/
│       ├── overview.md
│       ├── spec.md
│       ├── doc-tecnico.md      # Documentacion tecnica de la integracion
│       └── historias.md
└── tracking.md                 # Plan de tracking de analytics (eventos, propiedades)
```

### Reglas de estructura

- Cada epica vive en su propia carpeta dentro de `epicas/`.
- Toda pagina nueva debe registrarse en el indice de navegacion (o tabla de contenidos del index).
- Los nombres de archivos usan `kebab-case` y siempre en espanol: `historias.md`, no `stories.md`.
- Cuando una epica crece, se permiten paginas adicionales con nombres descriptivos (ej: `prompts.md`, `knowledge-tracking.md`, `specs-actividades.md`).

---

## Tipos de pagina y sus templates

### 1. index.md — Landing del producto

Contenido obligatorio:
- **Descripcion del producto** (1-2 parrafos)
- **Tagline** o vision en una linea
- **Mapa de epicas** con descripcion corta y estado de cada una
- **Convenciones de documentacion** (tabla de nomenclatura de archivos)
- **Referencias rapidas** (links a Figma, repo, gestor de tickets)
- Fecha de ultima actualizacion

**Template:**

```markdown
# [Nombre del producto]

[Descripcion del producto en 1-2 parrafos.]

> [Tagline / vision en una linea.]

## Epicas

| Epica | Descripcion | Estado |
|-------|-------------|--------|
| **[Nombre]** | [Descripcion corta] | [Estado con emoji] |

## Convenciones de documentacion

| Archivo | Contenido |
|---------|-----------|
| `overview.md` | Vision general de la epica |
| `spec.md` | Especificacion funcional detallada |
| `historias.md` | Historias de usuario y tickets |
| `decisiones.md` | Decisiones de diseno/producto |

## Referencias rapidas

- **Figma:** [link]
- **Tickets:** [link]
- **Repositorio:** [link]

---
*Ultima actualizacion: [fecha]*
```

### Emojis de estado para epicas

| Emoji | Significado |
|-------|-------------|
| 🟢 | Lanzado / Mayormente lanzado |
| 🟡 | En desarrollo |
| 🟠 | Proximo (priorizado) |
| 🟣 | Horizonte (futuro) |

---

### 2. overview.md — Vision de la epica

Es la pagina de entrada a cada epica. Sigue una estructura consistente con estas secciones **en este orden**:

1. **Problema** — Que dolor resuelve esta epica (1-2 parrafos). Relacionado con index, product vision board (target, needs, etc)
2. **Objetivos** — Lista de 3-5 objetivos concretos.
3. **Alcance MVP** — Dividido en "Incluye" y "No incluye".
4. **Principios de diseno** — 2-4 principios que guian las decisiones de la epica.
5. **Sub-epicas** (si aplica) — Tabla con componentes y descripcion.
6. **Decisiones abiertas** — Preguntas pendientes de definicion. Marcadas con WARNING.
7. **Referencias** — Links a Figma, tickets, epicas relacionadas.

**Template:**

```markdown
# [Nombre de la epica]

> [Descripcion de una linea]

## Problema

[Que dolor del usuario resuelve esta epica. 1-2 parrafos.]

## Objetivos

- [Objetivo 1]
- [Objetivo 2]
- [Objetivo 3]

## Alcance MVP

### Incluye

- [Feature 1]
- [Feature 2]
- [Feature 3]

### No incluye

- [Feature fuera de scope] → ver [epica relacionada]
- [Feature fuera de scope]

## Principios de diseno

- **[Nombre del principio]:** [Explicacion breve]
- **[Nombre del principio]:** [Explicacion breve]

## Sub-epicas

| Componente | Descripcion |
|------------|-------------|
| [Nombre] | [Que hace] |

## Decisiones abiertas

> **ATENCION:** Los siguientes puntos estan pendientes de definicion:
> - [Pregunta 1]
> - [Pregunta 2]

## Referencias

### Figma

| Recurso | Link |
|---------|------|
| [Nombre] | [URL] |

### Tickets

| Ticket | Descripcion |
|--------|-------------|
| [ID] | [Titulo] |

### Epicas relacionadas

- **[Epica]** — [Relacion con esta epica]
```

**Lineamientos para overview:**
- Las decisiones resueltas se tachan con `~~texto~~` y se agrega la resolucion.
- Las decisiones abiertas son un bloque WARNING visible — no se esconden.
- "No incluye" siempre linkea a la epica que SI lo incluye.
- Los requerimientos no funcionales van despues de "Principios de diseno" si los hay.

---

### 3. spec.md — Especificacion funcional

Es el documento tecnico-funcional mas detallado de la epica. Estructura:

1. **Fuentes** — Tabla con links a Figma, FigJam, transcripciones, system prompts u otros insumos.
2. **Flujos principales** — Diagramas ASCII o descripciones paso a paso de los flujos core.
3. **Pantallas / Modulos** — Tabla mapeando cada pantalla/modulo con su descripcion y sub-epica.
4. **Componentes** — Detalle tecnico de los componentes principales (tool calls, APIs, prompts, etc.)
5. **Consideraciones tecnicas** — Matrices de decision, reglas de comportamiento, arquitectura.

**Template:**

```markdown
# Especificacion funcional — [Epica]

Para una vision general, ver [overview](./overview.md).

## Fuentes

| Recurso | Link |
|---------|------|
| [Nombre] | [URL] |

## Flujos principales

### [Nombre del flujo]

[Diagrama ASCII o descripcion paso a paso.]

```
[Diagrama ASCII del flujo]
```

### [Flujo secundario]

[Pasos numerados o diagrama.]

## Pantallas / Modulos

| Modulo | Descripcion | Sub-epica |
|--------|-------------|-----------|
| [Nombre] | [Que hace] | [A cual pertenece] |

## Componentes

### [Tipo de componente — ej: Tool Calls, APIs, Prompts]

| Nombre | Contexto | Descripcion |
|--------|----------|-------------|
| `[nombre]` | [Cuando se usa] | [Que hace] |

## Consideraciones tecnicas

### [Tema — ej: Matriz de momentos, Reglas de comportamiento]

| Criterio | Detalle |
|----------|---------|
| [Criterio] | [Explicacion] |
```

**Lineamientos para specs:**
- Usar diagramas ASCII para flujos (son portables, funcionan en cualquier renderer).
- Tablas > prosa para informacion estructurada (componentes, reglas, matrices).
- Cada regla de comportamiento critica va en un bloque de WARNING o NOTA.
- Las specs referencian al overview, nunca lo duplican.

---

### 4. historias.md — Historias de usuario y tickets

Consolida todas las historias de implementacion de una epica. Se agrupan por sub-epica o por tema.

#### Mapeo con Jira

Cada historia en la documentacion corresponde a una Historia (o Tarea) en Jira. Los campos del template se mapean 1:1 con los campos de Jira para que crear el ticket sea directo:

| Campo en docs | Campo en Jira | Tipo en Jira |
|---------------|---------------|--------------|
| Titulo del ticket | **Summary** | nativo |
| User story + Descripcion | **Description** | nativo (markdown) |
| Criterios de aceptacion | **Acceptance criteria** (`customfield_10070`) | rich text (ADF bullet list) |
| Detalles tecnicos | **Technical details** (`customfield_10072`) | rich text (ADF) |
| Link Figma | **Design** (`customfield_10071`) | URL |
| Casos de prueba | **Test cases** (`customfield_10085`) | rich text (ADF) |
| Prioridad | **Priority** | nativo |
| Asignado | **Assignee** | nativo |
| Epica padre | **Parent** (epic link) | nativo |
| Sprint | **Sprint** (`customfield_10020`) | ID numerico |

> **Regla clave:** La description en Jira solo contiene la user story y la descripcion funcional. Los criterios de aceptacion, detalles tecnicos y link de Figma van en sus custom fields separados — NO en la description.

#### Estructura de cada historia

```markdown
### [ID]: [Titulo del ticket]

**Epica:** [Nombre] / [Sub-epica] · **Prioridad:** [Alta/Media/Baja] · **Estado:** [Backlog/Todo/In Progress/QA/Done]

**Historia de usuario**

Como [rol], quiero [accion], para [beneficio].

**Descripcion**

[Detalle funcional del ticket. Incluir contexto, reglas de negocio, tablas de referencia si las hay.]

> En Jira: description (markdown). Solo la user story + descripcion funcional.

**Criterios de aceptacion**

- [ ] [Criterio verificable 1]
- [ ] [Criterio verificable 2]
- [ ] [Criterio verificable 3]

> En Jira: customfield_10070 — Acceptance criteria (ADF bullet list).

**Detalles tecnicos**

Backend:
- [Detalle backend 1]
- [Detalle backend 2]

Frontend:
- [Detalle frontend 1]

> En Jira: customfield_10072 — Technical details (ADF con headers + bullets).

**Figma:** [URL del diseno]

> En Jira: customfield_10071 — Design (URL).

**Metadata**

- Asignado: [nombre]
- Labels: [Frontend/Backend/UX-UI/AI]
- Epica padre: [ID - Nombre]
- Sprint: [nombre del sprint]
- Tickets relacionados: [IDs]
```

#### Lineamientos para historias

**Estructura del documento:**
- Las historias se agrupan por sub-epica con separadores (`---`).
- Una tabla resumen al inicio de cada grupo ayuda a la navegacion rapida:

```markdown
| Ticket | Titulo | Estado | Asignado |
|--------|--------|--------|----------|
| [ID] | [Titulo] | [Estado] | [Nombre] |
```

- Al cierre del documento, incluir un bloque con orden de prioridad sugerido para el sprint actual y el siguiente.

**Redaccion de campos:**
- La **description** solo contiene la user story ("Como... quiero... para...") + descripcion funcional. Sin criterios de aceptacion, sin detalles tecnicos, sin links de Figma.
- Los **criterios de aceptacion** se escriben como checkboxes (`- [ ]`). Cada criterio debe ser **verificable** — no ambiguo.
- Los **detalles tecnicos** se organizan por area (Backend / Frontend / AI) con sub-bullets. Solo incluir si hay informacion tecnica relevante.
- Los **eventos analiticos**, si los hay, van como seccion adicional al final de la historia.

**Tipos de ticket:**
- **Historia** — User story con todos los campos. Tipo default.
- **Tarea** — Trabajo general sin user story formal. La description es directa.
- **Error / Bug** — El titulo empieza con `[BUG]`. La description describe el problema actual vs el esperado.
- **Design** — Trabajo de diseno. Incluye link de Figma obligatorio.
- **QA** — Testing/calidad. Incluye test cases obligatorios.

**Estados validos:**

| Estado en docs | Estado en Jira | Significado |
|----------------|----------------|-------------|
| Backlog | Tareas por hacer | Pendiente, sin iniciar |
| In Progress | En curso | En desarrollo activo |
| Por subir | Por subir | Desarrollo terminado, pendiente PR/deploy |
| QA | Control de calidad | En testing |
| En revision | En revision | Code review |
| Done | Finalizada | Completado |
| Blocked | Blocked | Bloqueado por dependencia |
| Canceled | Cancelado | Descartado |

---

### 5. decisiones.md — Decisiones de diseno/producto

Documenta decisiones tomadas en reuniones o instancias de definicion. Estructura libre pero con estos elementos:

- **Fuente** al inicio (quien, cuando, donde se decidio).
- Cada decision como seccion con titulo claro.
- **Pendientes** al final marcados como WARNING.

```markdown
# Decisiones de diseno — [Epica]

> Fuente: reunion con [persona], [fecha].

## [Titulo de la decision]

- [Punto 1 de la decision]
- [Punto 2]

## [Otra decision]

[Detalle]

## Pendientes

> **ATENCION:** Los siguientes puntos estan abiertos y requieren definicion:
> - [Pendiente 1]
> - [Pendiente 2]
```

---

### 6. identity.md — Identidad del agente/personaje (si aplica)

Si el producto tiene un agente de IA, chatbot o personaje central, este documento es la **fuente de verdad** sobre su identidad. Estructura:

1. **Quien es** — Nombre, rol, plataforma. Por que ese nombre.
2. **Personalidad** — Tabla de rasgos centrales con manifestacion. "Lo que ES" y "Lo que NO ES".
3. **Voz y tono** — Registro linguistico, tono segun contexto (tabla), longitud de mensajes, uso de emojis.
4. **Principios de comportamiento** — Reglas inquebrantables (WARNING), adaptacion al perfil del usuario, gestion de errores.
5. **Comportamiento por modo/momento** — Desglose del comportamiento esperado en cada estado del producto.
6. **Limites** — Que puede y que NO puede hacer.
7. **Anti-patrones** — Tabla de cosas que nunca debe hacer con la razon.
8. **Uso de este documento** — Como lo usan los equipos de prompts, diseno, contenido y QA.

**Lineamiento clave:** Este documento prevalece ante cualquier conflicto con prompts individuales o specs de epicas.

---

### 7. roadmap.md — Estado del producto

Estructura:

1. **Norte de producto** — La metrica o vision que guia todas las priorizaciones.
2. **Resumen por epica** — Tabla con estado de cada epica.
3. **Estado del producto** — Agrupado por fase: Lanzado, En desarrollo, Proximo, Horizonte.
4. **Sprint activo** — Tabla de historias del sprint actual con ID, titulo, epica y prioridad.
5. **Criterio de priorizacion** — Tabla con los factores que se usan para priorizar.

---

### 8. metricas.md — Framework de metricas

Estructura en 3 niveles:

1. **North Star** — La metrica principal y por que se eligio.
2. **Nivel 1 — Metricas estrategicas** — Categorias macro (Alcance, Activacion, Engagement, Retencion, Negocio).
3. **Nivel 2 — Metricas especificas** — Metricas concretas por categoria.
4. **Nivel 3 — Eventos trackeables** — Eventos del producto que alimentan las metricas.

---

### 9. tracking.md — Plan de tracking de analytics

Estructura:

1. **Configuracion** — Token, inicializacion por plataforma, identificacion de usuarios.
2. **Naming convention** — Formato de nombres de eventos (ej: `{modulo}.{area}.{accion}`).
3. **Modulos y eventos** — Agrupados por modulo/feature, cada evento con sus propiedades en tabla.

---

## Convenciones de escritura

### Idioma y tono

- **Idioma:** Espanol. Usar el registro local del equipo (en TUNI: argentino con voseo).
- **Voz activa**, segunda persona.
- **Sentence case** para titulos (solo mayuscula la primera palabra).
- **Directo y conciso** — evitar prosa innecesaria. Preferir tablas y listas sobre parrafos.

### Formato

- **Negrita** para elementos de UI, nombres de features, y terminos clave.
- `Codigo` para nombres de archivos, comandos, paths, nombres de funciones/endpoints, tool calls.
- Links internos entre documentos siempre que se mencione otra epica o pagina.
- Tablas para informacion estructurada (componentes, reglas, decisiones, etc.)
- Diagramas ASCII para flujos.

### Nomenclatura de archivos

| Archivo | Contenido |
|---------|-----------|
| `overview.md` | Vision general de la epica o feature |
| `spec.md` | Especificacion funcional detallada |
| `historias.md` | Historias de usuario y tickets |
| `decisiones.md` | Decisiones de diseno/producto |
| `identity.md` | Identidad del agente/personaje central |

### Marcadores especiales

- **WARNING / ATENCION:** Para decisiones abiertas, reglas inquebrantables y pendientes.
- **NOTA:** Para aclaraciones tecnicas, contexto adicional o TODOs.
- `~~texto tachado~~` para decisiones que fueron resueltas (se mantiene visible con la resolucion al lado).

---

## Ciclo de vida de la documentacion

### Cuando crear

- **overview.md** — Apenas se define una nueva epica (aunque sea solo problema + objetivos).
- **spec.md** — Cuando hay flujos definidos y se va a empezar a construir.
- **historias.md** — Cuando se derivan tickets de implementacion.
- **decisiones.md** — Cuando hay una reunion de definicion con decisiones registrables.

### Cuando actualizar

- **roadmap.md** — Cada sprint o cuando cambie el estado de una epica.
- **overview.md** — Cuando se resuelvan decisiones abiertas o cambie el alcance.
- **historias.md** — Cuando cambien estados de tickets (Backlog → In Progress → Done).
- **identity.md** — Cuando haya cambios en el comportamiento del agente.

### Que NO documentar

- Conversaciones efimeras o contexto de sprint que no sea reutilizable.
- Implementacion tecnica de bajo nivel (eso va en el codigo o en docs de infra).
- Decisiones que aun no estan tomadas como si fueran hechos.

---

## Cross-linking entre documentos

### Reglas

- El **overview** de cada epica linkea a su spec, historias y decisiones.
- La **spec** linkea de vuelta al overview ("Para vision general, ver [overview](./overview.md)").
- El **index** linkea a todos los overviews.
- El **roadmap** linkea a cada overview.
- Cuando una epica menciona a otra en "No incluye", linkear a la epica correspondiente.
- Las **epicas relacionadas** se listan al final de overview y spec.

### Ejemplo de cross-links en un overview

```markdown
## Referencias

- [Especificacion funcional](./spec.md)
- [Historias de usuario](./historias.md)
- [Decisiones de diseno](./decisiones.md)

### Epicas relacionadas

- **[Clase](../clase/overview.md)** — Flujo de tutoria que consume datos de onboarding.
- **[Dashboard](../dashboard/overview.md)** — Punto de llegada post-onboarding.
```

---

## Checklist para nueva epica

Al crear documentacion para una nueva epica, verificar:

- [ ] Crear carpeta `epicas/{nombre-epica}/`
- [ ] Crear `overview.md` con: Problema, Objetivos, Alcance MVP, Principios de diseno
- [ ] Registrar la epica en `index.md` (tabla de epicas)
- [ ] Registrar la epica en `roadmap.md` (tabla de estados)
- [ ] Crear `spec.md` cuando haya flujos definidos
- [ ] Crear `historias.md` cuando se deriven tickets
- [ ] Crear `decisiones.md` si hubo reuniones de definicion
- [ ] Verificar cross-links con epicas relacionadas
- [ ] Agregar referencias Figma si existen
