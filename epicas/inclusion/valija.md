---
title: "Valija inclusiva"
description: "Kit físico de dispositivos adaptativos organizados en tres rampas temáticas para eliminar barreras de aprendizaje."
---

> Kit físico de dispositivos adaptativos organizados en tres rampas temáticas para eliminar barreras de aprendizaje en el aula.

## Qué es la valija inclusiva

Cada institución educativa recibe una **Valija Inclusiva**: un kit de apoyo a la inclusión educativa con equipamiento y materiales que permiten a todos los estudiantes — en especial a aquellos con discapacidad o necesidades específicas de aprendizaje — participar plenamente en las actividades del aula.

La valija incluye:
- Materiales pedagógicos inclusivos
- Herramientas tecnológicas y no tecnológicas
- Recursos para acompañar la diversidad en el aprendizaje
- Guías de uso pedagógico para docentes

Cada dispositivo cuenta con un **código QR** que permite identificarlo, registrar su uso y acceder a su ficha directamente desde Alizia.

## Las tres rampas

Los dispositivos se organizan en tres rampas temáticas según el tipo de barrera que abordan.

### Rampa Digital

Herramientas tecnológicas para alumnos con limitaciones motoras, sensoriales o de acceso digital.

| Dispositivo | Cantidad | Descripción | Necesidad que atiende |
|-------------|----------|-------------|----------------------|
| **Tablet 10" Android** | x3 | 8GB RAM, 128GB | Acceso digital general |
| **Auriculares con micrófono** | x3 | Aislamiento de ruido, comando de voz | Acceso digital, concentración |
| **Mouse trackball** | x1 | Control motor alternativo. Compatible con contactores para clic | Motricidad, movilidad reducida |
| **Teclado CLEVY** | x1 | Letras grandes, colores diferenciados por grupos de teclas | Motricidad, dificultad visual/cognitiva |
| **Stickers contraste teclado** | x20 | Teclas grandes y colores contrastantes | Dificultad visual |
| **Pulsador botón USB** | x1 | Alternativa a teclado/ratón, activación por presión | Motricidad severa |
| **Soporte flexible celular/tablet** | x1 | Brazo articulado para posicionar dispositivo | Movilidad reducida |

### Rampa Didáctico-Pedagógica

Recursos de apoyo a la lectura, escritura y motricidad fina.

| Dispositivo | Cantidad | Descripción | Necesidad que atiende |
|-------------|----------|-------------|----------------------|
| **Pen reader** | x1 | Escanea texto y lo lee en voz alta | Lectura, comprensión |
| **Regla lupa** | x2 | Lupa central que destaca una línea de texto | Dificultad visual, lectura |
| **Regla de lectura con ventana** | x2 | Mantiene atención en una línea, reduce distracciones | Atención, dificultad cognitiva |
| **Finger focus** | x2 | Mejora autonomía y fluidez lectora | Dificultad aprendizaje/cognitiva |
| **Tijeras adaptadas** | x1 | Reapertura automática, para zurdos o movilidad reducida | Motricidad, zurdos |
| **Pinzas de escritura** | x3 | Postura correcta de dedos para sostener lápiz | Motricidad fina, dispraxia |

### Rampa de Autorregulación Sensorial

Herramientas para regulación emocional, concentración y descarga motora.

| Dispositivo | Cantidad | Descripción | Necesidad que atiende |
|-------------|----------|-------------|----------------------|
| **Elástico para silla** | x1 | Libera energía de forma controlada sin interrumpir | Concentración, hiperactividad |
| **Patas de silla (sopapas)** | x4 | Estímulo sensorial controlado, reduce inquietud | Autorregulación sensorial |
| **Time timer** | x1 | Referencia visual clara del tiempo para actividades | Ansiedad, concentración |
| **Pelota antiestrés gel** | x1 | Descarga sensorial, alivia estrés y ansiedad | Regulación emocional |
| **Auriculares cancelación ruido** | x1 | Reduce sobrecarga sensorial sin aislar del grupo | Sensibilidad auditiva, concentración |

## Kits disponibles

Existen dos configuraciones de kit según el alcance:

| Kit | Cantidad de items | Perfiles principales |
|-----|-------------------|---------------------|
| **Kit DEA** | 26 items | DEA (dislexia, disgrafía, discalculia), TDAH, motricidad fina |
| **Valija Discapacidad** | 14 items | Discapacidad motora, visual, auditiva, intelectual, TEA, altas necesidades de apoyo |

Los catálogos detallados están disponibles en `inputs/` como archivos CSV.

## Matriz de necesidades

La relación entre necesidades del alumno y dispositivos recomendados se estructura así:

| Necesidad | Escritura | Lectura | Digital | Recorte | Regulación |
|-----------|-----------|---------|---------|---------|------------|
| **Motricidad fina** | Pinza escritura | — | Trackball | Tijeras | — |
| **Movilidad reducida manos** | Pinza escritura | Finger focus | Pulsador | Tijeras | — |
| **Dificultad visual** | — | Regla lupa | Stickers teclado | — | — |
| **Atención/concentración** | — | Regla ventana | — | — | Time timer |
| **Regulación sensorial** | Pelota antiestrés | — | Auric. cancel. | — | Elástico silla |
| **Acceso tecnología** | — | Pen reader | Teclado CLEVY | — | — |
| **Comunicación** | — | — | Pulsador botón | — | — |

> **Atención**
>
> Esta matriz es una guía. En el MVP, la recomendación se basa en prompt engineering: Alizia recibe la descripción de todos los dispositivos y cruza actividad + necesidad para recomendar. En versiones futuras se implementará una matriz codificada como fallback + IA como capa inteligente.

## Sistema QR

Cada dispositivo físico tiene un QR que codifica una URL tipo:

```
https://alizia.educabot.com/inclusion/dispositivo/{id}
```

- La cámara nativa del celular abre el link en el navegador
- No requiere app nativa ni escáner especial
- La ruta es **pública** (no requiere login) para acceso inmediato
- Desde la ficha, el docente puede "Planificar uso" o "Buscar otra herramienta"

## Perfiles educativos atendidos

Los dispositivos de la valija cubren los perfiles identificados por el Ministerio de Educación de la Nación en articulación con UNICEF:

- **DEA** — dislexia, disgrafía, disortografía, discalculia
- **Discapacidad intelectual**
- **TEA** — trastorno del espectro autista
- **Altas capacidades**
- **Altas necesidades de apoyo** — dos o más discapacidades asociadas
- **Discapacidad visual**
- **Discapacidad auditiva**
- **TDAH** — trastorno por déficit de atención con o sin hiperactividad

## Referencias

- [Overview del módulo de inclusión](./overview)
- [Especificación funcional](./spec)
- Catálogos detallados: `inputs/Listado de productos Valija 2026 - Kit DEA.csv`, `inputs/Listado de productos Valija 2026 - Valija Discapacidad.csv`
- Matriz completa: `inputs/Listado de productos Valija 2026 - Matriz Necesidades.csv`

---
*Última actualización: 2026-03-27*
