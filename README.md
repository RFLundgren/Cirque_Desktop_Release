# Cirque Desktop Release

Cirque Desktop is a dedicated Windows music client for Navidrome and compatible Subsonic API servers. It is built for people who want a fast self-hosted music app with strong desktop playback, downloads, queue persistence, tray integration, mini-player support, smart mixes, podcasts, folders, Pulse recap surfaces, and richer server-backed insight where available.

Cirque Desktop is not open source. It is currently shared for testing and is planned as donationware when it is ready for wider public use.

## Current Downloads

- Windows x64: GitHub release asset `Cirque.Desktop.v1.0.2.win-x64.zip`
- Windows ARM64: GitHub release asset `Cirque.Desktop.v1.0.2.win-arm64.zip`
- Version: `1.0.2`
- Build type: self-contained packaged Windows executable
- Primary executable: `Cirque.Desktop.App.exe`

Download the asset that matches your PC architecture, extract the zip to a normal folder, then run `Cirque.Desktop.App.exe`.

## Device Compatibility

Cirque Desktop is built for Windows and currently supports these device types:

- Windows x64 PCs: primary packaged desktop release.
- Windows ARM64 PCs: native ARM64 packaged release.

Desktop-specific capabilities include:

- resizable windowed desktop UI
- mini-player mode
- system tray integration
- Windows media transport controls
- keyboard and desktop playback workflow support

## Server Compatibility

Cirque Desktop works with standard Navidrome for the core Subsonic music-client experience. Some newer areas are only visible when the connected server advertises the required optional or experimental endpoints.

### Works With Standard Navidrome

- Connection profiles
- Local, VPN/Tailscale, domain/HTTPS, and custom connection styles
- Home, Search, Library, Now Playing, Help, and Settings
- Albums, artists, songs, playlists, favorites, search, and downloads
- Playback, queue, shuffle, repeat, resume, and saved queue state
- Album, playlist, and song downloads for offline/local playback
- Themes, desktop layout persistence, and diagnostics
- Smart Mix entry points from supported library surfaces

### Requires Navidrome Experimental Or Companion Plugins

These features are optional. Cirque Desktop probes the server and hides unsupported sections rather than showing broken screens.

| Feature | Server channel | What Cirque Desktop uses it for |
| --- | --- | --- |
| Podcast support | supported Navidrome experimental builds | Podcasts section, channel browsing, episode playback, and desktop-side podcast integration. |
| Physical folder browsing | supported Navidrome experimental builds | Folder roots, folder browsing, visible-track playback, and ZIP download flows. |
| Enhanced scrobble attribution | newer Navidrome experimental builds | `nd_source`, playback origin, and playback-mode attribution for desktop playback and richer Pulse breakdowns. |
| Pulse insights | Navidrome with plugin support plus the Pulse plugin | Weekly, monthly, and yearly listening recap cards and story surfaces. |
| AI Tags / My Tags | newer Navidrome experimental builds | Library dashboards and tag-based browsing for AI/server-enriched tags and user tags. |
| Skip / auto-pass disliked songs | newer Navidrome experimental builds | Dimmed/skipped track indicators and skip-aware library detail when exposed by the server. |

Experimental repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-Auto-Tagging-Plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/ai-mood-playlists)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/navidrome-pulse)

### Pulse Notes

Pulse is not part of the normal Subsonic API. It requires a Navidrome build with plugin support plus the Pulse plugin itself. It records scrobbles and writes generated insight snapshots that Cirque Desktop can read and render as Pulse overview cards and story-style recap surfaces.

Pulse starts collecting from the point it is installed. It does not import historical listening from Last.fm or other services. After installation, play music normally and allow the plugin scheduler to run before expecting real cards to appear in Cirque Desktop.

Cirque Desktop can render Pulse sections such as:

- summary totals and listening-shape metrics
- top artists, tracks, albums, and genres
- where you listened
- playback origins
- playback modes
- source by content
- source x origin matrix
- story-mode recap cards

Older Pulse payloads still load. Newer sections only appear when the server and plugin provide them.

## Desktop Feature Highlights

Cirque Desktop currently includes:

- multi-profile server connections for local, VPN, domain, and custom endpoints
- Home, Search, Library, Now Playing, Pulse, Help, and Settings navigation
- albums, artists, genres, AI Tags, My Tags, songs, playlists, favorites, downloads, podcasts, and folders when the active server exposes them
- folder roots and folder browsing with visible-track playback, selected-folder ZIP download, and current-folder ZIP download on supported servers
- queue persistence, resume state, shuffle, repeat, mini-player, tray integration, and Windows media transport controls
- album, playlist, and track downloads with repair tools, storage limits, and local playback
- Smart Mix entry points from Home, Genres, Favorites, and Artist detail
- Pulse overview, story mode, home recap card, and plugin-backed recap parsing
- Audio Profiles, local AutoEQ import, and guarded NAudio DSP validation paths

## Install

1. Open the latest release.
2. Download the correct zip for your machine:
   `win-x64` for Intel/AMD Windows PCs or `win-arm64` for Windows on ARM.
3. Extract the zip to a normal folder such as `C:\Apps\Cirque Desktop`.
4. Run `Cirque.Desktop.App.exe`.

## First Test Checklist

1. Launch `Cirque.Desktop.App.exe`.
2. Add a connection profile for your server.
3. Test the connection before saving.
4. Open Library and confirm albums, artists, songs, and playlists load.
5. Start playback and confirm the mini-player and Windows media controls respond.
6. Download a small album or playlist and confirm it appears under Downloads.
7. If your server supports them, confirm Podcasts, Folders, AI Tags, My Tags, and Pulse only appear where expected.
8. If you use a newer experimental server, confirm playback attribution and richer Pulse source/origin surfaces are populated.

## Documentation

- Main source repository: [RFLundgren/Cirque-Desktop](https://github.com/RFLundgren/Cirque-Desktop)
- Release assets: use the `Releases` page in this repository
- In-app user help is bundled as `desktophelp.md`
- In-app release history is bundled as `releasenotes.md`

## Feedback

Please include the Cirque Desktop version, Windows version, device architecture (`x64` or `ARM64`), server version, connection type, and whether you are using standard Navidrome or the experimental fork when reporting problems.
