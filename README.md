<p align="center"><img src="banner.png" alt="Airplayn: movies and shows from your Mac to your Apple TV, in 4K HDR" width="100%"></p>

Airplayn is an app for browsing movies and shows and playing them from your own sources. On a Mac it also sends them to an Apple TV over AirPlay.

It doesn't host or provide any video. It plays your own files, links you open, and streams from an [AIOStreams](https://github.com/Viren070/AIOStreams) setup you connect yourself. Only watch what you have the right to.

## Download

| | Download | Works on |
|---|---|---|
| **Mac** | [Airplayn 1.3](https://github.com/natekalos/airplayn-downloads/releases/download/v1.3/Airplayn-1.3.dmg) | macOS 13.5 or later, Apple silicon and Intel |
| **Windows** (preview) | [Airplayn 2.0 beta 1](https://github.com/natekalos/airplayn-downloads/releases/download/v2.0.0-beta.1/Airplayn-2.0.0-beta.1-windows-setup.exe) | 64-bit Windows 10 or 11 |
| **Linux** (preview) | [Airplayn 2.0 beta 1](https://github.com/natekalos/airplayn-downloads/releases/download/v2.0.0-beta.1/airplayn-2.0.0-beta.1-linux-amd64.deb) | Ubuntu 24.04, Debian 13 or newer, 64-bit Intel or AMD |

The Windows and Linux apps are new and still being tested. [What's known to be missing or untested](https://github.com/natekalos/airplayn-downloads/releases/tag/v2.0.0-beta.1)

## Install

**Mac.** Open the download and drag Airplayn into Applications. The first time you open it, macOS says it can't verify it, because it isn't signed with a paid Apple Developer account. Click **Done**, then go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. If macOS asks to find devices on your local network, allow it, or your Apple TV won't show up.

**Windows.** Open the download. Windows may say it protected your PC, because the installer isn't signed. Click **More info**, then **Run anyway**. It installs for you only, so it needs no administrator.

**Linux.** In the folder you downloaded it to, run:

```sh
sudo apt install ./airplayn-2.0.0-beta.1-linux-amd64.deb
```

To check a download, compare its SHA-256 with the one on its release page.

## Privacy

- No accounts, ads or analytics. Your history stays on your computer.
- By default, Airplayn only uses the internet through a VPN and stops if it drops. You can choose your normal connection on the welcome screen or in Settings.
- Your AIOStreams link is kept in your system's own password store, never written to the log, and never given to guests.
- Titles and artwork come from Stremio's public catalog, and the in-theaters list comes from Wikipedia. Watch Together's messages pass through public relays that can't read them, and the person who shares a stream sees a guest's IP address.

## Software inside Airplayn

Airplayn runs ffmpeg as a separate program. It is free software under the [GNU GPL version 3](licenses/GPL-3.0.txt), and you can get its source code. [Third-party software, licenses and source code](THIRD-PARTY.md)

Airplayn isn't affiliated with Apple, AIOStreams, FFmpeg, Jellyfin, mpv, Stremio or Wikipedia. AirPlay, Apple TV and macOS are trademarks of Apple Inc.
