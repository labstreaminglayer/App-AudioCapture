# Third-party notices - AudioCapture

AudioCapture itself is MIT licensed (see `LICENSE`). Release builds bundle the
third-party components below. Full license texts are in the `licenses/`
directory next to this file (macOS: `AudioCapture.app/Contents/Resources/licenses/`).

| Component | Version | License | Bundled in |
|---|---|---|---|
| liblsl | `LSL_FETCH_REF` in `CMakeLists.txt` | MIT (`licenses/liblsl-MIT.txt`) | macOS (`lsl.framework`), Windows, Linux (shared library) |
| Qt 6 (Core, Gui, Widgets, Svg, DBus, Multimedia, Network, plugins) | 6.8.3 in the macOS release (Qt 6.8.* installed by CI via `jurplel/install-qt-action`) | LGPL-3.0 (`licenses/LGPL-3.0.txt`, `licenses/GPL-3.0.txt`) | macOS app bundle, Windows (windeployqt). Linux .deb packages depend on the system Qt and do not bundle it |
| FFmpeg libavcodec, libavformat, libavutil, libswresample, libswscale | 7.1 (libavcodec 61.19.100), the build shipped inside Qt 6.8's Multimedia FFmpeg backend | LGPL-2.1-or-later (`licenses/LGPL-2.1.txt`) | macOS app bundle, Windows (if deployed by windeployqt). Not bundled on Linux |

## LGPL components: source and replacement

Qt and FFmpeg are dynamically linked (shared libraries / frameworks inside the
application bundle) and may be replaced with your own build of the same
library version; the application does not need to be relinked. On macOS,
replace the file in `AudioCapture.app/Contents/Frameworks` (re-sign the app
afterwards with `codesign`).

Corresponding source code for the bundled versions:

- Qt: https://download.qt.io/official_releases/qt/ (e.g. `6.8/6.8.3/submodules/`), repositories at https://code.qt.io/cgit/qt/
- FFmpeg: https://ffmpeg.org/download.html (release 7.1; https://ffmpeg.org/releases/). The FFmpeg libraries are built by the Qt Project for Qt Multimedia, which publishes its FFmpeg build recipe in the `qtmultimedia` repository; they are LGPL builds (no GPL or non-free components enabled).

## Other components

- liblsl: https://github.com/sccn/liblsl (MIT). Its license text is `licenses/liblsl-MIT.txt`.
