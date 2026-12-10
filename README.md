# 🎵 TinyPlayer 2.2 — PP4MNK

**Two playback engines. One tiny player. / Dos motores de reproducción. Un reproductor diminuto.**

[English](#english) · [Español](#español)

## English

### Overview

TinyPlayer is a minimalist graphical player for local audio files, designed primarily for F96CE_XFCE_FUSILLI, Puppy Linux and EasyOS. It combines a Python/GTK3 interface with realgraybox's TinyPlay 1.0.1 static x86 engine and optional mpv integration. Version 2.2 is a beta focused on simplicity, portability and interactive playback navigation.

The PET package is approximately 137 KiB (140,178 bytes), including the original engine, interface and documentation, but excluding system dependencies. No Internet connection is required for local playback.

### Features

- Play MP3, FLAC, Ogg Vorbis, PCM WAV and MIDI files.
- Two playback engines: bundled TinyPlay and optional mpv, automatically selected when installed for non-MIDI tracks.
- Play, pause/resume, stop, previous and next track; double-click a track to play it.
- Shuffle, repeat one and repeat all; automatic advancement through the playlist.
- Add multiple files, recursively scan folders, drag and drop local files or folders from a compatible file manager.
- Import and export local M3U playlists; relative paths are resolved against the playlist directory on import. Duplicate paths are skipped. Remove selected tracks or clear the playlist.
- Interactive progress slider in mpv mode: click or drag to preview a position, then release to seek. Displays elapsed time and duration when available.
- Artist, title and album tags and duration through optional ffprobe; WAV duration can be read without ffprobe. Falls back to filename when tags are absent.
- System volume button opens the first available graphical mixer: pavucontrol, alsamixergui, retrovol or xfce4-mixer. This is system mixer access, not an independent volume slider.
- Compact Mini mode hides the playlist and file controls; Hide to tray allows background playback and restoration by clicking the tray icon on compatible desktops.
- Multimedia play/pause, stop, previous and next keys when the window receives the events.
- Default audio button requests confirmation before changing supported MIME associations (installed version).
- Saves the playlist and TinyPlay output preference on normal exit in `~/.config/tinyplayer/state.json`.
- Command-line file arguments and a portable launcher.

### Supported formats (bundled TinyPlay engine)

| Format | Details |
|---|---|
| MP3 | MPEG 1, 2 and 2.5, Layers I, II and III |
| FLAC | Any bit depth and sample rate supported by the upstream decoder |
| OGG | Vorbis; chained streams and pre-2004 files are not supported |
| WAV | Uncompressed PCM, 8 or 16 bit |
| MIDI | .mid, .rmi; built-in General MIDI instruments, no external SoundFont required. The GUI also accepts .midi filenames. |

mpv may support additional codecs internally, but the GUI currently filters files to these extensions. Actual playback depends on the selected engine and audio device.

### Two playback engines

| Capability | TinyPlay | mpv (optional) |
|---|---|---|
| Local audio playback | Yes | Yes, except MIDI routed to TinyPlay |
| External multimedia framework required | No | mpv and its dependencies |
| Built-in MIDI sounds | Yes | MIDI handled by TinyPlay |
| Progress | Estimated elapsed time; duration if known | Position and duration reported by mpv |
| Click/drag seeking | No | Yes, when duration is known |
| Audio output selection | Auto, pulse, oss, tinyalsa | Automatic mpv output |

Uncheck **Advanced (mpv)** to use the original engine. Engine and output changes apply to the next playback start. TinyPlay supports PulseAudio, PipeWire through PulseAudio compatibility, OSS and TinyALSA, subject to the host configuration and device access. The GUI does not expose all upstream command-line options.

### Installation and requirements

Install `TinyPlayer-2.2-PP4MNK.pet` with the Puppy package installer. Open TinyPlayer from the Multimedia menu or run:

```sh
tinyplayer
tinyplayer /path/to/song.mp3
```

Portable edition:

```sh
tar -xzf TinyPlayer-2.2-PP4MNK.tar.gz
cd TinyPlayer-2.2-PP4MNK
./run.sh
```

Required: Python 3 (source compatible with Python 3.8 syntax), PyGObject, GTK3, a graphical session and x86 32-bit executable support (including on compatible x86-64 kernels). Optional: mpv for seeking, ffprobe for metadata, a supported graphical mixer for volume, and a compatible tray for background operation. The portable edition still uses host GUI dependencies and the user's configuration directory. It does not install desktop associations automatically.

### Quick start and troubleshooting

1. Add files or a folder, or import an M3U playlist.
2. Double-click a track or select it and press Play.
3. With Advanced (mpv) enabled, drag the progress slider and release at the desired time.
4. Open System volume to adjust audio through your desktop mixer.
5. Save M3U to export your collection; close normally to save the current playlist.

If the slider is disabled, check `command -v mpv`, enable Advanced mode and restart the track. MIDI and TinyPlay cannot seek. If metadata is missing, check `command -v ffprobe`. If sound fails, try Auto or another TinyPlay backend and verify the audio device. If the mixer does not open, install a compatible graphical mixer. For startup errors run `tinyplayer` in a terminal and check Python/GTK dependencies. Desktop shortcuts may intercept multimedia keys.

### Why choose TinyPlayer?

TinyPlayer is a complementary alternative to Audacious, VLC and mpv, not a replacement for every feature they offer. Its compact bundled engine, built-in MIDI instruments, minimal interface and optional advanced engine make it attractive for small Puppy ISO images, older x86 computers, offline music collections and simple desktop playback. It avoids requiring FFmpeg or GStreamer for basic TinyPlay playback. It can reuse mpv already installed on the system rather than bundling another large engine. Actual RAM, CPU and startup performance have not been benchmarked against other players; Python/GTK overhead and optional dependencies must be included in any fair comparison.

### Limitations and future potential

This beta has not been runtime-tested here on Puppy Linux. The interface is mainly English with some bilingual labels. No streaming radio, video, equalizer, album art, global multimedia shortcuts or independent volume slider is implemented. M3U import is local-only; TinyPlay elapsed time is approximate and its progress is display-only. Shuffle is random selection, not a guaranteed non-repeating shuffled queue. Playback position, repeat and shuffle settings are not persisted.

Possible future improvements (not implemented): native C/GTK interface, native seeking in TinyPlay, per-player volume across backends, gapless playlist transitions, album art, richer metadata, playlist search and sorting, global shortcuts, additional architectures and measured performance comparisons.

### License and credits

The PP4MNK graphical interface is licensed under GNU GPL v3.0 only (`GPL-3.0-only`). TinyPlay 1.0.1 is the work of **realgraybox** and retains its upstream licensing and notices. See the bundled `GPL-3`, `LICENSE` and `THIRD-PARTY-NOTICES` files in `usr/share/tinyplayer/`. The static uClibc build also carries LGPL 2.1 obligations: before public binary redistribution, verify and provide applicable corresponding source, relinking materials or another compliant mechanism, and retain notices. The bundled notices alone do not establish full compliance.

Original project: https://github.com/realgraybox/tinyplay

Thanks to realgraybox for the original engine and to the Puppy Linux community for its ideas and feedback.

---

## Español

### Presentación

TinyPlayer es un reproductor gráfico minimalista de audio local, pensado principalmente para F96CE_XFCE_FUSILLI, Puppy Linux y EasyOS. Combina una interfaz Python/GTK3 con el motor estático x86 TinyPlay 1.0.1 de realgraybox y la integración opcional de mpv. La versión 2.2 es una beta centrada en sencillez, portabilidad y navegación interactiva durante la reproducción.

El paquete PET ocupa aproximadamente 137 KiB (140.178 bytes), incluyendo motor, interfaz y documentación, sin contar dependencias del sistema. No necesita Internet para reproducir archivos locales.

### Características

- Reproducción de MP3, FLAC, Ogg Vorbis, WAV PCM y MIDI.
- Dos motores: TinyPlay integrado y mpv opcional, seleccionado automáticamente si está instalado para archivos distintos de MIDI.
- Reproducir, pausar/reanudar, detener, pista anterior y siguiente; doble clic para reproducir una pista.
- Reproducción aleatoria, repetir una pista o toda la lista y avance automático.
- Añadir varios archivos, explorar carpetas recursivamente y arrastrar archivos o carpetas desde gestores compatibles.
- Importar y exportar listas M3U locales; admite rutas relativas al importar y evita rutas duplicadas. Eliminar pistas o vaciar la lista.
- Barra de progreso interactiva con mpv: pulsar o arrastrar para previsualizar la posición y soltar para desplazarse. Muestra tiempo transcurrido y duración cuando se conoce.
- Información de artista, título, álbum y duración mediante ffprobe opcional; duración WAV sin ffprobe. Si no hay etiquetas, muestra el nombre del archivo.
- Botón System volume: abre el primer mezclador gráfico disponible entre pavucontrol, alsamixergui, retrovol y xfce4-mixer. No es un deslizador de volumen independiente.
- Modo Mini que oculta la lista y controles de archivos; Hide to tray permite escuchar en segundo plano y recuperar la ventana pulsando el icono en escritorios compatibles.
- Teclas multimedia de reproducción/pausa, parada, anterior y siguiente cuando la ventana recibe los eventos.
- Default audio solicita confirmación antes de cambiar las asociaciones MIME compatibles (versión instalada).
- Guarda la lista y la salida de TinyPlay al cerrar normalmente en `~/.config/tinyplayer/state.json`.
- Admite archivos como argumentos de terminal y dispone de lanzador portable.

### Formatos compatibles (motor TinyPlay integrado)

| Formato | Detalles |
|---|---|
| MP3 | MPEG 1, 2 y 2.5, capas I, II y III |
| FLAC | Profundidades de bits y frecuencias admitidas por el decodificador original |
| OGG | Vorbis; no admite archivos encadenados ni anteriores a 2004 |
| WAV | PCM sin comprimir de 8 o 16 bits |
| MIDI | .mid y .rmi, instrumentos General MIDI integrados sin SoundFont externo. La interfaz también acepta nombres .midi. |

Aunque mpv pueda admitir otros códecs, la interfaz actualmente filtra los archivos por estas extensiones. La reproducción depende del motor y del dispositivo de audio.

### Dos motores de reproducción

| Función | TinyPlay | mpv (opcional) |
|---|---|---|
| Audio local | Sí | Sí, excepto MIDI derivado a TinyPlay |
| Motor multimedia externo obligatorio | No | mpv y sus dependencias |
| Instrumentos MIDI integrados | Sí | MIDI gestionado por TinyPlay |
| Progreso | Tiempo estimado y duración si se conoce | Posición y duración proporcionadas por mpv |
| Desplazamiento mediante clic o arrastre | No | Sí, si se conoce la duración |
| Salida de audio | Auto, pulse, oss, tinyalsa | Automática de mpv |

Desmarca **Advanced (mpv)** para utilizar el motor original. Los cambios de motor y salida se aplican al iniciar la siguiente reproducción. TinyPlay admite PulseAudio, PipeWire mediante compatibilidad PulseAudio, OSS y TinyALSA según la configuración y permisos del dispositivo. La interfaz no expone todas las opciones de terminal del motor original.

### Instalación y requisitos

Instala `TinyPlayer-2.2-PP4MNK.pet` con el instalador de paquetes de Puppy. Abre TinyPlayer desde Multimedia o ejecuta:

```sh
tinyplayer
tinyplayer /ruta/cancion.mp3
```

Versión portable:

```sh
tar -xzf TinyPlayer-2.2-PP4MNK.tar.gz
cd TinyPlayer-2.2-PP4MNK
./run.sh
```

Requisitos: Python 3 (código compatible sintácticamente con Python 3.8), PyGObject, GTK3, sesión gráfica y soporte de ejecutables x86 de 32 bits, también en kernels x86-64 compatibles. Opcionales: mpv para desplazamiento, ffprobe para metadatos, mezclador gráfico compatible y bandeja del sistema. La versión portable utiliza las dependencias gráficas y el directorio de configuración del usuario; no instala automáticamente asociaciones de escritorio.

### Guía rápida y solución de problemas

1. Añade archivos, carpetas o importa una lista M3U.
2. Haz doble clic en una pista o selecciónala y pulsa Play.
3. Con Advanced (mpv) activado, arrastra la barra y suéltala en la posición deseada.
4. Pulsa System volume para ajustar el sonido desde el mezclador del escritorio.
5. Exporta la colección con Save M3U; cierra normalmente para guardar la lista actual.

Si la barra está desactivada, comprueba `command -v mpv`, activa Advanced y reinicia la pista. MIDI y TinyPlay no permiten desplazamiento. Si faltan metadatos, comprueba `command -v ffprobe`. Si no hay sonido, prueba Auto u otra salida de TinyPlay y revisa el dispositivo. Si no abre el mezclador, instala uno compatible. Ante errores de inicio, ejecuta `tinyplayer` desde terminal y revisa Python/GTK. Los atajos del escritorio pueden interceptar las teclas multimedia.

### Ventajas y potencialidades

TinyPlayer es una alternativa complementaria a Audacious, VLC y mpv, no un sustituto de todas sus funciones. Su motor compacto, instrumentos MIDI integrados, interfaz minimalista y motor avanzado opcional resultan interesantes para ISO Puppy pequeñas, ordenadores x86 antiguos, colecciones musicales sin conexión y reproducción cotidiana. No exige FFmpeg ni GStreamer para la reproducción básica con TinyPlay y puede reutilizar mpv si ya está instalado. No se han realizado mediciones comparativas de RAM, CPU o arranque; una comparación justa debe incluir Python/GTK y las dependencias opcionales.

### Limitaciones y posibles mejoras

Esta beta no se ha probado aquí en ejecución real sobre Puppy. La interfaz es principalmente inglesa con algunas etiquetas bilingües. No incorpora radio por Internet, vídeo, ecualizador, carátulas, atajos globales ni deslizador de volumen independiente. Las listas M3U son locales; el tiempo de TinyPlay es estimado y su barra solo informativa. El modo aleatorio no garantiza recorrer todas las pistas sin repetir. No guarda la posición, el modo aleatorio ni la repetición.

Posibles mejoras futuras (no incorporadas): interfaz nativa C/GTK, desplazamiento nativo en TinyPlay, volumen independiente en todas las salidas, transiciones sin pausas entre pistas, carátulas, metadatos ampliados, búsqueda y ordenación, atajos globales, más arquitecturas y pruebas comparativas de rendimiento.

### Licencia y agradecimientos

La interfaz gráfica de PP4MNK se distribuye bajo GNU GPL v3.0 exclusivamente (`GPL-3.0-only`). TinyPlay 1.0.1 es obra de **realgraybox** y conserva sus licencias y avisos originales. Consulta `GPL-3`, `LICENSE` y `THIRD-PARTY-NOTICES` en `usr/share/tinyplayer/`. La compilación estática con uClibc también implica obligaciones LGPL 2.1: antes de redistribuir públicamente los binarios, verifica y proporciona el código correspondiente, materiales de reenlazado u otro mecanismo conforme, y conserva los avisos. Los avisos incluidos por sí solos no acreditan el cumplimiento completo.

Proyecto original: https://github.com/realgraybox/tinyplay

Gracias a realgraybox por el motor original y a la comunidad Puppy Linux por sus ideas y aportaciones.

---

**PP4MNK — Keeping Linux small, fast and simple.**
