# therogueprotocol · fábrica de videos

Repo de traspaso del proyecto de video que se estaba armando en Google Antigravity con la cuenta `riescocontardosantiago@gmail.com`. La cuota del plan se agotó el 28 de diciembre de 2026 (se renueva el 3 de enero de 2027 a las 22:59), así que el trabajo sigue desde otra cuenta y todo el estado queda acá.

## Qué hay en el repo

- `AGENTS.md` — reglas de marca y flujo de producción del equipo de 10 agentes. Leerlo primero: manda sobre todo lo demás.
- `spiderman-doomsday-v1/` — el video en curso: composición HyperFrames de 1080x1920 a 30 fps.
- `docs/PROYECTO-VIDEO.md` — ficha del video: guion, paleta, tipografía, tiempos por escena, subtítulos y especificaciones del audio.
- `CONTINUA-AQUI.md` — qué está hecho, qué falta y los comandos exactos para seguir.

## Estado en una línea

Guion, voz y subtítulos aprobados por el usuario; animación escrita y sin verificar; **el MP4 nunca se renderizó**.

## Cómo retomar

1. Lee `CONTINUA-AQUI.md` completo antes de tocar nada.
2. `npm install`
3. `npx hyperframes check spiderman-doomsday-v1`
4. `npx hyperframes render` desde la raíz (mira `npx hyperframes render --help` para la ruta de salida y las banderas `--start`, `--end`, `--background`).
5. Verifica el MP4 con `ffprobe` y revisa fotogramas con `npx hyperframes snapshot`.

## Requisitos

- Node 20 o superior y npm (el proyecto usa `hyperframes@^0.10.79`).
- ffmpeg y ffprobe para medir y verificar audio y video.
- Solo si hay que regenerar audio: `edge-tts` de Python.
- Solo si hay que re-alinear subtítulos: `whisper` con `--word_timestamps True`.

## Aviso de licencia de voz

La voz del video se generó con Edge TTS, que usa voces de Microsoft por internet sin permiso comercial confirmado. Sirve para pruebas y para el feed; si el video se vende o se licencia, hay que grabar voz propia o usar una con licencia.

## Origen

Sale de la conversación "Crear video animado con Antigravity" (Antigravity, 28 de diciembre de 2026). El proyecto se exportó completo ese mismo día, sin `node_modules`.
