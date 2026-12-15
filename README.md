<p align="center">
  <img src="media/icon.png" width="96" alt="Uxie Island alien mascot">
</p>

<h1 align="center">Uxie Island</h1>

<p align="center">A dynamic island for Windows.</p>

Uxie Island is a little black pill that sits at the top of my screen, like the Dynamic Island on an iPhone. At rest it shows the time and my next reminder. When something happens it changes shape to show it: a song, earbuds connecting, a timer, a recording, or [Uxie](https://github.com/Manoj-lab777/uxie) listening. Hover over it for a quick glance, click it and it grows into a full panel of tools.

It runs as its own app, and Uxie has it built in too.

> **This is a showcase repo.** The source code is private.

| Controls | Stats | Customize |
|---|---|---|
| ![Controls tab with Wi-Fi, Bluetooth and dark mode tiles](media/screenshot-controls.jpg) | ![Stats tab describing CPU, memory and graphics in plain words](media/screenshot-stats.jpg) | ![Customize tab with a live preview of the pill and mascot picker](media/screenshot-customize.jpg) |

## What's on the pill

- **Now playing:** album cover, title, artist and bars that dance in the cover's colour, with lyrics that slide in on time (Tamil and Hindi songs in English letters).
- **Volume and brightness:** a row of ticks that glides to the new level.
- **Timer:** a progress ring and the time left.
- **Notices:** earbuds connected with their battery, timer done and more.
- **A white alien mascot** that blinks, wears headphones for music and gets sleepy late at night.
- It **hides by itself** when a game or video goes fullscreen, and can **step aside** when an app window is under it.

## The panel

| Tab | What it does |
|---|---|
| Customize | Mascot, colours, finishes, glass, letters on the pill |
| Controls | Wi-Fi, Bluetooth, dark mode, volume, brightness |
| Music | Big cover, controls, three lines of lyrics |
| Today | Reminder cards, timer, a morning briefing |
| Stats | CPU, memory and GPU in plain words, with live sparklines |
| Clipboard | Copy history with search and filters (password-manager copies are never kept) |
| Apps | My app list |
| Wallpaper | Set wallpapers from recent ones or by topic |
| Power | Lock, sleep, restart, shut down |

All the motion is springs: it swells on hover, squishes on press and morphs smoothly between pill and panel.

## Built with

Python 3.12, a native pill window drawn per-pixel, a WebView2 panel, Windows media sessions for now-playing, LRCLIB for lyrics.

## Status

Built in November 2026. Running every day on my laptop.

## Copyright

Copyright (c) 2026 Manoj ([@Manoj-lab777](https://github.com/Manoj-lab777)). All rights reserved. See [COPYRIGHT.md](COPYRIGHT.md).
