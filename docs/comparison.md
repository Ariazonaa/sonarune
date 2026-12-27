# How Sonarune compares

Four Jellyfin music clients for Windows, measured the same way.

All four ran against the same local Jellyfin stand-in
([`scripts/devserver`](../scripts/devserver/README.md)) with the same 10-album
library, signed in, idle on their library view, default window size. Sonarune was version 0.1.0
(September 2026); newer versions have not been measured again. Each run
settles for 15 seconds, then samples for 45. Two runs per client, median of the
settled samples. Memory is summed across the whole process tree, because a
browser engine spreads itself over several processes and counting only the
parent would flatter it. One Windows 11 machine, so read the shape rather than
the exact digits.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="bench-dark.svg">
    <img src="bench-light.svg" alt="Four Jellyfin music clients measured on the same library, shorter is better. Installer: Sonarune 7.2, Supersonic 49.8, Sonixd 81.7, Feishin 178 MB. On disk: 28, 169, 332, 644 MB. Launch to window: 177, 594, 719, 722 ms. Working set: 427, 198, 406, 760 MB. Private bytes: 273, 404, 213, 464 MB. Idle CPU: 0.65, 0.2, 4.95, 2.1 percent." width="900">
  </picture>
</p>

<details>
<summary><b>The same figures as a table</b></summary>

| | Sonarune 0.1.0 | Supersonic 0.22.1 | Feishin 1.17.0 | Sonixd 0.15.5 |
| --- | ---: | ---: | ---: | ---: |
| Runtime | Rust + WebView2 | Go + Fyne | Electron | Electron |
| Installer | **7.2 MB** | 49.8 MB | 178 MB | 81.7 MB |
| On disk | **28 MB** | 169 MB | 644 MB | 332 MB |
| Launch → window | **177 ms** | 594 ms | 722 ms | 719 ms |
| Memory, working set | 427 MB | **198 MB** | 760 MB | 406 MB |
| Memory, private bytes | 273 MB | 404 MB | 464 MB | **213 MB** |
| CPU, idle | 0.65 % | **0.2 %** | 2.1 % | 4.95 % |
| Processes | 7 | **1** | 6 | 5 |

Sonixd has been archived since February 2024. It is here because it is Feishin's
predecessor and still widely installed, not as a live competitor.

Jellyfin Media Player, the official desktop client, is deliberately absent. It
is a video player that also plays music: its library view is films and series,
so "idle on the library view" would not mean the same thing as it does for the
four above. For scale, its installer is 149 MB and it takes 338 MB on disk.

Reproduce it: start `node scripts/devserver/server.mjs`, sign each client in at
`http://127.0.0.1:8096`, then run
`node scripts/bench.mjs --exe <path> --label <name>` against each. The chart
comes from `node scripts/bench-chart.mjs`.

</details>

Sonarune ships the smallest installer, takes the least disk and opens its
window first, by a wide margin in all three. Supersonic uses the least memory
and the least CPU. Neither result is an accident.

Of Sonarune's 427 MB, about 47 MB is its own process. The rest is WebView2:
116 MB for the browser process, 104 MB for the GPU process, 88 MB for the
renderer, and a handful of utility processes. Supersonic has none of that. It
is a Go program drawing its own widgets, so 198 MB is the whole thing in one
process. That is the trade Sonarune makes: a browser engine for the interface,
paid for in resident memory, in exchange for the web toolchain and a 7 MB
installer, because the engine is already on the machine.

That trade only has to be paid while you are looking at it. Audio runs on a
Rust thread, not in the WebView, so once the window goes to the tray or gets
minimised there is nothing left for the WebView to do, and WebView2 is told to
release the renderer. Measured with a track playing: **442 MB visible, 115 MB
in the background**, with the server still receiving a progress report every
ten seconds throughout. An Electron client cannot do this, because the audio it
would have to keep alive lives inside the renderer it would have to suspend.

Worth flagging: the two memory columns disagree. Supersonic holds 198 MB
resident but commits 404 MB, because Go reserves generously up front. Sonixd is
the reverse. Working set is the closer answer to "how much RAM is this using
right now".

Features overlap more than the framing suggests. Feishin and Supersonic both
have an equalizer, scrobbling and lyrics, and Feishin has a visualizer too.
What Sonarune does differently is where the audio lives.
