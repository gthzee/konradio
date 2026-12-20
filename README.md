# könradio

**könradio is an internet radio player for Windows.** Find live stations from around the world, see what’s playing, and tune the sound with a ten-band equalizer. Recent history makes it easy to find a station or track you heard earlier.

`2.0 Preview` · `Windows x64 / x86` · [GPL-3.0-only](./LICENSE)

![könradio’s Discover page in dark mode, showing Radio Browser stations and the country and bitrate filters](./app.png)

![könradio’s Now playing in dark mode, showing playback, station name and the spectrum and bitrate](./play.png)

## Get started

Grab the **Setup EXE** or **Portable ZIP** for your system from **Releases**. Setup asks for administrator approval and adds desktop and Start menu shortcuts. The portable version needs no install: extract the whole ZIP, then run `konradio.exe` from the extracted folder so it can find its libraries and plugins.

Open **Discover**, choose **Radio Browser** or **Rcast**, and click a station to tune in. The default filter is **16 kbps**; pick **Any bitrate** if your search comes up empty or you want to see more stations.

## Features

### Discover

- **Two station directories:** search Radio Browser and Rcast by name, filter by listed bitrate, or narrow by country in Radio Browser.
- **Check the stream before switching:** use **Check bitrate** without interrupting playback. The directory’s listed bitrate can differ from what the stream actually delivers. **Unreachable** means the URL didn’t respond on that attempt, not necessarily that the broadcaster is offline.
- **Control discovery traffic:** the **Internet** setting adjusts how many results are requested per batch, not the stream’s bitrate. Turn off startup discovery if you’d rather search only when needed.

### Now Playing

- **See what’s on:** track title and artwork when available, plus codec, measured stream bitrate, and the directory’s listed rate when stream details are shown. Long titles can scroll, and track titles can be copied from Recent.
- **Shape the sound:** a collapsible ten-band EQ, **−12 to +12 dB** preamp, genre presets, and per-station EQ profiles.
- **Watch the spectrum:** an optional Winamp-style visualizer. Pick **Dark** or **Light** and a gradient accent to go with it.
- **Stay tuned in:** auto reconnect can retry indefinitely or stop after a time limit. Pausing or stopping cancels retries. A slow stream may take time to open, but playback connections run separately from the window.

### Recent and everyday controls

- **Find it again:** **Recent** keeps stations and tracks in separate lists. Tune in to a saved station, copy a track title, remove individual entries, or clear both lists. Track history is a record of what played, not a replay library.
- **Use the taskbar:** hover over the könradio icon for **Play/Pause**, **Stop**, and **Mute/Unmute**, even when minimized. Windows supplies the normal preview; the spectrum may appear static there.
- **Set a sleep timer:** choose from preset durations from **1 to 120 minutes**, then stop the stream, close könradio, or force Windows to shut down. The timer runs while minimized. **Force shutdown** requires confirmation and can close other apps without saving their work.
- **Choose what to load or keep:** switch artwork off, or choose station artwork first (the default) or track artwork first, with the other as a fallback. Listening history is optional.

## Install, uninstall, and compatibility

- Setup defaults to Program Files. `konradio.exe` and `uninstaller.exe` sit directly inside the `könradio` folder. The uninstaller lets you keep or remove settings (including EQ) and Recent history separately; both are kept by default.
- Installed and portable copies share `%LOCALAPPDATA%\konradio\` for preferences, EQ profiles, and history. Portable means no installation is required, not that settings stay in the extracted folder.
- könradio is designed for **Windows 7 SP1 and newer**. This release is a preview.
- The experimental spectrum uses local audio capture. **Use system audio** may also visualize audio from other apps on the default playback device. It doesn’t save or upload recordings.

## Thanks and credits

Thanks to the stations that put their broadcasts online, and to the people who make those stations easier to find.

- **[Radio Browser](https://www.radio-browser.info/)** and **[Rcast](https://www.rcast.net/)** — the station directories. könradio is an independent player, not affiliated with either service or the listed stations.
- **[VideoLAN](https://www.videolan.org/)** — libVLC for playback, metadata, and EQ. The bundled version is **3.0.21**; see the VLC notices and [upstream source](https://download.videolan.org/pub/videolan/vlc/3.0.21/vlc-3.0.21.tar.xz).
- **[Mbed TLS](https://github.com/Mbed-TLS/mbedtls/releases/tag/mbedtls-3.6.8)** — HTTPS, and **[Mozilla](https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/)** and **[curl CA Extract](https://curl.se/docs/caextract.html)** — the root certificate data and PEM bundle.
- **[Niels Lohmann and contributors](https://github.com/nlohmann/json)** — JSON for Modern C++ ([MIT notice](./licenses/nlohmann-json-MIT.txt)).
- **[pycountry](https://github.com/pycountry/pycountry)** and **[Debian iso-codes](https://salsa.debian.org/iso-codes-team/iso-codes)** — country names and codes.
- **[CMake](https://cmake.org/)** and **[NSIS](https://nsis.sourceforge.io/)** — build and packaging tools.

## License

könradio’s own code is licensed under the **GNU General Public License, version 3 only**. See [LICENSE](./LICENSE). Third-party components keep their own licenses and notices; this repository does not license broadcasters’ streams, artwork, or metadata.
