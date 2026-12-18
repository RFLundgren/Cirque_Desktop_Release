# Cirque Desktop Release

Cirque Desktop is a dedicated Windows music client for Navidrome and compatible Subsonic API servers. This repository is the public distribution point for the desktop installer builds, screenshots, release notes, and user help.

Cirque Desktop is distributed for testing and evaluation.

## Current Downloads

- **Windows x64 Setup**: [downloads/Cirque.Desktop.v1.0.43.win-x64.Setup.exe](downloads/Cirque.Desktop.v1.0.43.win-x64.Setup.exe)
- **Windows ARM64 Setup**: [downloads/Cirque.Desktop.v1.0.43.win-arm64.Setup.exe](downloads/Cirque.Desktop.v1.0.43.win-arm64.Setup.exe)
- **Version**: `1.0.43`
- **Build type**: Per-user Windows installer
- **Primary executable after install**: `Cirque.Desktop.App.exe`
- **Minimum OS**: Windows 10 version 2004 / build 19041 or later

The installers do not require Administrator / UAC elevation. They install per-user under `%LocalAppData%\Programs\Cirque Desktop`.

## Device Compatibility

Cirque Desktop is built for Windows and currently supports:

- Windows x64 PCs
- Windows ARM64 PCs

Desktop-specific capabilities include:

- resizable windowed desktop UI
- mini-player mode
- system tray integration
- Windows media transport controls
- keyboard and desktop playback workflow support

## What Cirque Desktop Does

- Connects to Navidrome with saved Local, VPN/Tailscale, Domain/HTTPS, and Custom connection profiles
- Streams music from standard Navidrome servers with queue persistence, resume, shuffle, repeat, and saved playback state
- Supports album, playlist, and track downloads with offline/local playback
- Includes podcasts and physical folder browsing where the connected server exposes those experimental endpoints
- Includes AI Tags, My Tags, skipped-track indicators, and richer drill-in dashboards where supported by the connected server
- Renders Pulse overview and story recap surfaces when compatible Pulse snapshots are available
- Includes desktop DSP/audio-profile features such as EQ, dynamics, stereo shaping, and AutoEQ import
- Plays the internet radio stations saved on your Navidrome server, with Artist Radio and Song Radio, synced lyrics and a fuller mini player
- Carries on listening across your devices with Cirque Connect: resume the queue another device left, or send what is playing to your phone, TV or another PC
- Shows new and missing albums from your artists with the [New Releases](https://github.com/RFLundgren/navidrome-new-releases) server plugin
- Folds songs played in a row from one album into one album tile in Recently Played
- Sorts playlists into collapsible groups on a Navidrome Experimental server that has playlist groups, with a group box when saving the queue, a Smart Mix or a new playlist

## Server Compatibility

Cirque Desktop works with standard Navidrome for the core Subsonic music-client experience. Some newer areas are shown only when the connected server advertises the matching experimental endpoints or plugin data.

### Works With Standard Navidrome

- Connection profiles
- Local, VPN/Tailscale, domain/HTTPS, and custom connection styles
- Home, Search, Library, Now Playing, Pulse, Help, and Settings
- Albums, artists, songs, playlists, favorites, search, and downloads
- Playback, queue, shuffle, repeat, resume, and saved queue state
- Themes, desktop layout persistence, and diagnostics
- Smart Mix entry points from supported library surfaces

### Requires Navidrome Experimental Or Companion Plugins

These features are optional. Cirque Desktop probes the server and hides unsupported sections rather than breaking against a standard Navidrome server. If a feature is not supported by the connected server, Cirque Desktop hides that section rather than showing a broken screen.

Important: not every experimental feature is available in every `navidrome-experimental` build. The `stable` tag is the safer checkpoint. The `develop` tag is where newer work appears first.

| Feature | Server channel | What Cirque Desktop uses it for |
| --- | --- | --- |
| [Podcast support](https://github.com/RFLundgren/navidrome_experimental/blob/master/PODCAST_PLAN.md) | `stable` and `develop` | Podcasts section, channel browsing, episode playback, remote podcast attribution, and desktop-side podcast integration |
| [Physical folder browsing](https://github.com/RFLundgren/navidrome_experimental/blob/master/navidrome-folder-roadmap.md) | `stable` and `develop` | Folder roots, folder browsing, visible-track playback, selected-folder ZIP download, and current-folder ZIP download |
| [Enhanced scrobble attribution](https://github.com/RFLundgren/navidrome_experimental#enhanced-scrobble-attribution-pulse-integration) | `stable` and `develop` for base attribution; newer Pulse source/device, origin, playback-mode, and source/origin matrix cards require `develop` | `nd_source`, playback origin, and playback-mode attribution for desktop music playback and richer Pulse/source context |
| [Pulse insights](https://github.com/RFLundgren/pulse) | Navidrome with plugin support, build dated 2026-03-03 or later, plus the Pulse plugin. Newer Pulse source/device, origin, playback-mode, and source/origin matrix breakdowns require navidrome-experimental `develop` plus a compatible Pulse plugin | Weekly, monthly, and yearly listening recap cards and story surfaces in Cirque Desktop |
| [User-defined song tagging](https://github.com/RFLundgren/navidrome_experimental#user-defined-song-tagging-experimental) | `develop` only | My Tags visibility, tag browsing, and tag-based desktop library workflows |
| [AI Genre / AI Mood / My Tags dashboards](https://github.com/RFLundgren/navidrome_experimental#ai-genre--ai-mood--my-tags-dashboards-experimental) | `develop` only | Library dashboards for AI Tags and My Tags, including desktop-side tag drill-in and paging |
| [Skip / auto-pass disliked songs](https://github.com/RFLundgren/navidrome_experimental#skip--auto-pass-disliked-songs-experimental) | `develop` only | Dimmed/skipped track indicators in Cirque Desktop and skip-aware detail views where the server exposes them |
| [Playlist groups](https://github.com/RFLundgren/navidrome_experimental#playlist-groups-experimental) | `develop` only | Library > Playlists as collapsible groups, Move to Group, and a group box when saving playlists. The AI Mood Playlists and AI Daily Mixes plugins (0.4.0 or later) file their playlists in groups |
| Cirque Connect: Continue on | `develop` only | Sending what's playing to another open Cirque app (Resume from another device works on any Navidrome) |
| [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) | Navidrome with plugin task queues and actions (such as `develop`) plus the New Releases plugin | New from your artists on Home and Missing albums on artist pages |

Experimental repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-Auto-Tagging-Plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/AI-Mood-Playlists-Plugin)
- AI daily mixes plugin: [RFLundgren/AI_Daily_Mixes_Plugin](https://github.com/RFLundgren/AI_Daily_Mixes_Plugin)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/pulse)
- New Releases plugin: [RFLundgren/navidrome-new-releases](https://github.com/RFLundgren/navidrome-new-releases)

## Cirque Connect: Carry On Listening On Another Device

New in 1.0.43. Start an album on your phone, then pick it up on your PC at the same song and second, or the other way round.

- **Resume from another device:** while Cirque Desktop plays, it saves the queue, the current song and the position to your server. Open Cirque on another device signed in to the same server and user ([Cirque](https://github.com/RFLundgren/Cirque_Release) on your phone or TV, or Cirque Desktop on another PC) and a `Resume from` bar names the other device, the song and the position. Click `Resume` to carry on. This uses the server's standard play queue, so it works on **any Navidrome server**. Opening Cirque Desktop never overwrites the queue another device left.
- **Continue on:** on a Navidrome Experimental server (`develop`) with the Cirque Connect extension, Now Playing and the player bar have `Continue on`. Pick another device that has Cirque open, and it starts the same queue at the same point while this PC pauses.
- **Settings:** `Settings > Cirque Connect` turns sync and Continue on off and sets the name your other devices see for this PC (the computer name by default). The Continue on switch only appears when the server supports it.
- Podcast episodes and internet radio are not synced.

## New Releases: New And Missing Albums From Your Artists

New in 1.0.43. Needs the [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) on your server, which checks MusicBrainz once a week for every artist in your library.

- **New from your artists** on Home: albums released in the last few weeks and announced ones. Click one to open the artist.
- **Missing albums** on artist pages: the albums and EPs you don't have. Click one to see it on MusicBrainz.
- `Settings > New Releases` turns the Home row and the artist rows on or off, and lists artists the plugin skipped because they have no MusicBrainz artist ID in their tags, or one MusicBrainz doesn't know.
- On servers without the plugin nothing appears, and the plugin's `Releases-Data` playlist is hidden from your playlists.

## Recently Played Grouped By Album

New in 1.0.43. Songs you played in a row from one album fold into one album tile in Recently Played on Home; click it to open the album. Single songs stay as song tiles, `View History` still lists every song, and the history keeps the last 100 plays.

## Pulse Notes

Pulse is not part of the normal Subsonic API. It requires a Navidrome build with plugin support, currently documented by Pulse as a build dated 2026-03-03 or later, plus the Pulse plugin itself. It records scrobbles and writes generated insight snapshots that Cirque Desktop can read and render as Pulse overview cards and story-style recap surfaces.

Pulse starts collecting from the point it is installed. It does not import historical listening from Last.fm or other services. After installation, play music normally and allow the plugin scheduler to run before expecting real cards to appear in Cirque Desktop.

## Screenshots

### Home Discovery
![Home](screenshots/home.png)

### Library Browsing
![Library](screenshots/library.png)

### Now Playing
![Now Playing](screenshots/nowplaying.png)

### Downloads
![Downloads](screenshots/librarydownloads.png)

### Podcasts
![Podcasts](screenshots/podcasts.png)

### Folders
![Folders](screenshots/folders.png)

### Pulse Overview
![Pulse Monthly Overview](screenshots/pulsemonthlyoverview.png)

### Pulse Story
![Pulse Weekly Story](screenshots/pulseweeklystorysource.png)

### Settings
![Settings](screenshots/settings.png)

## Installation

1. Download the installer that matches your PC architecture:
   - `Cirque.Desktop.v1.0.43.win-x64.Setup.exe` for Intel/AMD Windows PCs
   - `Cirque.Desktop.v1.0.43.win-arm64.Setup.exe` for ARM64 Windows PCs
2. Run the installer.
3. Complete the install wizard.
4. Launch Cirque Desktop and complete connection setup.

Updating is done by running a newer installer over the existing installation. Your saved connections, queue state, settings, and downloads remain under `%LocalAppData%\CirqueDesktop`.

## First Test Checklist

1. Launch `Cirque Desktop`.
2. Add a connection profile for your server.
3. Test the connection before saving.
4. Open Library and confirm albums, artists, songs, and playlists load.
5. Start playback and confirm the mini-player and Windows media controls respond.
6. Download a small album or playlist and confirm it appears under Downloads.
7. If your server supports them, confirm Podcasts, Folders, AI Tags, My Tags, and Pulse only appear where expected.
8. If you use a newer experimental server, confirm playback attribution and richer Pulse source/origin surfaces are populated.

## Documentation

- Full user help: [HELP.md](HELP.md)
- Release notes: [RELEASE_NOTES.md](RELEASE_NOTES.md)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Desktop source repository: [RFLundgren/Cirque-Desktop](https://github.com/RFLundgren/Cirque-Desktop)

## Feedback

Please include the Cirque Desktop version, Windows version, device architecture (`x64` or `ARM64`), server version, connection type, and whether you are using standard Navidrome or the experimental fork when reporting problems.
