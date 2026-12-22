# Ventra

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/ventra-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/ventra-releases/issues/new/choose)

A fast, lightweight Windows app for LCD fan screens: live sensor themes, GIFs and videos, synced animations across several fans, and a theme editor. One file, no installer, about 80 MB of memory in the tray.

**[Download the latest release](https://github.com/kaanduzbastilar/ventra-releases/releases/latest)**

<img src="assets/themes.png" width="780" alt="Built-in themes drawn with sample sensor values" />

## Features

- **Live themes:** CPU and GPU temperature, load, power and clock, memory, fan speed and time on the fan screen, up to 60 fps. 40+ built-in themes, including 3D and particle effects.
- **GIFs and videos:** put your own file on the screen, or search Giphy. With several fans, one GIF is split across the screens and plays in sync; or give every fan its own GIF and let them play together or take turns.
- **Music:** bars, ring or wave that follow the sound of your PC, plus the current song title, artist, cover art and synced lyrics. Sound is never recorded.
- **Screen mirroring:** show your PC screen on the fan display, zoomed, cropped or following the mouse.
- **Theme editor:** text, values, rings, bars, charts, images and effects. Text can scroll, glow, glitch, type itself or circle the screen. Themes can be exported and shared.
- **Screen memory:** set the clip the screen plays by itself at startup and while Ventra is closed.
- **Per-screen settings:** brightness, rotation and theme for each screen; turn any screen off on its own.
- **Sleep mode:** screens turn off when Windows locks or after an idle time.
- **Updates:** Ventra checks this page and can update itself; each download is verified with SHA-256 before it is installed.
- **English and Turkish:** follows your Windows language; change it in Settings → Appearance.

## Install on Windows x64

1. Download the file ending in `windows_x64.zip` from [Releases](https://github.com/kaanduzbastilar/ventra-releases/releases/latest) and extract it.
2. Close the Jungle Leopard app, then run `Ventra.exe`. Only one program can use the screen at a time; Ventra can close the original app for you.
3. On first start Ventra offers to **install** itself: it goes to Program Files, gets Start menu and desktop shortcuts, and can be removed from Windows' *Installed apps*. You can also keep using it without installing, or install later from Settings → Startup.
4. For CPU temperature and motherboard fan speeds, click **Grant admin rights** on the dashboard once. After that Ventra always starts with admin rights, without a UAC prompt.

The app is unsigned, so Windows SmartScreen may show a warning (More info → Run anyway).

## Supported devices

| Device | USB | Status |
|---|---|---|
| Jungle Leopard Interstellar V4 LCD fan (1.5", 360×360) | `33C3:7792` | **Full support**, tested daily (firmware 4.6) |
| Jungle Leopard fan / ARGB controller | `1A86:8040`–`8044` (and `A012`, `AA12`) | Fan curve and per-channel speed. RGB effects and RPM reading not yet |
| Jungle Leopard 5.5", 6.67", 9.16" and 11.88" case screens | `33C3:7788`, `33C3:7814` | Same protocol as the fan LCD, **untested** on real hardware |
| HID screens, liquid cooler, keyboard | | Recognized, no driver yet |

Using one of the untested devices? Please [open an issue](https://github.com/kaanduzbastilar/ventra-releases/issues/new/choose) with the file from Devices → **Diagnostic log**, so support can be confirmed.

Motherboard fans (CPU_FAN, SYS_FAN) are shown on the dashboard but controlled by your BIOS (Smart Fan) or the board's own tool.

## Firmware

Ventra shows the screen's firmware version and tells you when the manufacturer publishes a newer one. **Update** downloads the official file from the manufacturer's server, checks that it is complete, undamaged and made for your exact screen model, and writes it. The original app isn't needed for TXW818 screens like the one above. Ventra never writes modified firmware. For other screen families, **Update with the original app** releases the screen, opens the Jungle Leopard app, and takes the screen back when you close it.

## Privacy

Settings and themes stay in `%APPDATA%\Ventra`. Ventra checks this page for new versions and the manufacturer's public firmware list; nothing about you or your PC is sent, and both checks can be turned off in Settings. Giphy search works out of the box; Giphy receives only your search term, when you use it. Lyrics come from lrclib.net: the song title, artist and length are sent there only while a theme with lyrics is shown.

## Verify your download

Compare the SHA-256 of the zip with its line in `SHA256SUMS.txt` on the release:

```powershell
Get-FileHash .\Ventra_X.Y.Z_windows_x64.zip -Algorithm SHA256
```

Independent software, not affiliated with Jungle Leopard or GIPHY. This repository hosts downloads and support.
