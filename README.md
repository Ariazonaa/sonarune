<div align="center">

<img src="docs/logo.png" alt="" width="96" height="96">

# Sonarune

**A fast music player for your [Jellyfin](https://jellyfin.org) server, for Windows and Linux.**

**[Download](#download)** · [Screenshots](#screenshots) · [How it compares](#how-it-compares) · [Deutsch](#deutsch)

[![Release](https://img.shields.io/github/v/release/Ariazonaa/sonarune?display_name=tag&color=1db954)](https://github.com/Ariazonaa/sonarune/releases/latest)
[![CI](https://github.com/Ariazonaa/sonarune/actions/workflows/ci.yml/badge.svg)](https://github.com/Ariazonaa/sonarune/actions/workflows/ci.yml)
[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)
![Platform: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg)

<img src="docs/screenshots/home.png" alt="The Sonarune library view: a black interface with album rows" width="860">

</div>

Sonarune plays the music from your own Jellyfin server in a small, native-feeling desktop app. The installer is about
9 MB because it does not bring its own browser. Gapless playback, equalizer and crossfade run in a separate audio engine,
so the music keeps playing when the window is closed to the tray.

It is not at version 1.0 yet but works for daily use. Known gaps and plans are in the
[issues](https://github.com/Ariazonaa/sonarune/issues).

## Download

You need a **Jellyfin server, version 10.11 or newer**, with music on it.

### Windows 10 and 11

```sh
winget install Ariazonaa.Sonarune
```

Or download `Sonarune_<version>_x64-setup.exe` from the
[latest release](https://github.com/Ariazonaa/sonarune/releases/latest). It needs no administrator rights. The setup is not
signed, so Windows may warn on the first start: click **More info** and then **Run anyway**.

There is also a portable ZIP for use without installing.

### Linux

For 64-bit PCs with Ubuntu 22.04, Debian 12 or newer. Both files are in the
[latest release](https://github.com/Ariazonaa/sonarune/releases/latest):

- **Debian, Ubuntu:** `sudo apt install ./Sonarune_<version>_amd64.deb`
- **Other distributions:** make `Sonarune_<version>_amd64.AppImage` executable with `chmod +x` and start it

The sign-in is kept in the keyring of your desktop (GNOME Keyring or KWallet). Without one you have to sign in again after
each start.

### First start

Enter the address of your server and sign in with your name and password or with Quick Connect. If your server has a
self-signed certificate, Sonarune shows its fingerprint and asks you once.

### Updates

The app looks for a new version when it starts and installs it from the settings when you say so. The check can be
switched off. The portable version has to be updated by hand.

If you still have **Jellysic** 0.5.x, the old name of this app, run the new installer over it once. Your sign-in, settings
and queue are kept.

## What it can do

- **Playback:** FLAC, MP3, Vorbis, WAV and Opus, gapless or with crossfade, at 0.5 to 2 times the speed
- **Sound:** 10-band equalizer, equal loudness per track or album, choice of output device
- **Library:** albums, artists, genres, favorites, search, tag editing for many tracks at once
- **Queue and playlists:** drag and drop, undo, remove duplicates; the queue survives a restart
- **Discover:** similar tracks by sound without a server plugin, instant mixes, smart views and an auto-DJ that keeps the
  music going
- **Lyrics:** synced by line or word, in a panel or fullscreen
- **Visualizer:** 393 MilkDrop presets, also in its own window for a second monitor
- **Desktop:** media keys, tray, mini player, sleep timer, keyboard shortcuts and a command palette with Ctrl+K
- **Statistics:** your play history and a year in review, stored only on your computer
- **ListenBrainz** scrobbling

The interface is in English and German. The full list is in [docs/features.md](docs/features.md), and the
[walkthrough](docs/usage.md) shows how everything works.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/now-playing.png" alt="Now playing with the cover backdrop and the queue"></td>
    <td width="50%"><img src="docs/screenshots/visualizer.png" alt="A MilkDrop preset filling the window"></td>
  </tr>
  <tr>
    <td align="center"><b>Now playing</b>: cover backdrop, waveform, up next</td>
    <td align="center"><b>Visualizer</b>: 393 MilkDrop presets via Butterchurn</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/album.png" alt="Album view with its track list"></td>
    <td><img src="docs/screenshots/discover.png" alt="Discover hub with random albums and genres"></td>
  </tr>
  <tr>
    <td align="center"><b>Album</b>: tracks, favorites, queue actions</td>
    <td align="center"><b>Discover</b>: random albums, genres, instant mixes</td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b></summary>

<table>
  <tr>
    <td><img src="docs/screenshots/albums.png" alt="The album grid"></td>
    <td><img src="docs/screenshots/artist.png" alt="Artist page"></td>
  </tr>
  <tr>
    <td align="center"><b>Library</b>: virtualized grid, A–Z scrubber</td>
    <td align="center"><b>Artist</b>: albums, top tracks, similar artists</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/queue.png" alt="The queue panel open beside the library"></td>
    <td><img src="docs/screenshots/search.png" alt="Search results"></td>
  </tr>
  <tr>
    <td align="center"><b>Queue</b>: drag to reorder, one-step undo</td>
    <td align="center"><b>Search</b>: across albums, artists and tracks</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/playlist.png" alt="A playlist with its tracks"></td>
    <td><img src="docs/screenshots/settings.png" alt="Settings"></td>
  </tr>
  <tr>
    <td align="center"><b>Playlists</b>: reorder, dedup, transfer</td>
    <td align="center"><b>Settings</b>: EQ, output device, accent, shortcuts</td>
  </tr>
</table>

</details>

<sub>Screenshots come from a generated demo library
(<a href="scripts/devserver/README.md"><code>scripts/devserver</code></a>).
The artists, albums and cover art are invented. Nothing here is anyone's real
collection.</sub>

## How it compares

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/bench-dark.svg">
    <img src="docs/bench-light.svg" alt="Four Jellyfin music clients measured on the same library, shorter is better. Installer: Sonarune 7.2, Supersonic 49.8, Sonixd 81.7, Feishin 178 MB. On disk: 28, 169, 332, 644 MB. Launch to window: 177, 594, 719, 722 ms. Working set: 427, 198, 406, 760 MB. Private bytes: 273, 404, 213, 464 MB. Idle CPU: 0.65, 0.2, 4.95, 2.1 percent." width="900">
  </picture>
</p>

Sonarune has the smallest installer, needs the least disk space and opens its window first. Supersonic uses less memory
and less CPU. In the background, with music playing, Sonarune goes down from 442 to 115 MB. Measured with Sonarune 0.1.0;
the numbers, how they were measured and what they mean are in [docs/comparison.md](docs/comparison.md).

## Privacy and security

Sonarune has no server of its own and no telemetry. It talks to your Jellyfin server and asks GitHub for updates; services
like ListenBrainz only when you switch them on. Your sign-in is kept in the credential store of the system. Details are in
the [privacy policy](PRIVACY.md).

Please report security problems privately as described in [SECURITY.md](SECURITY.md).

## For developers

Sonarune is built with Tauri 2, Svelte 5 and Rust. [CONTRIBUTING.md](CONTRIBUTING.md) explains the setup, also how to work
without a Jellyfin server. Then:

```sh
npm install
npm run tauri dev
npm run verify     # all checks that CI runs
```

[docs/architecture.md](docs/architecture.md) shows how it works inside, [docs/testing.md](docs/testing.md) how it is
tested.

Issues and pull requests are welcome. Large parts of Sonarune were written with an AI assistant, and the maintainer
reviews and tests the result. The rules for contributions with AI are in [AI_POLICY.md](AI_POLICY.md). By taking part you
agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[GPL-3.0-or-later](LICENSE). Copyright (C) 2026 Ariazonaa.

Sonarune contains no code or assets from Feishin and bundles no third-party source. Its dependencies are permissively
licensed (MIT, Apache-2.0, ISC), except **Symphonia** (MPL-2.0), which is used unchanged. Decoding also uses **libopus**
(BSD-3-Clause), the visualizer uses **Butterchurn** (MIT).

Jellyfin is a trademark of the Jellyfin project. Sonarune is an independent client and is not affiliated with or endorsed
by it.

## Deutsch

**Sonarune spielt die Musik von deinem eigenen Jellyfin-Server am PC**, unter Windows und Linux. Es kann unter anderem
lückenlose Wiedergabe, Equalizer, Songtexte, Visualizer, Mini-Player und Medientasten. Die Oberfläche gibt es auf Deutsch
und Englisch. Du brauchst einen Jellyfin-Server ab Version 10.11.

- **Windows:** `winget install Ariazonaa.Sonarune`, oder das Setup aus dem
  [neuesten Release](https://github.com/Ariazonaa/sonarune/releases/latest). Es ist nicht signiert. Warnt Windows beim
  ersten Start, auf **Weitere Informationen** und dann auf **Trotzdem ausführen** klicken.
- **Linux:** `.deb` für Debian und Ubuntu oder AppImage, beides im selben Release.

Beim ersten Start die Adresse deines Servers eingeben und anmelden. Fehler und Wünsche gern auf Deutsch als
[Issue](https://github.com/Ariazonaa/sonarune/issues).
