# GUÍA DE ESTILO — SÍNTESIS

## Principios Rectores de Prosa

### 1. Minimalismo Semántico

- **Preferencia:** Palabras precisas, no evocativas
- **Evitar:** Adjetivos que añadan interpretación
- **Objetivo:** El lector infiere emoción de estructura, no de vocabulario

**Ejemplo incorrecto:**
> Soren miró con horror la terminal, sintiéndose profundamente solo y desconectado del mundo que lo rodeaba.

**Ejemplo correcto:**
> Soren miró la terminal. Parpadeaba.

### 2. Distancia Narrativa Controlada

La narración mantiene proximidad a los personajes pero **nunca entra en dramatización emocional**.

- **Free indirect discourse:** sí
- **Internal monologue denso:** no
- **Descripción de acción interior:** sí, pero minimalista

**Ejemplo incorrecto:**
> El corazón de Soren latía frenéticamente mientras comprendía la horrible verdad que le destruiría para siempre.

**Ejemplo correcto:**
> Soren comprendió. Su cuerpo continuó trabajando.

### 3. Tiempo y Ritmo

- **Presente de narración:** preferible para mantener frialdad
- **Alternancia pasado:** solo para establecer contexto
- **Duración de escenas:** proporcional a su importancia epis­temológica, no emocional

### 4. Diálogos

- **Directo:** Mínimo
- **Indirecto:** Preferible (preserva distancia)
- **Sin marcadores emocionales:** No "susurró", "gritó", "suplicó"
- **Solo:** "dijo", "preguntó", "respondió"

**Ejemplo:**
```
Soren preguntó por el significado del cierre.
Su colega respondió que el problema ya estaba resuelto.
```

---

## Formato de SÍNTESIS en Texto

### Estructura

```
[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

CONSULTA: [texto de consulta]

RESPUESTA:
[contenido de respuesta]

[FIN DE TRANSMISIÓN]
```

### Integración en Narrativa

Los outputs de SÍNTESIS aparecen como **bloques discretos** dentro de las escenas:

```
Soren escribió la consulta y presionó envío.

[SÍNTESIS v.2649.07 | PROTOCOLO ACTIVO]

CONSULTA: ¿Estado del log del evento N-04B-771?

RESPUESTA:
Compresión actual: 87%
[...]

[FIN DE TRANSMISIÓN]

Su pantalla cambió. Volvió a mirar la línea de compresión.
```

### Características

- **Monoespaciado:** (usar formato de código o preformatted text)
- **Perfección sintáctica absoluta**
- **Cero emocionalidad**
- **Cero interpretación de intención humana**

---

## Punto de Vista y Perspectiva

### Para Escenas de Soren
- Proximidad cercana a su consciencia
- Acceso a su proceso deductivo
- Sin acceso a sus emociones (solo observación de cuerpo)
- El lector deduce su estado emocional de sus acciones

### Para Escenas de Kael
- Proximidad cercana a su experiencia
- Énfasis en comprensión/incomprensión progresiva
- Acceso a sus confusiones conceptuales
- Poco acceso a su "intencionalidad criminal" (porque no existe)

### Para Escenas de Otros Personajes
- Distancia máxima
- Observación externa
- Nunca interior emocional

---

## Tratamiento de Conceptos Clave

### "Irreversibilidad"
- Nunca nominada directamente al inicio
- Emergente como comprensión progresiva
- Cuando aparece el concepto, emerge de acciones/observaciones
- Nunca explicado por la narración

### "Significado vs. Verdad"
- Esta tensión es el núcleo de la novela
- Nunca debe ser nominada explícitamente como concepto narrativo
- Debe ser observable en la fricción entre SÍNTESIS y Soren

### "Privacidad Absoluta"
- Tratada como restricción técnica, no como concepto político
- Las implicaciones emergen del conflicto operativo

---

## Elementos Prohibidos

- ❌ Musicality de prosa (evitar rimas, ritmos obvios)
- ❌ Descripciones extensas de naturaleza/arquitectura
- ❌ Monólogos interiores intrincados
- ❌ Diálogos que expliquen la tesis
- ❌ Metáforas que comenten la acción
- ❌ Presencia atmosférica de la IA (solo outputs formateados)
- ❌ Cambios de perspectiva dentro de un párrafo
- ❌ Dramatización emocional

---

## Elementos Requeridos

- ✓ Precisión de detalles técnicos/administrativos
- ✓ Coherencia lógica de acciones
- ✓ Alternancia clara de puntos de vista
- ✓ Outputs de SÍNTESIS formateados correctamente
- ✓ Distancia narrativa controlada
- ✓ Emoción inferida de estructura

---

## Tipografía y Formato

### Para Markdown (.md)

- **Títulos de capítulos:** `# CAPÍTULO X: Título`
- **Separaciones de escena:** Tres espacios en blanco o `---` (mínimo)
- **Énfasis narrativo:** Evitar bold/italic; usar estructura
- **Bloques de SÍNTESIS:** Código preformatted (triple backtick)

### Para GitHub

- Todos los capítulos en `/04-capitulos/`
- Nombres: `CAP-0X.md`
- Readme de cada capítulo linkea a archivo
- Commits descriptivos ("Cap 2: Primera interacción Soren-SÍNTESIS")

---

## Checklist de Revisión

Antes de finalizar un capítulo:

- [ ] ¿Hay algo en la prosa que explique la emoción en lugar de mostrarla?
- [ ] ¿Hay más de 3 adjetivos que añadan interpretación?
- [ ] ¿SÍNTESIS aparece formateado correctamente?
- [ ] ¿Hay diálogos con marcadores emocionales?
- [ ] ¿La escena es tan larga como necesaria, no más?
- [ ] ¿El punto de vista es consistente?
- [ ] ¿Hay algún momento donde la tesis se explica directamente?

---

## Inspiración de Tono

Autores/obras que resuenan con este registro:

- Thomas Bernhard: precisión destructiva
- Ted Chiang: ciencia ficción epistemológica
- Kazuo Ishiguro: distancia emocional con proximidad narrativa
- Haruki Murakami: lo extraño emerge de lo cotidiano
- Bruno Schulz: prosa densa, atmósfera sin sentimentalismo

---

Última actualización: 2026-07-01
