# Cirque Desktop Release

Cirque Desktop is a dedicated Windows music client for Navidrome and compatible Subsonic API servers. It plays your server's library, or just the music files on your PC. For Android phones, tablets, cars and TVs, see [Cirque](https://github.com/RFLundgren/Cirque_Release). This repository is the public distribution point for the desktop installer builds, screenshots, release notes, and user help.

Cirque Desktop is distributed for testing and evaluation.

## Current Downloads

- **Windows x64 Setup**: [downloads/Cirque.Desktop.v1.0.44.win-x64.Setup.exe](downloads/Cirque.Desktop.v1.0.44.win-x64.Setup.exe)
- **Windows ARM64 Setup**: [downloads/Cirque.Desktop.v1.0.44.win-arm64.Setup.exe](downloads/Cirque.Desktop.v1.0.44.win-arm64.Setup.exe)
- **Version**: `1.0.44`
- **Build type**: Per-user Windows installer
- **Primary executable after install**: `Cirque.Desktop.App.exe`
- **Minimum OS**: Windows 10 version 2004 / build 19041 or later

The installers do not require Administrator / UAC elevation. They install per-user under `%LocalAppData%\Programs\Cirque Desktop`.

## What Cirque Desktop gives you

| | |
|---|---|
| **Bit-perfect playback** | Exclusive WASAPI output sends FLAC, WAV and AIFF to your DAC untouched and gapless, with a live check that proves it |
| **Your whole library** | Albums, artists, songs, genres, playlists, favourites, podcasts, folders and tags, streamed in original quality or played offline from downloads |
| **Carry on on another device** | Cirque Connect resumes your queue on a phone, TV or another PC, hands it over, and lets any device control another |
| **Chromecast** | Cast to Google and Nest speakers, Chromecasts, Android TVs and speaker groups |
| **Music discovery** | Sonic Radio and Journey (songs that *sound* alike), Artist and Song Radio, Smart Mixes, smart playlists and internet radio |
| **News from your artists** | New and missing albums, lineup changes, and upcoming gigs with ticket links |
| **Lyrics** | Synced lyrics that light up word by word, and search for a song by a line you remember |
| **Pulse** | Weekly, monthly and yearly recaps of your listening, as a dashboard or an auto-playing story |
| **Sound shaping** | 10-band and dynamic EQ, compressor, gate, stereo width, crossfeed, reverb and AutoEQ import |
| **At home on Windows** | Mini-player, tray, media keys, taskbar buttons, themes, keyboard shortcuts and automatic updates, for x64 and ARM64 |
| **Works without a server too** | Plays the music files in folders on your PC |

Some of these need a plugin on your server or the [Navidrome Experimental](https://github.com/RFLundgren/navidrome_experimental) server. [Server Compatibility](#server-compatibility) says which. Cirque Desktop hides what your server can't do.

## New in 1.0.44

- **Sonic Radio and Journey:** queues of songs that sound alike, and a path from one song's sound to another's
- **Chromecast:** cast from Now Playing or the player bar, with Cirque as the remote
- **Cirque Connect remote control:** see and control what your other devices are playing
- **Smart playlist editor:** playlists that fill themselves from rules, with a live preview
- **Word-by-word lyrics**, and **finding a song by a line of its lyrics**
- **Live Gigs:** upcoming gigs by your artists, near you or anywhere
- **Latest** on artist pages: new and announced releases, and band lineup changes
- **On This PC:** play music files from your own folders, and use Cirque with no server at all
- **The playing song is highlighted** on the album screen, and AI Tags and My Tags cards have counts and colours
- **Fixed:** the app could close when a DAC was unplugged or switched off in exclusive mode
- **Fixed:** playing a song while the server was off stayed on `Loading...` with no explanation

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

## Desktop Feature Highlights

Cirque Desktop currently includes:

- Multi-profile server connections for local, VPN, domain, and custom endpoints
- Home, Search, Library, Now Playing, Pulse, Help, and Settings navigation
- Albums, artists, genres, AI Tags, My Tags, songs, playlists, favorites, downloads, podcasts, and folders when the active server exposes them, with song and album counts on each tag card on newer servers
- Sonic Radio, More like this and Journey on a server with a sound analysis plugin such as AudioMuse-AI
- Chromecast: cast to a Chromecast, Google or Nest speaker, Android TV or speaker group from Now Playing or the player bar, with Cirque as the remote (queue, seek, volume, mute) and a clean hand-back to the PC when casting stops
- The album screen highlights the song that's playing, and the highlight follows the queue
- On This PC: play FLAC, MP3, M4A, OGG, Opus, WAV, AIFF and WMA files from folders on this PC, offline, bit-perfect through exclusive output
- Folder roots and folder browsing with visible-track playback, selected-folder ZIP download, and current-folder ZIP download on supported servers
- Internet radio stations saved on your Navidrome server (its Radios), played live, with Next/Previous to change station
- Clear the queue in one click (everything, or all but the song playing), and clear a saved playlist while keeping it
- Playlist groups on a server that has them: Library > Playlists as collapsible groups (with a Grouped switch), Move to Group on a playlist's right-click menu, and a Group box when saving the queue, a Smart Mix or a new playlist, starting in `Queues`, `Radio` or `Genres` (changeable in Settings)
- Cirque Connect: resume the queue another device left, Continue on to hand what's playing to another device (phone, TV or PC), and remote control of your other devices, on a server that supports it
- New Releases on a server with the New Releases plugin: "New from your artists" on Home, and "Latest" and "Missing albums" on artist pages
- Live Gigs on a server with the Live Gigs plugin: upcoming gigs by your artists near you, by country, across Europe or everywhere, with ticket links
- Recently Played on Home folds songs played in a row from one album into one album tile
- Queue persistence with resume from your exact place in the song after a restart, shuffle, repeat, mini-player, tray integration, Windows media controls on every playback engine, and Previous / Play-Pause / Next taskbar thumbnail buttons
- Original-quality streaming (`format=raw`) and original-file downloads (`download.view`)
- Quality badges (CD, 24-bit, Hi-Res, DSD, lossy) on song lists, albums, Now Playing, Up Next and the mini player
- Exclusive (bit-perfect) WASAPI output for FLAC, WAV and AIFF, with gapless playback, Range-resume streaming, a safe pause when the DAC is unplugged or switched off, a live FLAC MD5 bit-perfect check, a DAC rate-switching test and device format readout
- An output badge that shows what actually reaches the DAC, bit-perfect check marks on badges, and a Library "Bit-perfect only" filter
- Synced lyrics on Now Playing from your server, with an optional LRCLIB lookup, words that light up one by one when the lyrics are timed for it, and a Lyrics button on the mini player
- Find a song by a line of its lyrics in Search (Navidrome Experimental servers from December 2026 or later)
- Artist Radio and Song Radio: up to 100 songs from your library, the artist's mixed with similar artists' (like Navidrome's Radio button)
- An artist biography popup from Now Playing (click the artist name), without interrupting playback
- Back on album, artist and playlist pages returns to where you came from (search results, Library, Now Playing)
- A choice of how much audio exclusive mode buffers ahead (6, 15 or 30 seconds) for slow networks
- Help hub with topics, search, a step-by-step Troubleshooter and a What's new timeline
- Album, playlist, and track downloads with repair tools, storage limits, and local playback
- Smart Mix entry points from Home, Genres, Favorites, and Artist detail
- Smart playlist editor with rules, groups, sort, limit, live preview and edit as text (Navidrome Experimental servers that support it)
- Pulse overview dashboard (default landing), auto-playing story-mode reels with share cards, a listening persona, listening rhythm, device / origin / playback-mode attribution, a home recap card, and per-user recaps with Pulse plugin v1.4.0+
- Audio Profiles, 10-band EQ, dynamic EQ, compressor/gate, stereo shaping, reverb, local AutoEQ import, and guarded NAudio DSP validation paths

## Cirque Connect: Carry On Listening On Another Device

New in 1.0.43. Start an album on your phone, then pick it up on your PC at the same song and second, or the other way round.

- **Resume from another device:** while Cirque Desktop plays, it saves the queue, the current song and the position to your server. Open Cirque on another device signed in to the same server and user ([Cirque](https://github.com/RFLundgren/Cirque_Release) on your phone or TV, or Cirque Desktop on another PC) and a `Resume from` bar names the other device, the song and the position. Click `Resume` to carry on. This uses the server's standard play queue, so it works on **any Navidrome server**. Opening Cirque Desktop never overwrites the queue another device left.
- **Continue on:** on a Navidrome Experimental server (`develop`) with the Cirque Connect extension, Now Playing and the player bar have `Devices`. Pick another device that has Cirque open, and it starts the same queue at the same point while this PC pauses.
- **Remote control (new in 1.0.44):** on a server with Cirque Connect version 2, the `Devices` menu shows what each device is playing and has `Control`, and a `Playing on` bar appears when another device plays while this PC doesn't. The control bar has the song, previous, play or pause, next, seek and (phones and TVs) volume. Other devices can control this PC too (everything but volume, which Windows owns).
- **Settings:** `Settings > Cirque Connect` turns sync, Continue on and remote control off and sets the name your other devices see for this PC (the computer name by default). The Continue on and remote control switches only appear when the server supports them.
- Podcast episodes and internet radio are not synced.

## Sonic Radio And Journey

New in 1.0.44. Needs a sound analysis plugin such as [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) enabled on your server, which makes Navidrome advertise the `sonicSimilarity` extension.

- **Sonic Radio:** right-click any song and choose `Sonic Radio`. That song plays first, then songs that *sound* like it. Song Radio goes by similar artists; this goes by the audio itself.
- **More like this:** on Now Playing, keeps the current song and refills the rest of the queue with songs that sound like it.
- **Journey:** right-click one song and choose `Start Journey Here`, then right-click another and choose `End Journey Here`. Cirque plays a path of about 25 songs that moves gradually from the first song's sound to the second's.
- **Settings:** `Settings > Sonic Radio & Journey` turns them off and sets the Sonic Radio length: 25, 50 or 100 songs, or `Continuous`, which adds 25 more whenever three or fewer are left.
- Songs the plugin hasn't analysed yet say so. On servers without the plugin nothing appears and the settings page stays hidden.

## Music Files On This PC

New in 1.0.44. Turn it on with `Show On This PC` in `Settings > Offline & Downloads`; it is off by default. The `On This PC` page plays music files from folders on your own disks, with or without a server and in Offline Mode.

- Click `Add Folder...` and pick folders (subfolders are included). Cirque reads the tags and shows your music by album, by artist or as one song list, with format badges and cover art (`cover.jpg` / `folder.jpg`, or the picture inside the file).
- No server saved? Cirque opens on this page by itself and hides the pages that need a server. Connect one at any time with `Connect A Server` or in `Settings > Connection`.
- Filter, play, `Play All`, `Shuffle`, or add songs to the queue. They play through the same player and queue as server songs.
- With exclusive output on, FLAC and WAV reach your DAC bit-perfect, like downloads. Keep the volume at 100%.
- FLAC, MP3, M4A, OGG, Opus, WAV, AIFF and WMA. The list is remembered between runs; `Rescan` reads only new or changed files.
- Nothing about these files is sent to your server: no scrobbles, favourites or saved queue, and Sonic Radio and casting don't apply.

## Chromecast

New in 1.0.44. Play your music on a Chromecast, a Google or Nest speaker, an Android TV or a speaker group.

- Click the cast button on Now Playing, or `Cast` in the player bar, and pick a speaker. It streams straight from your server, and Cirque stays the remote: play, pause, skip, seek, the queue and media keys all control it.
- The cast menu has the speaker's volume, mute and `Stop casting`. When casting stops, the song comes back to this PC at the same point, paused.
- The speaker must be able to reach the server address Cirque uses: a home network address works, a Tailscale address does not. Downloads are streamed from the server while casting, and formats a speaker can't play are sent as MP3 320.
- `Settings > Playback > Chromecast` turns it off and hides the buttons.
- Speakers are found with mDNS on your local network, so this PC and the speaker must be on the same network (Windows Firewall must allow Cirque on private networks). Audio Profiles, exclusive output and crossfade apply only to the PC, not the speaker.

## New Releases: New And Missing Albums From Your Artists

New in 1.0.43. Needs the [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) on your server, which checks MusicBrainz once a week for every artist in your library.

- **New from your artists** on Home: albums released in the last few weeks and announced ones. Click one to open the artist.
- **Latest** on artist pages (new in 1.0.44): the artist's announced and new releases, and who joined or left the band in the last two years. Lineup changes need version 0.2.0 or later of the plugin.
- **Missing albums** on artist pages: the albums and EPs you don't have. Click one to see it on MusicBrainz.
- `Settings > New Releases` turns the Home row and the artist rows on or off, and lists artists the plugin skipped because they have no MusicBrainz artist ID in their tags, or one MusicBrainz doesn't know.
- On servers without the plugin nothing appears, and the plugin's `Releases-Data` playlist is hidden from your playlists.

## Live Gigs: Upcoming Gigs By Your Artists

New in 1.0.44. Needs the [Live Gigs plugin](https://github.com/RFLundgren/navidrome-live-gigs) on your server, which asks [JamBase](https://www.jambase.com) once a day for gigs by the artists in your library. An administrator enters a JamBase API key and the home city on the plugin's page in Navidrome.

- **Live Gigs** page: gigs near your home city (50 to 500 km), in one country, across Europe or everywhere, with a filter box. `Tickets` opens the seller's page in your browser.
- **Home**: gigs near you, or in your country when there are none nearby.
- **Artist pages**: the artist's next three gigs, and `See all` for the rest.
- `Settings > Live Gigs` turns each part on or off, sets how many months ahead to show (1 to 6, or everything the server has), shows the plugin's status and lists the artists it skipped.
- On servers without the plugin nothing appears, and the plugin's `Gigs-Data` playlist is hidden from your playlists.

## Recently Played Grouped By Album

New in 1.0.43. Songs you played in a row from one album fold into one album tile in Recently Played on Home; click it to open the album. Single songs stay as song tiles, `View History` still lists every song, and the history keeps the last 100 plays.

## Pulse On Desktop

Pulse is not part of the normal Subsonic API. It is a Navidrome plugin ([RFLundgren/pulse](https://github.com/RFLundgren/pulse)) that records your scrobbles and writes generated insight snapshots, which Cirque Desktop reads and renders as a recap dashboard and story-style reels. It needs a Navidrome build with plugin support (currently documented by Pulse as a build dated 2026-03-03 or later) plus the Pulse plugin itself.

Pulse starts collecting from the point it is installed. It does not import historical listening from Last.fm or other services. After installation, play music normally and allow the plugin scheduler (every five minutes) to run before expecting real cards to appear.

### What you get

- **Overview dashboard** (the default landing page): summary totals and listening-shape metrics, top artists, tracks, albums and genres, and the plugin's other insight sections whenever your server provides them
- **Story mode**: a full-screen, swipeable reel of recap chapters (13 in a typical snapshot) with **Auto-Play** (pause, and a 3 / 5 / 8 / 12 second pace), Previous / Next, **Share Recap** and share buttons for Facebook, Twitter / X, Instagram and TikTok
- **Listening Rhythm**: your peak day and favourite time of day, in *your* time zone, with a Time-of-Day Window panel (Morning 5am–12pm, Afternoon 12–5pm, Evening 5–10pm, Night 10pm–5am) that marks your Peak Time and shows each window's plays and share
- **Where you listened**, **Playback Origin** and **Playback Mode**: device (`Windows Desktop`, `Phone`, `Android Auto`), where each play started (`Album`, `Playlist`, `Search`, `Radio`, `Artist`, `Smart Mix`, `Library`, `Folders`, `Downloads` or `Queue`) and streamed vs downloaded, plus a source × origin matrix such as *"Windows Desktop to Radio"*
- **Source by content**: music vs podcasts vs radio, with each one's share of your listening and the device or player it mostly came from
- **Podcasts & Shows**: how many episodes you listened to, for how long and what share of your listening that was, your top shows, and the latest episodes by title, channel and date — shown only for periods where you actually listened to podcasts
- **Listening Style & Persona**: a headline such as *"Deep Purple Explorer"* (your top artist plus an Explorer / Enthusiast / Loyalist style), with the 5-axis radar chart and an **Unlocked Badges** tile that lists only the badges your listening actually earned (Marathoner for a 50+ minute session, Night Owl for an evening or night peak, Album Purist, Sonic Explorer for 10+ artists, Daily Streak for 5+ days)
- **Repeat Favorite**: the track you couldn't stop playing, with a frequency histogram
- **Home recap card** that links straight into your latest recap

Older Pulse payloads still load. Newer sections only appear when the server and plugin provide them.

### Every user gets their own Pulse

With Pulse plugin **v1.4.0 or later**, the plugin builds a separate recap for each user with listening history and stores it in that user's own private `Pulse-Data` playlist. Cirque Desktop looks the playlist up by name *as the user you are signed in as*, so it always shows **your** recap — nothing to configure, and nothing from other users is ever mixed in. If a profile shows no Pulse, check that the plugin is allowed to act for that user in its Navidrome plugin settings.

### Set your time zone for accurate rhythm

Peak day, time-of-day and the week / month / year boundaries come from the plugin. Set the plugin's **Time Zone** (for example `Australia/Sydney`) so your listening is bucketed by your own clock, including daylight saving. If it is left blank the plugin uses UTC, and daytime listening in distant time zones can show up as a "Night" peak.

### How Desktop reports where you listened

For music playback, Cirque Desktop adds lightweight attribution to each scrobble: `nd_source` (`windows_desktop`), the playback origin (`origin`, also sent as `nd_origin`) and the playback mode (`playbackMode`, also sent as `nd_playback_mode`). Both spellings are sent because navidrome-experimental reads the origin and mode under the bare names `origin` and `playbackMode`, while `nd_source` is read as-is. Remote podcast episode streams send `nd_source` only. Standard Navidrome simply ignores these extra parameters.

- Source/device, playback-origin, streamed/downloaded and source × origin breakdowns need navidrome-experimental `develop` and a compatible Pulse plugin; they are not available in the current `stable` channel.
- Plays recorded **before** a client started sending these details stay "unknown" permanently. Pulse can't backfill them. Cirque Desktop always lists "unknown" **last** and never lets it headline a card or a percentage while any real value exists, so a real origin takes the top spot as soon as one is recorded.

### Known limitations

- **Podcast episode list.** The list of individual episodes needs Pulse plugin v1.1.4 or later; older plugins still give the episode count, time and top shows.
- **Playback origins.** Cirque Desktop records `Album` (playing an album or a song on an album page), `Search` (a search result), `Playlist` (a playlist or a song on a playlist page), `Artist` (an artist's top tracks or an artist mix), `Smart Mix`, `Radio`, `Library` (the Library song lists), `Downloads`, `Folders` and `Queue` (songs you add to the queue yourself, and Home's recently-played list). `Library`, `Folders` and `Downloads` need Pulse plugin v1.5.0 or later; an older plugin shows those plays as `Unknown`.
- **Podcast sources.** A podcast play reports the player that streamed it rather than the device, so under Source By Content the podcast row names the player. It needs Pulse plugin v1.5.0 or later.

## Server Compatibility

Cirque Desktop works with standard Navidrome for the core Subsonic music-client experience. Some newer areas are only visible when the connected server advertises the required experimental endpoints.

### Works With Standard Navidrome

- Multi-profile server connections for Local, VPN/Tailscale, Domain/HTTPS, and Custom profiles
- Home, Search, Library, Now Playing, Pulse, Help, and Settings navigation
- Albums, artists, songs, playlists, favorites, search, and downloads
- Playback, queue, shuffle, repeat, resume, and SQLite-saved queue state
- Equal-power background crossfading and dual playback engine support (Windows MediaPlayer and NAudio DSP)
- Album, playlist, and track downloads with repair tools, storage limits, and offline playback
- Themes, navigation rail positioning, layout persistence, and diagnostic logging
- Smart Mix entry points from Home, Genres, Favorites, and Artist detail
- Internet radio stations (Navidrome's Radios), shown when the server has at least one
- Chromecast casting, synced and word-by-word lyrics, music files on this PC, and resuming the queue another device left

### Requires Navidrome Experimental Or Companion Plugins

These features are optional. Cirque Desktop probes the server and hides unsupported sections rather than breaking against a standard Navidrome server. If a feature is not supported by the connected server, Cirque Desktop hides that section rather than showing a broken screen.

Important: not every experimental feature is available in every navidrome-experimental build. The `stable` tag is the safer checkpoint. The `develop` tag is where newer work appears first.

| Feature | Server channel | What Cirque Desktop uses it for |
| --- | --- | --- |
| [Podcast support](https://github.com/RFLundgren/navidrome_experimental/blob/master/PODCAST_PLAN.md) | `stable` and `develop` | Podcasts section, channel browsing, episode playback, remote podcast attribution, and desktop-side podcast integration. |
| [Physical folder browsing](https://github.com/RFLundgren/navidrome_experimental/blob/master/navidrome-folder-roadmap.md) | `stable` and `develop` | Folder roots, folder browsing, visible-track playback, selected-folder ZIP download, and current-folder ZIP download. |
| [Enhanced scrobble attribution](https://github.com/RFLundgren/navidrome_experimental#enhanced-scrobble-attribution-pulse-integration) | `stable` and `develop` for base attribution; newer Pulse source/device, origin, playback-mode, and source/origin matrix cards require `develop` | `nd_source`, playback origin (`origin`) and playback-mode (`playbackMode`) attribution for desktop music playback and richer Pulse/source context when available to the server and plugins. |
| [Pulse insights](https://github.com/RFLundgren/pulse) | Navidrome with plugin support, build dated 2026-03-03 or later, plus the Pulse plugin. Newer Pulse source/device, origin, playback-mode, and source/origin matrix breakdowns require navidrome-experimental `develop` plus a compatible Pulse plugin. | Weekly, monthly, and yearly listening recap cards and story surfaces in Cirque Desktop, including top artists, tracks, albums, genres, listening persona, playback origin, source/device, streamed/downloaded, dedicated radar/histogram visualizers, and other plugin-provided insight sections. Pulse plugin v1.4.0+ gives every user their own recap. |
| [User-defined song tagging](https://github.com/RFLundgren/navidrome_experimental#user-defined-song-tagging-experimental) | `develop` only | My Tags visibility, tag browsing, and tag-based desktop library workflows. |
| [AI Genre / AI Mood / My Tags dashboards](https://github.com/RFLundgren/navidrome_experimental#ai-genre--ai-mood--my-tags-dashboards-experimental) | `develop` only | Library dashboards for AI Tags and My Tags, including desktop-side tag drill-in and paging. Song and album counts on each tag card need a `develop` build from December 2026 or later. |
| [Skip / auto-pass disliked songs](https://github.com/RFLundgren/navidrome_experimental#skip--auto-pass-disliked-songs-experimental) | `develop` only | Dimmed/skipped track indicators in Cirque Desktop and skip-aware detail views where the server exposes them. |
| [Playlist groups](https://github.com/RFLundgren/navidrome_experimental#playlist-groups-experimental) | `develop` only | Library > Playlists shown as collapsible groups, Move to Group on a playlist, and a group box when saving the queue, a Smart Mix or a new playlist. The server advertises the `playlistGroups` OpenSubsonic extension, and Cirque Desktop hides all of it when that is missing. |
| Find a song by its lyrics | `develop` only, from December 2026 (`lyricsSearch` extension) | A Lyrics list in Search for a line you remember |
| Smart playlist editor | `develop` only, from December 2026 (`smartPlaylists` extension) | New Smart Playlist in Library > Playlists, Edit Rules on a smart playlist, and Make A Smart Playlist in the Smart Mix Builder |
| Cirque Connect | Resume works on any Navidrome; Continue on and remote control need `develop` | Resume where another device left off (standard play queue), and on a server with the `cirqueConnect` OpenSubsonic extension, Continue on sends what's playing to another open Cirque app, and (version 2) any device can control another. |
| Sound similarity (Sonic Radio and Journey) | Navidrome 0.62+ or navidrome-experimental, plus a sound analysis plugin such as [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin) v8+ | Sonic Radio, More like this and Journey. The server advertises the `sonicSimilarity` OpenSubsonic extension while the plugin is enabled; Cirque Desktop hides all of it when that is missing. |
| [New Releases plugin](https://github.com/RFLundgren/navidrome-new-releases) | Navidrome with plugin support, plus the New Releases plugin (v0.2.0 or later for lineup changes) | "New from your artists" on Home, and "Latest" and "Missing albums" on artist pages, from the plugin's weekly MusicBrainz check. Hidden when the plugin is missing. |
| [Live Gigs plugin](https://github.com/RFLundgren/navidrome-live-gigs) | Navidrome with plugin support, plus the Live Gigs plugin and a JamBase API key entered in its settings | The Live Gigs page, gigs near you on Home and upcoming gigs on artist pages, from the plugin's daily JamBase check. Hidden when the plugin is missing. |

Features marked `develop` only have not reached a tagged `stable` checkpoint yet. See [Getting navidrome-experimental](https://github.com/RFLundgren/navidrome_experimental#getting-navidrome-experimental) for what the two tags mean.

Experimental repositories:

- Navidrome experimental fork: [RFLundgren/navidrome_experimental](https://github.com/RFLundgren/navidrome_experimental)
- AI auto tagging plugin: [RFLundgren/AI-auto-tagging-plugin](https://github.com/RFLundgren/AI-Auto-Tagging-Plugin)
- AI mood playlists plugin: [RFLundgren/AI-Mood-Playlists-Plugin](https://github.com/RFLundgren/AI-Mood-Playlists-Plugin) (v0.4.0+ files new playlists in playlist groups)
- AI daily mixes plugin: [RFLundgren/AI_Daily_Mixes_Plugin](https://github.com/RFLundgren/AI_Daily_Mixes_Plugin) (v0.4.0+ files new mixes in playlist groups)
- Pulse plugin and insight system: [RFLundgren/pulse](https://github.com/RFLundgren/pulse)
- New Releases plugin: [RFLundgren/navidrome-new-releases](https://github.com/RFLundgren/navidrome-new-releases)

Download the Live Gigs plugin from its [releases page](https://github.com/RFLundgren/navidrome-live-gigs/releases). Until it is installed on your server, Cirque Desktop keeps Live Gigs hidden.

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
   - `Cirque.Desktop.v1.0.44.win-x64.Setup.exe` for Intel/AMD Windows PCs
   - `Cirque.Desktop.v1.0.44.win-arm64.Setup.exe` for ARM64 Windows PCs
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

## Feedback

Please include the Cirque Desktop version, Windows version, device architecture (`x64` or `ARM64`), server version, connection type, and whether you are using standard Navidrome or the experimental fork when reporting problems.
