<p align="center"><img src="banner.png" alt="Airplayn: movies and shows from your Mac to your Apple TV, in 4K HDR" width="100%"></p>

Airplayn is an app for browsing movies and shows and playing them from your own sources. On a Mac it also sends them to an Apple TV over AirPlay.

It doesn't host or provide any video. It plays your own files, links you open, and streams from an [AIOStreams](https://github.com/Viren070/AIOStreams) setup you connect yourself. Only watch what you have the right to.

## Download

| | Download | Works on |
|---|---|---|
| **Mac** | [Airplayn 1.3](https://github.com/natekalos/airplayn-downloads/releases/download/v1.3/Airplayn-1.3.dmg) | macOS 13.5 or later, Apple silicon and Intel |
| **Mac** (preview) | [Airplayn 2.0 beta 5](https://github.com/natekalos/airplayn-downloads/releases/download/v2.0.0-beta.5/Airplayn-2.0.0-beta.5-mac.dmg) | macOS 13.5 or later, Apple silicon and Intel |
| **Windows** (preview) | [Airplayn 2.0 beta 5](https://github.com/natekalos/airplayn-downloads/releases/download/v2.0.0-beta.5/Airplayn-2.0.0-beta.5-windows-setup.exe) | 64-bit Windows 10 or 11 |
| **Linux** (preview) | [Airplayn 2.0 beta 5](https://github.com/natekalos/airplayn-downloads/releases/download/v2.0.0-beta.5/airplayn-2.0.0-beta.5-linux-amd64.deb) | Ubuntu 24.04, Debian 13 or newer, 64-bit Intel or AMD |

On a Mac, Airplayn 1.3 is the finished version. Airplayn 2.0 is new and still being tested. [What's known to be missing or untested](notes/2.0.0-beta.5.md)

## Install

**Mac.** Open the download and drag Airplayn into Applications. The first time you open it, macOS says it can't verify it, because it isn't signed with a paid Apple Developer account. You only need to do this once:

1. Open Airplayn. When macOS stops it, click **Done**, not Move to Trash.

   <img src="images/mac-1-done.png" alt="Drawing of the macOS message, with the Done button marked" width="480">
2. Within an hour, open **System Settings > Privacy & Security**, scroll down to **Security** and click **Open Anyway**.

   <img src="images/mac-2-settings.png" alt="Drawing of Privacy & Security in System Settings, with the Open Anyway button marked" width="480">
3. Click **Open Anyway** once more, and use Touch ID or your Mac's password.

   <img src="images/mac-3-open.png" alt="Drawing of the last message, with the Open Anyway button marked" width="480">

These are drawings, so the windows on your Mac look a little different, and their exact words depend on your version of macOS.

If macOS asks to find devices on your local network, allow it, or your Apple TV won't show up.

**Mac preview.** It installs the same way, as **Airplayn 2**, next to Airplayn 1.3. The first time it opens, it copies your history, My List, settings and AIOStreams link from 1.3, and leaves 1.3 as it was. macOS may ask if it can read the saved link.

**Windows.** Open the download. Windows may say it protected your PC, because the installer isn't signed. Click **More info**, then **Run anyway**. It installs for you only, so it needs no administrator.

**Linux.** In the folder you downloaded it to, run:

```sh
sudo apt install ./airplayn-2.0.0-beta.5-linux-amd64.deb
```

To check a download, compare its SHA-256 with the one in its notes: [1.3](notes/1.3.md), [2.0 beta 5](notes/2.0.0-beta.5.md).

## Privacy

- No accounts, ads or analytics. Your history stays on your computer.
- By default, Airplayn only uses the internet through a VPN and stops if it drops. You can choose your normal connection on the welcome screen or in Settings.
- Your AIOStreams link is kept in your system's own password store, never written to the log, and never given to guests.
- Airplayn 2.0 looks at this page's releases on GitHub to tell you about new versions. You can turn that off in Settings.
- Titles and artwork come from Stremio's public catalog, and the in-theaters list comes from Wikipedia.
- In Watch Together, messages pass through public relays that can't read them. When someone shares a stream, the video goes straight between your computers, encrypted, or through a relay run by [iroh](https://www.iroh.computer) that can't see it. The person sharing and their guests can see each other's IP address: the VPN's if you use one, otherwise your home's.

## Software inside Airplayn

Airplayn runs ffmpeg as a separate program. It is free software under the [GNU GPL version 3](licenses/GPL-3.0.txt), and you can get its source code. [Third-party software, licenses and source code](THIRD-PARTY.md)

Airplayn isn't affiliated with Apple, AIOStreams, FFmpeg, Jellyfin, mpv, Stremio or Wikipedia. AirPlay, Apple TV and macOS are trademarks of Apple Inc.
