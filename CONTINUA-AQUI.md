# Continúa aquí

Este repo es el traspaso completo de un video que se estaba armando en Google Antigravity (cuenta `riescocontardosantiago@gmail.com`) y que quedó a medias cuando se agotó la cuota del plan el 28 de diciembre de 2026. La cuota se renueva el 3 de enero de 2027 a las 22:59, pero el usuario quiere seguir en otra cuenta de Antigravity.

## Qué es el video

Vertical de unos 18 segundos para `therogueprotocol` (contenido de Marvel en inglés para Instagram y TikTok). Tema: la teoría de que el Spider-Man de Andrew Garfield aparece en Avengers: Doomsday. Se plantea como hipótesis, sin cifras ni filtraciones inventadas. Todo el arte es SVG y tipografía propia: no hay fotos, video ni música de terceros.

## Estado exacto al 28 de diciembre de 2026, 03:15 UTC

Hecho y aprobado por el usuario ("Si apruebo todo dale"):

- Guion de 6 escenas, 41 palabras escritas y unas 44 habladas.
- Paleta "Fractura de Acero" y tipografías (Barlow Condensed + Chakra Petch).
- Voz generada y optimizada: `voz.mp3`, 16.128 s.
- Subtítulos alineados con Whisper: 19 bloques de 1 a 4 palabras.
- Animación escrita en HyperFrames: `index.html` con 6 escenas y una capa de subtítulos.

NO hecho:

- No está confirmado que `npx hyperframes check` pase.
- **El MP4 nunca se renderizó.** El agente de motion murió por cuota justo antes de exportar y `borradores/` está vacío.
- No hubo revisión técnica ni revisión final del video.
- El usuario nunca vio el resultado.

## Qué hacer ahora, en orden

1. `npm install`
2. `npx hyperframes check spiderman-doomsday-v1` y arreglar todo lo que marque.
3. `npx hyperframes snapshot spiderman-doomsday-v1` para mirar fotogramas clave: zona segura, subtítulos y contraste.
4. `npx hyperframes render` y guardar el borrador en `borradores/v1.mp4`.
5. Verificar con `ffprobe`: 1080x1920, 30 fps, unos 18 s, con pista de audio.
6. Revisar el cierre: la última palabra termina en 15.780 s y el video debe dar unos 2 segundos más para que el CTA se lea.
7. Mostrarle el borrador al usuario. Él decide si se publica o qué se cambia.

## Reglas que no se negocian

- `AGENTS.md` manda: marca, formato, equipo de agentes y flujo por etapas con aprobación del usuario.
- No cambiar el audio sin volver a alinear los subtítulos: los tiempos de `subtitulos.json` están atados a `voz.mp3`.
- No tocar el texto del guion sin aprobación. Ya está aprobado.
- Nada de cifras, filtraciones, fotos, video ni música que el usuario no haya entregado.
- Subtítulos grandes, de 1 a 4 palabras por bloque, dentro de la zona segura (entre 380 y 420 px del borde inferior).

## Trampas conocidas

- `voz_raw.mp3` (20.352 s) es el audio original con pausas largas de Edge TTS. `voz.mp3` es el bueno, con las pausas recortadas a unos 0.30 s.
- `voz_fast.mp3` es una variante más rápida que no se usó.
- `.hyperframes/` guarda el estado del proyecto (versión, historial, último chequeo). No borrarlo.
- `borradores/` está vacío a propósito: ahí van los renders, versionados como `v1`, `v2`, etc.

## Pendiente de decisión del usuario

- Si publica el video tal como quedó el guion, o pide cambios después de verlo.
