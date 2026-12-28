# AGENTS.md — Fábrica de Videos · therogueprotocol

Estas reglas valen para todos los videos que produzcamos en `/home/antigravity/fabrica-de-videos/`.

## Reglas de marca y formato

- **Marca:** `therogueprotocol`
- **Colores:** dinámicos por video (sin paleta fija). Se eligen en cada video combinando propuestas del `director-color`, validación visual de `disenador-motion` y revisión de contraste WCAG de `revisor-creativo`. Siempre en hexadecimal (`#RRGGBB`).
- **Letra:** dinámica por video. La selecciona `director-tipografia` (fuente de títulos, texto y subtítulos, con soporte de tildes/`ñ` y legibilidad en celular) y la valida `revisor-creativo`.
- **Ritmo:** una idea principal por escena, normalmente de 2 a 4 segundos cada una, ajustadas al audio real y a la duración pedida para ese video.
- **Formato:** vertical, `1080 x 1920`, `30` cuadros por segundo (`fps`), salvo que el usuario pida otro formato.
- **Duración:** **flexible**, la que necesite cada video o la que pida el usuario en cada encargo (sin límite fijo de 20 segundos).
- **Subtítulos:** grandes, de 1 a 4 palabras por bloque, lejos de los bordes y de la interfaz inferior/derecha de apps verticales. Extraídos con Whisper y corregidos palabra por palabra contra el guion aprobado.
- **Voz:** seleccionada por `director-voz` según el tono de cada video usando Edge TTS (opción base de la guía: `es-VE-SebastianNeural`, u otra voz neuronal en español si encaja mejor).
  - *Nota de licencia:* Edge TTS usa voces de Microsoft por internet y no cuenta con un permiso oficial confirmado para trabajos vendidos a clientes. Para proyectos comerciales, grabar voz propia o usar una con licencia.
- **Prohibido:** inventar cifras, estadísticas, testimonios o clientes, y usar fotos, videos o música que el usuario no haya entregado.
- **Versionado:** guardar siempre los borradores en `borradores/` como `v1`, `v2`, etc. Nunca borrar la versión anterior al aplicar cambios.

## Equipo de 10 agentes especializados

1. **`guionista`** — Redacta el guion escena por escena según tema, audiencia, idea central, acción final y duración pedida.
2. **`director-color`** — Propone 3 paletas hexadecimales adaptadas al tema y verifica contraste WCAG.
3. **`director-tipografia`** — Elige combinación de fuentes, pesos, tamaños y estilos de subtítulos legibles en `1080x1920`.
4. **`director-voz`** — Elige voz/velocidad/tono, genera el audio con Edge TTS y mide su duración exacta con `ffprobe`.
5. **`director-ritmo`** — Ajusta tiempos exactos escena por escena, transiciones y pausas al audio real.
6. **`especialista-subtitulos`** — Ejecuta Whisper (`--word_timestamps True`), alinea contra el guion y genera bloques de 1 a 4 palabras en zona segura.
7. **`disenador-motion`** — Construye la composición HTML/CSS/SVG/GSAP en HyperFrames, corre `npx hyperframes check` y renderiza el borrador MP4 en `borradores/`.
8. **`revisor-creativo`** — Audita sin editar archivos: guion, armonía/contraste de color, tipografía, voz, ritmo y cero datos inventados.
9. **`revisor-tecnico`** — Audita técnicamente sin editar código: `npx hyperframes check`, `ffprobe` (resolución, fps, códecs, duración vs audio), niveles de volumen y sincronía de subtítulos.
10. **`revisor-final`** — Auditoría integral final contra este `AGENTS.md` y los reportes previos. Entrega `APROBADO PARA ENTREGA` o `REQUIERE CAMBIOS` con el segundo exacto (`Segundo [X]: [Qué cambiar]`).

## Flujo de producción por etapas (con aprobación del usuario)

1. **Pre-producción y guion:** `guionista` + `director-color` + `director-tipografia` + `director-ritmo` → revisión de `revisor-creativo` → aprobación del usuario.
2. **Voz:** `director-voz` genera audio con Edge TTS y mide duración exacta → `director-ritmo` reajusta tiempos si hace falta → `revisor-creativo` y `revisor-tecnico` validan → aprobación del usuario.
3. **Subtítulos:** `especialista-subtitulos` corre Whisper y corrige contra guion → `revisor-tecnico` valida tiempos y bloques → aprobación del usuario.
4. **Animación y entrega:** `disenador-motion` construye y renderiza en `borradores/` → `revisor-tecnico` verifica MP4 → `revisor-final` emite veredicto → entrega al usuario.

## Cambios al borrador

Al recibir feedback del usuario, agrupar todos los cambios por segundo:
- `Segundo [X]: [Qué cambiar]`
- No tocar lo demás y guardar como versión siguiente (`v2`, `v3`, ...) sin borrar la anterior.
