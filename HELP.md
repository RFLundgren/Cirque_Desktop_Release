# Cirque Desktop Help

Cirque Desktop is a Windows music client for Navidrome and compatible Subsonic API servers. Help is grouped into topics: pick a topic, search for a word, or open the Troubleshooter. Each section gives the steps, then notes, then checks to run if something does not behave as expected.

## What Cirque Desktop Supports

Cirque Desktop connects to your own Navidrome server and lets you browse, search, queue, play, download, and manage your music library from Windows. It does not connect to a streaming subscription service.

### How to use it

1. Open Cirque Desktop.
2. Save at least one connection to your Navidrome or compatible Subsonic server.
3. Use the navigation strip to move between `Home`, `Search`, `Library`, `Now Playing`, `Help`, `Pulse`, and `Settings`.
4. Open albums, artists, songs, playlists, downloads, and favorites directly from cards, lists, or context menus.
5. Use the mini-player or Playing screen to control queue, shuffle, repeat, and transport.

### Notes

- Cirque Desktop is built around your personal server library.
- Playback queue, recent searches, display preferences, audio profiles, and download state are stored locally on this Windows device.
- Downloads are supported for albums, playlists, and tracks.
- Smart Mixes are supported from Home, Genres, Favorites, and Artist detail.
- Pulse recaps are supported when the optional Navidrome Pulse plugin is installed.
- Cirque can play music files from folders on this PC, with or without a server. See Music Files On This PC and Use Cirque Without A Server.
- Your queue can move between devices, and one device can control another. See Resume On Another Device, Continue On Another Device and Control Another Device.
- Music can be cast to a Chromecast, a Google or Nest speaker, an Android TV or a speaker group. See Casting To Chromecast.
- Some features appear only when your server supports them: Sonic Radio And Journey, Live Gigs, Smart Playlists, playlist groups, lyric search, podcasts, folders and tags.
- Original-quality streaming and downloads: Cirque asks the server for the file itself, not a converted copy.
- Quality badges such as `FLAC 24/96` on songs, albums, Now Playing, Up Next and the mini player.
- Exclusive (bit-perfect) output to a USB DAC or other device, with gapless playback, a live bit-perfect check, and an output badge that shows exactly what reaches the device.
- Windows media controls (media keys, the media flyout and lock screen) and Previous, Play/Pause and Next buttons on the taskbar thumbnail, on every playback engine.
- Audio Profiles support EQ, dynamics, stereo shaping, reverb, presets, local AutoEQ import, and route assignment when the `NAudio DSP` engine is selected.

---

## Before You Connect

Cirque Desktop needs a reachable Navidrome or compatible Subsonic API server before it can show your music.

### How to use it

1. Confirm your Navidrome server is already running.
2. Gather the server address, port, protocol, username, and password.
3. Decide whether the connection is local, VPN/Tailscale, public HTTPS domain, or custom.
4. Test the address in a normal web browser first if you are unsure.

### Notes

- Typical local Navidrome setups use `http` on port `4533`.
- Typical reverse-proxy setups use `https` on port `443`.
- You can paste a full URL into the address field and Cirque will split it into address, port, and protocol when possible.
- Windows desktop connectivity depends on the active network route, local firewall rules, and server reachability.

### If something is wrong

- If the server does not load in your browser, fix that first before troubleshooting Cirque.
- If you use Tailscale or another VPN, connect it before testing the profile.
- If the address works in a browser but not in Cirque, check the saved port, protocol, and password.

---

## First Run Setup

With no server saved, Cirque Desktop opens on `On This PC`, with a `Have a Navidrome server?` card at the top. `Connect A Server` opens `Settings > Connection`. No server? See the next section.

### How to use it

1. Open Cirque Desktop and click `Connect A Server`.
2. Choose the connection type.
3. Enter the server address.
4. Confirm the port.
5. Choose `http` or `https`.
6. Enter your username.
7. Enter your password.
8. Click `Test Connection`.
9. Read the success or error result.
10. Click `Test and Save` or `Save Profile` when the connection works.

### Notes

- Desktop uses explicit connection types and saved profiles for long-term connection management.
- Auto-detect is available for local setups and fills the editor only. It does not save or switch profiles until you confirm.
- The same `Settings > Connection` page is also the long-term connection management surface after first run.

### If something is wrong

- If test fails, confirm the same address opens in a browser on the same Windows machine.
- If test succeeds but nothing loads later, re-open the profile and confirm you saved the correct password.
- If the server changed address, port, or protocol, update those values before saving again.

---

## Use Cirque Without A Server

You don't need a Navidrome server to play the music files on this PC.

### How to use it

1. Open Cirque Desktop. While no server is saved, it opens on `On This PC`. There is nothing to choose.
2. Click `Add Folder...` and choose the folders your music is in.
3. Click `Hide` on the `Have a Navidrome server?` card if you don't need it.

### Notes

- The pages that need a server (`Home`, `Search`, `Library` and `Pulse`) and their settings are hidden. `Now Playing`, `Help` and `Settings` stay.
- To connect a server later, open `Settings > Connection` and save a profile. The hidden pages come back, and your folders stay on `On This PC`.
- A saved server that is switched off or can't be reached changes nothing: Cirque only works this way when no server is saved.
- To stop using a server, open `Settings > Connection` and click `Delete` on its profile. Cirque asks first. When it was your only server, Cirque switches to the music on this PC:
  - Your downloads are kept, under `Library`.
  - Songs in the queue that aren't downloaded are taken out.
  - Plays that haven't reached the server yet are kept, and sent if you connect the same server and user again.
  - To connect it again you need its address, your username and your password.

---

## Connection Types

Connection type tells Cirque Desktop how to treat the address you enter and which saved profile should be preferred during automation.

### How to use it

1. Open `Settings`.
2. Click `Connection`.
3. Choose one of the connection types:
   - `Local / LAN`
   - `Tailscale / VPN`
   - `Domain / HTTPS`
   - `Custom`
4. Enter the address, port, protocol, username, and password for that profile.
5. Click `Test Connection`.
6. Save the profile when it succeeds.

### Notes

- `Local / LAN` is for a server on the same network as the Windows PC.
- `Tailscale / VPN` is for private mesh or VPN routes such as Tailscale, WireGuard, or MagicDNS.
- `Domain / HTTPS` is for public domain or reverse-proxy access, usually on port `443`.
- `Custom` exists for unusual cases that do not match the standard patterns.
- You can keep multiple saved profiles. Automation tries your active profile first. If it cannot be reached, it picks the first reachable one in this order:
  1. `Local / LAN`
  2. `Tailscale / VPN`
  3. `Domain / HTTPS`
  4. `Custom`

### If something is wrong

- If `Local / LAN` auto-detect does not find anything, enter the address manually.
- If a VPN profile works only sometimes, confirm the VPN is fully connected before running connection automation.
- If a public domain works in a browser but not in Cirque, verify the profile is saved as `https` and the correct public port.

---

## Settings And Saved Connections

Settings is organised into focused pages so you can find what you need quickly. Connection is where you add and manage server profiles. The other pages cover playback quality, offline use, display, Pulse, audio profiles, support, and diagnostics.

### How to use it

1. Open `Settings`.
2. Click `Connection` to add, test, save, edit, or delete server profiles.
3. To change a saved profile, click its `Edit` button. The editor fills in and says which profile you are editing. Change what you need and click `Save Profile` (there is one under the credentials too).
4. Click `Playback` to change streaming quality, exclusive (bit-perfect) output, crossfade, manual skip behavior, and playback engine.
5. Click `Offline & Downloads` to manage Offline Mode, network policy, storage limit, repair actions, and download location.
6. Click `Display` to manage lyrics, theme, accent color, navigation strip position, chip visibility, sidebar width, and artwork cache.
7. Click `Pulse` to refresh or review recap behavior when the plugin is installed.
8. Click `Audio Profiles` to create, assign, import, and compare listening profiles.
9. Click `Genre Groups` to merge raw genres into cleaner local display groups.
10. Click `About & Support` to open diagnostics, release notes, support tools, and donation options.

### Notes

- Saved profiles remain available across restarts.
- Editing a profile changes it in place. Leaving the password field empty keeps the stored password, and a new name renames the profile instead of leaving a copy behind.
- Changing the address, port or transport clears the old resolved address, so the saved list shows the new one.
- With automation on, Cirque tries the profile you made active first, and only falls back to the type order when that one cannot be reached.
- Deleting a saved profile also removes its protected stored credential.
- Automation is opt-in. It does not switch profiles unless you enable it.
- Offline fallback is separate from connection automation and only triggers if you enabled that behavior.
- Navigation strip position, sidebar width, chip visibility, Offline Mode, diagnostics verbosity, and other user preferences persist across restart.

### If something is wrong

- If no saved profile appears, go back to `Settings > Connection` and save one explicitly.
- If you changed your Navidrome password, re-enter the new password in the profile and save again.
- If automation chose the wrong profile, review the saved types and run `Run Automation Now` again after fixing them.

---

## Display And Themes

Display controls the visual look and layout of Cirque Desktop.

### How to use it

1. Open `Settings`.
2. Click `Display`.
3. Choose the theme mode:
   - `Always Dark`
   - `Always Light`
   - `Follow Windows`
4. Choose an accent preset or set a custom hue.
5. Move the navigation strip to the `Left`, `Right`, `Top`, or `Bottom`.
6. Show or hide Home shortcut chips, Library chips, and Downloads filter chips.
7. Resize the left navigation panel if you want more or less room, then leave it where you want it.
8. Review `Artwork Cache` and refresh or clear it if needed.

### Notes

- Theme and accent changes apply immediately.
- Navigation strip position changes apply immediately.
- Sidebar width is restored automatically when the app reopens.
- At least one Home shortcut chip and one Downloads filter chip remain enabled so those screens stay usable.
- Clearing the artwork cache does not delete any music. It only removes locally cached artwork files.

### If something is wrong

- If a theme change does not look right, switch away and back again to force a visible comparison.
- If artwork seems stale or mismatched, clear the artwork cache and reopen the affected screen.
- If the navigation rail is on the top or bottom, the compact server-health indicator is hidden to preserve space.

---

## Privacy And Licenses

Cirque Desktop does not include advertising or third-party analytics. It connects only to the server you configure (and, when you play one, to an internet radio station, the optional lyrics lookup, or a Chromecast speaker on your own network) and stores its working data locally on your Windows device.

### How to use it

1. Open `Settings`.
2. Click `About & Support`.
3. Read the privacy and support information there.

### Notes

- Cirque stores connection profiles, queue state, recent searches, download state, audio profile settings, and other app preferences locally.
- Protected credentials are stored locally for the saved profiles you create.
- Diagnostics remain local unless you explicitly export a support bundle.
- Songs whose lyrics are missing from your server, or have no word times, are looked up on LRCLIB (lrclib.net) when online lookup is on. Only the song's title, artist, album and length are sent; turn it off in `Settings > Display > Lyrics`.
- Internet radio stations (Radios) play straight from each station's own address, so the station's server sees your IP address while you listen, as with any radio player. Cirque sends it nothing else.
- Cirque Connect saves your play queue and this PC's device name to your own server so your other devices can resume it, and on a server with Continue On keeps a connection open to your server with a random device ID and that name. With remote control, it also tells your server what this PC is playing (song, artist, album, position) so your other devices can show it; the server keeps that in memory only, and only your own devices see it. Turn it off in `Settings > Cirque Connect`.
- Casting looks for Chromecast speakers on your local network (mDNS). While you cast, the speaker is given the song's stream address on your server, which includes your server's sign-in token, plus the title, artist, album and cover art, so it can fetch the music itself. Nothing goes to Google beyond what the speaker itself does. Turn it off in `Settings > Playback > Chromecast`.
- New Releases cards come from your own server; its plugin contacts MusicBrainz. Cirque only opens a MusicBrainz page in your browser when you click a missing album.
- Live Gigs come from your own server; its plugin contacts JamBase. Cirque only opens a ticket page or jambase.com in your browser when you click a button or the JamBase link.
- Artist Radio, Song Radio and artist biographies come from your own server. Cirque contacts no other service for them (your server may ask Last.fm, depending on its settings).
- Exclusive output writes a local log (`exclusive-output.log` in `%LOCALAPPDATA%\CirqueDesktop\logs`). It records song ids, formats and device events only, never your password, token or server address details.
- Donation checkout happens in Stripe-hosted pages in your normal browser, not inside Cirque.

### If something is wrong

- If you plan to share a support bundle, review it before sending it anywhere.
- If you want to clear local support status or cached artwork, use the explicit settings actions instead of deleting files manually.

---

## Pulse - Quick Start

Pulse is the optional listening recap feature backed by the Navidrome Pulse plugin.

### How to use it

1. Install and enable the Navidrome Pulse plugin on your server.
2. Open `Settings`.
3. Click `Pulse`.
4. Enable the recap periods you want Cirque to check.
5. Open the `Pulse` page from navigation.
6. Click `Refresh`.
7. Open `Overview` or `Story` mode when recap data is available.

### Notes

- Pulse is optional. Normal browsing and playback do not depend on it.
- Navigating to Pulse opens directly on the `Overview` dashboard by default.
- Home can show a Pulse card when recap data is available.
- Story mode features a complete 13-slide recap reel with dedicated visual histograms for Listening Persona traits (5-axis radar chart + 5 trait progress bars) and Repeat Obsession timelines (daily frequency spike chart + 3D spinning vinyl record animation).
- Story mode uses bottom detail cards for habit metrics and track stats, eliminating internal panel scrollbars.
- Weekly, monthly, and yearly behavior depends on the plugin having already produced data.
- When the active server and Pulse plugin support playback attribution, Pulse can also show `Where You Listened`, `Playback Origins`, `Playback Modes`, `Source By Content`, and `Source x Origin Matrix` sections using friendly labels such as `Windows Desktop`, `Phone`, `Android Auto`, `Album`, `Playlist`, `Search`, `Smart Mix`, `Queue`, `Downloaded`, and `Streamed`.
- On the Listening Rhythm chapter, the Time-of-Day Window shows your plays in Morning (5am-12pm), Afternoon (12-5pm), Evening (5-10pm) and Night (10pm-5am), marks the busiest as `Peak Time`, and sizes the bars from your listening. Set the plugin's Time Zone so these follow your own clock.
- The `Unlocked Badges` tile on the Listening Style chapter lists only the badges you earned this period, such as `Marathoner` (a 50+ minute session), `Night Owl`, `Album Purist`, `Sonic Explorer` (10+ artists) and `Daily Streak` (5+ days), or `None yet`.
- Desktop reports where each play started: `Album`, `Search`, `Playlist`, `Artist`, `Smart Mix`, `Radio`, `Library`, `Downloads`, `Folders` or `Queue` (Home's recently-played list counts as `Queue`). `Library`, `Downloads` and `Folders` need Pulse plugin v1.5.0 or later.
- The story's Content Breakdown panel shows your music plays, podcast episodes and radio plays with their shares, plus the device or player each mostly came from. The device split needs Pulse plugin v1.5.0 or later.

### If something is wrong

- If Pulse is unavailable, confirm the plugin is installed and the server is reachable.
- If no recap appears yet, the plugin may still be collecting enough listening data.

---

## Pulse

Pulse shows plugin-backed weekly, monthly, and yearly listening recaps.

### How to use it

1. Open `Pulse` from the navigation strip.
2. Choose `Weekly`, `Monthly`, or `Yearly`.
3. Click `Refresh`.
4. Use `Overview` for the full recap.
5. Use `Story` for simplified card-style reading.

### Notes

- Cirque can show summary totals, top artists, top tracks, top genres, plugin-provided listening-shape metrics, and source-attribution sections when the plugin emits them.
- `Overview` opens by default for instant access to metrics, period filters, and social sharing.
- `Story` mode presents full 13-slide recap chapters with dedicated radar and frequency histogram visualizers on slides 12 and 13.
- `Where You Listened` shows overall source-tagged playback breakdown.
- `Source By Content` shows which source led different content types, such as music or podcasts, when the plugin provides those details.
- `Podcasts & Shows` appears only for periods where you listened to podcasts. It shows how many episodes you played, how long you listened, your top shows and your latest episodes (the episode list needs Pulse plugin v1.1.4 or later).
- With Pulse plugin v1.4.0 or later every user on the server has their own recap, and Cirque always shows the one for the profile you are signed in as.
- The Home card can be dismissed without removing the recap itself.
- Pulse system playlists remain hidden from the normal playlist library.

### If something is wrong

- If `Refresh` reports a connection problem, test the active saved profile in `Settings > Connection`.
- If Pulse content appears out of date, refresh it again after the plugin finishes its next server-side run.

---

## Audio Profiles - Quick Start

If you have never used EQ or audio processing before, start here. The goal is to get one working profile on desktop in a few minutes, then adjust the details later.

### How to use it

1. Open `Settings`.
2. Click `Playback`.
3. Change `Playback Engine` to `NAudio DSP`.
4. Restart Cirque Desktop.
5. Open `Settings` again.
6. Click `Audio Profiles`.
7. Click `New`.
8. Enter a profile name.
9. Enable the profile.
10. Click `Assign Current Route` if you want the profile tied to the current Windows output device.
11. Start with one of these:
    - built-in preset
    - local AutoEQ import
    - small manual EQ adjustment
12. Play music while adjusting the controls.
13. Click `Save Profile` when the profile sounds right.

### Notes

- `Windows MediaPlayer` remains the recommended default desktop engine for stability, SMTC integration, and crossfade behavior.
- `NAudio DSP` is the advanced optional engine used for the full Audio Profiles DSP path.
- Slider changes preview immediately while playback is running. Saving persists them.

### If something is wrong

- If profile changes do nothing, confirm you restarted after selecting `NAudio DSP`.
- If the wrong profile applied, open that profile and check its route assignments.
- If you want a simple starting point, use a preset or local AutoEQ import instead of building a curve manually.

---

## Audio Profiles - Overview And Routing

Audio Profiles are named listening profiles that can apply automatically based on the active Windows output route.

### How to use it

1. Open `Settings`.
2. Click `Audio Profiles`.
3. Select or create a profile.
4. Adjust the processing tabs you want to use.
5. Click `Refresh Route` to read the current Windows output.
6. Click `Assign Current Route` to bind the profile to that route.
7. Optionally mark another profile as the default fallback.
8. Save the profile.

### Notes

- Desktop route classification now separates speaker, wired/headset, generic Bluetooth, named Bluetooth devices, HDMI/display audio, and USB-style external outputs using Windows device metadata and heuristics.
- Matching order is:
  1. exact Bluetooth route match
  2. generic Bluetooth match
  3. wired/headset match
  4. speaker match
  5. selected active profile
  6. default profile
  7. first enabled profile
- While exclusive (bit-perfect) output is on, Audio Profiles are paused, because the device must receive the file's own samples. They still apply to songs that fall back to standard playback, and they come back when you turn exclusive output off in `Settings > Playback`.
- The profile editor is split into focused areas so you can edit the current profile directly instead of recreating it.

### If something is wrong

- If the wrong profile keeps applying, remove the incorrect route assignment and save again.
- If Bluetooth route matching is too broad, use a specific Bluetooth name assignment instead of generic Bluetooth.
- If a profile sounds right but does not persist, confirm you clicked `Save Profile` after testing.

---

## Audio Profiles - Parametric EQ

EQ changes tonal balance by boosting or cutting specific frequency bands.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Select the profile you want to edit.
3. Open the EQ section.
4. Adjust the gain slider for each band you want to change.
5. Leave bands you do not need at `0.0 dB`.
6. Use `Preamp / Output Trim` if the overall profile needs more or less level.
7. Use `Reset EQ` if you want to return the EQ section to flat.

### Notes

- Desktop currently exposes a 10-band EQ layout for the guarded DSP engine.
- Small changes are usually better than extreme changes.
- If you apply several positive boosts, lower preamp or enable limiter protection to avoid clipping.

### If something is wrong

- If the sound becomes harsh or distorted, reduce high-frequency boosts and lower preamp.
- If the sound becomes muddy, reduce heavy low-mid boosts before adding more treble.

---

## Audio Profiles - Dynamic EQ

Dynamic EQ changes how much a band is boosted or cut only when the signal in that range becomes strong enough.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Select a band you want to make dynamic.
3. Turn on `Dynamic`.
4. Adjust `Threshold`.
5. Adjust `Ratio`.
6. Play familiar music and compare with `A/B Compare`.

### Notes

- Dynamic EQ is useful when you want a band to react only on louder content.
- Threshold controls when the dynamic action starts.
- Ratio controls how strongly the dynamic action responds after the threshold is crossed.
- Desktop now shows threshold and ratio in separate full-width rows so they are easier to adjust accurately.

### If something is wrong

- If you hear no change, lower the threshold so the band reacts more often.
- If the effect feels too aggressive, reduce the ratio.

---

## Audio Profiles - Gate And Compressor

Gate and compressor control dynamics rather than tone.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Open the Dynamics section.
3. Enable the gate only if you need to suppress low-level noise or hiss.
4. Enable the compressor if you want loud sections tamed and quieter sections more consistent.
5. Adjust the controls while music is playing.
6. Compare with `A/B Compare`.

### Notes

- Gate is usually a specialist tool. Most users will leave it off.
- Compressor is more broadly useful for leveling playback between tracks or listening late at night.
- Strong compression can reduce impact and openness if overused.

### If something is wrong

- If playback sounds flattened or lifeless, reduce compression.
- If quiet detail disappears, the gate may be set too aggressively.

---

## Audio Profiles - Exciter Width And Crossfeed

These tools shape presence and stereo presentation.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Open the shaping section.
3. Increase `Exciter` slightly if you want more perceived sparkle or edge.
4. Adjust `Stereo Width` if you want a wider or narrower presentation.
5. Use `Crossfeed` mainly for headphone listening if hard left/right separation feels unnatural.
6. Compare with `A/B Compare`.

### Notes

- Small adjustments usually work better than extreme settings.
- Width and crossfeed affect how the stereo field feels, not just frequency balance.
- Crossfeed is often most useful with older hard-panned recordings on headphones.

### If something is wrong

- If the sound becomes fatiguing, reduce exciter first.
- If the stereo image becomes vague, reduce width or crossfeed.

---

## Audio Profiles - Convolution Reverb

Desktop supports a guarded reverb stage with wet mix and optional impulse-response file selection.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Select the profile you want to edit.
3. Open the reverb section.
4. Enable reverb.
5. Adjust `Wet Mix`.
6. Optionally choose an impulse-response file.
7. If you do not select a file, use the built-in small-room fallback.
8. Compare the result with `A/B Compare`.

### Notes

- Reverb is easy to overdo. Start small.
- The built-in fallback is intended as a quick test path when you do not yet have your own IR files.
- Desktop does not implement room-measurement capture or auto-generated room correction at this stage.

### If something is wrong

- If the result feels washed out, lower wet mix.
- If selecting a file has no effect, confirm the profile is active and `NAudio DSP` is the selected playback engine.

---

## Audio Profiles - Presets And AutoEQ

Desktop supports built-in presets, local AutoEQ text import, and local AutoEQ repository browsing.

### How to use it

1. Open `Settings > Audio Profiles`.
2. Use a built-in preset if you want a quick starting shape.
3. Use `Import AutoEQ` if you already have an AutoEQ-style file.
4. Use `Choose Folder` in the local AutoEQ repository area if you want to browse many local preset files.
5. Filter the list if the folder contains many presets.
6. Import the selected preset into a new profile.
7. Fine-tune it and save.

### Notes

- Built-in starting shapes include options such as `Flat`, `Bass Lift`, `Vocal Focus`, `Late Night`, `Bright Detail`, and `Warm Speakers`.
- AutoEQ import maps the file onto desktop's 10-band EQ layout and imports preamp when present.
- Desktop supports local repository browsing only. Online repository browsing is not part of the current parity target.

### If something is wrong

- If an imported preset sounds extreme, reduce preamp and compare against flat.
- If the file does not import cleanly, try a standard AutoEQ text export or a simpler Equalizer APO-style file.

---

## Offline Mode

Offline Mode switches library browsing to local downloaded music instead of the live server library.

### How to use it

1. Open `Settings`.
2. Click `Offline & Downloads`.
3. Turn `Offline Mode` on.
4. Open `Library`.
5. Use the Downloads-focused offline library.
6. Turn `Offline Mode` off when you want to browse the live server again.

### Notes

- Offline Mode is saved across restart on desktop.
- It does not move files. It changes which library surface Cirque shows.
- Home may show an offline state when Offline Mode is active.

### If something is wrong

- If only Downloads appears and you expected the live server, turn Offline Mode off.
- If a downloaded album is missing offline, confirm the download actually completed first.

---

## Home

Home is the main landing screen for shelves, quick actions, recently played, and optional Pulse recap entry points.

### How to use it

1. Open `Home`.
2. Use `Quick Actions` to jump to `Library`, `Search`, `Downloads`, or `Smart Mix Builder`.
3. Open items directly by clicking their cards.
4. Drag or click-scroll horizontal shelves with the mouse.
5. Use `Recently Played` to resume or reopen recent listening. Songs played in a row from one album show as one album tile; click it to open the album.
6. Use the `Refresh` button to reload the shelves.
7. With the New Releases plugin on your server, `New from your artists` lists recent and announced albums by artists in your library. Click one to open the artist.
8. With the Live Gigs plugin on your server, Home shows gigs near you. `All gigs` opens the Live Gigs page.

### Notes

- Home shelves are horizontal and intentionally hide visible scroll bars for a cleaner desktop presentation.
- Mouse wheel input is reserved for vertical page scrolling. Horizontal shelf movement uses click-drag or direct horizontal interactions.
- Artwork is cached locally for faster shelf loading.
- The right-hand context panel was removed; item cards now open their actual detail screens directly.
- Recently Played keeps the last 100 plays on this PC. `View History` lists every song.
- `New from your artists`, and `Latest` and `Missing albums` on artist pages, come from the New Releases plugin's weekly MusicBrainz check. `Latest` shows an artist's announced and new releases, and who recently joined or left the band (plugin 0.2.0 or later). `Until` means the last date they were in the band; MusicBrainz doesn't say why. Click an album to see it on MusicBrainz. `Settings > New Releases` turns each one off and lists the artists the plugin skipped (no MusicBrainz artist ID in their tags, or one MusicBrainz doesn't know). On servers without the plugin they never appear.

### If something is wrong

- If shelves do not load, test the active saved connection in `Settings > Connection`.
- If items click but nothing opens, refresh Home and confirm the connection is still active.
- If artwork is missing repeatedly, refresh or clear the artwork cache in Display settings.

---

## Live Gigs

Live Gigs lists upcoming gigs by the artists in your library. It needs the Live Gigs plugin on your server; without it, the page and its settings don't appear.

### How to use it

1. Open `Live Gigs`.
2. Use `Where` to choose gigs near your home city, one country, Europe or everywhere. Near home, `Within (km)` sets how far. Cirque remembers your choice.
3. Type in the filter box to find an artist, venue or city.
4. Click `Tickets` to open the seller's page in your browser. `Details` opens the event on JamBase when there is no ticket page.
5. Click an artist's name to open the artist. Artist pages show the next three gigs, and `See all` lists the rest.
6. `Back` returns to the page you came from, or Home if you opened `Live Gigs` from the menu.

### Notes

- Until you choose a place, the page opens on the nearest one with gigs: near home, then your country, then everywhere.
- Home shows gigs near you, or in your country when there are none nearby. It shows nothing when there are none in your country either.
- Dates and times are the venue's own.
- The plugin checks JamBase once a day. An administrator enters the JamBase key, home city and country on the plugin's page in Navidrome.
- `Settings > Live Gigs` has `How far ahead`: the next 1 to 6 months, or everything the server has. It applies to the page, Home and artist pages on this PC. If the plugin's `Months Ahead` in Navidrome is set lower, that limit wins.
- `Settings > Live Gigs` turns off the page, the Home row or the artist page gigs, and shows how many of the month's JamBase lookups are used.

### If something is wrong

- If an artist on tour isn't listed, check `Settings > Live Gigs`. It lists artists with no MusicBrainz ID in their tags, and artists JamBase doesn't know.
- If a message says the key wasn't accepted, an administrator needs to check the JamBase key in the plugin's settings.
- If `Near` isn't offered, the home city or country isn't set in the plugin, or JamBase doesn't know the city.

---

## Library Albums

Library Albums shows all albums available from the current live server library or from offline downloads when Offline Mode is enabled.

### How to use it

1. Open `Library`.
2. Click `Albums`.
3. Switch between `Grid` and `List` if you want a different layout.
4. Use the filter box to narrow the results.
5. Click an album card to open the album detail page.
6. Right-click the album for album actions.

### Notes

- Album cards are direct navigation targets now. You do not need a separate open button.
- Favorite state is shown in relevant album surfaces when the album is already starred.
- Album artwork is cached locally after first load.

### If something is wrong

- If the filter returns nothing, clear it and confirm albums exist in Navidrome.
- If cards look stale, refresh the library or clear the artwork cache.

---

## Library Artists

Library Artists shows all artists from the active library.

### How to use it

1. Open `Library`.
2. Click `Artists`.
3. Switch between `Grid` and `List` if you prefer.
4. Use the filter box to narrow the results.
5. Click an artist card to open Artist detail.
6. Use the artist page to browse albums, tracks, similar artists, or artist-based Smart Mix entry points.

### Notes

- Artist cards are direct navigation targets.
- Artist detail includes the artist mix entry point.
- Some artist metadata depends on Navidrome-side integrations such as Last.fm-backed content.

### If something is wrong

- If similar artists or about text are missing, confirm the server-side integration exists.
- If no artists appear, test the connection and refresh the library.

---

## Library Songs

Library Songs shows tracks from the live library or offline library, depending on the current mode.

### How to use it

1. Open `Library`.
2. Click `Songs`.
3. Use the filter box to narrow the song list.
4. Click a song row or card to start playback or open the relevant context action path.
5. Tick `Bit-perfect only` to show just the songs that would play bit-perfect on your DAC in exclusive mode. Albums, artists and playlists are not filtered.
6. Right-click a song for track actions such as favorite, playlist operations, download, or remove from playlist when applicable.

### Notes

- Song rows can use album artwork where available so songs do not feel visually empty.
- Each song shows a quality badge, such as `FLAC 24/96` or `MP3 320`. See Audio Quality Badges.
- A check mark on a badge means the song would play bit-perfect on your DAC. See What Reaches Your DAC.
- `Bit-perfect only` needs exclusive output on, Streaming Quality set to `Original`, and your DAC's formats read once (Cirque reads them when you turn exclusive output on, or press `Read device formats`).
- Context actions differ slightly depending on whether the song is in a normal library surface, playlist surface, or downloads surface.

### If something is wrong

- If a song plays but no metadata appears, check whether Navidrome itself has the track metadata.
- If `Bit-perfect only` hides every song, check that exclusive output is on, Streaming Quality is `Original`, and `Settings > Playback > Device formats` lists your DAC's rates.
- If the wrong album art appears, clear artwork cache and reopen the list.

---

## Library Genres

Genres let you browse or mix music by genre, including optional local Genre Groups.

### How to use it

1. Open `Library`.
2. Click `Genres`.
3. Use the filter box to narrow the list.
4. Click a genre to browse that genre.
5. Use `Genre Mix` from the card or context menu to open Smart Mix with that genre prefilled.
6. Open `Settings > Genre Groups` if you want to merge several raw genres into one display label.

### Notes

- Genre Groups are a Cirque-only presentation layer. They do not retag your source library.
- Smart Mix expands a grouped genre back to all mapped raw genres when building the mix.

### If something is wrong

- If the raw genre list is empty in settings, use `Load Genres`.
- If there are too many genres to scan manually, use the genre search box in `Genre Groups`.

---

## Library AI Tags And My Tags

AI Tags and My Tags are optional library sections backed by newer Navidrome builds. Cirque Desktop hides these chips entirely when the active server does not expose the corresponding feature.

### How to use it

1. Open Library.
2. Click AI Tags or My Tags when those chips are visible.
3. For AI Tags, open a category such as Genre, Language, or Mood first, then choose a tag.
4. For My Tags, open a tag directly.
5. Use Prev and Next for large tagged-song result sets.
6. Review the range summary at the top of the page, for example Showing 101-200 of 512 songs for alternative.
7. Use the Back action to step from songs back to the selected tag list or AI category list.

### Notes

- AI Tags and My Tags only appear when the connected server reports support for them.
- Large tagged-song results are paged so the desktop app does not try to render every matching song at once.
- If the server does not provide a true total for a paged section, Cirque shows a conservative range such as Showing 1-24 of 24+ albums rather than inventing an exact total.
- Tagged-song rows support the same play, favorite, and add-to-playlist actions used in the main Songs section.
- Each tag card shows how many songs carry the tag and how many albums (an album counts when at least half its songs have it), the same numbers as the web page's AI Tags and My Tags pages. The counts need a Navidrome Experimental server from December 2026 or later; older servers show the plain `AI genre tag` or `My tag` label. Cards are coloured like the Genre cards.

### If something is wrong

- If AI Tags or My Tags are missing, confirm the active Navidrome build actually supports those endpoints and that the feature is enabled server-side.
- If the chip is visible but a tag list is empty, refresh the library and confirm the same tags appear in the server web client.
- If the first page loads but paging looks stuck, confirm whether the summary range changes after clicking Next.

---

## Library Folders

Library Folders appears only when the active server exposes physical folder browsing. It lets you browse folder roots, step into subfolders one level at a time, play visible tracks from the current folder level, and download either the whole current folder branch or only selected child folders.

### How to use it

1. Open `Folders` when it is visible in the left navigation.
2. Click `Open` on a folder row to step into that folder.
3. Use `Back To Folder` to move up one level.
4. Use `Play Visible`, `Shuffle Visible`, or `Add Visible` when the current level contains tracks.
5. Use `Download ZIP` to save the current folder branch as one ZIP file.
6. On folder-heavy levels such as an artist directory full of album folders, tick only the folders you want and use `Download Selected`.

### Notes

- Desktop currently mirrors the Android first-pass folder scope: Subsonic-only browsing, one level at a time, with no native-REST recursive queue actions yet.
- The folder list can contain both subfolders and tracks in one mixed view.
- `Download Selected` saves one ZIP per checked folder into the destination folder you choose.
- `Download ZIP` saves the entire currently open folder branch, which may be much broader than one album if you are still at an artist or library level.
- Unsupported servers hide `Folders` completely instead of showing a dead screen.

### If something is wrong

- If `Folders` is missing, confirm the connected Navidrome build actually supports physical folder browsing.
- If `Open` does nothing, refresh the page and confirm the same folder opens in the server web client.
- If you only want a few album folders, use the checkboxes and `Download Selected` instead of `Download ZIP`.
- If a folder opens but no items appear, confirm the server has indexed content in that physical folder and that the current user can see it.

---

## Library Playlists

Playlists shows server playlists and lets you open, play, rename, download, sync, clear, or delete them.

### How to use it

1. Open `Library`.
2. Click `Playlists`.
3. Click a playlist to open playlist detail.
4. Use playlist actions such as:
   - `Play`
   - `Rename`
   - `Download`
   - `Enable Smart Sync`
   - `Clear`
   - `Delete`
5. Use track-level actions inside the playlist to play, favorite, add to playlist, or remove from the current playlist.
6. To empty a playlist but keep it, click `Clear` on the playlist page (or right-click the playlist in Library and choose `Clear All Songs...`), then `Yes, Clear`.
7. On a Navidrome Experimental server that has playlist groups, Playlists is shown in collapsible groups, then `Not in a group`, then `Shared with me`. Click a group's name to open or close it, untick `Grouped` for one plain list, and right-click one of your playlists and choose `Move to Group...` to file it (`No group` takes it out). The search box also matches group names.
8. Saving the queue, a Smart Mix (artist, genre or favourites) or a new playlist from Add To Playlist has a `Group (optional)` box that suggests your existing groups. A saved queue starts in `Queues`, an artist mix in `Radio` and a genre mix in `Genres`; change them under `Settings` > `Display` > `Playlist Groups`.

### Notes

- Groups belong to the playlist's owner. Playlists other people share with you stay in `Shared with me` and ignore their group. A group name can be up to 100 characters and cannot contain `/`.
- Plugins that build playlists (AI Mood Playlists and AI Daily Mixes, 0.4.0 or later) file new playlists in a group but never move one you have re-filed.
- Nothing about groups appears on a server without playlist groups.
- Playlist track action buttons were aligned for consistent desktop layout.
- Smart Sync for playlists focuses on queuing missing or failed tracks rather than acting as a full scheduled sync engine.
- `Clear` removes every song from the playlist on your server, but keeps the playlist and its name so you can fill it again. It cannot be undone. `Delete` removes the playlist itself.

### If something is wrong

- If rename, clear or delete fails, confirm the server is reachable and the profile credentials are still valid. You can only change playlists you own.
- If download fails for only some tracks, use the repair/retry tools in Downloads settings.

---

## Starring And Favorites

Favorites is the combined starred content surface for albums, artists, and songs.

### How to use it

1. Open `Library`.
2. Click `Favorites`.
3. Choose the area you want to view:
   - `Albums`
   - `Artists`
   - `Songs`
4. Choose `List` or `Grid` where available.
5. Use the remove-from-favorites action to unstar items directly from the favorites surface.

### Notes

- Favorite state is shown on album detail and other relevant surfaces when an item is already starred.
- Favorites Mix is available as a Smart Mix entry point.

### If something is wrong

- If a star action has no visible effect, confirm the server is reachable and the profile is signed in.
- If favorites counts look stale, refresh the library or reopen the page after the star change completes.

---

## Library Downloads

Library Downloads shows everything saved locally for offline listening.

### How to use it

1. Open `Library`.
2. Click `Downloads`.
3. Downloads opens on all your downloaded tracks; use the chips to group them by album, artist or playlist.
4. Switch between `List` and `Grid` where supported.
5. Open downloaded items directly from the list.
6. Use repair actions if downloads are incomplete or missing.

### Notes

- Downloads fetch the original file from the server (`download.view`), so a FLAC stays a FLAC even when the server transcodes streams.
- Each download keeps the file's details (format, sample rate, bit depth, channels), so badges and bit-perfect checks work offline too. A download whose saved format differs from the original is marked as converted.
- Downloaded music can be played locally without reaching the server.
- Desktop tracks download progress with byte-based progress when the server provides size information.
- While downloads are running, the bar at the bottom of the window fills as they progress and says how many are done, for example `Downloading 16 tracks in the background… 5 of 16 done (31%)`. Press `View Downloads` to open the list.
- Up to three tracks download at the same time; the rest wait their turn as `Pending`.
- Downloads opens on every downloaded track. Choose `Albums`, `Artists` or `Playlists` to group them, or `Songs` to go back to the full list. Tracks appear once they finish.
- To play downloads, press `Play` on an album, artist, playlist or song, or click the row. An album plays in track order, a playlist in its own order and an artist album by album. Only finished tracks are queued, and they play from the saved files, so they work offline.
- If a file goes missing from disk but the manifest entry still exists, repair tools can recover or clean it up.

### If something is wrong

- If Downloads is empty, you need to download something first.
- If tracks stay on `Pending` and never start, update to the latest build. Earlier builds could not start any queued download.
- If an old download shows a lossy badge for a lossless album, it was saved by an earlier build through the stream path. Remove it and download it again to get the original file.
- If an item is marked complete but the file is gone, use `Retry Missing Files` or `Remove Orphan Entries`.

---

## Music Files On This PC

`On This PC` plays music files stored on this computer's own disks, not just songs from your server. It works with no server at all and in Offline Mode.

### How to use it

1. Open `Settings > Offline & Downloads` and tick `Show On This PC`. It is off until you turn it on.
2. Click `On This PC` in the navigation.
3. Click `Add Folder...` and choose one or more folders with music in them (subfolders are included).
4. Cirque reads the files' tags. Choose `Albums`, `Artists` or `Songs` to browse them: an artist opens to their albums, an album opens to its songs, and `Back` goes back a step. Cirque remembers the choice.
5. Type in the filter box to narrow down what the page shows. To find a song by title or file name, choose `Songs` first.
6. Double-click a song, or press its play button, to play it. The queue becomes the songs the list shows, so Next carries on down the list. `Play All` and `Shuffle` play everything the page shows; `+` adds a song, album or artist to the end of the queue.
7. Click `Rescan` after adding or changing files. The folder button opens the file in File Explorer.

### Notes

- Cirque plays FLAC, MP3, M4A (AAC and ALAC), OGG, Opus, WAV, AIFF and WMA files.
- The songs play through the same player, queue, Audio Profiles and Now Playing as server songs.
- Bit-perfect: with exclusive output on (`Settings > Playback`), FLAC and WAV files go to your DAC untouched, exactly like downloads. Keep the volume at 100% for bit-perfect playback.
- Tags, length and format come from Windows' own readers; FLAC sample rate and bit depth are read from the file itself. Cover art comes from a `cover.jpg` or `folder.jpg` in the album folder, or from the picture inside the file.
- Albums are grouped by album name and album artist. Files without an album artist tag are grouped by album name and folder, and an album with several artists is listed under `Various Artists`.
- The list is remembered, so it appears straight away next time; a rescan only reads new or changed files.
- These files stay on this PC: nothing about them is sent to your server. They are not scrobbled, can't be favourites, aren't part of Cirque Connect's saved queue, and Sonic Radio, Song Radio and casting don't work on them.
- Unticking `Show On This PC` only hides the page. Your folders are still there when you turn it back on.
- The `✕` on a folder removes it from Cirque's list only. The folder and its files stay on the disk.

### If something is wrong

- If a song shows the file name and `Unknown artist`, the file has no tags (or Windows can't read tags for that type). Tag it in a tag editor, then click `Rescan`.
- If a song says the file is no longer on this PC, it was moved or deleted since the last scan. Click `Rescan`.
- If a folder is missing songs, check their file types are in the list above.

---

## Search

Search finds artists, albums, and songs across the current server library.

### How to use it

1. Open `Search`.
2. Enter a search term.
3. Review grouped results for artists, albums, and songs.
4. Click a result to open it or start playback, depending on the item type and action.
5. To find a song by its words, type a line you remember. The `Lyrics` list at the bottom shows the songs with a line like it, best match first. A few wrong words are fine.

### Notes

- Search results use a clear information hierarchy: artwork, main title, secondary metadata, and cleaner spacing.
- Search uses the active connection profile and current server library.
- The `Lyrics` list needs a Navidrome Experimental server from December 2026 or later. It covers lyrics in your music files and in lyrics files next to them, not lyrics Cirque found online.
- Opening an album or artist from the results and then pressing Back brings you back to the same results, with your search still in the box. Back works the same way from the Library, and from one page to the page you opened it from.

### If something is wrong

- If all searches return nothing, confirm the connection is active and the server library contains the expected content.
- If some artwork is missing in results, refresh or clear artwork cache.

---

## Album Detail And Starting Playback

Album detail is the main launch point for album playback, downloads, favorites, playlist actions, and smart sync.

### How to use it

1. Open any album from Home, Search, Library, Favorites, or another surface.
2. Review artwork, artist, year, and track list.
3. Click `Play Album` to start the full album.
4. Use album actions such as:
   - `Favorite Album`
   - `Add Album To Playlist`
   - `Download Album`
   - `Enable Smart Sync`
5. Use track-level actions for favorite, add to playlist, and remove from playlist when applicable.

### Notes

- The album header shows the album's quality tier, plus the shared format and resolution (such as `Hi-Res · FLAC 24/96`) when every track matches. The lowest track decides the tier.
- The header badge gets a check mark when every track would play bit-perfect on your DAC.
- Each track row has its own badge.
- Album playback now queues the full album instead of playing only the first track.
- Favorite state is shown on the album page if the album is already starred.
- Clicking the album itself opens album detail directly; the old side panel workflow was removed.
- The song that is playing is highlighted in the track list: an accent border and tint, and a note icon in place of its track number. The highlight follows the queue as songs change, so you can see where you are in the album at a glance.

### If something is wrong

- If only one track plays, check whether the queue was populated correctly and confirm the track list exists on the album page.
- If track streaming errors mention server-side file paths or unsupported responses, confirm the Navidrome server can stream the file through its own web interface too.

---

## Mini-Player

The mini-player is the persistent compact playback bar.

### How to use it

1. Start playback.
2. Use the mini-player controls for play, pause, next, previous, seek, lyrics, and open-now-playing.
3. Click the resume/play control to continue playback from pause.

### Notes

- The mini player shows artwork, title, artist and album, what plays next, shuffle, previous, play/pause, next and repeat, and a seek bar with elapsed and total time.
- It also shows the current song's quality badge and the output badge, which says what actually reaches the device (for example `24/96 · Bit-perfect`). Hover it for an explanation.
- The seek bar jumps to where you click and seeks once when you let go. While an internet radio station plays it shows `LIVE` and the seek bar is off.
- Resume behavior was fixed so the Home resume action and mini-player transport use the actual playback state correctly.
- The mini-player stays available while you move between screens.
- The `Lyrics` button on the right opens Now Playing with the lyrics showing. It hides when lyrics are off in Settings > Display.
- The `Cast` button sends what's playing to a Chromecast or Google speaker and shows the speaker's name while casting. It hides when casting is off in Settings > Playback. See Casting To Chromecast.

### If something is wrong

- If the mini-player shows a track but playback does not resume, reopen the queue and confirm the current item is still present.
- If metadata updates lag during heavy crossfade transitions, audio is usually still correct even if the Windows media overlay trails briefly.

---

## Playing Screen

Playing is the full-screen playback surface for transport, queue context, and active track details.

### How to use it

1. Start playback.
2. Open `Now Playing`.
3. Use the full transport controls.
4. Review current track, album, artist, artwork, and queue controls.
5. Use favorite, queue, and navigation actions from the playing context.

### Notes

- Click the artist's name under the song title for a popup with their photo and biography. What's playing carries on. Close it with Close, Esc or a click outside it, or click `Go to artist page` for their albums (Back brings you to Now Playing again).
- The right-hand panel switches between `Up Next` and `Lyrics`. See Lyrics.
- Now Playing shows the song's quality badge, the output badge (what reaches the device) and badges on Up Next. See What Reaches Your DAC.
- Click anywhere on the seek bar to jump there, or drag the dot. Cirque seeks once, when you release the mouse, and ignores position updates while you hold it.
- The Playing screen is the main place to review the active queue position and playback state.
- Crossfade and SMTC behavior are described separately in the playback sections below.
- The cast icon left of the heart sends what's playing to a Chromecast or Google speaker. While casting it turns the accent colour and shows the speaker's name. See Casting To Chromecast.

### If something is wrong

- If the Playing screen looks out of sync with the queue, reopen the queue after the current transition completes.
- If the progress bar seems momentarily wrong during crossfade, that is the known SMTC progress limitation rather than an audio failure.

---

## Lyrics

Now Playing has a Lyrics tab next to Up Next. Timed lyrics follow the song line by line, and clicking a line jumps there. When the lyrics have a time for every word, the current line lights up word by word, like karaoke.

### How to use it

1. Click the `Lyrics` button in the player bar at the bottom of the window. Or open `Now Playing` (Ctrl+N) and click `Lyrics` at the top of the right-hand panel.
2. Click `Up Next` to go back to the queue.
3. Watch the current line light up and move to the middle as the song plays.
4. Click any timed line to jump to that point in the song.
5. Scroll the lyrics yourself to read ahead. They pick up the song again a few seconds later.

### Notes

- Cirque looks on your server first: the OpenSubsonic `getLyricsBySongId` call (timed lyrics from LRC files or embedded tags), then the older `getLyrics`. It only reads; it never changes the server or your files.
- When your server has none, or its lyrics have no word times, and `Look up lyrics online` is on, Cirque asks LRCLIB (lrclib.net), a free lyrics database. It sends only the song's title, artist, album and length.
- Your server's lyrics show straight away. If LRCLIB has a version with word times whose words and length match, it replaces them a moment later, and the note under the lyrics changes to LRCLIB. If nothing matches, Cirque asks again after a month.
- Many songs have no word times anywhere. They follow the song line by line, as before.
- Results, including "none found", are kept on this PC in `%LOCALAPPDATA%\CirqueDesktop\lyrics-cache`, so each song is looked up once. "None found" is checked again after a week.
- The note under the lyrics says where they came from, and "(not timed)" for plain lyrics, which do not follow the song.
- Instrumental songs say so. Podcasts have no lyrics.
- Whether the Lyrics tab was open is remembered.
- Turn off `Light up the lyrics word by word` in `Settings > Display > Lyrics` to highlight whole lines only. Songs that already have lyrics are then not looked up online.
- Turn lyrics off, or online lookup off, in `Settings > Display > Lyrics`. With lyrics off, the tab disappears and nothing is looked up.

### If something is wrong

- If it says no lyrics were found, click `Look again`. If your server should have them, check that Navidrome finds the `.lrc` file or embedded lyrics for that song.
- If the lyrics run early or late, the LRC file's timings are off for this version of the song. An `[offset:]` tag in the LRC file shifts them.
- If old or wrong lyrics keep showing, click `Clear kept lyrics` in `Settings > Display`, then open the song again.
- If lyrics could not be loaded, check the connection to your server, or your internet connection for LRCLIB, then click `Look again`.

---

## Queue Shuffle And Repeat

Queue controls let you inspect, reorder, and continue the current listening session.

### How to use it

1. Start playback from an album, playlist, song, favorite, Smart Mix, or Radio.
2. Open `Now Playing`.
3. Open the queue.
4. Reorder or inspect items as needed.
5. Toggle `Shuffle` or `Repeat`.
6. Continue playback from the queue.
7. To clear the queue, click `Clear` at the top right of `Up Next` and choose:
   - `Clear Queue` to remove every song and stop playback.
   - `Clear All But Current Song` to keep the song that is playing and remove everything else, so you can build a new queue behind it.

### Notes

- Queue state is persisted locally and restored on restart when the app closes normally.
- Your place in the current song is saved too: every 10 seconds while playing, when you pause and when Cirque closes. Press Play after starting Cirque again and it carries on from that spot ("Carrying on from 2:15, where you left off").
- Artist Radio and Song Radio replace the queue with up to 100 songs. See Artist Radio And Song Radio.
- A cleared queue stays cleared: it does not come back the next time you start Cirque. Use the `×` on a song to remove just that one.
- Clearing the queue only affects this PC. Saved playlists on your server are not touched; to empty one of those, use `Clear` on the playlist's page.
- Playback actions from albums, playlists, and Smart Mixes feed into the same queue system.

### If something is wrong

- If the queue disappears after a crash or forced close, the last persisted save may have been skipped.
- If shuffle or repeat looks wrong, toggle it off and on once to confirm the visible state matches the playback state.

---

## Resume On Another Device

Cirque Connect lets you carry on listening on another device. Start an album on your phone, then open Cirque Desktop and pick up at the same song and second, or the other way round.

### How to use it

1. Play something in Cirque on one device, for example Cirque on your phone.
2. Pause it, or just leave it playing.
3. Open Cirque Desktop (or switch back to it) on a PC signed in to the same server and user.
4. A bar appears at the top saying `Resume from` and the other device's name, with the song and position.
5. Click `Resume` to load the whole queue and continue from that point, or `Dismiss` to ignore it.

### Notes

- While Cirque plays, it saves the queue, the current song and the position to your server about every 30 seconds, and whenever you pause, change song or close Cirque.
- This uses the server's standard play queue, so it works on any Navidrome server.
- Starting Cirque never overwrites the queue another device left; Cirque saves only after you start playing here.
- Podcast episodes and internet radio are not synced.
- `Settings > Cirque Connect` turns sync off and sets the name your other devices see for this PC (the computer name by default).

### If something is wrong

- Both devices must use the same server and the same user.
- The offer appears only for queues saved in the last 7 days, and not when this PC is already at the same song and position.
- A dismissed offer comes back only when the other device saves a new queue.

---

## Continue On Another Device

Send what's playing to another of your devices in one click. The other device carries on at the same song and second, and Cirque Desktop pauses.

### How to use it

1. Open Cirque on the device you want to listen on, for example Cirque on your TV or phone. Leave it open.
2. In Cirque Desktop, click `Devices` in the player bar, or the arrow button on `Now Playing`.
3. Pick the device from the menu (on a server with remote control, point at the device and choose `Continue on this device`).
4. The other device starts the same queue at the same point, and Cirque Desktop pauses.

When another device sends its playback here, Cirque Desktop starts it and shows `Continuing from` and that device's name.

### Notes

- This needs a server with the Cirque Connect extension (Navidrome Experimental). On other servers the button stays hidden, and Resume On Another Device still works.
- A device is listed while Cirque is open on it. A phone must have Cirque on screen to receive.
- Podcast episodes and internet radio can't be sent.
- `Settings > Cirque Connect` turns Continue On off for this PC and sets the name your other devices see.

### If something is wrong

- Both devices must use the same server and the same user.
- If a device is missing from the menu, open Cirque on it and wait a few seconds.
- If the other device shows an error, press Play in Cirque Desktop; it has only paused.

---

## Control Another Device

Use Cirque Desktop as the remote for your phone, TV or another PC: see what it is playing, and play, pause, skip, seek and change its volume from here. Your other devices can control this PC the same way.

### How to use it

1. Open Cirque on the other device and play something.
2. If nothing is playing on this PC, a bar at the top says `Playing on` and the device's name, with the song. Click `Control`.
3. Or click `Devices` in the player bar (or the arrow button on `Now Playing`), point at the device, and choose `Control`. The menu shows what each device is playing.
4. A control bar appears at the top of every page: the song and cover, previous, play or pause, next, a seek bar, and a volume slider for phones and TVs.
5. Click the `X` on the bar to stop controlling the device. It keeps playing.

### Notes

- This needs a Navidrome Experimental server with Cirque Connect remote control (December 2026 or later). On other servers nothing appears.
- Cirque Desktop's own volume is set by Windows (and by your DAC with exclusive output), so other devices can't change it here; they get every other control.
- A phone or TV can be controlled while Cirque is open on it, while it plays music in the background, and for 10 minutes after it stops.
- `Settings > Cirque Connect > Remote control` turns this off: this PC then neither controls nor can be controlled. Continue On must be on.

### If something is wrong

- Both devices must use the same server and the same user.
- If a device is missing from the menu, open Cirque on it and wait a few seconds.
- If the bar says the device is no longer online, open Cirque on it again.

---

## Streaming Quality

Streaming Quality controls what Cirque asks the server to send.

### How to use it

1. Open `Settings`.
2. Click `Playback`.
3. Under `Streaming Quality`, choose one of:
   - `Original (FLAC/MP3)`
   - `Transcode (MP3 128kbps)`
   - `Transcode (MP3 192kbps)`
   - `Transcode (MP3 320kbps)`
4. Test playback again on the same track if you are troubleshooting.

### Notes

- `Original` is the default and the best choice when your server and network are healthy. Cirque asks for the file itself (`format=raw`, no bitrate limit), so the server's own transcoding rules for players do not shrink it.
- The MP3 options ask the server to convert to MP3 at that bitrate. They save bandwidth on slow or metered connections.
- Exclusive (bit-perfect) output and the bit-perfect check marks need `Original`. A converted stream is never bit-perfect, and the output badge shows it as, for example, `FLAC → MP3`.
- Downloads always fetch the original file, whatever this setting says.
- Desktop crossfade uses two overlapping streams with equal-power fades on standard playback.
- Manual skip behavior can remain instant or use fade-in, depending on the playback setting.

### If something is wrong

- If some formats fail in `Original`, switch to an MP3 option and test again.
- If the output badge shows `FLAC → MP3` while `Original` is selected, your server is converting anyway. Check the player's transcoding settings for `cirque-desktop` in Navidrome.
- If crossfade sounds wrong after seeking manually, remember that manual seek cancels any in-progress fade state and returns playback to normal.

---

## Exclusive Output (Bit-Perfect)

Exclusive output sends your music straight to the DAC or other output device, with no Windows mixer, resampling or volume in between. FLAC, WAV and AIFF files arrive bit-perfect: the device gets the file's own samples at the file's own rate.

### How to use it

1. Connect your USB DAC and pick it as the Windows output (or in Cirque's device list).
2. Open `Settings > Playback`.
3. Set `Streaming Quality` to `Original (FLAC/MP3)`.
4. Turn on `Use exclusive output`.
5. Play a FLAC song. The output badge on Now Playing and the mini player should read, for example, `24/96 · Bit-perfect`.
6. Set the volume on your DAC. Leave Cirque's volume at 100%.

### Notes

- It is off by default. The change applies from the next song.
- While Cirque plays, other apps cannot use the device. Cirque lets go of it 30 seconds into a pause, or 5 seconds after the queue ends, and takes it back when you press Play.
- The Windows volume slider may stop working for the device. Use your DAC's own volume.
- Samples are padded into a 32-bit container first (24-in-32, then 32-bit), which is still exact. Many USB DACs, the FiiO K13 R2R among them, only change rate when they get a 32-bit container.
- The session stays open between songs of the same format. A song at a different rate or bit depth re-opens it, and the DAC's display changes.
- MP3, AAC, ALAC and other formats are decoded by Windows and play through the same exclusive session. Lossy files are never bit-perfect, and the badge says so.
- A song at a rate your device does not take plays through standard playback instead, and Settings shows why.
- Audio Profiles are paused while exclusive output is on, and songs play gaplessly instead of crossfading.
- Pause plays silence for a moment so resuming is instant.

### If something is wrong

- If the badge does not say Bit-perfect, hover it for the reason, and check that Streaming Quality is `Original`.
- If the DAC's display does not change rate, run `Test DAC rate switching` (see Exclusive Output - Checks And Logs).
- If another app reports the device is busy, pause Cirque for 30 seconds or stop playback.
- If playback fails to start, Cirque falls back to standard playback and writes the reason to the output log.

---

## Exclusive Output - Gapless And Resilience

In exclusive mode, Cirque plays albums without gaps, survives network drops, and pauses safely if the DAC goes away.

### How to use it

1. Play an album or a queue with exclusive output on.
2. Near the end of each song, Cirque preloads the next one. When both use the same device format, the next song starts on the very next sample.
3. Seek by clicking the seek bar or dragging the dot. Cirque fetches the part you jumped to straight away.
4. If you unplug the DAC, switch it off, or another app takes it, Cirque pauses on the same song and position. Plug it back in and press Play.

### Notes

- Gapless hand-over starts about 12 seconds before the end of a song. The screen moves to the next song when its first sample is heard, not earlier.
- When the next song has a different rate or bit depth, Cirque re-opens the device for it, which takes a moment.
- A dropped download resumes where it stopped with an HTTP range request (up to 5 tries, waiting a little longer each time).
- A seek far ahead of the download restarts it at the new point instead of waiting for everything in between. Parts already fetched are kept, so seeking back is instant.
- A newer seek, or closing the song, cancels a seek still under way, so the seek bar never jumps around and Stop never waits.
- When the DAC disappears, Cirque never switches to your speakers. It pauses, and Play re-opens the same device.
- Closing Cirque waits at most 2 seconds for the device.
- Cirque keeps several seconds of each song ready ahead of what you hear. Choose how much in Settings > Playback > Buffer ahead: Normal (6 seconds, the default), Large (15 seconds) or Very large (30 seconds). The choice applies from the next song.
- If the buffer still runs out, Cirque pauses briefly until a third of it (at least 2 seconds) has refilled, then carries on. A short clean pause is better than music breaking up.

### If something is wrong

- If the music breaks up, or pauses for a moment and then carries on, songs are arriving from your server more slowly than they play. Set Buffer ahead to Large or Very large. A cable instead of Wi-Fi, for this PC or the server, helps most. The output log's "Supply:" lines show the download speed against what each song needs.
- If there is a short gap between songs, the two songs probably have different rates or bit depths. That gap is the DAC switching rate.
- If seeking waits a long time, your server or proxy may not support HTTP range requests.
- If playback paused by itself, check the DAC's cable and power, and whether another app opened it in exclusive mode.

---

## Exclusive Output - Checks And Logs

Settings > Playback has tools to see what your DAC accepts, prove that playback is bit-perfect, and test rate switching.

### How to use it

1. Open `Settings > Playback`.
2. Click `Read device formats` to list the rates and sample layouts your DAC accepts in exclusive mode (Cirque also reads them when you turn exclusive output on).
3. Play a FLAC song from start to end in exclusive mode, then read the `Bit-perfect check` line.
4. Click `Test DAC rate switching` to play quiet 4-second tones at 44.1 and 96 kHz in each sample layout while you watch your DAC's display.
5. Click `Open output log folder` to open the folder with `exclusive-output.log`.

### Notes

- The bit-perfect check hashes every sample Cirque hands to the device and compares the result with the MD5 stored in the FLAC file. A match proves the DAC received the file exactly.
- The check runs by itself on FLAC songs played from start to end. Seeking skips it for that song.
- The output badge's tooltip says when a song's samples matched the file's MD5.
- Device formats must be read while Cirque is not using the device. If it is busy, pause for 30 seconds or stop playback first.
- The rate test stops playback first.
- The log records each device open, reuse and close with its format, seeks, gapless hand-overs and errors. It never contains your password or token.

### If something is wrong

- If `Read device formats` says the device is in use, pause for 30 seconds or stop playback, then read again.
- If the rate test shows that only the 32-bit layouts switch your DAC, that is expected for many USB DACs, and Cirque already prefers them.
- If no layout switches the DAC, check its driver and firmware, and send the output log with your report.
- If the bit-perfect check fails, make sure Audio Profiles are paused (exclusive output on), the stream is `Original`, and nothing else is altering the signal.

---

## Audio Quality Badges

Quality badges show what each file is, such as `FLAC 24/96`, `DSD64` or `MP3 320`. The colour shows its tier.

### How to use it

1. Look at any song list, Album Detail, album cards, Now Playing, Up Next or the mini player.
2. Read the badge text for the format and resolution.
3. Use the colour to compare at a glance.

### Notes

- Tiers, first match wins:
  - `DSD`: DSD files (DSF, DFF), shown as DSD64, DSD128 and so on.
  - Lossy files (MP3, AAC, Opus and others) get a plain grey badge with the bitrate.
  - `Hi-Res`: lossless above 48 kHz.
  - `24-bit`: lossless above 16 bits at up to 48 kHz.
  - `CD`: other lossless files, such as 16/44.1.
- When the server sends its own quality tier, Cirque uses it.
- An album takes the tier of its lowest track. Album cards use the server's album tier, so they stay blank if your server does not send one; Album Detail works it out from its tracks.
- A check mark on a badge means the song would play bit-perfect on your DAC. See What Reaches Your DAC.
- The badge describes the file, not what you hear. The output badge on Now Playing describes what reaches the device.

### If something is wrong

- If badges are missing, the server did not send the file's details. Rescan the library in Navidrome.
- If album cards never show a tier, your server does not send album quality tiers. Album Detail still shows one.

---

## What Reaches Your DAC

The output badge on Now Playing and the mini player shows what actually reaches your device, not just what the file is.

### How to use it

1. Play a song.
2. Read the output badge next to the song's quality badge.
3. Hover it for an explanation.

### Notes

- `24/96 · Bit-perfect`: exclusive output, and the device receives the file's exact samples.
- `16/44.1 → 48 kHz`: standard playback, and the Windows mixer resamples to the device's shared rate.
- `FLAC → MP3`: the server sent a converted stream instead of the file. Set Streaming Quality to `Original`.
- `24/192 → 24/96`: the file plays in exclusive mode but is converted, for example to a rate the device takes.
- A lossy label in exclusive mode means Windows decoded the file and sent it over the exclusive session. Lossy files are never bit-perfect.
- The file's own label alone means standard playback, which Cirque cannot read back.
- Check marks on song and album badges say a song would play bit-perfect on your DAC: it is lossless, streamed as the original, and at a rate and bit depth the DAC accepts in exclusive mode.
- Check marks and the `Bit-perfect only` filter in Library Songs use the device formats Cirque reads in `Settings > Playback`.

### If something is wrong

- If no check marks appear, turn on exclusive output, set Streaming Quality to `Original`, and click `Read device formats`.
- If the badge says Bit-perfect but the DAC display shows a different rate, run `Test DAC rate switching` and send the output log.

---

## Background Playback And System Controls

Cirque Desktop works with the Windows media controls (System Media Transport Controls, SMTC) and adds buttons to its taskbar thumbnail.

### How to use it

1. Start playback in Cirque.
2. Use your keyboard media keys, the Windows media flyout (from the volume indicator or quick settings), or the lock screen controls.
3. Hover Cirque's taskbar icon and use the `Previous`, `Play/Pause` and `Next` buttons under the thumbnail.
4. Drag the seek bar in the Windows media flyout to seek.

### Notes

- Media controls come from Cirque itself, not from one playback engine, so they work on every engine, including exclusive output.
- The Windows flyout shows title, artist, album, artwork and position.
- The taskbar `Play/Pause` button changes its icon with the playback state.
- `Windows MediaPlayer` remains the recommended desktop default engine because its Windows integration is the most stable overall.

### If something is wrong

- If media keys do not affect Cirque, another media app may currently own the active Windows media session. Press play once in Cirque to take it back.
- If artwork is missing from the flyout, confirm the server actually provided artwork for the track.
- If the taskbar buttons are missing, check that the main window is showing in the taskbar (they are hidden while Cirque is minimized to the tray).

---

## Listening History Sync

Cirque Desktop updates Navidrome listening history during normal playback and also survives offline sessions.

### How to use it

1. Play a track normally.
2. Let it pass the listening threshold.
3. Keep using Cirque normally.
4. Reconnect later if you listened offline or the server was unavailable.

### Notes

- Cirque sends a `Now Playing` update when a track starts.
- It queues a listening-history submission after the track passes roughly half its duration.
- Failed or offline scrobbles are stored locally and retried later.
- Desktop now tags normal music scrobbles with `nd_source=windows_desktop` when the server build understands that optional field.
- Remote podcast episode playback also includes the same `nd_source=windows_desktop` hint, while local/offline files do not.
- Saved queue and resume state preserve the playback source so restored playback can still scrobble with the correct source later.
- This is local device queueing for Navidrome listening history, not external Last.fm or ListenBrainz integration.

### If something is wrong

- If Navidrome `Recently Played` is missing tracks, check diagnostics for scrobble queue or flush failures.
- If you changed profiles or servers before pending history flushed, the old pending entries may not be accepted by the new active server.

---

## Bluetooth And Windows Audio Outputs

Desktop audio routing depends on Windows output devices rather than a mobile Bluetooth stack.

### How to use it

1. Connect or switch the Windows output you want to use.
2. Open `Settings > Audio Profiles`.
3. Click `Refresh Route`.
4. Review the detected route.
5. Assign it to a profile if needed.

### Notes

- Desktop route detection now uses Windows output metadata and heuristics to classify Bluetooth, USB DAC or interface devices, HDMI/display outputs, wired outputs, and speakers.
- Standard playback goes through the Windows mixer, which resamples to the device's shared rate. For a USB DAC, turn on exclusive output to send the file's own samples. See Exclusive Output (Bit-Perfect).
- Bluetooth is never bit-perfect: Windows re-encodes the audio for the Bluetooth codec.
- Windows itself still controls the underlying codec, buffer path, and output selection.

### If something is wrong

- If a device is classified too broadly, assign a specific route or Bluetooth name instead of relying on the generic type.
- If switching outputs does not change the assigned profile immediately, refresh the route manually once and save the corrected assignment.

---

## Artist Radio And Song Radio

Radio plays up to 100 songs from your own library: the artist's, mixed with songs by similar artists. It works like the Radio button in Navidrome's web player, and it's a bit different each time.

### How to use it

1. Open an artist's page and click `Radio`, or right-click an artist anywhere and choose `Artist Radio`.
2. For a radio built around one song, right-click the song (in Search, the Library, an album or a playlist) and choose `Song Radio`. That song plays first.
3. The radio replaces the current queue and starts playing straight away.

### Notes

- Your server picks the songs. Navidrome finds similar artists from its online sources, such as Last.fm, and mostly picks their popular songs that are in your library.
- Only songs in your own library are played. Nothing is streamed from elsewhere.
- The first radio for an artist can take up to a minute while Navidrome looks up similar artists online. It keeps what it finds, so the next time is quicker. If it takes longer than 90 seconds, Cirque plays the artist's own songs, shuffled, instead.
- If your server knows no similar artists for someone (for example, Last.fm is not set up in Navidrome, or the artist is obscure), Cirque plays that artist's own songs, shuffled, and says so.

### If something is wrong

- If every radio is only the one artist, check that Last.fm is enabled in your Navidrome settings (LastFM.Enabled), so it can find similar artists.
- If the radio has very few songs, your library may have little by similar artists.

---

## Sonic Radio And Journey

On a server with a sound analysis plugin such as AudioMuse-AI, Sonic Radio plays songs that sound like a song, and a Journey plays a path of songs that moves gradually from one song's sound to another's. Song Radio goes by similar artists; these go by the sound itself.

### How to use it

1. Right-click a song (in Search, the Library, an album or a playlist) and choose `Sonic Radio`. That song plays first, then up to 50 songs that sound like it (`Settings > Sonic Radio & Journey` sets 25, 50, 100 or Continuous).
2. On Now Playing, click `More like this`. The current song keeps playing and the rest of the queue is replaced with songs that sound like it.
3. For a Journey, right-click a song and choose `Start Journey Here`. Then right-click another song, anywhere in Cirque, and choose `End Journey Here`. Cirque plays the first song, a path of songs between them, and the second song last.
4. To give up on a Journey before choosing its end, right-click any song and choose `Cancel Journey`.

### Notes

- These only appear when your server offers sound similarity (the OpenSubsonic `sonicSimilarity` extension), which Navidrome does while a sound analysis plugin is enabled. `Settings > Sonic Radio & Journey` turns them off on this PC.
- Continuous Sonic Radio keeps going: when three or fewer songs are left, Cirque adds up to 25 more that sound like the last one. It stops when you play something else. A Journey is always about 25 songs.
- The plugin has to analyse each song first. Until it has, that song has no matches and Cirque says so. While your server is still analysing your library, results get better as it goes.
- They need your server, so they are hidden in Offline Mode.

### If something is wrong

- If `Sonic Radio` is missing, check `Settings > Sonic Radio & Journey`. If that page is missing too, your server has no sound analysis plugin enabled (or an old version of it); after enabling it, reconnect or restart Cirque.
- "No sound matches for this song yet" means the plugin hasn't analysed that song. Try another, or wait for the analysis to get further.

---

## Casting To Chromecast

Play your music on a Chromecast, a Google or Nest speaker, an Android TV or a speaker group. The speaker streams straight from your server, and Cirque Desktop stays the remote.

### How to use it

1. Start a song, then click the cast button on Now Playing (left of the heart) or `Cast` in the player bar.
2. Pick a speaker from the list. Each time the menu opens, Cirque looks for speakers on your network for a few seconds.
3. The song carries on on the speaker from the same point, and this PC goes quiet. Play, pause, skip, seek, the queue, Sonic Radio and Windows media keys all control the speaker.
4. Open the cast menu again to change the speaker's volume, mute it or `Stop casting`. When casting stops, the song comes back to this PC at the same point, paused.

### Notes

- The speaker fetches the music from your server itself, so it must be able to reach the server address Cirque uses. A home network address (such as 192.168.x.x) works; a Tailscale or other VPN address does not.
- Downloaded songs are streamed from the server while casting. Formats the speaker can't play (WMA, ALAC, DSD, or anything above 96 kHz) are sent as MP3 320.
- Casting needs your server, so it is not available in Offline Mode. Audio Profiles, exclusive output and crossfade apply only to this PC.
- `Settings > Playback > Chromecast` turns casting off and hides the buttons.

### If something is wrong

- If no speakers show up, check that this PC and the speaker are on the same network, and that Windows Firewall allows Cirque on private networks. Then open the cast menu again.
- If the speaker connects but stays silent or shows an error, it probably can't reach your server address. Use the server's home network address in Cirque's connection settings.
- If casting drops, the song comes back to this PC paused. Press play to carry on here, or cast again.

---

## Internet Radio Stations

Radios plays the internet radio stations saved on your server, live. In Navidrome you add them under `Radios` in the web interface (a name, the stream address and, if you like, the station's website).

### How to use it

1. Add one or more stations in Navidrome's web interface, under `Radios`.
2. In Cirque, reconnect (or restart Cirque) so it sees them. `Radios` then appears in the navigation.
3. Open `Radios` and click `Play` on a station, or double-click it. The station playing has an accent border.
4. `Next` and `Previous` (and the media keys) change station. `Website` opens the station's own site in your browser, when Navidrome has one for it.

### Notes

- `Radios` only appears when your server has at least one station saved. Servers without any don't show an empty page. Cirque checks when it connects; if you delete every station in Navidrome, `Refresh` on the Radios page hides the tab straight away.
- These are live internet stations, not Artist Radio or Song Radio, which build a queue from your own library.
- A station plays straight from its own address, not through your server. Your server only keeps the list.
- Live radio has no length: the player shows `LIVE` instead of a total time, and the seek bar and skip-back/forward are off. The time on the left counts how long you have been listening.
- Pausing and then playing again reconnects, so you hear the station live rather than from where you paused.
- Radio always plays through standard Windows output, even when exclusive (bit-perfect) output is on. Stations send MP3 or AAC, which can't be bit-perfect, and have no end to prepare for.
- Stations whose address is a playlist file (`.pls`, `.m3u` or `.asx`) work too: Cirque reads the first stream address in it. HLS streams (`.m3u8`) play as they are.
- Radio plays aren't scrobbled or added to Recently played, have no lyrics, and can't be favourited, downloaded or saved in a playlist.
- If you close Cirque while a station plays, it is in the queue next time; press Play to tune in again.

### If something is wrong

- If `Radios` doesn't appear, check that the station is saved in Navidrome, then reconnect in Settings > Connection.
- If a station won't play, open its stream address in a browser or VLC. If it doesn't play there, the station has moved or is off the air; update the address in Navidrome.
- Some stations only allow listeners from certain countries, or need a player that sends special headers. Those may not play in Cirque.
- Offline Mode turns radio off, since every station needs the internet.

---

## Smart Mixes And Playlists

Smart Mixes build instant playable mixes from your library rules, and can also save the result as a server playlist.

### How to use it

1. Open one of the Smart Mix entry points:
   - `Home > Smart Mix Builder`
   - `Library > Genres > Genre Mix`
   - `Artist Detail > Artist Mix`
   - `Library > Favorites > Favorites Mix`
2. Choose mix size such as `25`, `50`, or `100`.
3. Add genre, artist, favorites, recently-added, or avoid-repeats rules as needed.
4. Choose:
   - `Play Now`
   - `Add To Queue`
   - `Save As Playlist`

### Notes

- All Smart Mix entry points feed into the same builder with the relevant filters prefilled.
- Genre Groups automatically expand back to the mapped raw genres when used inside a mix.
- Duplicates are removed automatically where possible.

### If something is wrong

- If a mix seems empty, confirm the chosen filters actually match content on the current server.
- If saving the mix as a playlist fails, confirm the server is reachable and the profile credentials are valid.

---

## Smart Playlists

A smart playlist fills itself from rules and stays up to date as your library, ratings and plays change. A Smart Mix is a one-off list; a smart playlist keeps going. The editor appears on Navidrome Experimental servers that support it.

### How to use it

1. Open `Library > Playlists` and click `New Smart Playlist`. To change an existing one, open it and click `Edit Rules`, or right-click it in Library and choose `Edit Rules...`.
2. Give it a name. A description, a group and `Share with other users of the server` are optional.
3. Add rules with `+ Add Rule`: pick a field (such as Genre, Year, Rating, Last played or Playlist), a condition and a value.
4. Choose whether a song must match `all` or `any` of the rules. `+ Add Group` adds a set of rules with its own `all` or `any`.
5. Choose the sort order and, if you like, a limit in songs or as a percentage of the matches.
6. Check the `Preview` on the right, then click `Save`.

To start from a mix, open the Smart Mix Builder, choose genres, artists or the other options, and click `Make A Smart Playlist...`.

### Notes

- `Edit As Text` shows the same rules as an `.nsp` file. Rules this editor has no controls for are kept as they are and can be changed there.
- You can only edit smart playlists you own, unless you are an administrator of the server.
- A playlist that comes from an `.nsp` file on the server shows a warning, because the next library scan puts the file's rules back. Turn off Auto-import for it on Navidrome's web page to keep your changes.
- Navidrome refreshes a smart playlist when you open it.

### If something is wrong

- If `New Smart Playlist` or `Edit Rules` is missing, the server doesn't support the editor, or the playlist is not a smart playlist you may change.
- If the preview shows no songs, try `any` instead of `all`, or remove one rule at a time.

---

## Download Network And Storage Settings

Offline and Downloads controls how Cirque Desktop downloads music and how much local storage it may use.

### How to use it

1. Open `Settings`.
2. Click `Offline & Downloads`.
3. Choose the network policy:
   - `Wi-Fi only`
   - `Wi-Fi and metered`
4. Review or change the download folder.
5. Set the storage limit.
6. Use the repair tools if needed:
   - `Retry Failed`
   - `Retry Waiting`
   - `Retry Missing Files`
   - `Remove Orphan Entries`

### Notes

- `Wi-Fi only` is enforced on desktop using Windows network-cost information.
- Desktop enforces the storage limit both before queueing and again during transfer as a second guard.
- A recommended storage limit is suggested based on current free space.
- Storage breakdown can identify the largest local collections.

### If something is wrong

- If downloads are blocked, check whether the current network is metered and whether the policy allows it.
- If downloads stop because of storage, remove content or increase the storage limit.
- If completed entries exist without files, run `Retry Missing Files` or `Remove Orphan Entries`.

---

## Keyboard Shortcuts

Desktop supports keyboard-driven navigation and playback.

### How to use it

1. Use `Tab` and `Shift+Tab` to move focus.
2. Use `Enter` or `Space` to activate the focused control.
3. Use standard playback keys where available on your keyboard.

### Notes

- Windows media keys integrate through SMTC, not only through focused in-app controls.
- Some shortcut behavior depends on which control currently has focus.

### If something is wrong

- If a key press does nothing, check whether focus is currently inside a text field.
- If media keys affect another app, make Cirque the active media app again by interacting with playback once.

---

## System Tray

Cirque Desktop can remain available from the Windows notification area.

### How to use it

1. Minimize the app.
2. Use the tray icon to reopen or control playback.
3. Right-click the icon for tray actions.

### Notes

- Tray actions include play/pause, next track, open window, and exit.
- `Minimize to tray` can be enabled from `Settings > Display`.

### If something is wrong

- If you do not see the tray icon, check the Windows hidden-icons area.
- If minimizing still leaves the app in the taskbar, confirm `Minimize to tray` is enabled.

---

## Support Cirque

Cirque is free to use. No features are locked behind donations. Support is optional and helps keep the project alive.

### How to use it

1. Open `Settings`.
2. Click `About & Support`.
3. Open `Support Cirque`.
4. Choose one of the Stripe-hosted options:
   - `Coffee - A$5`
   - `Lunch - A$10`
   - `Your choice`
5. Complete payment in your normal browser.

### Notes

- Cirque never collects or stores card details.
- Donation verification is a courtesy-only local thank-you state on this Windows device.
- Verified support uses a signed return token after the hosted Stripe success flow.
- Home can also show a normal `Support Cirque` reminder card after meaningful use: 14+ days since first meaningful playback, 7+ active-use days, and 20+ started tracks.
- `Not Now` hides that Home reminder for 60 days.
- `Don't Ask Again` only appears after the reminder has surfaced at least 3 times on this device.
- Features do not unlock or change after donating.

### If something is wrong

- If the Stripe page opens, the support link itself is working.
- If desktop does not show verified support afterward, the hosted verification endpoint or desktop public-key configuration may not yet be set up for that build.

---

## Release Notes

Release Notes list what changed in each version, newest first. The `What's new` topic in Help shows the latest versions at a glance.

### How to use it

1. Open `Help`.
2. Click `Release Notes` at the top right, or open the `What's new` topic and click `All release notes`.
3. You can also open them from `Settings > About & Support`.

### Notes

- Help explains how to use the app.
- Release Notes explain what changed between versions, including fixes.

---

## Troubleshooting

Most problems on desktop fall into one of these groups: connection, playback, downloads, artwork, or local state.

### How to use it

1. Open `Settings > Connection` and test the active profile.
2. Confirm the same address works in a browser on the same PC.
3. If playback fails, switch between `Original` and `Transcode MP3`.
4. If only offline content appears, check `Offline Mode`.
5. If downloads are stuck, review the network policy, storage limit, and repair actions.
6. If the problem persists, open `Settings > About & Support > Diagnostics`.
7. Turn on verbose diagnostics only when you need deeper troubleshooting.
8. Reproduce the problem.
9. Export a support bundle if needed.

### Notes

- The Troubleshooter in this Help walks through the most common problems one step at a time.
- Exclusive output keeps its own log, which you can open from `Settings > Playback > Open output log folder`.
- Desktop diagnostics now cover more migration, download, help-loading, and infrastructure failures than earlier builds.
- Artwork problems are often server-side metadata problems rather than Cirque rendering failures.
- Database migration now checks schema state explicitly instead of silently assuming column changes succeeded.

### If something is wrong

- Connection succeeds but content is missing: refresh the affected page and confirm the content exists in Navidrome itself.
- Playback stops after one track: confirm the queue contains more than one item and the server can stream the next track through its own web interface.
- Download retries never progress: confirm the current network policy allows the active Windows connection.
- The DAC's display stays at one rate: see Exclusive Output - Checks And Logs, and run `Test DAC rate switching`.
- The output badge does not say Bit-perfect: hover it to see why. The usual reasons are exclusive output being off, a lossy file, a transcoded stream, or a rate the DAC does not take.
- Seeking is slow on a song that just started: Cirque fetches the part you jumped to straight away, but a server that ignores HTTP range requests makes it wait for the download.
- Playing stays on `Loading...` or says the server can't be reached: check the server is on and that its address opens in a browser on this PC, then press Play. With standard output the message can take about 15 seconds.
- Playback paused by itself: the DAC was unplugged, switched off or taken by another app. Plug it back in and press Play.
- Cirque stops responding: it should not, even during a seek. If it does, close it from Task Manager, then send the exclusive output log from `Settings > Playback > Open output log folder`.
- The app fails on startup after an update: reopen it once more and then inspect diagnostics if the issue repeats.

---

## Glossary

**Navidrome**  
An open-source self-hosted music server for your own library.

**Subsonic API**  
The API Cirque uses to talk to Navidrome and compatible servers.

**Reverse Proxy**  
A public-facing web server such as Caddy, Nginx, or Traefik that forwards external HTTPS traffic to Navidrome.

**Tailscale / VPN**  
A private network path used to reach your server securely without exposing it directly to the public internet.

**SMTC**  
Windows System Media Transport Controls: the Windows media overlay, hardware media key integration, taskbar media controls, and lock-screen media session.

**AutoEQ**  
A popular community format for headphone EQ correction presets.

**Impulse Response (IR)**  
A captured room, cabinet, or effect response file used by convolution reverb processing.

**Radio (Artist Radio, Song Radio)**  
A queue of up to 100 songs from your own library, built by your server from an artist or a song plus similar artists it knows of (for Navidrome, from Last.fm).

**Internet radio station (Radios)**  
A live stream from a radio station on the internet, saved on your server (in Navidrome, under Radios). It has no length and can't be seeked.

**Buffer ahead**  
How many seconds of music Cirque keeps ready in exclusive mode before you hear them. More helps on a slow network or server.

**Exclusive mode (WASAPI exclusive)**  
A Windows audio mode where one app owns the output device. Nothing is mixed, resampled or volume-scaled by Windows, so the device receives exactly what the app sends.

**Bit-perfect**  
The DAC receives the file's own samples unchanged: same rate, same bits, no volume or EQ applied.

**Container (sample layout)**  
How samples are packed for the device. A 16-bit or 24-bit sample can be padded into a 32-bit container without changing its value. Some USB DACs only switch rate when they get a 32-bit container.

**Gapless**  
The next song starts on the very next sample, with no silence between tracks.

**STREAMINFO MD5**  
A fingerprint of the decoded audio stored inside every FLAC file. Cirque compares it with the samples it sent to prove a song played bit-perfect.

**Quality tier**  
The badge colour: CD (16-bit, up to 48 kHz), 24-bit, Hi-Res (above 48 kHz) or DSD. Lossy files get a plain badge.

**LRC**  
A lyrics file format with a time stamp on each line, such as `[01:02.50]`, so lyrics can follow the song.

**ReplayGain**  
Loudness values stored in the file so songs or albums can play at a similar level. Not used by Cirque Desktop yet.

---

## What Is Still Planned

Some items are still planned, and some are deliberately not planned.

### Notes

- ReplayGain (loudness levelling) is planned next: Off, Track or Album, with a preamp. On exclusive output it will stay off by default, because any gain breaks bit-perfect.
- A spectrum visualiser on Now Playing is planned (on the NAudio and exclusive engines).
- Podcast bookmarks and listened state are planned.
- For internet radio, showing the song the station is playing (from the stream's own track titles) and adding or editing stations from Cirque are planned.
- Track ratings are still planned.
- Optional external scrobbling such as Last.fm or ListenBrainz is still planned.
- ALAC files currently play through Windows decoding in exclusive mode (not checked bit for bit). A bit-exact ALAC decoder may follow.
- Folder browsing is already implemented for supported servers, but recursive whole-tree folder queue actions beyond the current visible level are still planned.
- Full custom theme editing and theme import/export are still planned.
- Windows Jump List support is still planned.

Not planned:

- DAC (hardware) volume control. Leave Cirque at 100% and use your DAC's own volume knob, which keeps playback bit-perfect.
- ASIO output. WASAPI exclusive already delivers bit-perfect PCM.
- A Microsoft Store or MSIX build. Cirque ships as one GitHub build.
- Other login modes (API key or plain password). Cirque uses Subsonic token login.
- Room-measurement capture and online AutoEQ browsing.
