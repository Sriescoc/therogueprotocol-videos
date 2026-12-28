# Continua aqui

Este repo es el traspaso completo de un video que se estaba armando en Google Antigravity (cuenta `riescocontardosantiago@gmail.com`) y que quedo a medias cuando se agoto la cuota del plan el 28 de diciembre de 2026. La cuota se renueva el 3 de enero de 2027 a las 22:59, pero el usuario quiere seguir en otra cuenta de Antigravity.

## Que es el video

Vertical de unos 18 segundos para `therogueprotocol` (contenido de Marvel en ingles para Instagram y TikTok). Tema: la teoria de que el Spider-Man de Andrew Garfield aparece en Avengers: Doomsday. Se plantea como hipotesis, sin cifras ni filtraciones inventadas. Todo el arte es SVG y tipografia propia: no hay fotos, video ni musica de terceros.

## Estado exacto al 28 de diciembre de 2026, 03:15 UTC

Hecho y aprobado por el usuario ("Si apruebo todo dale"):

- Guion de 6 escenas, 41 palabras escritas y unas 44 habladas.
- Paleta "Fractura de Acero" y tipografias (Barlow Condensed + Chakra Petch).
- Voz generada y optimizada: `voz.mp3`, 16.128 s.
- Subtitulos alineados con Whisper: 19 bloques de 1 a 4 palabras.
- Animacion escrita en HyperFrames: `index.html` con 6 escenas y una capa de subtitulos.

NO hecho:

- No esta confirmado que `npx hyperframes check` pase.
- **El MP4 nunca se renderizo.** El agente de motion murio por cuota justo antes de exportar y `borradores/` esta vacio.
- No hubo revision tecnica ni revision final del video.
- El usuario nunca vio el resultado.

## Que hacer ahora, en orden

1. `npm install`
2. `npx hyperframes check spiderman-doomsday-v1` y arreglar todo lo que marque.
3. `npx hyperframes snapshot spiderman-doomsday-v1` para mirar fotogramas clave: zona segura, subtitulos y contraste.
4. `npx hyperframes render` y guardar el borrador en `borradores/v1.mp4`.
5. Verificar con `ffprobe`: 1080x1920, 30 fps, unos 18 s, con pista de audio.
6. Revisar el cierre: la ultima palabra termina en 15.780 s y el video debe dar unos 2 segundos mas para que el CTA se lea.
7. Mostrarle el borrador al usuario. El decide si se publica o que se cambia.

## Reglas que no se negocian

- `AGENTS.md` manda: marca, formato, equipo de agentes y flujo por etapas con aprobacion del usuario.
- No cambiar el audio sin volver a alinear los subtitulos: los tiempos de `subtitulos.json` estan atados a `voz.mp3`.
- No tocar el texto del guion sin aprobacion. Ya esta aprobado.
- Nada de cifras, filtraciones, fotos, video ni musica que el usuario no haya entregado.
- Subtitulos grandes, de 1 a 4 palabras por bloque, dentro de la zona segura (entre 380 y 420 px del borde inferior).

## Trampas conocidas

- `voz_raw.mp3` (20.352 s) es el audio original con pausas largas de Edge TTS. `voz.mp3` es el bueno, con las pausas recortadas a unos 0.30 s.
- `voz_fast.mp3` es una variante mas rapida que no se uso.
- `.hyperframes/` guarda el estado del proyecto (version, historial, ultimo chequeo). No borrarlo.
- `borradores/` esta vacio a proposito: ahi van los renders, versionados como `v1`, `v2`, etc.

## Pendiente de decision del usuario

- Si publica el video tal como quedo el guion, o pide cambios despues de verlo.
