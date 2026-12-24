# könradio

**könradio is an internet radio player for Windows.** Find live stations from around the world, see what’s playing, and tune the sound with a ten-band equalizer. Recent history makes it easy to find a station or track you heard earlier.

`2.0 Preview` · `Windows x64 / x86` · [GPL-3.0-only](./LICENSE)

![könradio’s Discover page in dark mode, showing Radio Browser stations and the country and bitrate filters](./app.png)

![könradio’s Now playing in dark mode, showing playback, station name and the spectrum and bitrate](./play.png)

## Get started

Grab the **Setup EXE** or **Portable ZIP** for your system from **Releases**. Setup asks for administrator approval and adds desktop and Start menu shortcuts. The portable version needs no install: extract the whole ZIP, then run `konradio.exe` from the extracted folder so it can find its libraries and plugins.

Open **Discover**, choose **Radio Browser**, **Rcast**, or **Xiph Icecast**, and click a station to tune in. The default filter is **16 kbps**; pick **Any bitrate** if your search comes up empty or you want to see more stations.

## Features

### Discover

- **Three station directories:** search Radio Browser, Rcast, or Xiph Icecast by name. Use `tag:jazz` (or `tag:classical`) for a tag or genre search. Rcast tag results are limited to listings its search returns with matching genre text. Country filtering uses Radio Browser.
- **Check the stream before switching:** use **Check bitrate** without interrupting playback. To check different stations at the same time, enable **Parallel bitrate checks** in Discovery settings and choose a limit of two, three, or four. The directory’s listed bitrate can differ from what the stream actually delivers. **Unreachable** means the URL didn’t respond on that attempt, not necessarily that the broadcaster is offline.
- **See repeat searches sooner:** Discover keeps its own `discovery-cache.json`, separate from listening history. **Auto discovery cache** is off by default. While it is off, Discover searches online without reading or writing the cache. Turn it on to save results, reuse them for repeat searches, and refresh the active search while Discover is open. Turning it off leaves any existing cache file untouched. Set the interval under **Refresh discovery cache**: **15 minutes**, **1 hour** (default), or **24 hours**. Refreshes append only new stream URLs. **No limit** checks successive pages in the background; other Internet profiles check one batch per interval and continue from the next page. Failed checks leave existing results intact.
- **Control discovery traffic:** the **Internet** setting adjusts how many results are requested per batch, not the stream’s bitrate. Turn off startup discovery if you’d rather search only when needed.

### Now Playing

- **See what’s on:** track title and artwork when available, plus codec, measured stream bitrate, and the directory’s listed rate when stream details are shown. Long titles can scroll, and track titles can be copied from Recent.
- **Shape the sound:** a collapsible ten-band EQ, **−12 to +12 dB** preamp, genre presets, and per-station EQ profiles.
- **Watch the spectrum:** an optional Winamp-style visualizer. Pick **Dark** or **Light** and a gradient accent to go with it.
- **Find alternate streams:** Auto reconnect checks the original listing and directory alternatives first. Opt in under **Settings → Now Playing → Find alternate streams (station website)** to also check the listed broadcaster’s HTTPS page for an unambiguous public audio or playlist link. No subdomain guesses or port scans.
- **Stay tuned in:** auto reconnect can retry indefinitely or stop after a time limit. After repeated failures, könradio checks for a replacement stream without asking for a link. It only tries a new URL when the listing ID matches or directory details identify the same station, and saves it in Recent only after it plays. Pausing or stopping cancels retries. Older Recent entries may need to be opened from Discover once to capture the listing ID. A slow stream may take time to open, but playback connections run separately from the window.

### Recent and everyday controls

- **Find it again:** **Recent** keeps stations and tracks in separate lists. Tune in to a saved station, copy a track title, remove individual entries, or clear both lists. Track history is a record of what played, not a replay library.
- **Use the taskbar:** hover over the könradio icon for **Play/Pause**, **Stop**, and **Mute/Unmute**, even when minimized. Windows supplies the normal preview; the spectrum may appear static there.
- **Set a sleep timer:** choose from preset durations from **1 to 120 minutes**, then stop the stream, close könradio, or force Windows to shut down. The timer runs while minimized. **Force shutdown** requires confirmation and can close other apps without saving their work.
- **Choose what to load or keep:** switch artwork off, or choose station artwork first (the default) or track artwork first, with the other as a fallback. Listening history is optional.

## Install, uninstall, and compatibility

- Setup defaults to Program Files. `konradio.exe` and `uninstaller.exe` sit directly inside the `konradio` folder. The uninstaller lets you keep or remove settings (including EQ) and Recent history separately; both are kept by default.
- Installed and portable copies share `%LOCALAPPDATA%\konradio\` for preferences, EQ profiles, and history. Use **Settings → Recent & Privacy → Open app data folder** to find it in File Explorer. Portable means no installation is required, not that settings stay in the extracted folder.
- könradio is designed for **Windows 7 SP1 and newer**. This release is a preview.
- The experimental spectrum uses local audio capture. **Use system audio** may also visualize audio from other apps on the default playback device. It doesn’t save or upload recordings.

## Thanks and credits

Thanks to the stations that put their broadcasts online, and to the people who make those stations easier to find.

- **[Radio Browser](https://www.radio-browser.info/)** and **[Rcast](https://www.rcast.net/)**, and **[Xiph Icecast](https://dir.xiph.org/)** — the station directories. könradio is an independent player, not affiliated with either service or the listed stations.
- **[VideoLAN](https://www.videolan.org/)** — libVLC for playback, metadata, and EQ. The bundled version is **3.0.24**; see the VLC notices and [upstream source](https://download.videolan.org/pub/videolan/vlc/3.0.24/vlc-3.0.24.tar.xz).
- **[Mbed TLS](https://github.com/Mbed-TLS/mbedtls/releases/tag/mbedtls-3.6.8)** — HTTPS, and **[Mozilla](https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/)** and **[curl CA Extract](https://curl.se/docs/caextract.html)** — the root certificate data and PEM bundle.
- **[Niels Lohmann and contributors](https://github.com/nlohmann/json)** — JSON for Modern C++ ([MIT notice](./licenses/nlohmann-json-MIT.txt)).
- **[pycountry](https://github.com/pycountry/pycountry)** and **[Debian iso-codes](https://salsa.debian.org/iso-codes-team/iso-codes)** — country names and codes.
- **[CMake](https://cmake.org/)** and **[NSIS](https://nsis.sourceforge.io/)** — build and packaging tools.

## License

könradio’s own code is licensed under the **GNU General Public License, version 3 only**. See [LICENSE](./LICENSE). Third-party components keep their own licenses and notices; this repository does not license broadcasters’ streams, artwork, or metadata.

