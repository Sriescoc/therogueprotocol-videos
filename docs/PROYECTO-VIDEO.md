# Ficha del video: Spider-Man de Andrew Garfield en Doomsday

Cuenta: `therogueprotocol`. Formato vertical 1080x1920, 30 fps, duración final alrededor de 18 s.

## Guion aprobado (41 palabras escritas)

> ¿Y si el Spider-Man de Andrew Garfield saliera en Avengers: Doomsday? Es teoría, pero encaja. Su pérdida aportaría peso emocional. Además, suma agilidad y experiencia entre realidades. Frente a Doom, sería clave. ¿Lo quieres de vuelta? Comenta y sigue a therogueprotocol.

En pantalla la marca se muestra como `therogueprotocol`; en la voz se escribe "The Rogue Protocol" para que el TTS la pronuncie bien.

## Escenas y tiempos

| # | Escena | Tiempo | Qué se ve |
|---|--------|--------|-----------|
| 1 | Gancho | 0.0-3.5 s | Retícula oscura, anillos fracturados, choque radial carmesí contra hexágono verde, badge ESCENARIO HIPOTÉTICO y titular ¿Y SI... DOOMSDAY? |
| 2 | Premisa | 3.5-6.0 s | Líneas temporales quebrándose y sello SOLO TEORÍA |
| 3 | Pausa emocional | 6.0-9.0 s | Limpieza visual, hilo vertical tenso, pulso tipo ECG y rótulo PÉRDIDA |
| 4 | Habilidad | 9.0-12.5 s | Tres siluetas en estela parabólica cruzando rombos y portales, fichas AGILIDAD y MULTIVERSO |
| 5 | Clímax | 12.5-16.0 s | Eje diagonal, forma angular con capucha arriba contra silueta ágil abajo, ALIADO CLAVE |
| 6 | Cierre y CTA | 16.0-20.0 s | Ícono de comentario animado, COMENTA · SIGUE y @therogueprotocol fijo |

Los cortes al milisegundo se recalcularon contra el audio real en la etapa 2. Los tiempos definitivos viven en `spiderman-doomsday-v1/subtitulos.json` y en `.hyperframes/video-state.json`.

## Paleta "Fractura de Acero"

- Fondo `#0B0F14`, superficie `#141C26`
- Texto principal `#F1F5F9` (17.5:1), secundario `#9AA8BA` (7.9:1)
- Acento Spider-Man (carmesí) `#E54353` (4.8:1 sobre fondo)
- Acento Doomsday (verde acero) `#2FA37A` (6.1:1)
- Resaltado y subtítulos clave (ámbar) `#F4C95D` (12.2:1)

Alternativas evaluadas y descartadas: "Latveria Nocturna" y "Colisión Neo-Noir".

## Tipografía

- Títulos y subtítulos: Barlow Condensed 700/800/900, con itálicas 800i y 900i. Hero 116 px, escena 78 px, subtítulos 62 px.
- Etiquetas, HUD y CTA: Chakra Petch 500/600/700. Badges 38 px, CTA y marca 44 px.
- Zona segura de subtítulos: 380 a 420 px desde el borde inferior.
- Soporte completo de á é í ó ú ñ ¿ ¡ con `padding-top: 0.14em` para que no se corten las tildes.

## Audio

- `voz.mp3`: Edge TTS, voz `es-VE-SebastianNeural`, velocidad +0%, pausas largas recortadas a unos 0.30 s. 16.128 s, última palabra en 15.780 s. 48 kHz, -16.8 LUFS, pico -1.7 dBFS.
- `voz_raw.mp3`: original sin recortar, 20.352 s.
- `voz_fast.mp3`: variante rápida, no usada.
- `voz_edge.vtt` y `voz_fast.vtt`: subtítulos automáticos de cada audio.

## Subtítulos

19 bloques de 1 a 4 palabras, de 0.000 a 15.780 s. Generados con Whisper small y `--word_timestamps True`, corregidos a mano contra el guion. Los errores típicos que se corrigieron: "DOOMSTHA" a "Doomsday?", "The Rock Protocol" a "therogueprotocol", "siga" a "sigue a".

Archivos: `subtitulos.json` (bloques con tiempos y resaltado por entidad), `subtitulos.srt` (para revisión) y `whisper_raw.json` (salida cruda de Whisper).

## Estructura del proyecto

```
spiderman-doomsday-v1/
  index.html                   timeline principal, carga las 6 escenas y la capa de subtítulos
  compositions/scene1..6.html  una escena por archivo
  compositions/captions.html   capa de subtítulos
  subtitulos.json / .srt       bloques y tiempos
  voz.mp3 / voz_raw.mp3 / voz_fast.mp3
  whisper_raw.json             salida cruda de Whisper
  assets/fonts/                16 woff2 de Barlow Condensed y Chakra Petch
  assets/gsap.min.js           animación
  .hyperframes/                estado del proyecto (video-state.json, historial, último check)
```
