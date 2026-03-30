---
title: "Especificación funcional — Inclusión"
description: "Flujos de usuario, requerimientos funcionales, modelo de datos y roadmap del módulo de inclusión."
---

> Flujos de usuario, requerimientos funcionales y consideraciones técnicas del módulo de inclusión.

## Fuentes

| Documento | Ubicación | Contenido |
|-----------|-----------|-----------|
| Programa de Inclusión con Dispositivos Adaptados | `inputs/Programa de Inclusión...v2.md` | Documento gubernamental: marco legal, perfiles, pilares, integración ministerial |
| Kit DEA | `inputs/Listado de productos Valija 2026 - Kit DEA.csv` | Catálogo de 26 items para DEA |
| Valija Discapacidad | `inputs/Listado de productos Valija 2026 - Valija Discapacidad.csv` | Catálogo de 14 items para discapacidad |
| Matriz de Necesidades | `inputs/Listado de productos Valija 2026 - Matriz Necesidades.csv` | Mapeo de 40+ productos a perfiles y necesidades |

## Los cuatro pilares del sistema

El documento gubernamental define cuatro pilares que estructuran la solución completa:

| Pilar | Descripción | Rol de Alizia |
|-------|-------------|---------------|
| **Valija inclusiva** | Kit físico con dispositivos adaptativos en 3 rampas | Alizia guía el uso de cada dispositivo |
| **Capacitación docente** | Formación en uso pedagógico, estrategias de participación, diseño accesible | Alizia complementa la capacitación con asistencia en el aula |
| **Plataforma digital** | Registro de uso, gestión de activos, contenidos, marketplace | Alizia es el punto de entrada a la plataforma |
| **IA pedagógica** | Asistencia, recomendación, seguimiento | Alizia misma |

## Flujos de usuario

### Flujo 1: Planificación completa (happy path)

```
Docente abre Alizia → Módulo Inclusión → "Planificar clase"
  │
  ├─ Alizia: "¡Hola! ¿Con qué trabajamos hoy?"
  │  Docente: "Prácticas del lenguaje, dictado de texto, 10 min, individual"
  │
  ├─ Alizia: "¡Genial! ¿Qué materiales vas a usar?"
  │  Docente: "Lápiz y cuaderno"
  │
  ├─ Alizia: "¿Para qué alumno necesitás adaptar?"
  │  → Muestra lista de alumnos con fichas de inclusión precargadas
  │  Docente selecciona: "Tomás"
  │
  ├─ Alizia muestra ficha: "Tomás — Dificultades en motricidad fina,
  │  debilidades musculares en la mano, retrasos madurativos"
  │
  ├─ Alizia: "Te recomiendo el ADAPTADOR DE ESCRITURA (Pinza de escritura),
  │  un recurso de la Rampa Didáctico-Pedagógica, que a tomi le va a ayudar mucho."
  │
  │  Porque:
  │  — Permite participar de la actividad sin restricción
  │  — Reduce frustración
  │  — Da autonomía inmediata
  │  — Se integra fácilmente al trabajo grupal
  │
  └─ Docente: "Dale, lo uso" o abandona chat → Alizia registra uso planificado
```

### Flujo 2: Escaneo de QR

```
Docente escanea QR del dispositivo con cámara nativa
  │
  ├─ Se abre link en navegador → Alizia
  │
  ├─ Alizia muestra ficha del dispositivo:
  │  — Nombre, imagen, descripción
  │  — Para qué sirve
  │  — Cómo instalarlo/usarlo
  │  — En qué actividades es útil
  │  — Para qué tipo de necesidad
  │
  ├─ Botones: [Planificar uso] [Buscar otra herramienta] [Volver]
  │
  └─ Si toca "Planificar uso" → entra al flujo de planificación
```

### Flujo 3: Asistencia en clase

```
Docente en el aula → Abre Alizia → "Necesito ayuda ahora"
  │
  ├─ Alizia: "Contame qué está pasando"
  │  Docente: "El alumno no puede usar la tijera con la mano izquierda"
  │
  ├─ Alizia: "Te recomiendo las TIJERAS ADAPTADAS de la Rampa
  │  Didáctico-Pedagógica. Tienen reapertura automática y
  │  funcionan para zurdos o estudiantes con movilidad reducida."
  │
  └─ Muestra ficha + cómo usarla
```

### Flujo 4: Onboarding de valija

```
Docente recibe valija por primera vez → Abre Alizia → "Conocer la valija"
  │
  ├─ Alizia muestra 3 cards de rampas:
  │  [Rampa Digital] [Rampa Didáctico-Pedagógica] [Rampa Autorregulación]
  │
  ├─ Docente toca "Rampa Digital" →
  │  — Descripción de la rampa
  │  — Lista de dispositivos con imagen y mini-descripción
  │  — Toca un dispositivo → ficha completa
  │
  └─ Puede navegar entre rampas o hacer preguntas a Alizia
```

### Flujo 5: Post-actividad (feedback)

```
Después de la clase → Alizia pregunta: "¿Cómo le fue a Tomás con el adaptador?"
  │
  ├─ Docente: "Le costó al principio pero después pudo escribir solo" o "Al final no lo usé"
  │
  ├─ Alizia registra feedback en la ficha del alumno
  │  Actualiza historial de uso del dispositivo
  │
  └─ Alizia: "La próxima vez te sugiero que le des unos minutos
     de práctica antes del dictado para que se acostumbre."
```

## Requerimientos funcionales

### RF01: Módulo de inclusión en Alizia

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF01.1 | Sección "Inclusión" visible desde la home de Alizia | Alta |
| RF01.2 | Botón de acceso al módulo desde el módulo de planificación existente | Alta |
| RF01.3 | Responsive mobile-first (uso principal desde celular en el aula) | Alta |

### RF02: Onboarding de valija

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF02.1 | Pantalla con 3 cards de rampas (Digital, Didáctico-Pedagógica, Autorregulación Sensorial) | Alta |
| RF02.2 | Al tocar una rampa: descripción + listado de dispositivos | Alta |
| RF02.3 | Ficha de cada dispositivo: nombre, imagen, descripción, uso, para qué tipo de necesidad | Alta |
| RF02.4 | Videos explicativos por rampa | Baja (futuro) |

### RF03: Escaneo de QR

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF03.1 | Cada dispositivo tiene un QR único que abre un deep link a Alizia | Alta |
| RF03.2 | El link lleva directamente a la ficha del dispositivo (navegador) | Alta |
| RF03.3 | Desde la ficha, CTA para "Planificar uso" o "Buscar otra herramienta" | Alta |

### RF04: Modo planificador

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF04.1 | Conversación guiada para relevar actividad (asignatura, objetivo, dinámica, duración, materiales) | Alta |
| RF04.2 | Selección de alumno desde fichas precargadas | Alta |
| RF04.3 | Visualización de ficha del alumno con condiciones de inclusión | Alta |
| RF04.4 | Si alumno nuevo: formulario de relevamiento de necesidad (ver RF06) | Alta |
| RF04.5 | Output: recomendación de dispositivo con justificación pedagógica | Alta |
| RF04.6 | Output: ficha de uso del producto recomendado | Alta |
| RF04.7 | Formato conversacional (chat con Alizia) | Alta |

### RF05: Asistencia en clase

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF05.1 | Chat rápido con Alizia para resolver dudas sobre dispositivos | Alta |
| RF05.2 | Recomendación directa basada en situación descrita | Alta |
| RF05.3 | Input por texto | Alta |
| RF05.4 | Input por voz (speech-to-text) | Media (a desarrollar) |

### RF06: Relevamiento de necesidad del alumno

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF06.1 | Pregunta: ¿La condición es transitoria o permanente? | Alta |
| RF06.2 | Checklist no patologizante: | Alta |
|  | — Tiene dificultad para mover o controlar sus manos o brazos | |
|  | — Tiene dificultad para comunicarse o expresar respuestas | |
|  | — Tiene dificultad para mantener la atención o regular emociones | |
|  | — Tiene dificultad para acceder a la tecnología digital | |
|  | — Tiene varias de estas dificultades | |
|  | — No estoy seguro / quiero explorar opciones | |
| RF06.3 | Las respuestas se guardan en la ficha del alumno | Alta |

### RF07: Catálogo de dispositivos

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF07.1 | Base de datos de todos los dispositivos: nombre, descripción, imagen, rampa, necesidad, uso | Alta |
| RF07.2 | Cada dispositivo vinculado a su QR único | Alta |
| RF07.3 | Búsqueda y filtrado de dispositivos | Media |

### RF08: Feedback post-actividad

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF08.1 | Alizia pregunta cómo le fue después de una actividad planificada | Media |
| RF08.2 | El feedback se registra en la ficha del alumno | Media |
| RF08.3 | El feedback alimenta futuras recomendaciones | Baja (futuro) |

### RF09: Integración con planificación existente

| ID | Requerimiento | Prioridad |
|----|---------------|-----------|
| RF09.1 | Desde el módulo de planificación, botón "Adaptar para inclusión" | Alta |
| RF09.2 | Si Alizia detecta alumnos con ficha de inclusión, sugerir proactivamente | Baja (futuro) |

## Modelo de datos

```
Dispositivo {
  id: UUID
  nombre: string              // "Pinza de escritura"
  descripcion: string
  descripcion_corta: string   // Para cards
  imagen_url: string
  rampa: enum [DIGITAL, DIDACTICO_PEDAGOGICA, AUTORREGULACION_SENSORIAL]
  qr_code: string             // Código QR único
  necesidades_target: string[] // ["motricidad_fina", "escritura"]
  como_usar: string
  recomendaciones: string     // Tips pedagógicos
  fundamentacion: string      // Por qué funciona
}

FichaInclusionAlumno {
  id: UUID
  alumno_id: UUID             // FK al alumno existente
  condicion_transitoria: boolean
  dificultades: enum[] [
    MOTRICIDAD_MANOS_BRAZOS,
    COMUNICACION_EXPRESION,
    ATENCION_REGULACION_EMOCIONAL,
    ACCESO_TECNOLOGIA_DIGITAL,
    MULTIPLES,
    SIN_DEFINIR
  ]
  descripcion_libre: string   // Notas del docente
  historial_uso: RegistroUso[]
  created_at: datetime
  updated_at: datetime
}

RegistroUso {
  id: UUID
  alumno_id: UUID
  dispositivo_id: UUID
  actividad_descripcion: string
  asignatura: string
  fecha: datetime
  feedback_docente: string
  resultado: enum [POSITIVO, NEUTRO, NECESITA_AJUSTE]
}

PlanificacionInclusion {
  id: UUID
  docente_id: UUID
  alumno_id: UUID
  asignatura: string
  objetivo_clase: string
  dinamica: string
  duracion: string
  materiales: string
  dispositivo_recomendado_id: UUID
  justificacion: string
  fecha_planificada: datetime
  feedback: string?
  created_at: datetime
}
```

## Lógica de recomendación

### MVP

La recomendación se basa en **prompt engineering**:
1. Alizia recibe en su contexto la descripción completa de todos los dispositivos, rampas y su fundamentación pedagógica
2. Con la información de la actividad + necesidad del alumno, la IA sugiere el dispositivo más adecuado
3. La IA usa la fundamentación pedagógica de cada dispositivo para justificar la recomendación

### Futuro

- Matriz codificada con reglas explícitas como fallback
- IA + matriz como sistema híbrido
- Feedback loop de docentes alimenta la matriz

## Consideraciones técnicas

### Integración con Alizia existente

- El módulo se integra como **sección dentro de Alizia**, no como app separada
- Acceso desde: (1) Home de Alizia, (2) Módulo de planificación (botón "Adaptar para inclusión"), (3) Deep link vía QR
- Reutiliza el sistema de alumnos existente, extendiéndolo con la ficha de inclusión
- Reutiliza el motor de chat/IA existente, agregando contexto de dispositivos y rampas

### Arquitectura QR

- URL tipo: `https://alizia.educabot.com/inclusion/dispositivo/{id}`
- Cámara nativa del celular abre el link
- No requiere app nativa ni escáner especial
- Ruta **pública** (no requiere login) para acceso inmediato

### Mobile-first

- Uso principal: celular en el aula
- Planificación: puede hacerse desde computadora
- La demo se muestra 100% desde celular

### Speech-to-text (futuro)

- Permitirá que el docente hable con Alizia por audio
- El sistema transcribe y procesa como texto

## Roadmap por fases

### Fase 0: Demo

- Entrada al módulo de inclusión
- Onboarding de valija (3 cards + fichas)
- Modo planificador (conversación guiada)
- Escaneo QR → ficha de dispositivo
- 3 alumnos precargados
- Mobile-first

### Fase 1: MVP completo

- Todos los dispositivos con ficha completa
- Formulario de relevamiento de necesidad
- Persistencia de fichas de inclusión
- Asistencia en clase (chat rápido)
- Registro de uso de dispositivos

### Fase 2: Inteligencia y feedback

- Feedback post-actividad
- Historial de uso por alumno
- Recomendaciones mejoradas basadas en historial
- Speech-to-text
- Videos en onboarding de rampas

### Fase 3: Datos y escala

- Dashboard de métricas para ministerio (trazabilidad, uso, impacto)
- Red de experiencias colaborativas entre docentes
- Integración proactiva: Alizia sugiere adaptar automáticamente si detecta alumnos con inclusión

## Referencias

- [Overview del módulo](./overview)
- [Valija inclusiva](./valija)

---
*Última actualización: 2026-03-27*
