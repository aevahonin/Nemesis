<div align="center">

<img src="media/logo.png" width="120" alt="Nemesis" />

# Nemesis

A local music player. Native UI on [iced](https://iced.rs/), no embedded browser.<br/>Beautiful, fast, hi-res PCM, no Electron. Windows & Linux.<br/>Now with a mobile version: **[Adrasteia](https://github.com/aevahonin/Adrasteia)** for Android (preview alpha).

<p align="center">
  <a href="https://github.com/aevahonin/Nemesis/releases/latest"><img src="https://img.shields.io/badge/release-latest-blue" alt="Release" /></a>
  <a href="https://flathub.org/apps/io.github.aevahonin.Nemesis"><img src="https://img.shields.io/badge/flathub-available-blue" alt="Flathub" /></a>
  <a href="https://rust-lang.org"><img src="https://img.shields.io/badge/built%20with-Rust-orange?logo=rust" alt="Rust" /></a>
  <a href="#linux-and-windows"><img src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-blue" alt="Platform" /></a>
  <a href="https://github.com/aevahonin/Adrasteia"><img src="https://img.shields.io/badge/android-Adrasteia-blue" alt="Android" /></a>
</p>

[Features](#features) · [Feature status](#feature-status) · [Install](#install) · [Changelog](CHANGELOG.md) · [Issues](https://github.com/aevahonin/Nemesis/issues)

**English** · [Русский](README.ru.md)

</div>

<p align="center">
  <picture>
    <source type="image/avif" media="(prefers-reduced-motion: no-preference)" srcset="media/demo.avif" />
    <img src="media/albums.png" alt="Nemesis demo: album library, settings and the artist page" />
  </picture>
</p>

<details>
<summary>More screenshots</summary>

<p align="center">
  <img src="media/albums.png" width="49%" alt="Albums: the grid with a card under the cursor" />
  <img src="media/artists.png" width="49%" alt="Artists: cards with album mosaics" />
  <img src="media/home.png" width="49%" alt="Home: continue listening, most played, fun facts" />
  <img src="media/1.png" width="49%" alt="Tracks: format, bitrate, bit depth and sample rate columns" />
</p>

<p align="center">
  <img src="media/visualizer.png" width="49%" alt="Full-screen spectrum" />
</p>

<p align="center">
  <img src="media/mini-player.png" width="500" alt="Mini player" />
</p>

</details>

---

## Android

Nemesis has a mobile version: **[Adrasteia](https://github.com/aevahonin/Adrasteia)** for Android. It is a separate app built on the same engine, so both players read the same music folder the same way: tags, cover art, CUE rips, playlists.

Adrasteia is a **preview alpha**. The [table below](#feature-status) shows what it can do today and what is still in development.

<img src="media/cover.png" alt="Nemesis on the desktop next to Adrasteia on a phone" />

---

## Features

**Library and playback**

- On-disk library: mp3, flac, wav, ogg/Vorbis, opus, m4a/aac, alac, wv (WavPack), ape, aiff/aifc, CUE sheets, covers.
- Home page with "Continue" and "Most played" rows, a stats strip and a random album button.
- Queue, albums, artists, tracks, folders, playlists; shuffle, repeat, crossfade, gapless, seek, favorites.
- Search over title, artist and album: case-insensitive (Cyrillic included), runs of spaces collapse, and «ё» counts as «е». Enter plays the results starting from the first one.
- Playlists: create, rename, delete, add tracks, save the queue as a playlist, import `m3u8` / `m3u` / `pls` (old m3u files in CP1251 are decoded too), export as `m3u8`.
- Mini player: the window folds into a compact bar that can be dragged from anywhere.

**Sound**

- **Native format:** the app outputs the file's sample rate and bit depth and does not resample itself. PipeWire or shared WASAPI may still resample downstream. The player shows the real bit depth and rate.
- **ReplayGain normalization:** target loudness −24…−12 LUFS (default −18) and a clipping-protection toggle.
- Graphic equalizer: five bands, seven presets and a preamp (−12…+12 dB).
- Crossfade in both output modes, native format included; gapless joints without clicks.

**Lyrics and artist info**

- Lyrics from local `.lrc` files and audio tags: the current line above the player, the full text with section markers on the "Now Playing" page.
- Lyrics search on the internet (LRCLIB), started by hand; a found text can be saved next to the track.
- "Now Playing" page with the cover and the track's waveform: click or drag the wave to seek.
- With the "Artist info from the internet" toggle: artist bios from Wikipedia, "Fun facts" and "On this day in music" on the Home page.

**Interface**

- Full-screen visualization: spectrum with peak-hold caps, album cover, expand button, cursor auto-hide.
- Translucent "islands" with a blurred background, frameless window, dark and light themes, 8 interface languages: Russian, English, German, French, Spanish, Italian, Portuguese and Polish.
- Media keys without focus: MPRIS on Linux, SMTC on Windows.
- Artist pages open on a large poster from the artist's folder.

Everything else that is on its way is listed in the next section.

Data: Linux `~/.nemesis/`, Windows `%USERPROFILE%\.nemesis\` (library, cover cache, window, settings).

---

## Feature status

What works today and what is on the roadmap, across the whole family: Nemesis on Linux and Windows, Adrasteia on Android. **In development** means the feature is being worked on and will arrive in one of the future releases.

| Feature | Linux | Windows | Android |
|---|---|---|---|
| **Library** | | | |
| Folder scan and manual rescan | yes | yes | yes |
| MP3, FLAC, WAV, OGG Vorbis, Opus, M4A/AAC | yes | yes | yes |
| ALAC (Apple Lossless) | yes | yes | in development |
| WavPack (.wv), APE, AIFF/AIFC | yes | yes | in development |
| CUE sheets: one image split into tracks | yes | yes | yes |
| Tags and cover art (embedded and folder) | yes | yes | yes |
| Home page with listening stats | yes | yes | yes |
| Random album | yes | yes | yes |
| Search | title, artist, album | title, artist, album | tracks, albums, artists, lists |
| Queue: shuffle, repeat, removing tracks | yes | yes | yes |
| Playback position restored after a restart | yes | yes | yes |
| Favourites | yes | yes | yes |
| Playlists: create, rename, delete, add tracks | yes | yes | yes |
| Save the queue as a playlist | yes | yes | yes |
| Import m3u, m3u8, pls | yes | yes | in development |
| Export playlists (m3u8) | yes | yes | in development |
| Folders section | yes | yes | in development |
| Artist pages | yes | yes | yes |
| Artist cards and playlist covers as album mosaics | yes | yes | in development |
| **Sound** | | | |
| Gapless transitions | yes | yes | in development |
| Crossfade | yes | yes | in development |
| ReplayGain normalisation | yes | yes | yes |
| Loudness target and clipping protection | yes | yes | in development |
| Loudness measurement for files without tags (EBU R128) | in development | in development | in development |
| Equalizer | 5 bands, 7 presets, preamp | 5 bands, 7 presets, preamp | 10 bands, preamp |
| Equalizer presets | yes | yes | in development |
| Parametric equalizer, custom curve slots | in development | in development | in development |
| Native format output (the app does not resample) | yes | yes | in development |
| Exclusive output: the device is taken over entirely | in development | in development | in development |
| Roll-off filter (treble cut) | in development | in development | in development |
| DSD (DSF, DFF) | in development | in development | in development |
| **Lyrics and artist info** | | | |
| Lyrics from .lrc files and tags | yes | yes | in development |
| Lyrics search on the internet (LRCLIB) | yes | yes | in development |
| Automatic lyrics download | in development | in development | in development |
| Waveform seek bar | yes | yes | in development |
| Artist biographies (Wikipedia), fun facts, on this day in music | yes | yes | in development |
| Covers and artist posters from the internet | in development | in development | in development |
| Visualizer: spectrum with the album cover | yes | yes | in development |
| Visualizer modes: Sphere, Sparks, Circle, Echo | in development | in development | in development |
| Per-channel spectrum | in development | in development | in development |
| **Interface** | | | |
| Mini player | yes | yes | yes |
| Media keys, headset, lock screen | MPRIS | SMTC | MediaSession |
| Track change notifications | yes | in development | yes |
| Dark and light themes | yes | yes | yes |
| Translucent islands with background blur | yes | yes | yes |
| Glass effect on the islands | yes | yes | in development |
| Interface languages | 8 languages | 8 languages | Russian |
| Icon styles | in development | in development | — |
| **Beyond one device** | | | |
| Music library in your Telegram account | in development | in development | in development |
| Sync and remote control between devices | in development | in development | in development |

---

## Linux and Windows

Windows x86_64 smoke: window, scan, play/next/stop, SMTC, theme.

| | Linux (x86_64) | Windows 10/11 (x86_64) |
|---|---|---|
| Scan, queue, shuffle, repeat, crossfade | yes | yes |
| Native PCM format | yes | yes |
| Volume in native format | `pactl` (sink-input) | WASAPI session volume |
| ReplayGain normalization, clipping guard | yes | yes |
| Visualization (fullscreen spectrum + cover) | yes | yes |
| Playlists, import m3u/m3u8/pls | yes | yes |
| Media keys without focus | MPRIS (`nemesis` on D-Bus) | SMTC |
| OS theme / accent | portal, GNOME, KDE | registry |
| Frameless, transparent window | yes | yes |
| Install | Flathub / `.deb` / `.rpm` / `.pkg.tar.zst` / AppImage / tar.gz | **setup.exe** (current user, no admin rights) or **portable zip** |

---

## Install

All packages are on the [releases page](https://github.com/aevahonin/Nemesis/releases/latest). On a typical PC take the **x86_64** build.

### [Flathub](https://flathub.org/apps/io.github.aevahonin.Nemesis) (any distribution)

```bash
flatpak install flathub io.github.aevahonin.Nemesis
```

### Debian / Ubuntu (12+ / 22.04+)

```bash
sudo dpkg -i nemesis-*-debian-x86_64.deb
sudo apt-get install -f   # if dependencies are missing
```

### Fedora (39+)

```bash
sudo dnf install nemesis-*-fedora-x86_64.rpm
```

### Arch / Manjaro / EndeavourOS

```bash
sudo pacman -U nemesis-*-arch-x86_64.pkg.tar.zst
```

No AUR package yet.

### AppImage

Make `nemesis-*-linux-x86_64.AppImage` executable and run it.

### Linux without a distro package

Extract `nemesis-*-linux-x86_64.tar.gz` at `/` (it contains `usr/bin/nemesis` and a `.desktop` file). Or run the binary from `usr/bin/` on a system with a matching glibc.

You need PipeWire or PulseAudio and a GPU driver (Vulkan/OpenGL).

### Windows

**Installer:** `nemesis-*-windows-x86_64-setup.exe` installs for the current user, no administrator rights.

**Portable:** unzip `nemesis-*-windows-x86_64-portable.zip` and run `nemesis.exe`. No extra DLLs. It does not add itself to the Start menu.

### Android

The Android app is [Adrasteia](https://github.com/aevahonin/Adrasteia): APK files are on its [releases page](https://github.com/aevahonin/Adrasteia/releases/latest).

---

## Support matrix

| Build | Status |
|---|---|
| Linux x86_64, glibc ≥ 2.36 (Debian 12, Ubuntu 22.04, Fedora 39+, current Arch) | primary |
| Windows 10/11 x86_64 | primary, installer or portable |
| Linux aarch64, Windows ARM64 | **experimental** |

Experimental builds have **not been run anywhere**: the package may not install, the window or audio may not start. For daily use, stick to x86_64.

Still untested (reports welcome if you try):

- a DE / compositor other than GNOME/KDE
- HiDPI, multi-monitor, Windows snap
- headset hardware keys, SMTC/MPRIS from the OS UI
- large libraries, CUE, odd tags
- native format 24-bit / 96 kHz on a given device
- Windows ARM / Linux ARM

---

## Stack

[Rust](https://rust-lang.org), [iced](https://github.com/iced-rs/iced) 0.14, [wgpu](https://github.com/gfx-rs/wgpu), [rodio](https://github.com/rustaudio/rodio), [cpal](https://github.com/RustAudio/cpal), [Symphonia](https://github.com/pdeljanov/symphonia) (flac / alac / mp4 / mp3 / ogg / wav / aiff), [libopus](https://github.com/xiph/opus) via audiopus, [WavPack](https://github.com/dbry/WavPack) via wavicle, [Monkey's Audio](https://www.monkeysaudio.com/) via ape-decoder, [Lofty](https://github.com/Serial-ATA/lofty-rs), [rusqlite](https://github.com/rusqlite/rusqlite) (SQLite linked in), [rfd](https://github.com/PolyMeilex/rfd) (file/folder dialogs), [souvlaki](https://github.com/sinono3/souvlaki) (media keys). Audio: [ALSA](https://github.com/alsa-project/alsa-lib) → [PipeWire](https://github.com/PipeWire/pipewire)/[Pulse](https://github.com/pulseaudio/pulseaudio) on Linux, [WASAPI](https://learn.microsoft.com/en-us/windows/win32/coreaudio/wasapi) on Windows.

---

## Feedback

[Issues](https://github.com/aevahonin/Nemesis/issues) on this repo. For the Android app, use the [Adrasteia issue tracker](https://github.com/aevahonin/Adrasteia/issues).

Please include:

1. OS and version (e.g. Arch, Ubuntu 24.04, Windows 11 23H2), desktop (GNOME / KDE / other).
2. Architecture: x86_64 or ARM.
3. Exact release filename (`nemesis_…deb`, zip, …).
4. Version from About.
5. What you did, what you expected, what happened. A screenshot for UI bugs.
6. Native format on/off, problem file format (flac 16/44.1, etc.).

Windows release has no console, so there is no cmd log. On Linux, paste terminal output if you launched it from a terminal.

Do not attach the whole library or `library.db`. One file that reproduces the bug (if you can share it) plus steps is enough.
