# Cirque Desktop Release Notes

Recent fixes, behavior changes, and release-history notes for Cirque Desktop. Open them from Help (Release Notes, or the What's new topic) or from Settings > About & Support.

## Recent Fixes And Changes

Issues that have been fixed in recent builds, newest first. Useful if you experienced a problem in an earlier version and want to confirm it has been addressed.

### 1.0.44

**Smart playlist editor**
Make playlists that fill themselves from rules, such as "genre is Jazz, rated above 3, not played in the last 180 days". Click `New Smart Playlist` in `Library > Playlists`, or `Edit Rules` on a smart playlist you own. Rules can match all or any and be put in groups, with a sort order and a limit, and the songs that match show as you change them. The Smart Mix Builder can also hand its choices to the editor with `Make A Smart Playlist...`. Needs a Navidrome Experimental server that supports it; on other servers nothing appears.

**Latest news on artist pages (with the New Releases server plugin)**
An artist's page now has a `Latest` section with their announced and new releases, and who joined or left the band in the last two years. It comes from the plugin's weekly MusicBrainz check, so it is as complete as MusicBrainz is. Lineup changes need version 0.2.0 or later of the plugin. `Settings > New Releases` turns it off; on servers without the plugin nothing appears.

**Lyrics that light up word by word**
When a song's lyrics have a time for every word, the current line on Now Playing lights up word by word, like karaoke. The times come from your server's lyrics (Enhanced LRC, TTML or Lyricsfile) or, when it has none, from LRCLIB. This means Cirque now also asks LRCLIB about songs your server already has lyrics for. The online version is used only when its words and length match your song; otherwise you keep your server's lyrics. `Settings > Display > Lyrics` turns the word lighting or all online lookups off.

**Find a song by its words**
Type a line you remember in `Search`. A `Lyrics` list under the other results shows the songs with a line like it, best match first, and a few wrong words are fine. Needs a Navidrome Experimental server from December 2026 or later; on other servers nothing appears.

**Live Gigs (with the Live Gigs server plugin)**
See when the artists in your library are playing. The new `Live Gigs` page lists upcoming gigs near your home city, in one country, across Europe or everywhere, with a filter box and a `Tickets` button that opens the seller's page in your browser. Home shows the gigs near you, or in your country when there are none nearby, and artist pages show the artist's next three. `Back` returns to the page you came from. The listings come from JamBase through the plugin on your server, where an administrator enters the JamBase key and home city. `Settings > Live Gigs` turns each part off, sets how many months ahead to show, shows the plugin's status and lists the artists it skipped. On servers without the plugin nothing appears, and its `Gigs-Data` playlist is hidden from your playlists.

**Fixed: Cirque could close when a DAC was disconnected**
With exclusive output on, unplugging the DAC or switching it off while a song played could close the app. Cirque now pauses on the same song and position and says the DAC was disconnected. Plug it back in and press Play to carry on.

**A clear message when your server can't be reached**
Playing a song while the server was off left it on `Loading...` with no explanation, as if the app had frozen. With exclusive output on, Cirque now says within a few seconds that it can't reach the server; with standard output the message appears once Windows gives up, about 15 seconds. Press Play to try again when the server is back.

**Use Cirque without a server**
No Navidrome server? Cirque now opens on `On This PC` by itself and hides the pages that need a server, until you connect one with `Connect A Server`. Removing your only server does the same: Cirque asks first, keeps your downloads, and takes songs it can no longer play out of the queue.

**Play music files on this PC**
Turn on `Show On This PC` in `Settings > Offline & Downloads` (it is off by default). The new `On This PC` page plays FLAC, MP3, M4A, OGG, Opus, WAV, AIFF and WMA files from folders on your own disks, with or without a server and in Offline Mode. Click `Add Folder...`, then browse by album, by artist or as one song list, with format and cover art; filter, play, shuffle or add them to the queue. They play through the same player and queue as server songs, and with exclusive output on, FLAC and WAV reach your DAC bit-perfect (keep the volume at 100%). Nothing about these files is sent to your server.

**Cirque Connect: control your other devices**
Use Cirque Desktop as the remote for your phone, TV or another PC. When another device is playing and this PC isn't, a `Playing on` bar appears at the top with `Control`; the player bar's `Devices` button (it was `Continue on`) lists every open device and what it is playing. The control bar shows the song and cover, previous, play or pause, next, a seek bar and, for phones and TVs, volume. Your other devices can control this PC the same way. Needs a Navidrome Experimental server from December 2026 or later; `Settings > Cirque Connect > Remote control` turns it off.

**Chromecast**
Play your music on a Chromecast, a Google or Nest speaker, an Android TV or a speaker group. Click the cast button on Now Playing or `Cast` in the player bar and pick a speaker. The speaker streams straight from your server and Cirque stays the remote: play, pause, skip, seek, the queue and media keys all control it, and the cast menu has volume, mute and `Stop casting`. When casting stops the song comes back to this PC at the same point, paused. The speaker must be able to reach your server's address (a home network address works; a Tailscale address does not). `Settings > Playback > Chromecast` turns it off.

**Sonic Radio and Journey (with a sound analysis plugin such as AudioMuse-AI)**
Right-click a song and choose `Sonic Radio` to play songs that sound like it, or `Start Journey Here` and then `End Journey Here` on another song to play a path that moves gradually from one sound to the other. Now Playing has `More like this`, which keeps the current song and fills the rest of the queue with songs that sound like it. `Settings > Sonic Radio & Journey` sets how long Sonic Radio is (25, 50 or 100 songs, or Continuous, which keeps adding songs). A note under the controls shows progress, and says why when nothing could be found. Songs the plugin hasn't analysed yet say so. The same page turns them off; on servers without the plugin nothing appears.

**The album screen highlights the song that's playing**
On an album's page, the song that's playing now has an accent border and tint, and a note icon in place of its track number. The highlight moves as the queue goes on, so you can always see where you are in the album.

**AI Tags and My Tags cards show counts and colours**
Each AI Tags and My Tags card now shows how many songs and albums carry that tag, the same numbers as the web page's tag pages, on a Navidrome Experimental server from December 2026 or later (older servers keep the plain label). The cards also have the same colour backgrounds as the Genre cards.

### 1.0.43

**Cirque Connect: carry on listening on another device**
While Cirque Desktop plays, it saves the queue, the current song and the position to your server. Open Cirque on your phone or TV (or Cirque Desktop on another PC) and a `Resume from` bar offers to pick up at the same song and second, and the other way round. This works on any Navidrome server. On a Navidrome Experimental server with Cirque Connect, Now Playing and the player bar also have `Continue on`: pick another device that has Cirque open, and it takes over while this PC pauses. `Settings > Cirque Connect` turns it off and sets the name your other devices see for this PC.

**New Releases (with the New Releases server plugin)**
Home shows `New from your artists`: albums by artists in your library released in the last few weeks, and announced ones. Artist pages show `Missing albums`, the albums and EPs you don't have; click one to see it on MusicBrainz. `Settings > New Releases` turns each row off and lists the artists the plugin skipped because their MusicBrainz ID is missing or unknown. On servers without the plugin nothing appears, and its `Releases-Data` playlist is hidden from your playlists.

**Recently Played groups albums**
Songs you played in a row from one album now show as a single album tile in Recently Played on Home; click it to open the album. Single songs stay as song tiles, `View History` still lists every song, and the history keeps the last 100 plays.

### 1.0.42

**Playlist groups (Navidrome Experimental)**
On a Navidrome server that has playlist groups, Library > Playlists can sort your playlists into groups: collapsible sections with a count, then `Not in a group`, then `Shared with me` for other people's playlists. Turn it off with the `Grouped` box next to the heading, and a search also matches group names. Right-click one of your playlists and choose `Move to Group...` to file it (or `No group` to take it out); the box suggests the groups you already have. Saving the queue, an artist, genre or favourites mix, or creating a playlist from Add to Playlist has a `Group (optional)` box too. New queue saves start in `Queues`, artist mixes in `Radio` and genre mixes in `Genres`; change those under `Settings > Display > Playlist Groups`. Refreshes by plugins such as AI Mood Playlists and AI Daily Mixes keep a playlist in the group you put it in. On other servers nothing changes and no group options appear.

**Fixed: the update check thought it was always out of date**
Builds up to 1.0.41 reported their own version as 1.0.2, so the automatic update check always found a newer release. The app now reports its real version, and only offers an update when a newer release exists.

**Internet radio stations (Radios)**
The radio stations you save in Navidrome (under Radios in its web interface) now play in Cirque. A `Radios` page appears in the navigation when your server has at least one station. Click `Play` or double-click a station to tune in; `Next` and `Previous` change station, and `Website` opens the station's site. Live radio shows `LIVE` instead of a length, with the seek bar off, and pausing then playing reconnects so you hear it live. Stations always play through standard output (even with exclusive mode on), aren't scrobbled, and `.pls` and `.m3u` station links are followed to the stream.

**Clear the queue or a playlist**
Up Next on Now Playing has a `Clear` button. Choose `Clear Queue` to empty it and stop, or `Clear All But Current Song` to keep the song that's playing and drop the rest. A cleared queue no longer comes back the next time you start Cirque. Saved playlists have a `Clear` button too (and `Clear All Songs...` when you right-click one in Library), which empties the playlist on your server but keeps it and its name.

**Artist biography from Now Playing**
Click the artist's name on Now Playing for a popup with their photo and biography, without stopping or changing what's playing. Close it with Esc or a click outside it, or go on to the full artist page.

**Artist Radio and Song Radio**
Like the Radio button in Navidrome's web player. Click `Radio` on an artist's page, or right-click an artist and choose `Artist Radio`, to play up to 100 songs from your library: theirs, mixed with songs by similar artists. Right-click any song and choose `Song Radio` to build one around that song. It's a bit different each time. If your server knows no similar artists, Cirque plays that artist's own songs, shuffled. The first radio for an artist can take up to a minute while the server looks up similar artists; Cirque waits up to 90 seconds before falling back.

**Synced lyrics on Now Playing**
Now Playing has a Lyrics tab next to Up Next, and the player bar at the bottom has a Lyrics button that opens it. Cirque reads lyrics from your server (OpenSubsonic `getLyricsBySongId`, then `getLyrics`), and when it has none asks LRCLIB (lrclib.net), sending only the song's title, artist, album and length. Timed lyrics light up line by line and keep the current line in the middle; click a line to jump there. Results are kept on this PC so each song is looked up once. `Settings > Display > Lyrics` turns lyrics or the online lookup off and clears kept lyrics.

**Fuller mini player bar**
The bottom bar now shows larger artwork, title, artist and album, the output badge, what plays next, shuffle, previous, play/pause, next and repeat, and a seek bar with elapsed and total time.

**Slim modern scroll bars**
Scroll bars across the app are thin, rounded and themed, with no arrow buttons. They widen on hover and turn the accent colour while dragged.

**Smoother scrolling**
Pages glide when you turn the mouse wheel instead of jumping, and the wheel goes to the list or page that can still move.

**Fixed: one wheel notch jumped far down some lists**
Lists that scroll by item moved about 120 items per notch. They now follow the Windows lines-per-notch setting.

**Fixed: crash when clicking text in a list**
Clicking a piece of text inside the navigation list (and some other lists) could crash Cirque. It no longer does.

**Exclusive mode: a pause to refill instead of breaking up**
When songs arrive from the server more slowly than they play, exclusive mode used to keep playing whatever little had arrived, which sounded like the music breaking up. It now holds about six seconds of audio, and if that runs out it pauses briefly until it has refilled. On a slow network or server you can keep more ready in Settings > Playback > Buffer ahead: Normal (6 seconds), Large (15 seconds) or Very large (30 seconds). The output log now also records the download speed each song needs and what it actually gets, to show whether the network or the server is the bottleneck.

**Back returns to where you came from**
Back on an album, artist or playlist page now returns to where you opened it: your search results (with your search still there), the Library, the artist page you came from, or Home. Choosing a section in the menu starts afresh. Only one of these pages is open at a time.

**Fixed: lyrics stopped following the song after leaving Now Playing**
Coming back to Now Playing left the lyrics where they were when you left, so the line being sung was out of view. They now jump back to the current line as soon as Now Playing or the Lyrics tab shows again.

**Fixed: carrying on where you left off after closing Cirque**
Cirque remembered the song you were playing but started it again from the beginning. It now saves your place in the song (every few seconds, on pause and when closing) and carries on from there when you press Play after starting Cirque again.

**Fixed: crash pressing Play after a long pause**
In exclusive mode, Cirque lets go of the DAC 30 seconds into a pause. Pressing Play after that could crash Cirque while it opened the DAC again. It now re-opens the DAC safely, and if that ever fails it shows a message instead of closing.

**Fixed: search opening the wrong thing**
Opening an artist or album you had already opened once (for example, searching the same artist again) showed Home instead of the artist's page. Going back to Search could also open a result you never clicked, and Go to Artist or Go to Album from a search result did nothing. All three are fixed. Typing quickly also no longer leaves results from half-typed text on screen, and tapping a recent search that matches the box searches again.

**Fixed: crackles in exclusive mode**
The exclusive session used a 10 ms device buffer, which a short pause on the PC could run dry. It now asks for 40 ms, keeps .NET garbage collection pauses short while playing, and logs any remaining dropout with its cause.

**Exclusive (bit-perfect) output added**
`Settings > Playback > Use exclusive output` sends FLAC, WAV and AIFF files to your DAC through WASAPI exclusive mode, with no Windows mixer, resampling or volume in between. Cirque decodes these files itself to their exact integer samples (checked bit for bit against reference decoders), streams them while they download, and keeps one device session open across songs of the same format. It is off by default. Audio Profiles are paused while it is on.

**USB DACs now switch sample rate reliably**
Some USB DAC drivers, such as the FiiO K13 R2R's, accepted a 16-bit stream but converted it at their fixed rate, so the DAC display never changed. Cirque now pads samples into a 32-bit container first (24-in-32, then 32-bit), as Tidal and foobar2000 do. The values are unchanged, and the DAC switches to the file's rate.

**DAC rate test, device formats and output log**
`Settings > Playback` gets `Test DAC rate switching` (quiet 4-second tones at 44.1 and 96 kHz in each sample layout), `Read device formats` (the rates and layouts your DAC accepts in exclusive mode), and `Open output log folder`. The log, `%LOCALAPPDATA%\CirqueDesktop\logs\exclusive-output.log`, records each device open, reuse and close, seeks and hand-overs, with song ids only and never credentials.

**Gapless playback in exclusive mode**
Near the end of a song Cirque preloads the next one. When both share a device format, the next song starts on the very next sample, and the screen moves on when that sample is heard.

**Live bit-perfect check**
Every sample sent to the device is hashed and compared with the MD5 stored in the FLAC file. The result shows in `Settings > Playback > Bit-perfect check`, in the log, and in the output badge's tooltip.

**Lossy and ALAC files over exclusive output**
MP3, AAC, ALAC and other formats are decoded by Windows and play through the same exclusive session instead of dropping back to standard playback. Lossy files are labelled as not bit-perfect.

**Safer device handling**
If the DAC is unplugged, switched off or taken by another app, Cirque pauses on the same song and position and never jumps to your speakers; Play re-opens the same device. Cirque lets go of the DAC 30 seconds into a pause or 5 seconds after the queue ends, so other apps can use it, and takes it back on Play.

**Network drops no longer end the song**
A dropped download in exclusive mode resumes where it stopped with an HTTP range request (up to 5 tries).

**Output badge: see what reaches your DAC**
Now Playing and the mini player show what actually reaches the device: `24/96 · Bit-perfect`, `16/44.1 → 48 kHz` (Windows mixer), `FLAC → MP3` (server transcode), or the file's own label, with a tooltip that explains it.

**Bit-perfect check marks and filter**
Song badges get a check mark when the song would play bit-perfect on your DAC (lossless, original stream, a rate and depth the DAC accepts). Album Detail's header gets one when every track does. Library Songs has a `Bit-perfect only` filter.

**Quality badges**
Song lists, Album Detail, album cards, Now Playing, Up Next and the mini player show badges such as `FLAC 24/96`, `DSD64` or `MP3 320`, coloured by tier (CD, 24-bit, Hi-Res, DSD). The server's own quality tier is used when it sends one.

**Original-quality streaming and downloads**
`Original` streaming now asks the server for the file itself (`format=raw`, no bitrate limit). The MP3 options now really request MP3 at the chosen bitrate; before, the setting was saved but never sent. Downloads fetch the original file through `download.view`, so a FLAC download stays FLAC even when the server transcodes streams. Songs, downloads and the saved queue keep each file's format, rate, bit depth and channels.

**Media controls on every engine, plus taskbar buttons**
The Windows media flyout, media keys and lock screen controls now come from Cirque itself rather than one playback engine, so they work on the NAudio and exclusive engines too. The flyout's seek bar can seek. The taskbar thumbnail has `Previous`, `Play/Pause` and `Next` buttons.

**Help redesigned**
Help now opens on a topic hub, like the Android app: search across every section, a featured Bit-perfect output topic with badge and output legends, a step-by-step Troubleshooter, a What's new timeline, and buttons that open the right Settings page. All sections were updated for this release.

**Fixed: seeking in exclusive mode**
Seeking made the seek bar jump around, waited for the whole song to download, and could leave Stop and closing the app stuck. A seek now fetches the part you jumped to straight away and keeps what was already fetched; a newer seek cancels an older one; FLAC seek points are remembered so going back is instant; the seek bar jumps to where you click and seeks once on release; and Stop and exit never wait on a seek or the network (closing waits at most 2 seconds).

**Fixed: editing saved server profiles**
Saved profiles now have an `Edit` button that changes the profile in place. An empty password keeps the stored one, a new name renames the profile instead of copying it, and changing the address clears the old resolved address. A second `Save Profile` button sits under the credentials.

**Fixed: automation replacing your active profile**
With connection automation on, Cirque used to switch to the first reachable profile by type at every start, replacing a Custom or Domain profile you had just made active. It now tries your active profile first.

**Fixed: media flyout buttons**
Next and Previous pressed in the Windows media flyout could fail, because Windows raises them on a background thread. They now run on the UI thread.

**Fixed: song ids sent as numbers**
Servers that send ids as numbers, or numbers as strings, no longer break parsing.

**Fixed: Pulse always showed the playback origin as "unknown"**
Desktop sent where a song was started from (album, playlist, search, queue and so on) and whether it was streamed or downloaded under names the server did not read, so only the device ever reached Pulse and the Playback Origin card showed 100% unknown. Cirque now sends both spellings, so plays started after this build show their real origin and mode. Older plays stay unknown, so on the Pulse origin, mode and device cards "unknown" now ranks below every recorded value and is left out of the headline and its percentage (it keeps its own row), which means the headline shows a real origin as soon as one exists.

**Fixed: playback dropping out of exclusive mode between songs**
When the DAC changed sample rate between songs (for example a 44.1 kHz song followed by a 96 kHz one), the device handle kept from the previous song could stop answering. The next song then failed to start in exclusive mode and fell back to the standard output, which can sound static and jumpy. Cirque now reopens the device handle when that happens and stays in exclusive mode.

**Fixed: deleted downloads came back as failed rows**
Deleting a download (or Clear All) removed the files and the database entries, but the Downloads list then showed the same tracks again as `0/12 complete - 12 failed`, so it looked as if Delete did nothing. The "this download was removed" notice was being shown as a failed download. It now simply drops the row.

**Fixed: Downloads opens on all your downloaded tracks**
Library > Downloads used to show nothing until you picked Albums, Artists, Playlists or Songs. It now opens on the full list of every downloaded track, and the chips regroup it by album, artist or playlist.

**Fixed: the Home shortcut for downloads did nothing**
The `Offline Downloads` button on Home only changed the Library's own section, so from Home nothing happened. It is now called `Downloads` and opens Library > Downloads. `View Favorites` on Home had the same problem and now opens Library > Favorites. The matching Settings toggle is renamed too.

**Added: play your downloads**
Downloaded albums, artists and playlists in Library > Downloads now have a `Play` button, and clicking a row plays it. An album plays in track order, a playlist in its own order, and an artist album by album. Songs have a `Play` button too. Only tracks that have finished downloading are queued; if some are still going, the status line says how many are playing. Downloaded tracks play from the saved files, so they work offline.

**Fixed: the Downloads list showed "0 of 16 downloaded tracks"**
The list was kept from the moment you opened the page and wasn't refreshed as downloads finished, so the count stayed at 0 and playing a song could queue only that one song. It now updates as each track completes.

**Fixed: downloads never started**
Queued downloads stayed on Pending forever and nothing was saved. The download queue was sorted by the time each item was added, which the local database cannot do, so the queue failed on every pass (every two seconds) without showing any message. It is now sorted after loading, and a test now queues several downloads and checks that they all finish. Downloads you queued before this build start by themselves the next time you open Cirque.

**Added: overall download progress**
The bar at the bottom of the window only spun. It now fills as your downloads progress and the text shows how many are done, for example "Downloading 16 tracks in the background… 5 of 16 done (31%)". Each batch starts again from 0%, and a track that fails no longer holds the bar back.

**Fixed: garbled text in the download messages**
The "Downloading N tracks in the background" message and the matching album and playlist messages showed a string of stray characters where the ellipsis or dash should be. They read normally now.

**Fixed: Pulse Time-of-Day panel and badges showed the same thing for everyone**
The Time-of-Day Window panel on the Listening Rhythm chapter always drew the same bars and called Evening the peak, with hour ranges that didn't match how Pulse buckets your listening. It now shows your real Morning (5am–12pm), Afternoon (12–5pm), Evening (5–10pm) and Night (10pm–5am) counts, marks the busiest window as Peak Time, and sizes the bars from your data. The "Unlocked Badges" tile on the Listening Style chapter always read "Marathoner & Night Owl"; it now names only the badges your listening earned, with the figure behind each (for example "80-min session"), or "None yet". The variety and recent-additions tiles no longer invent a figure when Pulse didn't report one.

**Fixed: Pulse origins for album and search plays**
Plays started from an album page, a search result, an artist's top tracks or a playlist page were sent with no origin, so they counted as unknown. They are now sent as Album, Search, Artist and Playlist. Songs you add to the queue yourself, and Home's recently-played list, are sent as Queue. Plays from the Library song lists, Downloads and Folders are sent as Library, Downloads and Folders (these need Pulse plugin v1.5.0 or later to be counted; an older plugin shows them as unknown).

**Fixed: the story's Content Breakdown panel showed made-up rows**
The panel always said "Music Tracks, 100% of period", "Podcasts & Shows, Plugin Active" and "Live Radio Streams, 0 plays". It now shows your real music plays, podcast episodes and radio plays, with each one's share and the device or player it mostly came from. The Source By Content section needs Pulse plugin v1.5.0 or later, which is what reports the split.

**Fixed: the Podcasts & Shows story chapter showed made-up numbers**
The chapter always said "0 podcast episode plays" and listed placeholder rows, whatever you had listened to. It now reads your real Pulse podcast data: the number of episodes, how long you listened and what share of your listening that was, your top shows, and your latest episodes by title, channel and date. The chapter only appears for periods where you listened to podcasts. The episode list needs Pulse plugin v1.1.4 or later.

**Behind the scenes**
All server requests now go through one shared request builder, so authentication and request changes happen in one place. Database migration v11 adds the file-detail columns.

**Plans changed**
DAC (hardware) volume control is not planned: leave Cirque at 100% and use your DAC's knob, which keeps playback bit-perfect. MSIX and Microsoft Store packaging are not planned; Cirque ships as one GitHub build. Next up: ReplayGain (off by default in exclusive mode), a visualiser and podcast bookmarks.

### 1.0.41

**Pulse default navigation changed to Overview**
Pulse navigation now opens directly on the Overview dashboard by default rather than Story mode, providing immediate access to your complete period recaps, charts, and detailed metrics.

**Pulse Story bottom card layout redesigned**
Listening Style and Repeat Favorite story slides now utilize the 3 bottom detail cards to display key habit breakdowns, badges, and track statistics. Internal card scrollbars and text truncation have been eliminated.

**Dedicated visual histograms added for Listening Persona and Repeat Obsession**
Slide 12 (Listening Style / Persona) now features a dedicated 5-Axis Radar Chart paired with 5 horizontal trait progress histograms (Exploration, Loyalty, Diversity, Intensity, Consistency). Slide 13 (Repeat Favorite / Obsession) features a vertical daily playback frequency histogram showing obsession listening spikes across the week alongside the 3D spinning vinyl record animation.

**Pulse hero panel un-nesting fix**
Fixed an issue where the right-side visual hero panels for Persona & Obsession (Panels 11 & 12) were nested inside the Podcast panel container, causing the right visual cards to be collapsed when podcasts were inactive. Both panels are now top-level hero panels.

### 1.0.40

**Pulse story recap expanded**
Pulse Story is no longer just a thin companion to Overview. Desktop story mode now carries fuller recap chapters for summary, listening time, sessions, source/origin context, top album, top track, listening style, repeat favorite, and a closing card so the story view feels complete on its own.

**Home support reminder added**
Desktop now mirrors Android's respectful support reminder approach. The Home screen can surface a normal Support Cirque card only after meaningful use has been reached, using on-device thresholds of 14+ days since first meaningful playback, 7+ active days, and 20+ started tracks. Not Now hides the card for 60 days, Don't Ask Again only appears from the third surfaced reminder onward, and verified support suppresses the card on that PC.
### 1.0.39

**Desktop folders moved from placeholder to real browser**
Desktop `Folders` is now a real Subsonic-backed folder browser instead of the earlier capability-gated placeholder page. Supported Navidrome builds can now show folder roots, step into subfolders one level at a time, render mixed folder/track rows from the current directory payload, and play visible tracks directly from the current folder view.

**Folder actions expanded for real-world browsing**
The desktop folder screen now supports `Play Visible`, `Shuffle Visible`, `Add Visible`, `Download ZIP` for the current folder branch, and `Download Selected` for checked folder rows such as a subset of album folders inside an artist directory. That means you no longer have to download an entire artist branch when you only want a few album folders.

### 1.0.38

**AI Tags and My Tags library sections added**
Desktop now surfaces optional `AI Tags` and `My Tags` chips in `Library` when the active Navidrome build exposes those server features. Unsupported or disabled servers hide those chips completely instead of showing empty placeholders.

**AI/My tag browsing, paging, and range summaries fixed**
Desktop can now drill into AI/My tag categories and tags, load tagged songs from newer Navidrome builds, and page large results instead of rendering the entire set at once. Library summaries now use clearer range copy such as `Showing 101-200 of 512 songs for alternative`, and mouse-wheel scrolling works correctly on the tag-song screens.

### 1.0.37

**Desktop source attribution added**
Cirque Desktop now sends `nd_source=windows_desktop` with standard music scrobbles and remote podcast stream requests when the active Navidrome build supports that optional hint. Pending/offline scrobbles preserve the source value locally, and restored queue playback keeps the source metadata so resumed listening still reports consistently.

**Pulse source cards added**
Pulse now parses `source_breakdown`, legacy `sources`, and `source_by_content_type` from plugin snapshots. When those fields are present, the Pulse overview and story surfaces can show `Where You Listened` and `Source By Content` sections using friendly labels such as `Windows Desktop`, `Phone`, and `Android Auto`. Older Pulse payloads continue to work and simply omit those sections.

### 1.0.36

**Verified Stripe donation return handling added**
Desktop no longer stops at opening outbound Stripe links. It now registers `cirque://` and `cirque-desktop://` donation return handlers, verifies a signed RS256 success token locally, and stores a courtesy-only verified support status on the device after a successful return. Invalid, expired, missing, or tampered tokens are rejected cleanly and never unlock or change features.

**Support status is now visible in Settings**
`Settings > About & Support > Support Cirque` now shows the current verified support status, the local return-handler status, and a `Clear Local Status` action for removing the stored courtesy flag from the current PC.

**Audio Profiles desktop engine policy clarified**
`Windows MediaPlayer` remains the recommended desktop default for stability, SMTC, and crossfade behavior. `NAudio DSP` is now positioned as the advanced optional engine for Audio Profiles sample-level DSP rather than a pending replacement for the default playback path.

**Windows route detection hardened**
Audio route classification now recognizes more common Windows output names for Bluetooth headphones, USB DACs/interfaces, wired outputs, HDMI/display audio, and speakers, improving automatic Audio Profile assignment on real-world device names.

### 1.0.35

**Connection automation and profile switching completed**
`Settings > Connection` now supports real multi-profile management instead of a single saved endpoint. Desktop can store Local/LAN, Tailscale/VPN, Domain/HTTPS, and Custom profiles, reuse protected credentials, show the active profile, and load or delete saved profiles directly from the settings page.

**Automatic profile selection added**
Desktop now has an opt-in `Automation Enabled` switch plus optional `Offline Fallback`. When enabled, desktop tests saved profiles in Local, VPN, Domain, then Custom order and switches to the first reachable profile. Automation and discovery decisions are logged to Diagnostics without writing passwords or tokens.

### 1.0.34

**Smart Mix entry-point parity completed**
Smart Mix is no longer just a Home-only builder. Desktop now exposes context-aware entry points for `Genre Mix` in `Library > Genres`, `Artist Mix` in `Artist Detail`, and `Favorites Mix` in `Library > Favorites`. Each path opens the same Smart Mix builder with the right filters pre-filled, so `Play Now`, `Add To Queue`, `Save As Playlist`, and `Genre Groups` expansion behave consistently everywhere.

**Download storage cap and repair actions added**
`Settings > Offline & Downloads` now enforces a configurable download storage limit in MB, shows a recommended default based on available free space, and surfaces the largest downloaded collections so it is clearer what is using disk space. Desktop also now exposes explicit repair actions for `Retry Failed`, `Retry Waiting`, `Retry Missing Files`, and `Remove Orphan Entries`, bringing the download recovery flow much closer to Android.

### 1.0.33

**Navidrome listening-history sync added**
Cirque now sends a `Now Playing` update when a track starts, queues a scrobble-worthy play after roughly 50% playback, and stores failed submissions locally when the server is offline or unreachable. Pending scrobbles flush in order when playback resumes later with a working connection, so downloaded/offline listening can still update Navidrome `Recently Played` after reconnecting.

### 1.0.32

**Audio Profiles DSP backend work started**
Audio Profiles now have a playback-engine boundary, a guarded NAudio DSP proof engine, Windows route capture, route-based profile resolution, and `Refresh Route` / `Assign Current Route` actions. The DSP chain now includes foundations for preamp, limiter, EQ filters, gate, compressor, stereo width, and crossfeed. The default playback engine remains the stable Windows MediaPlayer path until NAudio is validated against real Navidrome streams, formats, devices, seeking, track endings, SMTC, and crossfade behavior.

**Audio Profiles controls exposed**
The Audio Profiles editor now exposes configurable controls for gate, compressor, stereo width, and crossfeed. These settings save with the profile and are applied by the guarded NAudio DSP engine when launched with `CIRQUE_AUDIO_ENGINE=naudio`.

**Audio Profiles live preview fixed**
Audio Profile editor changes now preview immediately during playback instead of waiting for `Save Profile`. The page also shows which playback engine is active so it is clear when DSP sliders can affect sound. The default Windows MediaPlayer path only supports output trim; launch with `CIRQUE_AUDIO_ENGINE=naudio` to test sample-level DSP.

**Audio Profiles EQ controls added**
The Audio Profiles editor now includes a 10-band equalizer. Each band has enable/disable and gain controls, and changes preview immediately when the NAudio DSP engine is active.

**Audio Profiles live EQ crash fixed**
Changing EQ sliders during NAudio playback no longer crashes with `Collection was modified`. The DSP chain now swaps processing state atomically so the audio thread always reads a stable filter set while the UI updates profile settings.

**Audio Profiles harmonic exciter added**
The guarded NAudio DSP path now includes a harmonic exciter stage after the compressor. Settings > Audio Profiles exposes amount, frequency, and drive controls in the Presence / Stereo section.

**Audio Profiles Dynamic EQ added**
Each Equalizer row now has optional Dynamic processing with threshold and ratio controls. The guarded NAudio DSP path applies per-band gain reduction when a monitored band crosses its threshold, and the settings preview live when `CIRQUE_AUDIO_ENGINE=naudio` is active.

**Audio Profiles convolution/reverb added**
Settings > Audio Profiles now includes a guarded Convolution / Reverb section with enable, wet mix, and impulse-response file selection. The NAudio DSP path applies the selected response when available, or a built-in small room response when no file is selected.

**NAudio DSP validation setting added**
Settings > Playback now exposes a playback-engine choice. Use Windows MediaPlayer for the stable default path, or choose NAudio DSP and restart Cirque to validate Audio Profiles sample-level DSP without editing Visual Studio environment variables. The `CIRQUE_AUDIO_ENGINE=naudio` override still works for developer launches.

**Audio Profiles AutoEQ import added**
Settings > Audio Profiles now includes `Import AutoEQ`. It imports AutoEQ-style text files, carries `Preamp` when present, maps the imported response onto the desktop 10-band EQ layout, and creates a new editable Audio Profile.

**Audio Profiles presets and A/B compare added**
Settings > Audio Profiles now includes built-in presets, `Reset EQ`, `Reset Profile`, and an `A/B Compare` action that temporarily bypasses the current profile without changing the saved global bypass setting.

**Local AutoEQ repository browser added**
Settings > Audio Profiles now lets you choose a local AutoEQ folder, filter the available `.txt` and `.cfg` files, and import the selected preset directly into a new Audio Profile.

### 1.0.31

**Local server auto-detect foundation added**
`Settings > Connection` now has an `Auto-detect Server` action for Local/LAN setup. It scans common local Navidrome/Subsonic ports, optionally validates the current username/password, fills the connection editor with the best candidate, and records discovery activity in Diagnostics. It does not save or switch profiles automatically; click `Test Connection` and `Save Profile` when the detected endpoint is correct.

### 1.0.30

**Audio Profiles foundation added**
`Settings > Audio Profiles` now provides local profile persistence, create/edit/duplicate/delete, default profile selection, bypass, JSON import/export, and a first playback stage: preamp/output trim. The current Windows media backend applies that trim as player output gain; real parametric EQ, compressor, AutoEQ, convolution, and route assignment remain planned until the desktop playback engine supports sample-level DSP.

### 1.0.29

**Pulse Home card, Story mode, and parser coverage added**
Pulse now has a dismissible Home recap card when `Settings > Pulse > Show Pulse on Home` is enabled and a ready snapshot exists. The card opens the matching Pulse period and can be dismissed per snapshot. The Pulse page also has `Overview` and `Story` modes, so the same plugin data can be read either as detailed metrics or as simplified recap cards. The Pulse payload parser now has automated tests for ready, collecting, and invalid payload states.

### 1.0.28

**Pulse Desktop MVP added**
Cirque Desktop now has a Pulse screen and `Settings > Pulse` controls for weekly, monthly, and yearly recap periods. When the optional Navidrome Pulse plugin writes a `Pulse-Data` playlist, the desktop app can load the selected recap and show the summary, listening time, plays, top artists, top tracks, top genres, and listening-shape metrics that are present in the plugin payload. Pulse is optional and does not affect normal browsing, playback, playlists, or downloads.

### 1.0.27

**Genre Groups added for cleaner desktop browsing and Smart Mix filters**
`Settings > Genre Groups` now lets you map several raw Navidrome genres into one Cirque display genre, such as `Hip Hop` including `Hip Hop`, `Hip-Hop`, and `Rap`. The grouped display appears in `Library > Genres` and genre search results, while Smart Mix expands the group back to all mapped raw genres when it asks the server for tracks. This is an app-side view only; it does not change tags or Navidrome metadata.

### 1.0.26

**Changing the download folder now offers to move existing files**
Previously, picking a new download folder in `Settings > Offline & Downloads` would silently leave all downloaded files in the old location. The downloads list would still show them as completed but they would fail to play. Now, if there are completed files in the current folder, a dialog appears before the change is applied: "Move X files to the new location?" Choosing **Yes** moves every file and updates the database paths in one step. Choosing **No** applies the new folder path and leaves the files where they are (useful if you have already moved the folder manually). Choosing **Cancel** aborts the folder change entirely. Any files that cannot be moved are reported in a follow-up dialog; details go to Diagnostics.

### 1.0.25

**Manual skip now starts at full volume when crossfade is enabled**
With crossfade turned on, pressing Next or Previous used to fade the new track in from silence — the same path taken by automatic track-end transitions. The two cases are now separate. Manual skips (Next, Previous, clicking a queue row, or using media keys) start at full volume by default. The automatic crossfade path (triggered when the current track nears its end) still fades both streams simultaneously as before. The default can be changed in `Settings > Playback > Manual Skip`: choose **Instant (recommended)** or **Fade in** to restore the old behaviour.

### 1.0.24

**Downloads now run up to three tracks in parallel**
Previously the download queue processed one track at a time, which meant a slow or large track held up everything behind it. Up to three tracks now download simultaneously. Each runs in its own background task with its own database connection; progress, error handling, and network-policy gating all work the same as before, just concurrently. Queue order still controls which items get started first when new slots open.

### 1.0.23

**Audio crossfade could stutter if the UI was busy at the moment a fade started**
The crossfade volume timer ran on the WPF UI thread. On slower machines, scrolling a large library list or loading artwork at the same moment a crossfade fired could cause the volume envelope to step unevenly — audible as a brief stutter at the track boundary. The fade timer now runs on a background thread completely independent of UI rendering. Audio playback itself was never affected; only the smoothness of the volume curve.

### 1.0.22

**Automated test suite added**
A `Cirque.Tests` project (xUnit) now ships with the solution. 20 tests cover the database migration engine, the server health state machine, and the artwork cache key logic. Run `dotnet test` from the solution root to execute them. This is an internal quality gate — no user-visible behaviour changed.

### 1.0.21

**No way to reorder playlist tracks from the desktop**
Playlist tracks could only be reordered using Navidrome's own web UI. The playlist detail view now has ▲ and ▼ buttons on every track row. Tapping either button moves the track one position and saves the new order to the server immediately. The change is reflected in the list with no page reload required.

### 1.0.20

**Queue size was invisible unless you opened Now Playing**
The mini-player bar showed artwork, track title, and transport controls, but gave no indication of how many tracks were queued. A compact queue count chip (e.g. ☰ (5)) now appears in the mini-player controls area whenever a queue is active. Clicking it navigates directly to Now Playing where the full queue list is shown.

### 1.0.19

**Library scroll position reset when switching between sections**
Switching from Albums to Artists (or any other chip) and back would return the list to the top rather than where you left off. The root cause was a single shared scroll container for all sections: when a section hid, its layout height dropped to zero, shrinking the scroll range and clamping your position. Each section now independently remembers its scroll offset, restored immediately when you return to it.

### 1.0.18

**Search returned no results without any feedback**
When a search query matched nothing, all result sections stayed hidden and no message appeared, making it impossible to tell whether the search had completed or failed. A centered "No results / Try a different search term or check your connection." message now appears whenever a completed search returns zero results across all categories.

### 1.0.17

**Connection settings gave no warning about unsaved changes**
Editing server address, port, username, or any other connection field gave no indication that a "Save Profile" click was still required to persist the changes. An amber "You have unsaved changes — click Save Profile to apply." banner now appears above the action buttons as soon as any field is modified, and disappears after a successful save.

### 1.0.16

**Server health status label wrapped when nav rail was narrow**
Dragging the navigation rail splitter to a narrow width caused the health status label to wrap onto two lines, breaking the indicator layout. The label now truncates cleanly with an ellipsis.

### 1.0.15

**Keyboard shortcuts silently did nothing**
All six section shortcuts (Ctrl+H through Ctrl+Q) were bound to a command that did not exist (`NavigateCommand`). WPF silently discards bindings that can't resolve, so the keys appeared to register but had no effect. All shortcuts now correctly bind to `OpenSectionCommand`.

### 1.0.14

**Download status bar progress was always indeterminate**
The download bar's `ProgressBar` bound to `IsDownloadOverallIndeterminate` and `DownloadOverallProgress`, neither of which existed on `MainWindowViewModel`. The bar was always indeterminate regardless of actual state. Both properties now exist: the bar shows as indeterminate while downloads are active (we track count, not byte progress) and hidden when the queue is empty.

### 1.0.13

**Mini-player appeared on cold start with no active track**
`PlaybackSpikeViewModel` initialized `SourceUrl` to a SoundHelix test URL from development. `HasTrack` evaluated that URL as a signal that a track was loaded, so the mini-player briefly appeared on startup before real state was applied. `SourceUrl` now initializes to empty; `HasTrack` only responds to real playback state (`IsLoaded`, `IsPlaying`, and `CurrentTrackTitle`).

### 1.0.12

**Light theme: confirm and delete buttons showed unreadable colours; diagnostics log invisible**
Playlist confirm/remove buttons used hardcoded dark-red (`#FF8B2A2A`) and magenta (`#FFE91E63`) backgrounds that were visually jarring and could fail contrast checks in light mode. The diagnostics log in Settings used a hardcoded near-black background (`#FF0A0D10`) with hardcoded light-gray text — invisible in light theme. All three are now theme-aware: confirm/delete buttons use `DangerBrush` (dark red in dark theme, clearer red in light theme); the log box uses `LogPanelBrush` and `LogTextBrush`. The Library section nav chip "selected" state also used `Foreground="White"`, which was unreadable on the pale-green `NavSelectedBrush` in light theme — fixed to use `TextBrush`.

### 1.0.11

**No way to export diagnostic information for support**
There was no way to package diagnostic logs for troubleshooting without manually navigating the diagnostics viewer and copying text. `Settings > About & Support > Diagnostics` now has a **Create Support Bundle** button. Clicking it gathers the 500 most recent diagnostic events, all stored app settings, OS and .NET runtime details, and a manifest file, then writes them into a single ZIP archive and opens a Save As dialog. No passwords or server credentials are included — those are held in the Windows credential store and are never written to the settings database.

### 1.0.10

**No shell-level indicator of server or network state**
The app gave no visible signal at the shell level about whether Cirque was connected to your server, offline, or waiting for a network. You had to navigate to Settings or notice missing data to discover the problem. A compact status indicator now sits at the bottom of the navigation rail (hidden when the rail is positioned at the top or bottom of the window). It shows a colored dot and a short label:

- **Connected** (green) — the server responded successfully
- **Offline mode** (blue) — Offline Mode is active in Settings
- **Waiting for network** (amber) — one or more downloads are paused waiting for an unmetered connection
- **Server unreachable** (red) — the last server request failed with a network error
- **Auth failure** (red) — the server rejected the connection with an authentication error
- **Not connected** (gray) — no server contact has been made yet this session

The indicator updates automatically when you load home data, run a connection test, toggle Offline Mode, or when download states change.

### 1.0.9

**No way to see or clear the artwork cache**
Album and artist artwork was cached locally to `%LocalAppData%\CirqueDesktop\ArtworkCache` with no user-visible controls. `Settings > Display > Artwork Cache` now shows the current disk cache size (file count and total megabytes). A **Refresh** button recalculates the size on demand. A **Clear Cache** button deletes all cached artwork files and clears the in-memory bitmap store. Artwork refills automatically the next time you browse albums, artists, or playlists.

### 1.0.8

**In-app help rendered with the legacy IE engine**
The Help screen used the WPF `WebBrowser` control, which runs the Internet Explorer rendering engine. This caused CSS compatibility gaps — some layout and typography rules were silently ignored — and the page could not fully match the app theme. Help now uses WebView2 (Chromium), the same engine as Microsoft Edge. All CSS renders correctly, theme colours match, and anchor scrolling within the help document is smooth and reliable.

### 1.0.7

**Offline Mode banner was always visible regardless of the setting**
The "Offline" banner shown at the top of every screen was permanently displayed, even when Offline Mode was disabled. The banner's visibility binding could not resolve its source property, and WPF's default `Visibility` value is `Visible`, so the banner appeared unconditionally. The property is now correctly wired to the Offline Mode setting and the banner only appears when Offline Mode is actually active.

### 1.0.6

**Crossfade did not overlap two audio streams**
Earlier builds implemented crossfade as a single-stream volume fade: when the crossfade window opened, Cirque waited for the current track to end, then faded the new track in from silence on the same audio channel. The streams never overlapped. Crossfade is now a true two-stream implementation — when the crossfade window opens, Cirque immediately starts the next track on a second audio channel at volume zero and fades both streams simultaneously using equal-power curves (outgoing track uses a cosine fade, incoming track uses a sine fade). Both songs are audible during the transition window. Pausing during a crossfade pauses both streams in sync; resuming restarts both. Seeking or manually skipping cancels the crossfade cleanly.

### 1.0.5

**Home Resume Play did not always resume playback**
The `Resume Play` button on Home could do nothing after a restart or after restoring a queue because it only asked the loaded media player to resume. If the queue was restored but the stream had not been loaded yet, there was nothing for the backend to resume. Home now uses the same robust play path as the mini-player: it resumes a loaded paused stream when possible, or starts the current restored queue item when the backend is not loaded yet.

**Wi-Fi only download policy was visible but not enforced**
The Offline & Downloads page offered `Wi-Fi only` and `Any network`, but earlier builds did not block downloads on metered or costed Windows connections. `Wi-Fi only` is now enforced by the background download processor. Queued downloads remain pending while Windows reports a metered, roaming, over-limit, unavailable, or otherwise costed connection, and the bottom download bar shows `Waiting for an unmetered network.` The selected policy is saved across restarts.

**Server interruptions marked downloads as failed immediately**
Temporary download interruptions, such as the server being unreachable, network timeouts, or transient server errors, used to mark tracks as `Failed`. These tracks now move into `WaitingForNetwork`, stay in the active download queue, and retry automatically. Permanent HTTP errors, such as unauthorized or missing files, still fail so the problem is visible.

**Navigation strip position reset after restart**
Changing the navigation strip to Left, Right, Top, or Bottom applied only for the current session in earlier builds. Cirque now saves the selected navigation position and restores it automatically the next time the app opens.

**Display chip visibility reset after restart**
Home shortcut chips, Library section chips, and Downloads filter chips could be hidden for the current session, but the choices reset on restart. These display choices are now saved and restored automatically.

**Offline Mode reset after restart**
Offline Mode used to apply only for the current session. Cirque now saves the setting, restores it on launch, and shows a visible banner while Offline Mode is active so the app state is clear before you browse or play music.

**Diagnostics toggle did not have defined behavior**
The diagnostics checkbox previously suggested that all event logging could be turned on or off, but basic local diagnostics were always recorded. The setting is now defined as `Verbose diagnostics`: basic support logs remain local and always available, while debug-level events are recorded only when verbose mode is enabled. The verbose choice is saved across restarts.

**Original-format downloads used the wrong file extension**
Downloaded files previously always used `.mp3` even when the server returned FLAC, AAC, OGG, or another original audio format. Cirque now chooses the local file extension from the response filename, response content type, or stream URL, with `.mp3` only as a final fallback.

**Database migration errors could be hidden**
Older builds added download metadata columns by attempting the migration and ignoring any error, assuming the column already existed. Cirque now checks the SQLite table schema before adding columns and logs real migration failures to local diagnostics instead of treating them as success.

**Important best-effort failures were silent**
Several background and UI guard paths used to ignore errors completely. Cirque now records local diagnostics for failures such as download file deletion, download processor shutdown, failed download-state persistence, help loading, recent search/history loading, Smart Mix preference saves, layout saves, startup errors after diagnostics are available, and repeated artwork cache failures.

**Download progress bars jumped from 0 to 100**
Download progress used to stay at 0 while a track was downloading and jump to 100 only after completion. Cirque now reads the response stream in chunks and updates progress as bytes are written when the server provides `Content-Length`. Album and playlist download groups now show aggregate progress, and active transfers show speed and ETA where that can be calculated. If the server or proxy does not report a size, the app still shows the active transfer state and marks completion when the file finishes.

**No way to change the accent colour**
The app was always green. Six named presets (Emerald, Ocean, Sunset, Amethyst, Monochrome, Rose) are now available in `Settings > Display > Accent Colour`. A custom hue slider lets you pick any colour in the spectrum. Selecting a preset or moving the slider updates the entire app instantly — buttons, navigation highlights, selected queue items, and all other accent surfaces. The choice persists across restarts and works with both dark and light theme.

### 1.0.4

**No light theme or system theme following**
The app was always dark with no way to switch. Three theme modes are now available in `Settings > Display > Theme`: Always Dark, Always Light, and Follow Windows. Follow Windows matches the Windows system theme and switches in real time when you change it. The chosen mode persists across restarts.

### 1.0.3

**Mini-player bar disappeared after restarting with a paused track**
If you paused a track and closed the app, the mini-player bar at the bottom was not shown on the next launch even though the queue was correctly restored. The bar now appears immediately on startup whenever a track is ready to play, even if the media player has not yet loaded it.

**Clicking Play in Now Playing did nothing after restarting**
After a restart with a previously paused track restored, pressing Play (or the play/pause button) had no effect. The media player had not loaded the track yet so the resume path was silently skipped. Play now detects this state and starts the track fresh from the beginning.

**No compact floating mini-player**
There was no way to keep playback visible and controllable while working in other apps without keeping the full main window open. Clicking **⧉** in the mini-player bar (or pressing `Ctrl + M`) now opens a compact floating window (430 × 116 px) that shows artwork, track title, artist, a progress bar, and Previous / Play-Pause / Next / Stop controls. The window can be dragged freely, pinned always-on-top with the **⊕** button, and restored back to the main window with the **⧉** button. Screen position and pin state persist across restarts.

### 1.0.2

**Streaming quality selection reset to Original on every restart**
The selected streaming mode (Original, Transcode MP3 320/192/128kbps) was not saved between sessions. Cirque now persists the chosen streaming quality and restores it automatically on launch.

**Settings buttons did not clearly show which option was selected**
The active selection in Settings pages (Connection mode, Transport, Streaming Quality, Navigation position, Crossfade, and all chip toggles) was displayed with only a subtle background change that was nearly identical to the hover state. Selected buttons now fill solid green with dark text, making the active choice immediately obvious at a glance.

### 1.0.1

**No system tray icon or minimize-to-tray option**
Cirque had no presence in the Windows notification area and no way to keep running in the background without occupying the taskbar. A tray icon is now always visible while the app is open, showing the current track in its tooltip and providing a right-click menu with Play/Pause, Next Track, Open Cirque, and Exit. An optional **Minimize to tray** toggle in `Settings > Display > Window behaviour` hides the window from the taskbar on minimize and lets you restore it by double-clicking the tray icon.

**No way to reorder the queue or drag cards to enqueue**
The Now Playing queue could only be reordered using Up and Down buttons, one step at a time. Album and playlist cards had no drag behaviour. The Up/Down buttons have been replaced with a drag grip handle (⠿) on each queue row — drag any row to its new position and release to drop. Album cards from any shelf can now be dragged onto the mini-player bar to add them to the queue; playlist cards replace the queue and start playing. The mini-player border highlights when a compatible card is held over it.

**No way to delete individual downloads or clear the download history**
Library > Downloads had no delete capability — there was no way to remove a specific track, album, or playlist from local storage, and no way to clear stale or unwanted records from the download database. Each card and row in every chip view now has a **Delete** button that removes the item and deletes the file from disk. A **Clear All** button in the section header removes everything with a confirmation prompt.

**Download status bar disappeared after restarting while downloads were in progress**
If Cirque was closed while tracks were still downloading, the persistent download bar was not shown on the next launch even though the downloads resumed automatically. On startup Cirque now reads the database for any tracks still in a Pending or Downloading state and restores the status bar immediately, so you can always see that a download is running.

**Library > Downloads showed all tracks in every chip view**
The Albums, Artists, Playlists, and Songs chips in Library > Downloads were decorative — clicking them did nothing and all downloaded tracks were always shown in a single flat list. Each chip now shows a dedicated grouped view: Albums shows one card per downloaded album with a completion count; Artists groups across all download types by artist; Playlists shows only playlist downloads; Songs shows the flat per-track list with live progress bars.

**Smart Mix toggles reset to defaults every session**
The Include Favorites, Include Recently Added, and Avoid Repeats toggles in the Smart Mix Builder reverted to their default values each time the app was restarted. These settings are now saved to disk whenever you change them and loaded automatically at startup.

### 1.0.0

**App crash on startup after updating to a newer build**
Adding new features sometimes requires a new database table. Cirque previously crashed on startup when the local database was missing a table introduced in a newer build, because `EnsureCreated` does not add tables to an existing database. A `DatabaseMigrator` now runs at startup and explicitly creates any missing tables without touching existing data. Existing installations upgrade silently without data loss.

**Queue not restoring after restart**
The playback queue is now stored in a local SQLite database rather than a JSON file. Your queue — including the current track, position, shuffle state, and repeat mode — persists correctly across app restarts and system reboots.

**Cover art missing on the Jump Back In card**
The Jump Back In card on Home now uses the same authenticated image caching as the rest of the app. Cover art displays correctly when resuming a session, including for tracks accessed via a reverse proxy or VPN.

**App instability when switching tracks rapidly**
Background playback task handling has been improved. Rapid track skipping and queue modifications are now processed more reliably without corrupting queue state.

**Smart Mix and overlay state not resetting when navigating away**
Detail views (Album, Artist, Playlist), the Smart Mix builder, and playlist pickers now reset correctly when you navigate to a different section.

**Download option was disabled on album and playlist context menus**
The Download action in the Album and Playlist right-click menus was always greyed out unless the detail view was already open. Fixed — Download now works from any context menu regardless of whether the detail view has been loaded.

**Playlist cards had no right-click context menu**
Playlist cards in Library > Playlists showed no context menu on right-click. A full context menu is now available with Open Detail, Play Playlist, Smart Sync, Download, Rename, and Delete.

**No feedback when clicking Download**
Clicking Download queued tracks silently with no visible confirmation. Context menu commands also failed to fire in some scenarios due to a WPF popup binding issue. All context menus now use a `BindingProxy` which works correctly from popup scope. A persistent status bar at the very bottom of the window now appears immediately when a download is initiated, stays visible across all screens while tracks are downloading, and includes a **View Downloads** shortcut to `Library > Downloads`.

**No way to change the download folder**
Downloaded tracks were always saved to a fixed location inside the Windows user data folder. Settings > Offline & Downloads now includes a Download Folder section with a **Change Folder...** picker and an **Open in Explorer** shortcut. The chosen path persists across app restarts.

**Library > Downloads showed nothing when switching to the Downloads section**
Clicking the Downloads chip in Library never triggered a data load because the section-switching logic omitted `Downloads` from its list of sections that need loading. Fixed — switching to Downloads now fetches the full download list from the local database, the same as any other Library section.

**Settings > Offline & Downloads Storage section showed hardcoded zeros**
The Collections and Total Tracks figures in Settings were static placeholder text that never updated. They are now live values computed from the local download database each time the page is opened, counting only completed downloads.

[Back to Index](#index)

---








