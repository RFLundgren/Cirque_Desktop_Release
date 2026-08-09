# Cirque Desktop Release

Cirque Desktop is a dedicated Windows music client for Navidrome and compatible Subsonic API servers. It is built for people who want a fast self-hosted music app with strong desktop playback, downloads, queue persistence, tray integration, mini-player support, smart mixes, podcasts, folders, Pulse recap surfaces, and richer server-backed insight where available.

Cirque Desktop is not open source. It is currently shared for testing and is planned as donationware when it is ready for wider public use.

## Current Downloads

- **Windows x64 Setup (Installer + Auto-Updater)**: `Cirque.Desktop.v1.0.41.win-x64.Setup.exe`
- **Windows x64 Portable**: `Cirque.Desktop.v1.0.41.win-x64.zip`
- **Windows ARM64 Setup (Installer + Auto-Updater)**: `Cirque.Desktop.v1.0.41.win-arm64.Setup.exe`
- **Windows ARM64 Portable**: `Cirque.Desktop.v1.0.41.win-arm64.zip`
- **Version**: `1.0.41`
- **Build type**: Self-contained packaged Windows executables
- **Primary executable**: `Cirque.Desktop.App.exe`

For standard setup, download `Cirque.Desktop.v1.0.41.win-x64.Setup.exe` and run the installer. For portable use, download the `.zip` matching your architecture, extract to a folder, and run `Cirque.Desktop.App.exe`.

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

Cirque Desktop works with standard Navidrome for the core Subsonic music-client experience. Some newer areas are only visible when the connected server advertises the required experimental endpoints.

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

These features are optional. Cirque Desktop probes the server and hides unsupported sections rather than breaking against a standard Navidrome server. If a feature is not supported by the connected server, Cirque Desktop hides that section rather than showing a broken screen.

Important: not every experimental feature is available in every navidrome-experimental build. The `stable` tag is the safer checkpoint. The `develop` tag is where newer work appears first.

| Feature | Server channel | What Cirque Desktop uses it for |
| --- | --- | --- |
| [Podcast support](https://github.com/RFLundgren/navidrome_experimental/blob/master/PODCAST_PLAN.md) | `stable` and `develop` | Podcasts section, channel browsing, episode playback, remote podcast attribution, and desktop-side podcast integration. |
| [Physical folder browsing](https://github.com/RFLundgren/navidrome_experimental/blob/master/navidrome-folder-roadmap.md) | `stable` and `develop` | Folder roots, folder browsing, visible-track playback, selected-folder ZIP download, and current-folder ZIP download. |
| [Enhanced scrobble attribution](https://github.com/RFLundgren/navidrome_experimental#enhanced-scrobble-attribution-pulse-integration) | `stable` and `develop` for base attribution; newer Pulse source/device, origin, playback-mode, and source/origin matrix cards require `develop` | `nd_source`, playback origin, and playback-mode attribution for desktop music playback and richer Pulse/source context when available to the server and plugins. |
| [Pulse insights](https://github.com/RFLundgren/pulse) | Navidrome with plugin support, build dated 2026-03-03 or later, plus the Pulse plugin. Newer Pulse source/device, origin, playback-mode, and source/origin matrix breakdowns require navidrome-experimental `develop` plus a compatible Pulse plugin. | Weekly, monthly, and yearly listening recap cards and story surfaces in Cirque Desktop, including top artists, tracks, albums, genres, playback origin, source/device, streamed/downloaded, and other plugin-provided insight sections. |
| [User-defined song tagging](https://github.com/RFLundgren/navidrome_experimental#user-defined-song-tagging-experimental) | `develop` only | My Tags visibility, tag browsing, and tag-based desktop library workflows. |
| [AI Genre / AI Mood / My Tags dashboards](https://github.com/RFLundgren/navidrome_experimental#ai-genre--ai-mood--my-tags-dashboards-experimental) | `develop` only | Library dashboards for AI Tags and My Tags, including desktop-side tag drill-in and paging. |
| [Skip / auto-pass disliked songs](https://github.com/RFLundgren/navidrome_experimental#skip--auto-pass-disliked-songs-experimental) | `develop` only | Dimmed/skipped track indicators in Cirque Desktop and skip-aware detail views where the server exposes them. |

Features marked `develop` only have not reached a tagged `stable` checkpoint yet. See [Getting navidrome-experimental](https://github.com/RFLundgren/navidrome_experimental#getting-navidrome-experimental) for what the two tags mean.

Experimental repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-Auto-Tagging-Plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/AI-Mood-Playlists-Plugin)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/pulse)

### Pulse Notes

Pulse is not part of the normal Subsonic API. It requires a Navidrome build with plugin support, currently documented by Pulse as a build dated 2026-03-03 or later, plus the Pulse plugin itself. It records scrobbles and writes generated insight snapshots that Cirque Desktop can read and render as Pulse overview cards and story-style recap surfaces.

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

Desktop source/client attribution requires navidrome-experimental `develop` and compatible Pulse plugin support for Cirque attribution hints. Cirque Desktop sends lightweight `nd_source`, `nd_origin`, and `nd_playback_mode` values for music playback and `nd_source` for remote podcast episode streams; standard Navidrome ignores these extra parameters. Pulse source/device, playback-origin, streamed/downloaded, and source/origin matrix breakdowns are not available in the current `stable` navidrome-experimental channel.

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

## Screenshots

### Home Discovery

Home discovery and resume surfaces.

![Home](screenshots/home.png)

### Library Browsing

Library browsing across core and optional server-backed sections.

![Library](screenshots/library.png)

### Now Playing

Desktop playback, queue, and now playing workflow.

![Now Playing](screenshots/nowplaying.png)

### Downloads

Downloaded media and local playback support.

![Downloads](screenshots/librarydownloads.png)

### Podcasts

Podcast channels and episode playback on supported servers.

![Podcasts](screenshots/podcasts.png)

### Folders

Physical folder browsing on supported Navidrome builds.

![Folders](screenshots/folders.png)

### Pulse Overview

Pulse monthly recap overview.

![Pulse Monthly Overview](screenshots/pulsemonthlyoverview.png)

### Pulse Story

Pulse story cards with richer listening context.

![Pulse Weekly Story](screenshots/pulseweeklystorysource.png)

### Settings

Connection profiles, settings, and desktop configuration.

![Settings](screenshots/settings.png)

## Installation & Updates

### Option A: Standard Installer (Recommended)
1. Open the [Latest Release](https://github.com/RFLundgren/Cirque_Desktop_Release/releases/latest).
2. Download the Installer executable for your PC architecture:
   - `win-x64` (Intel/AMD Windows PCs): `Cirque.Desktop.v1.0.41.win-x64.Setup.exe`
   - `win-arm64` (ARM64 Windows PCs): `Cirque.Desktop.v1.0.41.win-arm64.Setup.exe`
3. Run `Setup.exe`. No Administrator / UAC rights are required.
4. **Automatic Updates**: When a new version is released, Cirque Desktop automatically checks for updates on launch, downloads them in the background, and prompts you to restart to apply the update seamlessly.

---

### Option B: Portable Version (Standalone ZIP)
1. Open the [Latest Release](https://github.com/RFLundgren/Cirque_Desktop_Release/releases/latest).
2. Download the Portable ZIP for your PC architecture:
   - `win-x64` (Intel/AMD Windows PCs): `Cirque.Desktop.v1.0.41.win-x64.zip`
   - `win-arm64` (ARM64 Windows PCs): `Cirque.Desktop.v1.0.41.win-arm64.zip`
3. Extract the `.zip` archive to any normal folder (e.g. `C:\Apps\Cirque Desktop`).
4. Run `Cirque.Desktop.App.exe`.
5. **Updating Portable Installs**: All settings, connection profiles, saved passwords, audio profiles, and downloaded music are safely stored in `%LocalAppData%\CirqueDesktop`. When updating a portable installation, simply extract the new release `.zip` into your existing application folder — all your personal data, queues, and settings remain 100% intact!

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
