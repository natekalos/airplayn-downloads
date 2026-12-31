# Third-party software in Airplayn

## Source code of ffmpeg

The Mac, Windows and Linux downloads contain ffmpeg and ffprobe 8.1.3-2, unmodified, in Jellyfin's portable build. They are licensed under the [GNU GPL version 3](licenses/GPL-3.0.txt). Their source code, with the build scripts that fetch and build the libraries inside them, is free to download:

- Source code: https://github.com/jellyfin/jellyfin-ffmpeg/tree/v8.1.3-2
- As one file: https://github.com/jellyfin/jellyfin-ffmpeg/archive/refs/tags/v8.1.3-2.tar.gz
- The programs as Jellyfin publishes them: https://github.com/jellyfin/jellyfin-ffmpeg/releases/tag/v8.1.3-2

The Mac downloads need one file for both kinds of Mac, so Jellyfin's Apple silicon and Intel programs are joined into one and signed again. Their code isn't changed.

## Airplayn 1.3 for Mac

| Program | License | Source code |
|---|---|---|
| ffmpeg, ffprobe 8.1.3-2 | [GPL version 3](licenses/GPL-3.0.txt) | Above |
| Node.js 26.15.1 | [MIT, with other licenses for its parts](licenses/node-LICENSE.txt) | https://github.com/nodejs/node/tree/v26.15.1 |

## Airplayn 2.0 for Windows, Linux and Mac (preview)

The interface is made with [Slint](https://slint.dev), used under its royalty-free license.

| Program | License | Source code |
|---|---|---|
| ffmpeg, ffprobe 8.1.3-2 | [GPL version 3](licenses/GPL-3.0.txt) | Above |
| mpv (libmpv), only in the Windows download. You may replace `libmpv-2.dll` with your own build. | [LGPL version 2.1](licenses/LGPL-2.1.txt) or later | https://github.com/mpv-player/mpv/tree/af4a2cd749, built by https://github.com/zhongfly/mpv-winbuild |
| OpenSSL 4.1.0 | [Apache License 2.0](licenses/Apache-2.0-OpenSSL.txt) | https://github.com/openssl/openssl/tree/openssl-4.1.0 |
| Cantarell (font), only in the Linux download | [SIL Open Font License 1.1](licenses/LICENSE-Cantarell.txt) | https://gitlab.gnome.org/GNOME/cantarell-fonts |
| MinGW-w64 (startup code), only in the Windows download | [Several permissive licenses](licenses/mingw-w64.txt) | https://www.mingw-w64.org |
| Inter (font) | [SIL Open Font License 1.1](licenses/LICENSE-Inter.txt) | https://github.com/rsms/inter |
| Framework7 Icons | [MIT](licenses/LICENSE-framework7-icons.txt) | https://github.com/framework7io/framework7-icons |

The Rust libraries inside the app are listed in the app's own license folder, with their license texts: `licenses` beside the app on Windows, `/usr/share/doc/airplayn` on Linux, and `Contents/Resources/licenses` inside Airplayn 2 on a Mac (Control-click the app and choose **Show Package Contents**).

One of them, option-ext 0.2.0, is under the Mozilla Public License 2.0. It is unmodified, and its source code is at https://crates.io/crates/option-ext/0.2.0.

## Airplayn 2.0 for iPhone (preview)

| Program | License | Source code |
|---|---|---|
| FFmpeg 8.1.4, without its GPL parts, as the separate library `AirplaynFF.framework`. You may replace it with your own build. | [LGPL version 2.1](licenses/LGPL-2.1.txt) or later | [airplayn-ios-ffmpeg-8.1.4-source.tar.gz](https://github.com/natekalos/airplayn-downloads/releases/download/v2.0.0-beta.6/airplayn-ios-ffmpeg-8.1.4-source.tar.gz), with steps for replacing it. FFmpeg itself is unchanged: https://github.com/FFmpeg/FFmpeg/tree/n8.1.4 |
| OpenSSL 4.1.0 | [Apache License 2.0](licenses/Apache-2.0-OpenSSL.txt) | https://github.com/openssl/openssl/tree/openssl-4.1.0 |
| Slint, Inter and Framework7 Icons | As for Windows, Linux and Mac | Above |

You may change Airplayn for your own use and reverse engineer it to fix problems with such changes. The Rust libraries inside the app are listed in `Payload/Airplayn.app/licenses` in the download, with their license texts.
