# 🎵 TinyPlayer 1.0 — PP4MNK

**Small, fast, simple and lightweight.**

TinyPlayer is a minimalist graphical audio player designed primarily for Puppy Linux, F96CE_XFCE_FUSILLI and EasyOS. It may also work on other compatible Linux distributions.

Developed by **PP4MNK**, it combines the tinyplay 1.0.1 playback engine by realgraybox with a Python/GTK3 graphical interface, avoiding heavyweight multimedia frameworks such as FFmpeg, VLC and GStreamer.

## Supported audio formats

| Format | Support |
| --- | --- |
| MP3 | MPEG 1, 2 and 2.5, Layers I, II and III |
| FLAC | Multiple bit depths and sample rates |
| OGG | Ogg Vorbis (excluding chained and pre-2004 files) |
| WAV | Uncompressed 8-bit and 16-bit PCM |
| MIDI | MID, MIDI and RMI, with built-in General MIDI sounds; no external SoundFont required |

## Main features

- Integrated statically linked tinyplay audio engine.
- Simple GTK3 graphical interface.
- Add multiple audio files or entire folders recursively.
- Drag and drop local files and folders from compatible file managers.
- Import and export local M3U playlists.
- Automatic duplicate prevention.
- Double-click a track to play it.
- Play, pause, resume, stop, previous and next track controls.
- Automatic playback of the next track.
- Shuffle mode and repeat-one or repeat-all modes.
- Automatic or manual audio output selection.
- Access to an installed graphical system volume mixer.
- Hide to system tray and restore by clicking the tray icon, where supported.
- Automatic restoration of the playlist and audio backend saved on normal exit.
- Multimedia menu integration and command-line file/folder arguments.
- Offline operation; no additional playback engine download required.

## Audio output

- **Auto:** uses tinyplay's automatic backend selection.
- **Pulse:** PulseAudio or PipeWire through its PulseAudio compatibility service.
- **OSS:** direct OSS output on supported systems.
- **TinyALSA:** direct audio device access on supported systems.

## Installation

### Puppy Linux / F96CE_XFCE_FUSILLI

Install `TinyPlayer-1.0-PP4MNK.pet` using the package installer. Open TinyPlayer from the Multimedia menu or run `tinyplayer` in a terminal.

### Debian / Ubuntu / Vitalinux

On a compatible amd64 system, install the DEB package:

```bash
sudo apt install ./TinyPlayer-1.0-PP4MNK.deb
```

### Requirements

Python 3, PyGObject, GTK3 and support for running 32-bit x86 executables. A working audio backend is required. An installed graphical mixer is optional. The tray feature requires a compatible desktop environment.

## Quick start

1. Launch TinyPlayer.
2. Use **Add files**, **Folder**, or **M3U** to populate the playlist, or drag local files into the track list.
3. Double-click a track or select it and press Play.
4. Use the playback controls, Shuffle and Repeat options as desired.
5. Use **Save M3U** to export the playlist or **Hide to tray** to keep listening in the background.

You can also launch it with a local file or folder:

```bash
tinyplayer /path/to/music
```

## Current limitations

- Version 1.0 is experimental; actual audio playback and desktop compatibility have not yet been verified across the target distributions.
- No seeking or elapsed-time progress bar.
- Volume is controlled through an external system mixer, not a built-in slider.
- Pause/resume uses Linux process signals; behaviour may depend on the audio backend.
- Repeat-one and audio backend changes take effect when a track is started.
- Shuffle continues until stopped; it does not guarantee each track is played exactly once.
- M3U support is for local files, not Internet radio or streaming URLs.
- Interface labels are mainly English, with some bilingual status text.

## License and credits

The TinyPlayer graphical interface by PP4MNK is released under the **GNU General Public License v3.0 only (GPL-3.0-only)**.

The original tinyplay engine by **realgraybox** retains its own zlib-style license and third-party component licenses. See the bundled `LICENSE`, `GPL-3` and `THIRD-PARTY-NOTICES` files.

Original engine source: https://github.com/realgraybox/tinyplay

Redistributors must preserve applicable notices and satisfy the corresponding source and relinking requirements for the statically linked LGPL-2.1 uClibc component. The binary package alone does not establish compliance with those requirements.

Special thanks to realgraybox for sharing tinyplay and inspiring this project, and to the Puppy Linux community for its ideas, feedback and support.

**PP4MNK — Keeping Linux small, fast and simple.**
