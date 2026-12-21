# Ventra

**English** · [Türkçe](README.tr.md) &nbsp; / &nbsp; [Releases](https://github.com/kaanduzbastilar/ventra-releases/releases) · [Report a bug or suggest a feature](https://github.com/kaanduzbastilar/ventra-releases/issues/new/choose)

Live themes, GIFs and sensor readouts for LCD fan screens. A single file for Windows, no installer.

**[Download the latest release](https://github.com/kaanduzbastilar/ventra-releases/releases/latest)**

<img src="assets/themes.png" width="780" alt="Built-in themes drawn with sample sensor values" />

## Install on Windows x64

1. Under Releases, choose the file ending in `windows_x64.zip` and extract it.
2. Close the Jungle Leopard app, then run `Ventra.exe`. Only one program can use the screen at a time.
3. For CPU temperature and motherboard fan speeds, select **Yönetici olarak aç** (open as administrator).

The app is unsigned, so Windows SmartScreen may show a warning. The interface is in Turkish.

## Supported screens

Tested with one device: the Jungle Leopard 1.5-inch 360×360 LCD fan screen (USB `33C3:7792`, firmware 4.6). Other models may work but are untested.

## Using Ventra

- **Panel** shows CPU, GPU and memory, a live preview of the screen and the theme gallery.
- **GIF / video koy** puts your own file on the screen. **Giphy** opens search and needs your own free key from [developers.giphy.com](https://developers.giphy.com/dashboard/).
- **Tema Editörü** builds themes from text, values, gauges, images and effects. Text can scroll, glow, glitch, type itself or circle the screen.
- **Ayarlar** has the accent color, sleep mode and the clips the screen plays by itself at startup and in standby. Writing a clip replaces the factory one, and Ventra cannot restore it.

Ventra reads motherboard fan speeds but does not change them. Set those in the BIOS.

## Privacy

Settings and themes stay in `%APPDATA%\Ventra`. At startup Ventra checks this page for a new version and the manufacturer's public list for firmware versions. Both checks can be turned off in **Ayarlar**. Giphy receives your search term and key only when you use it.

## Verify your download

Compare the SHA-256 of your download with the matching line in `SHA256SUMS.txt` on the release. Replace the sample filename with your download in `Get-FileHash .\file.zip -Algorithm SHA256`.

Independent software, unaffiliated with Jungle Leopard or GIPHY. This repository hosts downloads and support.
