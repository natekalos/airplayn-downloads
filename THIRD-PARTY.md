# Third-party software in Airplayn

## Source code of ffmpeg

Every download here contains ffmpeg and ffprobe 8.1.3-2, unmodified, in Jellyfin's portable build. They are licensed under the [GNU GPL version 3](licenses/GPL-3.0.txt). Their source code, with the build scripts that fetch and build the libraries inside them, is free to download:

- Source code: https://github.com/jellyfin/jellyfin-ffmpeg/tree/v8.1.3-2
- As one file: https://github.com/jellyfin/jellyfin-ffmpeg/archive/refs/tags/v8.1.3-2.tar.gz
- The programs as Jellyfin publishes them: https://github.com/jellyfin/jellyfin-ffmpeg/releases/tag/v8.1.3-2

## Airplayn 1.3 for Mac

| Program | License | Source code |
|---|---|---|
| ffmpeg, ffprobe 8.1.3-2 | [GPL version 3](licenses/GPL-3.0.txt) | Above |
| Node.js 26.15.1 | [MIT, with other licenses for its parts](licenses/node-LICENSE.txt) | https://github.com/nodejs/node/tree/v26.15.1 |

## Airplayn 2.0 for Windows and Linux

The interface is made with [Slint](https://slint.dev), used under its royalty-free license.

| Program | License | Source code |
|---|---|---|
| ffmpeg, ffprobe 8.1.3-2 | [GPL version 3](licenses/GPL-3.0.txt) | Above |
| mpv (libmpv), on Windows. You may replace `libmpv-2.dll` with your own build. | [LGPL version 2.1](licenses/LGPL-2.1.txt) or later | https://github.com/mpv-player/mpv/tree/af4a2cd749, built by https://github.com/zhongfly/mpv-winbuild |
| Inter (font) | [SIL Open Font License 1.1](licenses/LICENSE-Inter.txt) | https://github.com/rsms/inter |
| Framework7 Icons | [MIT](licenses/LICENSE-framework7-icons.txt) | https://github.com/framework7io/framework7-icons |

The Rust libraries inside the app are listed in the app's own license folder, with their license texts: `licenses` beside the app on Windows, and `/usr/share/doc/airplayn` on Linux.
