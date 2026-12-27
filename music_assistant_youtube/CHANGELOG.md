## 2.11.3
- Upstream Music Assistant server update to 2.11.3

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.11.2](https://github.com/music-assistant/server/releases/tag/2.11.2) · [See all commits](https://github.com/music-assistant/server/compare/2.11.2...2.11.3)_

### 🐛 Bugfixes

- Keep live stream now-playing info up to date on players without a position (by @ryanmac8 in #8908)
- Fix liked Spotify songs that could not be removed from the library (by @marcelveldt in #9311)
- Fix playback stutter while Plex loads search results, albums and artists (by @marcelveldt in #9342)
- Fix HEOS failing on 2GB of continuous WAV data  (by @Tommatheussen in #9367)
- Stop asking ListenBrainz for an artist's top tracks (by @marcelveldt in #9378)
- Show an external source when another app plays to a Sonos speaker (by @jbergler in #9385)
- Keep AirPlay speakers in their group when they briefly drop off the network (by @marcelveldt in #9393)
- Keep a skip when music is added to the queue right after it (by @marcelveldt in #9394)
- Fix QQ Music recommendation rows failing once they are cached (by @Rustam751 in #9404)
- Stop WLED Audio Sync repeating the last frame when frames stop coming (by @Rustam751 in #9405)
- Fix clearing a like on a track or radio station played from a URL (by @marcelveldt in #9423)
- Show accented and non-Latin characters correctly on UPnP/DLNA players (by @marcelveldt in #9427)
- Continue music after an announcement to a group that isn't playing (by @marcelveldt in #9429)
- Fix Plexamp draining the phone battery while it controls a Plex Connect player (by @marcelveldt in #9432)
- Keep the Spotify app's volume in step when you change one speaker of a group (by @marcelveldt in #9433)
- Bring a Sonos Port back into its AirPlay group after a network outage (by @marcelveldt in #9438)
- Avoid unnecessary lookups after a restart or when a music service was down (by @OzGav in #9442)
- Bring WiiM speakers back as their own players after the main speaker of their set is removed (by @marcelveldt in #9452)
- Send 24-bit audio to a player that only accepts 24-bit (by @marcelveldt in #9453)
- Keep an Endless Mix from one track going when its similar tracks were played recently (by @marcelveldt in #9456)
- Show embedded covers from a WebDAV share when Verify SSL is off (by @marcelveldt in #9471)
- Fix a short dropout at the start of Spotify tracks on a Raspberry Pi 5 (by @marcelveldt in #9480)
- Round volume reported by Home Assistant and DLNA players (by @luismanuel001 in #9485)
- Fix lossless playback staying silent on some Google Cast speakers (by @marcelveldt in #9488)
- Count a password sign-in attempt from the moment it starts (by @marcelveldt in #9499)
- Fix Spotify podcast episodes sometimes starting partway through (by @joepadmiraal in #9503)
- Fix radio stations that are slow to answer not starting (by @marcelveldt in #9510)

### 🎨 Frontend Changes

- Don't offer an admin players outside their player filter in the group controls (by @chriguschneider in [#3799](https://github.com/music-assistant/frontend/pull/3799))
- Make the title on detail pages selectable again (by @marcelveldt in [#3807](https://github.com/music-assistant/frontend/pull/3807))
- Fix locked group volume when the leading player has no volume control (by @marcelveldt in [#3776](https://github.com/music-assistant/frontend/pull/3776))
- Hide the "Known issues" button for community providers (by @marcelveldt in [#3818](https://github.com/music-assistant/frontend/pull/3818))

### 🧰 Maintenance and dependency bumps

<details>
<summary>15 changes</summary>

- Sync the library of streaming services once a day instead of twice (by @marcelveldt in #9346)
- Send fewer requests to ARD Audiothek for podcast episodes (by @marcelveldt in #9327)
- Send fewer requests to Storytel (by @marcelveldt in #9329)
- Leave more personal details out of the diagnostics report (by @marcelveldt in #9333)
- Let every music provider skip a library sync when nothing changed (by @marcelveldt in #9343)
- Read only what is new from a Spotify library after a change (by @marcelveldt in #9345)
- Don't keep restarting a Sonos speaker that can't reach Music Assistant (by @marcelveldt in #9349)
- Skip the Qobuz library sync when the favourites did not change (by @marcelveldt in #9353)
- Skip the Tidal library sync when the collection did not change (by @marcelveldt in #9354)
- Skip the Spotify library sync when the library did not change (by @marcelveldt in #9356)
- Keep a Tidal track in the library after Tidal replaced its id (by @marcelveldt in #9359)
- Skip an unchanged library sync again when the same item keeps failing (by @marcelveldt in #9389)
- YouTube Music: pace every request of a library sync (by @marcelveldt in #9392)
- Don't show an AirPlay Receiver as paused right after it starts (by @marcelveldt in #9399)
- Reconnect a browser or app player when its user's access changes (by @marcelveldt in #9501)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @Rustam751, @Tommatheussen, @chriguschneider, @jbergler, @joepadmiraal, @luismanuel001, @marcelveldt, @ryanmac8

## 2.11.2
- Upstream Music Assistant server update to 2.11.2

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.11.1](https://github.com/music-assistant/server/releases/tag/2.11.1) · [See all commits](https://github.com/music-assistant/server/compare/2.11.1...2.11.2)_

### ⚠ Breaking Changes

- Alexa provider is deprecated. Switch to Alexa Devices from the Community Catalog (by @OzGav in #9181)

### 🚀 Features and enhancements

- Keep syncing Spotify playlists when the shared app is rate limited (by @OzGav in #9182)
- Improve strict matching (by @OzGav in #9256)
- Use fewer requests when finding a song on another service (by @OzGav in #9258)

### 🐛 Bugfixes

- Fix squeezelite players with a large audio buffer dropping out of their group (by @howels in #9172)
- Show SiriusXM live song titles when the song actually plays (by @MarvinSchenkel in #9073)
- Deezer: create playlists as private (by @jdaberkow in #9168)
- Fix some Sounds episode numbering bugs (by @kieranhogg in #9171)
- Fix gaps between tracks on DLNA players (by @marcelveldt in #9177)
- Play a Home Assistant TTS message once instead of as a radio station (by @marcelveldt in #9178)
- Play the playlists of a MusicMe library account (by @JulienDeveaux in #9183)
- Fix the fanart.tv personal API key being ignored (by @OzGav in #9184)
- TeddyCloud: option to skip the check of the SSL certificate (by @meiser79 in #9187)
- Offer the tuner as the input a MusicCast zone switches to (by @fmunkes in #9189)
- Free AmpliPi sources held by idle rooms when another room needs one (by @mcaulifn in #9198)
- Skip untitled YouTube Music home sections in recommendations (by @Rustam751 in #9205)
- Give each Pandora instance its own HTTP session (by @Rustam751 in #9206)
- Fix Local files sync failing after a folder is moved or renamed (by @MarvinSchenkel in #9207)
- Fix YouTube Music Fast stream profile not starting tracks (by @MarvinSchenkel in #9208)
- Show the newest Nugs.net shows first on an artist page (by @MarvinSchenkel in #9209)
- Keep a speaker group playing when the AirPlay speaker leading it fails (by @marcelveldt in #9216)
- Only follow stream URLs from radio playlists and keep URL inputs off local protocols (by @MarvinSchenkel in #9218)
- Play from another source when the Plex server is offline (by @marcelveldt in #9219)
- Open Home Assistant on a public URL for a sign-in from the External URL (by @Vivswan in #9221)
- Fix white noise on MPD players playing 24-bit uncompressed audio (by @MarvinSchenkel in #9222)
- Keep HEOS on Spotify after a stream disconnect (by @realholgi in #9226)
- Resume Spotify Connect after announcements (by @MarvinSchenkel in #9232)
- Fix server hanging on shutdown when Plex Connect started a player twice (by @MarvinSchenkel in #9250)
- Fix a short audio gap after a Spotify Mix transition on Spotify Connect (by @MarvinSchenkel in #9251)
- Keep both copies of an album in Local files when a file changes (by @MarvinSchenkel in #9252)
- Stop counting local files with ReplayGain tags as pending loudness analysis (by @MarvinSchenkel in #9253)
- Mount a network share again when a Local files track can't be found (by @MarvinSchenkel in #9254)
- Fix playlists on SMB shares disappearing when adding a track (by @MarvinSchenkel in #9255)
- Keep playing past a run of unplayable tracks (by @OzGav in #9259)
- Find iHeartRadio songs that have a version in their title (by @OzGav in #9265)
- Fix players and queues getting stuck after a speaker loses its connection (by @sacredserengeti in #9275)
- Fix Linn players showing as idle and stopping after one track over DLNA (by @MarvinSchenkel in #9286)
- Return a sync group to its speaker's input after an announcement (by @MarvinSchenkel in #9287)
- Fix stuttering on lossless radio stations with a high bitrate (by @marcelveldt in #9291)
- Fix a WiiM going silent or pausing its group after a short network loss (by @marcelveldt in #9293)
- Select an input like Line In on a sync group that isn't playing (by @marcelveldt in #9294)
- Bring back greyed-out Local files tracks once their file is found again (by @marcelveldt in #9298)
- Fix WLED Audio Sync setup asking for the port with a slider (by @marcelveldt in #9299)
- Keep the next track playing when the speaker leading a group leaves (by @marcelveldt in #9303)
- Fix songs that could not be removed from a Spotify playlist (by @marcelveldt in #9305)
- Fix the favorite button for a radio song found by song recognition (by @marcelveldt in #9306)
- Fix recommended music that would not play when each user has their own streaming account (by @marcelveldt in #9307)
- Keep HEOS speakers playing over HEOS after a short connection loss (by @marcelveldt in #9319)

### 🎨 Frontend Changes

- Stop the Autoplay and Crossfade icon animations while playback is paused (by @MarvinSchenkel in [#3732](https://github.com/music-assistant/frontend/pull/3732))
- Show the player a live source belongs to in Browse (by @MarvinSchenkel in [#3700](https://github.com/music-assistant/frontend/pull/3700))
- Stop logging a remote mode timeout after the service worker answered (by @MarvinSchenkel in [#3674](https://github.com/music-assistant/frontend/pull/3674))
- Stop showing Reconnecting on a normal load from the Home Assistant sidebar (by @MarvinSchenkel in [#3673](https://github.com/music-assistant/frontend/pull/3673))
- Update the setup wizard hints now that Spotify Connect and AirPlay Receiver ask for speakers (by @marcelveldt in [#3681](https://github.com/music-assistant/frontend/pull/3681))

### 🧰 Maintenance and dependency bumps

<details>
<summary>5 changes</summary>

- Rebuild the base images every week when Python or Debian has updates (by @marcelveldt in #8973)
- Start a track added to a cleared queue from its beginning (by @marcelveldt in #9173)
- ⬆️ Update base image to 1.7.5 (by @musicassistant-bot[bot] in #9200)
- Update airplay-cli to v0.5.31 (by @musicassistant-bot[bot] in #9223)
- Use fewer Spotify requests for podcast episodes (by @OzGav in #9289)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @MarvinSchenkel, @OzGav, @Rustam751, @Vivswan, @fmunkes, @howels, @jdaberkow, @kieranhogg, @marcelveldt, @mcaulifn, @meiser79, @realholgi, @sacredserengeti

## 2.11.1
- Upstream Music Assistant server update to 2.11.1

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.11.0](https://github.com/music-assistant/server/releases/tag/2.11.0)_

### 🐛 Bugfixes

- Clear the Sendspin cover when the next image can't be decoded (by @MarvinSchenkel in #9035)
- Start multipart audiobooks with many chapters faster (by @marcelveldt in #9056)
- Fix ListenBrainz scrobbler not loading when the Base URL includes the API path (by @marcelveldt in #9057)
- Clean up community providers that are now built into Music Assistant (by @marcelveldt in #9060)
- Resume multipart audiobooks faster (by @marcelveldt in #9062)
- Restore the player volume after an announcement when the Spotify Connect session has ended (by @MarvinSchenkel in #9068)
- TeddyCloud: sign in when the web login is turned on (by @meiser79 in #9069)
- Let speakers that reconnect quickly rejoin a playing sync group (by @MarvinSchenkel in #9070)
- Start AirPlay on an Edifier at its own volume instead of its last AirPlay level (by @marcelveldt in #9072)
- Keep live and other versions apart when merging tracks of one recording (by @MarvinSchenkel in #9084)
- Raumfeld: absorb a room's renderer that returned under a new id (by @Simanias in #9085)
- Fix static on Squeezelite players playing uncompressed audio (by @marcelveldt in #9089)
- Fix iHeartRadio station title showing the raw now playing cart (by @MarvinSchenkel in #9092)
- Migrate SiriusXM favorites saved before the aiosxm swap (by @MizterB in #9096)
- Fix HomePods stuck on playing after an iPhone stops AirPlaying to them (by @marcelveldt in #9097)
- Stop AcoustID from giving live and acoustic files the studio recording (by @marcelveldt in #9098)
- Fix Sonos speakers dropping out of a group with Sendspin or AirPlay speakers (by @marcelveldt in #9106)
- Fix playing to a group with an Arylic or other older LinkPlay speaker (by @marcelveldt in #9110)
- Fix Bluesound players not playing with the default playback quality (by @marcelveldt in #9112)
- Fix tracks playing twice on some DLNA renderers (by @marcelveldt in #9113)
- Fix beeps at track changes on Sonos S1 speakers (by @marcelveldt in #9115)
- Fix AI Radio clips restarting on grouped Sonos speakers (by @marcelveldt in #9116)
- Ask which players to use when adding Spotify Connect or AirPlay Receiver (by @marcelveldt in #9117)
- Fix repeat and tracks without artwork when controlling from a Snapcast client (by @marcelveldt in #9121)
- Fix Plex login for an owned server that plex.tv lists as a sync device (by @MarvinSchenkel in #9128)
- Fix DLNA players refusing to play uncompressed audio (by @marcelveldt in #9135)
- Treat station logos Pillow can't decode as missing artwork (by @MarvinSchenkel in #9137)
- Fix dropouts on HLS radio stations that deliver their audio slowly (by @marcelveldt in #9138)
- Fix slow album pages for users with many favorites (by @marcelveldt in #9139)
- Fix Music Quiz games that can't start with music not shared with guests (by @marcelveldt in #9143)
- Play ambient sounds endlessly instead of repeating a 30 second clip (by @marcelveldt in #9144)
- Fix MusicMe sign-in (by @JulienDeveaux in #9145)
- Stop listing screen-only Sendspin devices as audio outputs (by @marcelveldt in #9148)
- Let the Pocket Casts Up Next and other special folders be played from the UI (by @MarvinSchenkel in #9149)
- Fix radio stopping after about 10 minutes on Fully Kiosk (by @marcelveldt in #9150)
- Keep playback responsive while scanning large local music libraries (by @MarvinSchenkel in #9152)

### 🎨 Frontend Changes

- Show every editable playlist in the Add to playlist dialog (by @MarvinSchenkel in [#3684](https://github.com/music-assistant/frontend/pull/3684))

### 🧰 Maintenance and dependency bumps

<details>
<summary>8 changes</summary>

- Read the base image version from the Dockerfile in tests and releases (by @marcelveldt in #8910)
- Install Debian updates in the base image and never overwrite a base image version (by @marcelveldt in #8972)
- Pull BuildKit from a Docker Hub mirror in image builds (by @marcelveldt in #9055)
- Log why a Spotify track gave no audio (by @marcelveldt in #9101)
- Show the Spotify Connect engines in the diagnostics report (by @marcelveldt in #9102)
- Ask to pair Spotify again when Spotify refused the stored login (by @marcelveldt in #9107)
- Update the Spotify Soloist engine right away when it is still on version 1 (by @marcelveldt in #9134)
- Keep the MusicBrainz linking tests off the network (by @marcelveldt in #9158)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @MarvinSchenkel, @MizterB, @Simanias, @marcelveldt, @meiser79

## 2.11.0
- Upstream Music Assistant server update to 2.11.0

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.16](https://github.com/music-assistant/server/releases/tag/2.10.16)_

### ⚠ Breaking Changes

- Update FastMCP Server provider to v2.1.22 (by @trudenboy in #5175)
- Update MSX Bridge provider from v1.4.9 to v1.6.2 (by @trudenboy in #5868)
- Bump `aiosendspin` to 12.0.0 and remove legacy device management (by @maximmaxim345 in #8397)
- Guest accounts can no longer control players and queues (by @MarvinSchenkel in #8437)

### 🚀 New Providers

- AudioMuse-AI provider (by @NeptuneHub in #4576)
- Add Yandex Disk provider (by @trudenboy in #4828)
- Add Telmore musik provider (by @math625f in #5502)
- Add WLED Audio Sync plugin provider (by @netmindz in #5537)
- Add Yoto provider (by @pantsman0 in #5584)
- Add VRT MAX music provider (by @bollewolle in #6098)
- Add iHeartRadio provider (by @OzGav in #6309)
- Add Teufel Raumfeld player provider (by @Simanias in #6364)
- Add native FeiNiu Music provider (by @neqq3 in #6416)
- Add Global Player music source (by @scarrington76 in #6630)
- Add NetEase Cloud Music scrobbler plugin (by @Kiranwin in #6759)
- Add BookOrbit audiobook music provider (by @justinwoodland in #7009)
- Auracast Provider (by @Yagoor in #7142)
- Add provider-independent share links for tracks, albums and artists (by @dmoo500 in #7172)
- Add FIP provider with live song details for FIP and its webradios (by @culmat in #7182)
- Add a Local metadata provider for a Kodi style artist information folder (by @OzGav in #7190)
- Add the Sunshine Live provider (by @jordiboehme in #7406)
- Add DR LYD provider (by @mikkelke in #7488)
- Add CBC Listen provider (by @iwismer in #7556)
- Add LIFX Lights Sync plugin provider (by @sonic1200 in #7947)

### 🚀 Features and enhancements

- Register Plex Connect players on plex.tv so mobile Plexamp apps can discover them (by @markjohnson303 in #4570)
- Add support for transcoding plex streams before playback (by @chicco-carone in #4615)
- Jellyfin replaygain tags (by @Florin-Popescu in #4784)
- Add external ID lookup infrastructure (by @dmoo500 in #5110)
- Implement Apple Music external ID lookup (ISRC/UPC) (by @dmoo500 in #5353)
- Implement Spotify external ID lookup (ISRC/UPC) (by @dmoo500 in #5356)
- Typed sorting for library listings with discoverable sort options (by @dmoo500 in #5498)
- Serve Pandora stations as dynamic radio stations (by @chrisuthe in #5557)
- Update Yandex Music Connect to v4.3.13 with linked accounts, AudioSource lifecycle, and queue controls (by @trudenboy in #5589)
- SiriusXM Library Swap (by @MizterB in #5603)
- Add statistics API for play history (by @dmoo500 in #5700)
- Add custom image upload for media items, scoped to genres (by @jozefKruszynski in #5753)
- Report completed plays back to Tidal (by @jozefKruszynski in #5835)
- Show transcripts for Pocket Casts podcast episodes (by @OzGav in #5895)
- Match imported playlist tracks against other providers when their source is gone (by @marcelveldt in #5986)
- Add playlist migration between providers (by @marcelveldt in #5989)
- Auto-Enable AirPlay when required for Sendspin (by @teancom in #6079)
- Make the balance slider work on mono tracks (by @OzGav in #6104)
- Retry a failed provider load sooner, with jitter (by @balloob in #6119)
- Sign in to Overcast with a QR code instead of a password (by @OzGav in #6126)
- Add triple J Hottest to ABC radio provider (by @Kludgy4 in #6140)
- Add Smart Fades-aware Smart Shuffle ordering (by @leonkdk in #6144)
- Prepare the core for AI Radio shows as playable radio stations (by @MarvinSchenkel in #6148)
- Bandcamp Song Lyrics support (by @ALERTua in #6152)
- Smart Fades: no more hard cuts or inaudible crossfades on tricky transitions (by @marcelveldt in #6163)
- Add support to use loudness data from plex (by @chicco-carone in #6166)
- Add ARTIST_TRACKS support to the Tidal provider (by @jozefKruszynski in #6167)
- Show the year a track was originally released (by @OzGav in #6182)
- Prefer loudness metadata from music providers over the built-in measurement (by @MarvinSchenkel in #6188)
- Add measured SendSpin delay for LG SPx Cast devices (by @Toverbal in #6204)
- Prefill the AmpliPi host from mDNS during setup (by @mcaulifn in #6206)
- Play hi-res radio stations at their original bit depth (by @OzGav in #6214)
- Play podcast episodes and radio stations from a browse folder (by @OzGav in #6232)
- Use album.nfo album artist when the tag is missing (by @OzGav in #6233)
- Tidal: add track and album lookup by ISRC and barcode (by @jozefKruszynski in #6248)
- Music sources get an owner and can be shared with household members (by @marcelveldt in #6255)
- Deezer: External id lookup (by @jdaberkow in #6257)
- Members can add and manage their own music sources (by @marcelveldt in #6267)
- Easier setup code copy option in setup flow for Tidal/Spotify/Audible music provider (by @afeldman1 in #6268)
- Profiler: tell mapped files from heap growth in memory reports (by @marcelveldt in #6273)
- Diagnostics dump includes the memory split and the full profiler report (by @marcelveldt in #6275)
- Let members pick who to share a music source with (by @marcelveldt in #6284)
- Personal Music Assistant playlists: private by default, shareable with other members (by @marcelveldt in #6285)
- Shuffle and repeat now work for Spotify Connect and other sources playing on Sonos (by @marcelveldt in #6292)
- Show the Home Assistant system account as a protected system user (by @marcelveldt in #6296)
- Play through your own account of a service, never through someone else's (by @marcelveldt in #6297)
- Let admins create their own user roles (by @marcelveldt in #6299)
- Let everyone play AI Radio stations (by @marcelveldt in #6301)
- Control shuffle and repeat for any service playing on Sonos (by @marcelveldt in #6304)
- Let anyone who may share a playlist pick the members to share it with (by @marcelveldt in #6325)
- Warn once per album folder about a missing ALBUMARTIST tag (by @balloob in #6330)
- Wake sleeping Sonos portable speakers automatically (by @MarvinSchenkel in #6342)
- Remove Open Subsonic podcast option (by @khers in #6348)
- Load Plex library metadata in batches instead of one item at a time (by @RyanAtTanagra in #6353)
- Sync a Plex library as soon as Plex reports that it changed (by @RyanAtTanagra in #6354)
- Add external id lookup to Qobuz provider (by @teancom in #6357)
- Add support for Jellyfin Quick Connect (by @afeldman1 in #6368)
- Play AI Radio shows as Radio stations (by @MarvinSchenkel in #6372)
- Move audio analysis storage into its own database file (by @chrisuthe in #6377)
- Promote audio analysis arrays to typed fields (by @chrisuthe in #6378)
- Store audio analysis records in a packed format (by @chrisuthe in #6379)
- Collapse Tidal quality variants in artist listings (by @jozefKruszynski in #6386)
- Add support for authors and narrators to the filesystem providers (by @fmunkes in #6399)
- Add support for audiobook collections to the filesystem providers (by @fmunkes in #6400)
- Serve the app on the first-time setup page (by @marcelveldt in #6403)
- Use the loudness provided by Tidal (by @StollD in #6406)
- Apply the announcement volume consistently on grouped speakers (by @marcelveldt in #6412)
- Nicovideo: show the MFA code as separate digit boxes (by @marcelveldt in #6444)
- Raise the MusicBrainz rate limit to 30 requests per 10 seconds (by @MarvinSchenkel in #6445)
- Let BBC Sounds rewind the programme on air to its start (by @thewillwilson in #6449)
- Allow playing playlist tracks sorted by date added (by @kees in #6455)
- Record when each Deezer playlist track was added (by @kees in #6457)
- Apple Music: carry the album releaseDate into metadata.release_date (by @sven-debug in #6461)
- Add a stream quality setting to the nugs.net provider (by @igray in #6480)
- Favorites are personal, and you can dislike (by @marcelveldt in #6482)
- Disliked tracks stay out of the music Music Assistant picks for you (by @marcelveldt in #6483)
- Show the publish date on more podcast episodes (by @OzGav in #6486)
- Give podcasts without a category the Spoken Word genre (by @OzGav in #6487)
- Match tracks and albums on other services by ISRC and barcode before searching (by @marcelveldt in #6489)
- Fill in library items and link music services through MusicBrainz (by @marcelveldt in #6490)
- Link existing libraries to MusicBrainz in the background (by @marcelveldt in #6496)
- Keep disliked artists and albums out of generated playback (by @marcelveldt in #6507)
- Send YouTube Music track likes and dislikes to your account (by @marcelveldt in #6508)
- Show an artist's full discography from MusicBrainz (by @marcelveldt in #6509)
- Fill in the audio quality of a linked music source when it is first played (by @marcelveldt in #6516)
- Let library writers refresh a library item from their music services (by @marcelveldt in #6521)
- Show transcripts for podcast episodes from RSS feeds and Podcast Index (by @OzGav in #6537)
- Deezer: ban disliked tracks and artists from recommendations (by @jdaberkow in #6542)
- Pick the folder of a Local files source instead of typing a path (by @marcelveldt in #6548)
- Keep pause, seek and skip working on a sync group playing the leader's own source (by @marcelveldt in #6549)
- Let the Roku provider play to any of a list of Roku app IDs (by @kees in #6554)
- Turn SMB and NFS music sources into Local files sources (by @marcelveldt in #6560)
- Show album type and artists in an artist's Appears on row (by @marcelveldt in #6582)
- Give crossfades on slower music sources their full length sooner (by @marcelveldt in #6584)
- Show full listing of Albums and Singles/EPs on Youtube Music artist pages (by @NasaGeek in #6591)
- Give playback and user actions priority over background requests (by @marcelveldt in #6595)
- Keep Spotify browsing and playback working while a custom Client ID is rate limited (by @marcelveldt in #6603)
- Enhance recommendations in the iTunes Podcast Search provider (by @fmunkes in #6617)
- Add a payload version to invalidate persisted recommendation payloads (by @fmunkes in #6618)
- Use native items in Audiobookshelf browse and recommendations (by @fmunkes in #6619)
- Optional collage background for streaming service playlists (by @marcelveldt in #6624)
- Link system settings to their documentation (by @marcelveldt in #6626)
- Add support for similar artists from YouTube Music (by @NasaGeek in #6632)
- Keep the Alexa skill's player screen open on next/pause/resume (by @szsolt in #6633)
- Give each built-in playlist its own artwork (by @marcelveldt in #6642)
- Add a Latest podcast episodes row to the Discover page (by @OzGav in #6659)
- Move a group back to its own sync after the Sendspin speaker leaves (by @marcelveldt in #6675)
- Make skipping back in podcasts and audiobooks fast (by @OzGav in #6682)
- Keep DSP preset selection when toggling DSP on/off (by @OzGav in #6684)
- Skip music sources that no longer have a track or album (by @marcelveldt in #6686)
- Add configurable response format to OpenAI TTS (by @OzGav in #6688)
- Find more albums on MusicBrainz by searching their name (by @marcelveldt in #6689)
- Add an order setting for playing an artist (by @szsolt in #6690)
- Name the Profiler section in diagnostics like other providers (by @marcelveldt in #6700)
- Announce AI Radio state changes as provider events (by @MarvinSchenkel in #6713)
- Show episode and season numbers on podcast episodes (by @OzGav in #6728)
- Add NetEase Personal Recommend section with daily and radar playlists (by @Kiranwin in #6742)
- Show the provider type in diagnostics sections (by @marcelveldt in #6754)
- Add issuer and audience claims to access tokens (by @MarvinSchenkel in #6758)
- Storytel - Add explicit cache durations for cache calls. (by @jonasbp2011 in #6763)
- Stop network share actions from hanging when the share does not respond (by @marcelveldt in #6766)
- Don't show "0 MB used" for the data folder on a fresh install (by @marcelveldt in #6777)
- Added episode_number property to PodcastEpisode media item in Storytel Provider (by @jonasbp2011 in #6784)
- Separate play history from media progress (by @dmoo500 in #6792)
- Require the impersonated user to hold the command's scope (by @fmunkes in #6801)
- Allow impersonation on item reads and recommendations (by @fmunkes in #6802)
- Allow impersonation on playlist edits, queue commands and lyrics (by @fmunkes in #6809)
- Adding music to a large shuffled queue no longer takes a minute (by @marcelveldt in #6813)
- Album tracks sort, search and page on the server (by @marcelveldt in #6848)
- Keep the tracks of a share that was already down when the server started (by @marcelveldt in #6855)
- Warn when another Local files source already reads the picked folder (by @marcelveldt in #6856)
- Sign in with Home Assistant from the remote app without an External URL (by @marcelveldt in #6859)
- Let the AI DJ talk over the intro of the next song (by @marcelveldt in #6866)
- Remember where each queue item was played from and play that copy first (by @marcelveldt in #6872)
- Let synced lyrics lead the AI Radio post onset (by @jpittelkow in #6882)
- Show the OpenSubsonic playlist comment as the playlist description (by @theomega in #6892)
- Add AI generated covers and descriptions to the Playlist Metadata provider (by @ryanmac8 in #6901)
- Add search support to the Nugs provider (by @jonesy827 in #6902)
- Let the AI DJ talk over the intro on Sonos and other gapless players (by @marcelveldt in #6924)
- Send Home Assistant text-to-speech engines a language they support (by @marcelveldt in #6925)
- Pause the AI DJ when its speech engine keeps failing (by @marcelveldt in #6927)
- Playlist tracks and podcast episodes sort, search and page on the server (by @marcelveldt in #6932)
- Apply the different-sample-rates crossfade option to the AI DJ's talk-over (by @marcelveldt in #6933)
- Artist and track listings sort, search and page on the server (by @marcelveldt in #6935)
- Version, genre and browse listings sort, search and page on the server (by @marcelveldt in #6937)
- Add power control and per-room mute to the Raumfeld provider (by @Simanias in #6939)
- Add a similar artists Autoplay mode (by @szsolt in #6940)
- Add folder rule to smart playlists (by @DerGary in #6945)
- Show the real model name of Raumfeld players (by @Simanias in #6946)
- Expose the Camelot key of a track (by @MarvinSchenkel in #6952)
- Add an option to keep remastered versions apart (by @marcelveldt in #6956)
- Play every track of an album from the same source (by @marcelveldt in #6958)
- Add BPM and key to playlist tracks (by @stvncode in #6960)
- Sharpen the bundled AI Radio host prompts (by @MarvinSchenkel in #6961)
- Keep untouched AI Radio preset hosts in sync with the bundled wording (by @MarvinSchenkel in #6966)
- Add a setting to choose which source plays (by @marcelveldt in #6978)
- Merge library artists that MusicBrainz shows are the same (by @OzGav in #6988)
- Control playback started outside Music Assistant on Raumfeld players (by @Simanias in #6989)
- Play albums from your own streaming account instead of the household's (by @marcelveldt in #6993)
- Add a setting to play a better copy of tracks below a chosen quality (by @marcelveldt in #6996)
- Skip unchanged Apple Music library syncs (by @MarvinSchenkel in #6998)
- Refetch Apple Music playlist tracks only when the playlist changed (by @MarvinSchenkel in #6999)
- Pick up Apple Music favourites on days the library sync is skipped (by @MarvinSchenkel in #7002)
- Play albums and playlists in the order their listing shows (by @marcelveldt in #7004)
- Alexa: fast two-way volume for Echo devices (by @szsolt in #7011)
- Add filters and paging for remaining listings (by @dmoo500 in #7014)
- Fix Sendspin display Play routing to static groups (by @teancom in #7015)
- Link genres right away when adding an item to the library (by @OzGav in #7017)
- Show Apple Music stations under Radio (by @MarvinSchenkel in #7021)
- Find the Raumfeld host on the network during setup (by @Simanias in #7024)
- Add a command to move a track within a playlist (by @pcc0x in #7031)
- OpenSubsonic: move a track within a playlist (by @pcc0x in #7032)
- Unpack only the analysis arrays a bulk reader asks for (by @chrisuthe in #7039)
- Allow including videos in YouTube Music searches (by @jetersen in #7045)
- Use Qobuz artist links when identifying artists on MusicBrainz (by @OzGav in #7046)
- Add counts for artist listings (by @dmoo500 in #7050)
- Show the playlist cover on AI Radio shows in the Radio library (by @MarvinSchenkel in #7051)
- Identify artists on MusicBrainz by their top track titles instead of streaming searches (by @OzGav in #7055)
- Send Thumbs up/down to Pandora stations when clicking favorite/dislike on a track (by @drawsmcgraw in #7068)
- Handle Audiobookshelf author socket events (by @fmunkes in #7069)
- Keep seeded random listing order stable across pages (by @dmoo500 in #7078)
- Follow Raumfeld zone changes and speed up regrouping (by @Simanias in #7079)
- Party: add configurable number of votes required to skip a song (by @martinbuergi in #7081)
- Similar tracks from a similarity plugin take precedence over the music provider (by @MarvinSchenkel in #7113)
- Support Plex in the AudioMuse-AI provider (by @MarvinSchenkel in #7119)
- Read Kodi artist NFO tags case-insensitively and import type, style, mood and life span (by @OzGav in #7130)
- Offer the station buttons of a Raumfeld speaker as sources (by @Simanias in #7141)
- Offer shuffle and repeat for Raumfeld playback started outside Music Assistant (by @Simanias in #7151)
- Add the ability to reorder Tidal playlists (by @apophisnow in #7162)
- Add a command to move several playlist tracks as one block (by @apophisnow in #7163)
- Compute the metadata of collapsed collections over all their items (by @fmunkes in #7170)
- Let a Raumfeld group restart its stream when a room joins (by @Simanias in #7179)
- Move YouSee Musik onto the shared 24-7 code (by @OzGav in #7192)
- Keep the Raumfeld renderers' UPnP actions, so switching stations starts a second sooner (by @culmat in #7198)
- Let the sleep timer stop at the end of the current item or chapter (by @fmunkes in #7209)
- Raumfeld: restart at once for a joined room that cannot hook into the stream (by @Simanias in #7214)
- Update Yandex Station provider to v1.5.24: option to stop mirroring Station volume to the intercept target (by @trudenboy in #7215)
- Raumfeld: show each track's cover, artist and album in the Raumfeld app in flow mode (by @Simanias in #7216)
- Raumfeld: default ICY metadata to basic (by @Simanias in #7218)
- Update Yandex Music Connect (Ynison) provider to v4.4.13: Ynison go-away handling and official-client alignment (by @trudenboy in #7220)
- Explain missing line-in autostart on Sendspin devices (by @maximmaxim345 in #7225)
- Update ABC Radio Network Provider to support multiple states in Australia (by @genesispc in #7226)
- Update FastMCP Server provider to v2.2.8: provider-registered commands, 401 resource metadata, guest token refusal (by @trudenboy in #7227)
- Ask for the line-in autostart target when setting up Sendspin devices (by @maximmaxim345 in #7229)
- Update Yandex Station provider to v1.7.9: Alice speech API commands and report-driven playback state (by @trudenboy in #7242)
- Identify more tracks on MusicBrainz by their ISRC (by @OzGav in #7261)
- Match an album's tracks to MusicBrainz in order when the whole album lines up (by @OzGav in #7262)
- Keep BookOrbit listening progress in the Music Assistant playlog (by @justinwoodland in #7281)
- Return every bucket in plays over time (by @stvncode in #7282)
- Return the artist with each listening time result (by @stvncode in #7283)
- Show Bluesound library playback as a Library source (by @Cyanogenbot in #7291)
- Add bookmarks for audiobooks and podcast episodes (by @fmunkes in #7292)
- Sync YouTube Music podcast progress (by @OzGav in #7293)
- Show song details from Italian RadioMediaset radio stations (by @OzGav in #7297)
- Show Qobuz editorial album lists as Discover recommendation rows (by @RobinFrcd in #7301)
- Show and control an app on a linked protocol player MA did not start (by @Simanias in #7312)
- Match tracks to MusicBrainz when MusicBrainz links the album (by @OzGav in #7314)
- Pair Sendspin players on the Home Assistant host with their local token (by @chrisuthe in #7315)
- Add a Qobuz Discover row with new releases from your favorite artists (by @RobinFrcd in #7317)
- Support moving a track within a Deezer playlist (by @jdaberkow in #7319)
- Add an experimental fast stream profile to YouTube Music (by @MarvinSchenkel in #7331)
- Filter an artist's discography by release type (by @OzGav in #7332)
- Update metadata now replaces outdated details (by @OzGav in #7338)
- Refresh item now clears a track's measured volume (by @OzGav in #7339)
- Support bookmarks in the Audiobookshelf provider (by @fmunkes in #7344)
- Give speakers a bit more lead on just-in-time music sources (by @marcelveldt in #7355)
- Refuse playlist edits whose positions no longer hold the expected tracks (by @pierosavi in #7359)
- Raumfeld: follow the host to a new address (by @Simanias in #7364)
- Raumfeld: call the speakers and the host's web service without hassfeld (by @Simanias in #7367)
- Raumfeld: follow the host's rooms and zones without hassfeld (by @Simanias in #7368)
- Raumfeld: show each speaker's software version (by @Simanias in #7369)
- Pair Sendspin players on the Home Assistant host with their local token (by @chrisuthe in #7371)
- Allow smart playlists to exclude favorites (by @dmoo500 in #7372)
- Open every Discover row in full (by @ryanmac8 in #7374)
- Allow admins to combine statistics of several users (by @fmunkes in #7375)
- Sort artist releases by full release date before paging (by @dmoo500 in #7376)
- Play the live Apple Music radio stations (by @jordiboehme in #7377)
- Feature/auracast provider improvements (by @Yagoor in #7379)
- Builtin MCP server for AI assistants and Home Assistant (by @marcelveldt in #7381)
- Tell which player holds Spotify instead of waiting 15 seconds (by @marcelveldt in #7382)
- Spotify Soloist: no more silence between tracks (by @marcelveldt in #7384)
- Play artists faster on providers without an artist tracks listing (by @apophisnow in #7390)
- Keep disliked genres out of radio, mixes and autoplay (by @apophisnow in #7393)
- Squeezelite: report the player names set in Music Assistant to the clients (by @lawrence-jeff in #7402)
- Play Deezer hi-res tracks at their real sample rate and bit depth (by @jpmenil in #7403)
- Spotify setup: Soloist as the default engine and updated wizard text (by @marcelveldt in #7416)
- Offer this device as the Music Quiz venue player (by @marcelveldt in #7417)
- Swap descriptions to the new language after a language change (by @OzGav in #7423)
- Add seek support to the AriaCast receiver (by @meiser79 in #7426)
- Raumfeld: follow the speakers' events instead of polling them (by @Simanias in #7427)
- Deezer: sync playback with the Deezer app (by @jdaberkow in #7428)
- Stop adding MediaItemImage objects for images outside of subsonic (by @khers in #7431)
- Turn on offline players through their power control (by @marcelveldt in #7435)
- Default MusicCast players to MP3 output (by @jerome-pouiller in #7440)
- Deezer: more metadata and a few small improvements (by @jdaberkow in #7441)
- Power off idle players through their power control (by @marcelveldt in #7446)
- Add a queue's items to an existing playlist (by @pierosavi in #7447)
- Choose how long a paused player stays paused before it stops (by @marcelveldt in #7451)
- Handle m4a albumartists tag (by @NasaGeek in #7459)
- Jump to a letter in the artist, album and track libraries (by @OzGav in #7468)
- Pick between provider and own resume progress by one rule everywhere (by @fmunkes in #7482)
- Add resume timestamps to providers where available (by @fmunkes in #7483)
- Grey out library podcasts and radio stations if their provider no longer has them (by @OzGav in #7490)
- Put the speaker's queue back after a Music Quiz game (by @marcelveldt in #7491)
- Support higher sample rate and bit depth for Sendspin sources (by @maximmaxim345 in #7506)
- Play line-ins on Sendspin players at the source's sample rate (by @maximmaxim345 in #7507)
- Deezer: play hi-res and add a stream quality setting (by @jdaberkow in #7512)
- Add player options to the Sonos provider (by @fmunkes in #7531)
- Re-order M3U playlists (by @OzGav in #7539)
- Sync Hue lamps on Home Assistant's ZHA without a Hue bridge (by @marcelveldt in #7540)
- Reorder tracks in Spotify playlists (by @OzGav in #7543)
- Reorder tracks in Qobuz playlists (by @OzGav in #7544)
- YouTube Music: edit and reorder your playlists (by @MarvinSchenkel in #7553)
- Add icon for the statistics controller (by @MarvinSchenkel in #7555)
- Update BBC Sounds provider to library v3.0.1 (by @kieranhogg in #7571)
- Add playlist reordering to the Audiobookshelf provider (by @fmunkes in #7572)
- Add a perceived energy level to track audio metadata (by @MarvinSchenkel in #7589)
- Send supported artist types with the provider (by @fmunkes in #7595)
- Replace the MilkDrop color tint setting with the artwork palette (by @jozefKruszynski in #7622)
- Community catalog: install, load and update providers that the community maintains (by @marcelveldt in #7641)
- Player linking improvements (by @marcelveldt in #7649)
- Keep the order of in-progress audiobooks and podcasts when providers sync progress (by @fmunkes in #7658)
- Report the progress time from Audiobookshelf, gPodder and Overcast (by @fmunkes in #7659)
- Keep in-progress episodes of library podcasts in the "In progress" row beyond a week (by @fmunkes in #7676)
- Link an artist to a newly added music service when its page is opened (by @marcelveldt in #7689)
- Marketplace: the server suggests what to add (by @marcelveldt in #7706)
- Show an artist's most played tracks from ListenBrainz when no music service ranks them (by @marcelveldt in #7709)
- Let a provider add its own entries to the menu of a track, album or playlist (by @marcelveldt in #7716)
- Let Squeezebox and squeezelite speakers play in sync with Sendspin speakers (by @marcelveldt in #7717)
- Marketplace: stop suggesting what you already have (by @marcelveldt in #7718)
- Browse the playlists and albums of followed SoundCloud users (by @robsonke in #7720)
- Spread the track energy level over the full 1 to 10 scale (by @MarvinSchenkel in #7721)
- Find a provider in the Marketplace by the name of your product (by @marcelveldt in #7728)
- Keep settings you chose explicitly when the default changes (by @marcelveldt in #7735)
- Keep a speaker's left, right or mono setting when it plays through a Sendspin bridge (by @marcelveldt in #7736)
- Play every group of Squeezebox and squeezelite speakers through Sendspin (by @marcelveldt in #7739)
- Lyrics continue to search for lrc lyrics after finding plain ones (by @tony-schellenberg in #7741)
- Let the play button of a stopped Squeezebox or squeezelite speaker start playback again (by @marcelveldt in #7745)
- DLNA: add devices manually by IP address or description URL (by @m-a-r-k-e in #7752)
- Give a speaker a Sendspin output when its AirPlay output is switched off (by @marcelveldt in #7753)
- Notice sooner when a speaker behind a smart plug has lost its power (by @marcelveldt in #7758)
- Add 'Listen from start' menu item to BBC Sounds station listings (by @kieranhogg in #7765)
- Make a positive sync delay play earlier on AirPlay, as on every other player (by @marcelveldt in #7778)
- Keep a speaker's Sendspin delay per bridge when another bridge takes the output over (by @marcelveldt in #7780)
- Let an analysis provider follow a live source, such as a turntable (by @marcelveldt in #7787)
- Show the sample rate and bit depth of the stream on squeezelite players such as WiiM (by @marcelveldt in #7790)
- Let the user disable audio analysis of a line-in or VBAN input (by @marcelveldt in #7798)
- Tell Music Assistant when a smart plug cuts the power of a player (by @marcelveldt in #7799)
- Spotify: keep browsing responsive when your own Client ID is rate limited (by @marcelveldt in #7803)
- Play a Sendspin group at the sample rate of the music instead of its leader's (by @marcelveldt in #7805)
- Show the song an analysis provider recognises on radio stations without their own metadata (by @marcelveldt in #7809)
- Show why a player or queue action is refused (by @marcelveldt in #7812)
- Remove duplicate albums found during the MusicBrainz lookup (by @OzGav in #7821)
- Allow impersonation on the sleep timer and bookmark commands (by @fmunkes in #7827)
- Log ISRCs that MusicBrainz lacks for an album (by @OzGav in #7831)
- Bypass the MusicBrainz cache when refreshing a library item (by @OzGav in #7833)
- Match album tracks to MusicBrainz by release length and ISRC (by @OzGav in #7845)
- Add Title Reveal game to Music Quiz (by @justinladwig in #7852)
- Let a provider list tools for AI assistants in its manifest (by @marcelveldt in #7857)
- Show a set of speakers as one multi-channel player with its layout (by @marcelveldt in #7862)
- Show Sonos stereo pairs and home theater sets as multi-channel players (by @marcelveldt in #7863)
- Enable multi instance support in BBC Sounds provider (by @kieranhogg in #7877)
- Fetch missing 'now playing' metadata images from Spotify oEmbed API for BBC Sounds (by @kieranhogg in #7883)
- Offer the tools a provider declares to AI assistants (by @marcelveldt in #7885)
- Merge library tracks of one MusicBrainz recording (by @OzGav in #7893)
- Add Jellyfin playlist track editing (by @tobernguyen in #7896)
- Remove the old player of a Sonos speaker that became part of a stereo pair or home theater set (by @marcelveldt in #7897)
- Let Discover rows hide fully played episodes and audiobooks (by @OzGav in #7898)
- Let a provider declare its features in its manifest (by @marcelveldt in #7899)
- Use one default AI engine for every feature, unless it picks its own (by @marcelveldt in #7900)
- Add an icon for the MCP server provider (by @MarvinSchenkel in #7902)
- Add an icon for the WLED Audio Sync provider (by @MarvinSchenkel in #7903)
- Add an icon for the AudioMuse-AI provider (by @MarvinSchenkel in #7904)
- Add an icon for the OpenAI TTS provider (by @MarvinSchenkel in #7905)
- Raumfeld: show a room of several speakers as a multi-channel player (by @Simanias in #7906)
- Play a Sendspin device's line-in without a separate plugin (by @marcelveldt in #7909)
- Let a provider serve a page of its own, listed in the app's menu (by @marcelveldt in #7910)
- Prefer squeezelite over AirPlay for a speaker's Sendspin output (by @marcelveldt in #7917)
- Deezer: give audiobook authors their own pages (by @jdaberkow in #7927)
- Subsonic: use sonicSimilarity for similar tracks (by @anatosun in #7931)
- Add lyrics support for Jellyfin provider (by @dodog in #7933)
- Show the repeat and shuffle of the queue on Squeezebox and squeezelite players (by @marcelveldt in #7934)
- Play an Apple TV and its HomePods as one player (by @marcelveldt in #7936)
- Play a stereo pair of HomePods as one player (by @marcelveldt in #7937)
- squeezelite: show the current title and cover of a live stream on the player (by @PeterPablo in #7941)
- Map OpenSubsonic release_types field onto MusicAssistant AlbumType. (by @CDrummond in #7951)
- Combine Sendspin speakers into a stereo pair (by @marcelveldt in #7954)
- Pick the models while adding OpenAI Compatible (by @marcelveldt in #7958)
- Emby provider: support audiobook libraries (by @hatharry in #7962)
- Show remotes and volume knobs on Sendspin as controllers (by @marcelveldt in #7966)
- Start an AirPlay group without the speakers that fail to connect (by @kalebakeits in #7970)
- Reuse your Soloist API key between Spotify and Spotify Connect (by @marcelveldt in #7972)
- Add speaker calibration to the Sendspin provider (by @chrisuthe in #7976)
- Follow Home app volume changes on an idle HomePod (by @marcelveldt in #7982)
- Show a WiiM stereo pair as one player (by @marcelveldt in #7988)
- Support native decoding Jellyfin wma formats, including wmapro & wmalossless (by @afeldman1 in #7989)
- Standardise the naming across the BBC Sounds provider code (by @kieranhogg in #8006)
- Show only the pre-announce toggle in basic announcement settings (by @marcelveldt in #8009)
- Name the audio input of a Sendspin player (by @marcelveldt in #8010)
- Improve now playing for BBC Sounds (by @kieranhogg in #8012)
- Show the codec and bitrate on squeezelite players (by @lawrence-jeff in #8021)
- Add Spotify Recently Played browse folder and recommendation row (by @rutj87 in #8024)
- Show how long to wait when a provider is rate limited (by @marcelveldt in #8025)
- Show a live source by its own name on its own player (by @marcelveldt in #8031)
- Gather live sources in one Browse folder, and list them for the app (by @marcelveldt in #8037)
- Play the input of one Sonos or HEOS speaker on the others (by @marcelveldt in #8039)
- Stop showing Spotify Connect playback on a speaker that is off (by @marcelveldt in #8047)
- Read the ALBUMARTISTS tag from ID3 and APEv2 files (by @OzGav in #8058)
- Raumfeld: move the provider from experimental to beta (by @Simanias in #8077)
- Crossfade and hand over the next track on direct PCM queue streams (by @maximmaxim345 in #8081)
- Play Sendspin queues track by track, switching formats without a restart (by @maximmaxim345 in #8082)
- Replace a Sendspin next track that was already sent without a restart (by @maximmaxim345 in #8083)
- Allow moving the buffered next track on Sendspin players (by @maximmaxim345 in #8084)
- Deezer: sort audiobooks by release date and find them by their chapters (by @jdaberkow in #8089)
- Discover players on every local network the server is connected to (by @marcelveldt in #8091)
- Offer the NTP timing streaming mode on HomePods and Apple TVs (by @marcelveldt in #8110)
- YouTube Music: option to search with your account (by @MarvinSchenkel in #8113)
- Play announcements only on the speaker you send them to, and duck them on Sendspin over AirPlay (by @marcelveldt in #8117)
- Show the progress of each track on Google Cast devices in flow mode (by @marcelveldt in #8134)
- Find your own uploads when searching YouTube Music (by @MarvinSchenkel in #8135)
- Keep an AirPlay speaker connected while Spotify Connect is paused (by @LewisSmallwood in #8143)
- Hear a seek in the Spotify app right away on AirPlay speakers (by @LewisSmallwood in #8144)
- Follow volume changes made on the HomePods of an Apple TV (by @marcelveldt in #8147)
- Sync podcast listening progress with your iHeartRadio account (by @OzGav in #8149)
- Show players as paused while Spotify Connect is paused (by @marcelveldt in #8152)
- Add iHeartRadio artist radio and live radio recommendations (by @OzGav in #8153)
- Load dev providers from several folders (by @jgruber in #8154)
- Let a DLNA player pause, resume and seek by itself in a WAV track (by @marcelveldt in #8160)
- Let the owner choose when a shared account plays for others (by @marcelveldt in #8161)
- Let a Sonos speaker pause, resume and seek by itself in a WAV track (by @marcelveldt in #8167)
- Keep a sync group together while Spotify Connect is paused (by @marcelveldt in #8175)
- Let the owner of a shared account go first when someone else plays it (by @marcelveldt in #8177)
- Let a player pause, resume and seek by itself in a queue with crossfade (WAV) (by @marcelveldt in #8179)
- Connect Music Assistant to your AcoustID account (by @OzGav in #8181)
- Let a player pause, resume and seek by itself in an MP3 track (by @marcelveldt in #8191)
- Bug fixes for BBC Sounds (by @kieranhogg in #8192)
- Minor improvements to BBC Sounds (by @kieranhogg in #8193)
- Rename the "Auto-select" volume and mute option to "Follow protocol" (by @marcelveldt in #8196)
- Let Edifier and other LinkPlay speakers use their own volume control (by @marcelveldt in #8197)
- Squeezelite: connect a player in its saved power state (by @danijel1124 in #8201)
- Show a player as paused while the AirPlay sender is paused (by @marcelveldt in #8205)
- Pause and seek on a Cast device itself when it plays track by track (by @marcelveldt in #8210)
- Remove the fixed content length setting: players get what they need by themselves (by @marcelveldt in #8211)
- Playback quality: pick a quality level per player instead of an output codec (by @marcelveldt in #8212)
- Show the right position after a seek made on a DLNA player itself (by @marcelveldt in #8213)
- Make the playback settings simpler to read (by @marcelveldt in #8217)
- Add a skip command for players (by @marcelveldt in #8218)
- Make a skip asked of Siri on a HomePod or Apple TV work (by @marcelveldt in #8219)
- Show a queue as paused on speakers that can't pause (by @marcelveldt in #8227)
- Playback quality: Sonos speakers default to lossless, uncompressed (by @marcelveldt in #8237)
- Playback quality: HEOS players default to lossless, uncompressed (by @marcelveldt in #8238)
- Playback quality: DLNA players default to lossless, uncompressed (by @marcelveldt in #8239)
- Playback quality: Squeezelite players default to lossless, uncompressed (by @marcelveldt in #8240)
- Playback quality: Cast devices play track by track in high quality, compressed by default (by @marcelveldt in #8241)
- Keep a Sonos sync group playing when its leader is removed (by @marcelveldt in #8244)
- Playback quality: Sonos S1 speakers default to lossless, uncompressed (by @marcelveldt in #8245)
- Alexa: send the player id and track timing to the skill (by @arno0392 in #8252)
- Group RSS podcasts under one Browse folder (by @balloob in #8254)
- Playback quality: a radio station at the compressed level shows its titles on a Sonos speaker (by @marcelveldt in #8259)
- Playback quality: flow mode plays lossless on a Sonos speaker (by @marcelveldt in #8262)
- Keep a Sonos sync group playing when its leader is taken out in the Sonos app (by @marcelveldt in #8263)
- Add recommended albums and playlists to Apple Music recommendations (by @slukedev in #8270)
- Playback quality: send live sources to Sonos as MP3 instead of AAC (by @marcelveldt in #8277)
- Playback quality: keep radio playing on Sonos when the speaker ends a long lossless stream (by @marcelveldt in #8280)
- Add iHeartRadio playlists (by @OzGav in #8282)
- Play from another account when your Spotify account is playing on another device (by @marcelveldt in #8287)
- Add a party mode to Hue and LIFX Lights Sync (by @sonic1200 in #8288)
- Playback quality: show the setting on Snapcast players (by @marcelveldt in #8298)
- Playback quality: separate settings for radio and live sources (by @marcelveldt in #8299)
- Offer the lower slimproto sample rates to Squeezelite players below 44.1 kHz (by @shadow38 in #8300)
- Playback quality: a universal group follows the setting of each member (by @marcelveldt in #8301)
- Playback quality: Sendspin players use the setting instead of a preferred format (by @marcelveldt in #8302)
- Play DLNA speakers track by track when they support it (by @marcelveldt in #8303)
- Add Spotify recently played albums and playlists row (by @bdunn44 in #8308)
- Stop showing the output channel mode on a Sendspin bridge (by @marcelveldt in #8310)
- Playback quality: live sources lossless on Sonos (by @marcelveldt in #8314)
- Playback quality: universal group members lossless on Sonos (by @marcelveldt in #8320)
- Serve a track as a file with its exact length (by @marcelveldt in #8321)
- Give Spotify tracks their exact length on Cast speakers (by @marcelveldt in #8333)
- Show the song and program that play on ARD Sounds radio stations (by @jordiboehme in #8335)
- Remember the exact length of a track for the next time it plays (by @marcelveldt in #8337)
- Playback quality: WiiM players default to lossless, uncompressed (by @marcelveldt in #8340)
- ARD Sounds: browse the shows by category (by @jordiboehme in #8342)
- Rename the Sendspin server when the server name changes (by @maximmaxim345 in #8347)
- Give Emby albums and artists their MusicBrainz ids (by @EspenOst in #8377)
- Keep a small playlist's share in a mixed queue once its songs were played this week (by @marcelveldt in #8378)
- Make the Endless Mix more varied and less obscure (by @marcelveldt in #8380)
- Preserve album disc subtitles from local file tags (by @tgorochowik in #8382)
- Take elapsed times with a fraction of a second from the models (by @MarvinSchenkel in #8399)
- Log when an artist found through a streaming link has another name on MusicBrainz (by @OzGav in #8400)
- Keep the fraction of a second in the playback position of queues and live sources (by @MarvinSchenkel in #8401)
- Add on-demand playback and catalogue search to Pandora (by @chrisuthe in #8406)
- Disable Pandora's high quality option for accounts without it (by @chrisuthe in #8407)
- Add a troubleshooter for playback problems to a player's settings (by @marcelveldt in #8410)
- Let WiiM and Sonos S1 speakers pause, resume and seek by themselves in a track (by @marcelveldt in #8412)
- Raumfeld: give a track its real length and let the speaker fetch it in parts when flow mode is off (by @marcelveldt in #8415)
- Replace the flow mode switch with a playback method setting (by @marcelveldt in #8416)
- Troubleshooter for music sources, plugins and more player problems (by @marcelveldt in #8420)
- Read all local files again after changing the album artist setting (by @marcelveldt in #8427)
- Troubleshoot with the help of AI (by @marcelveldt in #8428)
- Plex: add, remove and reorder playlist tracks (by @chrisuthe in #8430)
- Reorder tracks in Jellyfin playlists (by @MarvinSchenkel in #8440)
- Crossfade and the audio overlay follow the playback method (by @marcelveldt in #8441)
- Offer Sendspin Sync from the troubleshooter's out of sync step (by @chrisuthe in #8443)
- Play each track as a file of its own on Bluesound players by default (by @marcelveldt in #8445)
- AI radio follows the playback method (by @marcelveldt in #8446)
- Bump `aiosendspin` to 12.1.0 so a speaker can return to its stereo pair by itself (by @marcelveldt in #8447)
- Play announcements on Sendspin speakers without stopping the music (by @marcelveldt in #8450)
- A continuous stream keeps the sample rate of its first track (by @marcelveldt in #8453)
- Pause, resume and seek in podcast episodes and audiobooks on the speaker itself (by @marcelveldt in #8454)
- Start players on lossless WAV by default (by @marcelveldt in #8459)
- Let MPD players play track by track (by @marcelveldt in #8462)
- Remember the loudness of radio stations, podcasts and audiobooks after the first listen (by @marcelveldt in #8463)
- Play playlist songs from your other music services when their own service cannot play them (by @marcelveldt in #8475)
- Play an album from your other music services when its own service cannot play it (by @marcelveldt in #8476)
- Seeking on Sonos, DLNA and WiiM speakers no longer restarts the track (by @marcelveldt in #8483)
- Play track by track on every player that can (by @marcelveldt in #8490)
- Start playback sooner and keep the volume steady with Automatic volume normalization (by @marcelveldt in #8496)
- Set expectations when reporting a problem from the troubleshooter (by @marcelveldt in #8502)
- Sonos: lossless FLAC that can pause, seek and play gapless (by @marcelveldt in #8504)
- Seeking on Bluesound players no longer restarts the track (by @marcelveldt in #8505)
- Announcements play over the music in Sendspin groups with AirPlay speakers (by @marcelveldt in #8507)
- Seeking on Google Cast speakers no longer restarts the track (by @marcelveldt in #8511)
- Bluesound: lossless FLAC, also track by track (by @marcelveldt in #8514)
- Google Cast: lossless FLAC that can pause and seek (by @marcelveldt in #8519)
- Squeezelite: offer the mute to Music Assistant again and keep it (by @lawrence-jeff in #8528)
- Show a live source by its own name, with its player on a line of its own (by @marcelveldt in #8556)
- Name the provider that holds the event loop (by @marcelveldt in #8569)
- Send Music Quiz end-of-game stats and awards from the server (by @stvncode in #8589)
- Tell clients when the server CPU is unsupported (by @MarvinSchenkel in #8600)
- Play tracks, radio stations and podcast episodes when you tap them (by @marcelveldt in #8601)
- Find a VRT MAX station by the names other directories use (by @bollewolle in #8627)
- Make what clicking an item does a personal setting (by @marcelveldt in #8635)
- Explain why explicit Apple Music tracks don't play (by @marcelveldt in #8699)
- Local files: work out a missing album artist from the album's own tracks (by @marcelveldt in #8720)
- Make the shuffle and repeat buttons work on AirPlay screens such as the HomeView (by @marcelveldt in #8747)
- Update Zvuk Music provider to v1.8.12: Reorder playlist tracks (PLAYLIST_TRACKS_MOVE) (by @trudenboy in #8749)
- Cast speakers show the right time after a seek or resume (by @marcelveldt in #8754)
- Local files: better titles, artists and track numbers for files without tags (by @marcelveldt in #8756)
- Local files: album and artist from the folder for files without those tags (by @marcelveldt in #8767)
- Share smart playlists with your household, like built-in playlists (by @MarvinSchenkel in #8774)
- Local files: recognise an album without album tags through MusicBrainz (by @marcelveldt in #8777)
- Apply a Discover row's filters when browsing it in full (by @pierosavi in #8780)
- Local files: a recognised album gets its track titles and artists from MusicBrainz (by @marcelveldt in #8785)
- Local files: complete an album with missing tags through MusicBrainz (by @marcelveldt in #8812)
- Hide the playback quality setting of Sendspin over Squeezelite (by @MarvinSchenkel in #8833)
- Update Sendspin over Cast to Sendspin 1.0.0-rc2 (by @maximmaxim345 in #8846)
- Refresh the Plex Discover rows after a library change is synced (by @RyanAtTanagra in #8848)
- Yandex Music Connect (Ynison): add volume sync and harden WebSocket client (by @trudenboy in #8855)
- Playing a track keeps the queue only while it is in use (by @marcelveldt in #8884)
- Add missing player information to ListenBrainz scrobble reports (by @Tommatheussen in #8899)
- Update Yandex Music provider to v3.9.1: My Waves and Music Catalog browse hubs (by @trudenboy in #8911)
- Turn Autoplay on by default (by @marcelveldt in #8917)
- Show fewer recommendation rows on the home screen by default (by @marcelveldt in #8918)
- Play the tracks you add before the Autoplay tracks (by @marcelveldt in #8929)
- Leave bootlegs and other unfindable releases out of the artist discography (by @marcelveldt in #8965)
- Show discography releases you opened before as available (by @marcelveldt in #8966)
- Show discography releases that are on your music services as available (by @marcelveldt in #8975)
- Show the release notes of a community provider update (by @marcelveldt in #8990)

### 🐛 Bugfixes

- Plex: announce a stable client identity to plex.tv (by @anatosun in #4217)
- Update KION Music provider to v3.0.12 (by @trudenboy in #5585)
- Fix Yandex Station credential borrowing and audio playback (by @trudenboy in #5605)
- Make the skip command accurate enough for fixed 10 and 30 second buttons (by @OzGav in #5794)
- Add a Cast player option to apply a volume set while idle at playback start (by @distante in #5800)
- Resolve the party player without guest access outside remote mode (by @jozefKruszynski in #5930)
- BBC Sounds return station catch-up menu to international users (by @kieranhogg in #6099)
- Fix chromecast player unload error during shutdown (by @balloob in #6113)
- Fix AriaCast receiver fetching artwork from arbitrary hosts (by @MarvinSchenkel in #6127)
- Record a failed analysis session in the failures overview (by @OzGav in #6138)
- Honor system CA certificates in client SSL contexts (by @ecohash-co in #6154)
- Properly surface "Other versions" of an album from Youtube Music (by @NasaGeek in #6159)
- Fix DSD PCM buffer accounting and bound retention (by @mwd102 in #6177)
- Improve Sounds playlist handling in BBC Sounds (by @kieranhogg in #6195)
- Subsonic scrobbler: credit plays to the playing user's server account (by @pcc0x in #6200)
- Scope favorite and library writes to the sources the acting user may write to (by @pcc0x in #6212)
- Cancel the prewarm of the old next track when a queue is replaced (by @MarvinSchenkel in #6238)
- Update Yoto API dependency with Oauth refresh token fixes (by @pantsman0 in #6240)
- Don't mark a track unplayable when a speaker only probes it (by @marcelveldt in #6243)
- Let repeat take priority over autoplay (by @MarvinSchenkel in #6250)
- Fix ariacast sticky active player on second session and beyond (by @arthurbre in #6261)
- Fix saving the sharing of a music source when its owner or a shared member is disabled (by @marcelveldt in #6277)
- Fix sync group volume capabilities (by @teancom in #6281)
- Fix ListenBrainz scrobbler blocking startup while validating its token (by @marcelveldt in #6289)
- Make AmpliPi setup aware of controllers that are already configured (by @mcaulifn in #6293)
- Stop Sonos speakers logging an error on every queue change (by @marcelveldt in #6302)
- Ask to re-authenticate Last.fm when its login stops working (by @marcelveldt in #6303)
- Fix Pandora album pages failing to open (by @OzGav in #6308)
- Prevent ListenBrainz scrobbling from hanging when the service is unresponsive (by @marcelveldt in #6312)
- Remove a playlist from the list of users who lose access to it (by @marcelveldt in #6314)
- Close pyatv session when an AirPlay control connect or pairing is cancelled (by @balloob in #6329)
- Import deferred provider modules off the event loop (by @balloob in #6333)
- Retry Wikipedia requests that hit a rate limit or an overloaded backend (by @balloob in #6335)
- Random library mixes now favor your least-played tracks (by @MarvinSchenkel in #6343)
- Stop a Sendspin player reporting a position ahead of what it is playing (by @caraar12345 in #6345)
- Keep one music provider from breaking every version lookup (by @stvncode in #6351)
- Fix library artists and albums picking up an invalid provider link (by @marcelveldt in #6362)
- Faster start and seek for remote MP3s with large ID3 tags (by @chrisuthe in #6374)
- Preserve localized setup errors across providers and flow aborts (by @teancom in #6382)
- Ensure an updated author or narrator reaches the library in a sync (by @fmunkes in #6398)
- Fix a crash caused by a broken leftover player setting (by @marcelveldt in #6410)
- Log an error when Bandcamp returns invalid JSON (by @teancom in #6417)
- Improved syncing in case it fails halfway on a single item (by @robsonke in #6418)
- Fix album track deduplication for repeated movement titles (by @teancom in #6425)
- Fix AirPlay speaker ignoring stop after a failed playback start (by @marcelveldt in #6439)
- Show an error when your ListenBrainz token stops working (by @marcelveldt in #6447)
- Fix Roku players providers failing to unload (by @kees in #6454)
- Keep VBAN receiver open while sender is idle (by @sprocket-9 in #6456)
- Break up a lead speaker's group when it's powered off from Music Assistant (by @marcelveldt in #6467)
- Share one player-access check across the core (by @marcelveldt in #6475)
- Better mime type handling squeeze sync group (by @Carunga in #6476)
- Use LMS synchronisation logic for squeezelite sync groups (by @Carunga in #6477)
- Show the publish date and genres on Pocket Casts podcasts (by @OzGav in #6478)
- A dislike no longer adds the track to your streaming library (by @marcelveldt in #6498)
- Drop dead Local files folder links and images of albums and artists once (by @MarvinSchenkel in #6506)
- Pin the RNG in the smart playlist headroom test (by @balloob in #6524)
- Release the queue when another app casts to a Chromecast via the Default Media Receiver (by @MarvinSchenkel in #6528)
- Fix music quiz release year lookup (by @marcelveldt in #6545)
- Fix YouTube Music album types for non-English languages (by @marcelveldt in #6552)
- Skip the zone renderers a Teufel Raumfeld host publishes as DLNA players (by @Simanias in #6563)
- Retry provider loads after a connection failure without a traceback (by @balloob in #6567)
- Keep a track's other providers when its local file is deleted (by @marcelveldt in #6587)
- Show images right away once a music source has loaded (by @marcelveldt in #6600)
- Let a paused player give up its stream when another player starts (by @marcelveldt in #6607)
- Load the Spotify provider even while Spotify rate limits its Web API (by @marcelveldt in #6612)
- Ask only once to set up Apple TV remote control (by @marcelveldt in #6625)
- Link the Raumfeld host room to its Chromecast, Sendspin and DLNA outputs (by @Simanias in #6635)
- Fix playlist migration failing tracks on a rate-limited provider (by @MarvinSchenkel in #6636)
- Fix URL playback refused on installs with a legacy builtin instance id (by @MarvinSchenkel in #6638)
- Keep the Sonos group together when a Sendspin bridge plays over AirPlay (by @MarvinSchenkel in #6639)
- Show podcast chapters in the player (by @OzGav in #6641)
- Search Spotify playlists on the global session when a custom client ID is set (by @theravengroup in #6647)
- Limit Digitally Imported to one stream at a time (by @frankhommers in #6653)
- Fix the documentation link of the WebDAV source (by @marcelveldt in #6658)
- Pick provider mappings by priority in _select_provider_id (by @OzGav in #6661)
- Make the Bandcamp provider more reliable and complete its library (by @ALERTua in #6666)
- Preserve FeiNiu setup error translations on retry (by @neqq3 in #6680)
- ORF Radiothek: fix catch-up order, missing days and split broadcasts (by @DButter in #6687)
- Share one narrowed list of provider fetch failures (by @teancom in #6695)
- Emby: include image tag in artwork URLs so they resolve with ValidateImageTags (by @hatharry in #6703)
- Show each user the artwork of their own music source (by @marcelveldt in #6708)
- Fix library items missing from search results when filtering by provider (by @marcelveldt in #6710)
- Qobuz: report playback start when the track actually starts playing (by @marcelveldt in #6711)
- Fix radio stations sharing the same artwork (by @MarvinSchenkel in #6715)
- Speed up the gPodder provider and fix its progress sync (by @fmunkes in #6718)
- Hide encrypted config values from the API (by @MarvinSchenkel in #6731)
- Deezer: Fix Family profiles showing the admin's library (by @jdaberkow in #6738)
- Update Zvuk Music provider to v1.8.11 (by @trudenboy in #6744)
- Return an error when sending commands to an unavailable player (by @MarvinSchenkel in #6748)
- Update FastMCP Server provider to v2.1.24 (by @trudenboy in #6755)
- Skip the DSP restart when the player is not playing the queue it would resume (by @mnestrud in #6760)
- Move non-classical aliases out of the classical genre (by @OzGav in #6761)
- Reconnect Home Assistant after an unexpected listener error (by @ryanmac8 in #6767)
- Hide Sendspin token pairing when a pairing code is available (by @maximmaxim345 in #6768)
- Let announcements and providers skip TLS verification for ffmpeg inputs (by @MarvinSchenkel in #6769)
- Write playlist files only to regular files inside the library root (by @MarvinSchenkel in #6773)
- Handle Sonos coordinator moves, session takeovers and announcement clip status (by @mnestrud in #6779)
- Only accept http(s) URLs and data URIs as builtin item artwork (by @MarvinSchenkel in #6780)
- Keep hi-res quality for sources that don't report their audio format (by @marcelveldt in #6781)
- Drop the old artist when a local file is moved and retagged (by @OzGav in #6790)
- Update Yandex Music provider to v3.8.28 (by @trudenboy in #6791)
- Establish default behaviour when playing an artist not in library (by @OzGav in #6795)
- Keep a Sonos group playing after the speaker reports a failed track (by @marcelveldt in #6797)
- Stop play requests from running at the same time on one queue (by @marcelveldt in #6798)
- Keep the next track in sync with quick queue edits (by @marcelveldt in #6807)
- Stop counting a track as played when it never started (by @marcelveldt in #6808)
- Fix audiobook playback position when repeating flow streams (by @teancom in #6810)
- Fix speaker discovery breaking after changing the discovery interfaces setting (by @marcelveldt in #6815)
- Make Bose SoundTouch survive flaky speaker responses (by @fmunkes in #6822)
- Give Local files sources with the same folder name a unique name (by @marcelveldt in #6823)
- Keep Local files sources inside their own folder (by @marcelveldt in #6831)
- Show which setting is wrong when saving settings fails (by @marcelveldt in #6834)
- Keep tracks of a disconnected share when syncing the folder above it (by @marcelveldt in #6869)
- Skipping a track on the speaker itself no longer stalls on music services with one stream (by @marcelveldt in #6873)
- Fix possible crashes when a lookup comes back empty (by @marcelveldt in #6876)
- Allow slashes and dots in playlist names (by @OzGav in #6885)
- Fix a track's source being opened for a request the player already gave up on (by @marcelveldt in #6926)
- Fail Raumfeld playback clearly when a room gets no zone (by @Simanias in #6947)
- Make OpenAI text-to-speech setup work with more self-hosted servers (by @marcelveldt in #6951)
- Keep playlist edits and provider mappings to real playlists (by @MarvinSchenkel in #6954)
- Keep radio playing when its stream url expires (by @MarvinSchenkel in #6959)
- Optimize the Audiobookshelf progress sync and keep its token on the server (by @fmunkes in #6977)
- Fail fast on low priority Apple Music requests during a throttle (by @MarvinSchenkel in #6994)
- Bump `aiosxm` to 0.3.1 to fix SiriusXM channels that 404 on every segment (by @MizterB in #7001)
- Don't blame the address when a self-hosted speech server is slow to start (by @marcelveldt in #7005)
- Update MSX Bridge provider to v1.6.5: fix native volume, Search and dynamic playlist playback (by @trudenboy in #7019)
- Keep Sonos playing when it gives up on a slow track (by @marcelveldt in #7026)
- Keep the AI DJ going when the song before a break fails or is skipped (by @marcelveldt in #7028)
- Fix Spotify Connect position counting the pause after a resume (by @maximmaxim345 in #7040)
- Update Yandex Station provider to v1.5.23 (by @trudenboy in #7043)
- Fix similar tracks for originals when remastered versions are kept apart (by @marcelveldt in #7061)
- Ignore Qobuz artist links without an artist id (by @OzGav in #7066)
- Fix Plex track artist library lookup (by @NasaGeek in #7072)
- Keep the YouTube Music session alive instead of letting the cookie expire (by @bbauti in #7075)
- Pin async-upnp-client 0.49.0 for Raumfeld too (by @Simanias in #7080)
- Join albums that share a barcode but list different album artists (by @OzGav in #7089)
- Fix Spotify playlist search failing while the shared Spotify client is rate limited (by @MarvinSchenkel in #7097)
- Show Aux In as the active source on WiiM devices (by @MarvinSchenkel in #7103)
- Fix Raumfeld rooms without a power state failing to play (by @MarvinSchenkel in #7112)
- Hide plugin and metadata results on music sources a user may not see (by @MarvinSchenkel in #7121)
- Sonos: allow 24-bit playback on Play:3 (by @mnestrud in #7122)
- Keep same-name artists on one streaming provider apart via MusicBrainz (by @OzGav in #7124)
- Fix radio metadata updates in groups with protocol-backed leaders (by @teancom in #7129)
- Keep Sonic Similarity's "Inspired by recently played" row separate per user (by @MarvinSchenkel in #7133)
- Fix Endless Mix not playing when seeded by a radio station (by @MarvinSchenkel in #7134)
- Use AirPlay 2 compatibility mode for a shairport-sync receiver on the MA host (by @MarvinSchenkel in #7135)
- Let the sample rates of each Raumfeld room be chosen, up to 96 kHz by default (by @Simanias in #7138)
- Fix short dropouts on SiriusXM and other HLS radio (by @MarvinSchenkel in #7139)
- Report a play or stop the Raumfeld host rejects (by @Simanias in #7140)
- Correct the Alexa player's position from the Echo's own reports (by @nyakaspeter in #7143)
- Play a reassigned Raumfeld station button's new item (by @Simanias in #7146)
- Play a Raumfeld group at a sample rate each of its rooms plays (by @Simanias in #7148)
- Keep the library when a migration runs out of disk space (by @MarvinSchenkel in #7153)
- Resume WiiM playback after the firmware restarts the stream on the first group join (by @MarvinSchenkel in #7157)
- Bump aioaudiobookshelf to 0.2.1 (by @fmunkes in #7161)
- Stop exposing the Jellyfin access token to API clients (by @MarvinSchenkel in #7164)
- Keep ICY flow streams flowing in small writes instead of one write per metadata interval (by @MarvinSchenkel in #7166)
- Give the Raumfeld host 10 s and three tries before dropping the connection (by @culmat in #7171)
- Raumfeld: a room of several speakers keeps its player (by @Simanias in #7180)
- Fix Nicovideo playback and track details after the watch API change (by @Shi-553 in #7184)
- Run tini as PID 1 so orphaned child processes are reaped (by @cateim in #7191)
- Standardise User Agent to fix podcast episodes failing with 403 (by @OzGav in #7193)
- Raumfeld: don't poll a room the host no longer lists (by @Simanias in #7194)
- Tell Music Assistant FIP's streams are 48 kHz, so they are not resampled twice (by @culmat in #7197)
- Stop album and track refreshes from renaming shared artists (by @OzGav in #7201)
- Play Apple Music purchases that Apple still sells (by @anthonws in #7202)
- Fix Apple Music track lookup for library IDs (by @anthonws in #7203)
- Report Plex playback in Plex for players without Plex Connect (by @anatosun in #7204)
- Follow artists and albums MusicBrainz merged into others (by @OzGav in #7212)
- Fix Roku Media Assistant player queue stalls and end-of-stream detection (by @kees in #7217)
- Update Yandex Smart Home provider to v2.2.12: fix Direct-mode setup, setup-flow wording and test coverage (by @trudenboy in #7219)
- Fix Bluesound metadata for library playback without an input ID (by @imoamo72 in #7221)
- Hide source-only Sendspin devices from the player menu by default (by @maximmaxim345 in #7223)
- Give a DIDL player the whole track's duration for a flow stream (by @Simanias in #7224)
- Fix pasted-link search returning the same item once per provider (by @jgruber in #7228)
- Show why LRCLIB lookups fail and stop retrying them in background scans (by @MarvinSchenkel in #7243)
- Keep other music sources' images when a library item is overwritten (by @GoatsAndMonkeys in #7246)
- Keep genres a provider adds after import when the genre scan runs (by @GoatsAndMonkeys in #7247)
- Stop the MusicBrainz link run reporting merged items as failed (by @OzGav in #7248)
- Link a playlist item's genres to the item's own media type (by @GoatsAndMonkeys in #7255)
- Keep a music provider on the account it was set up with (by @GoatsAndMonkeys in #7256)
- Show each item once in recently played (by @GoatsAndMonkeys in #7257)
- Offer overlay volumes of a container as media locations (by @GoatsAndMonkeys in #7258)
- Fix NetEase Cloud Music bitrate unit (bps to kbps) (by @lcisconl in #7263)
- Fix Snapcast timing with an external Snapserver (by @MarvinSchenkel in #7267)
- Release a disconnected player's prepared audio and pending next-track work (by @MarvinSchenkel in #7268)
- Show the TV input as the active source when a WiiM switches away from MA (by @GoatsAndMonkeys in #7270)
- Send album art to Home Assistant DLNA players (by @GoatsAndMonkeys in #7272)
- Keep the DLNA position across a pause on renderers that don't report one (by @GoatsAndMonkeys in #7273)
- Improve Listenbrainz_scrobble setup failure handling (by @Tommatheussen in #7279)
- Fill in a track's recording codes when it is refreshed (by @OzGav in #7302)
- Stop tracks running short by storing the content length only for streams that ran to their end (by @mnestrud in #7306)
- Refetch track lyrics on a forced metadata refresh (by @OzGav in #7313)
- Fix moving tracks in a Deezer playlist with an unavailable track (by @jdaberkow in #7333)
- Allow pairing a Sendspin device again after it was unpaired (by @maximmaxim345 in #7337)
- Time out hanging MAC address lookups (by @OzGav in #7346)
- Load chapters of audiobooks played from a listing (by @fmunkes in #7349)
- Raumfeld: a speaker keeps its player when it moves to another room (by @Simanias in #7350)
- Fix Open Subsonic remote image URLs being passed to getCoverArt (by @anatosun in #7351)
- Fix missing played status on a Spotify podcast episode page (by @OzGav in #7353)
- Link artists whose MusicBrainz page uses a play.qobuz.com link (by @OzGav in #7354)
- Fix misleading reconnect text on Sendspin devices another server took (by @maximmaxim345 in #7361)
- Keep regular providers off in safe mode (by @marcelveldt in #7394)
- Keep Sonos playing when the queue changes under it (by @marcelveldt in #7395)
- Squeezelite: start announcements on the small buffer (by @lawrence-jeff in #7400)
- Fix missing search_name indexes on upgraded libraries (by @CasperNaudts in #7404)
- Keep HLS radio playing through stalls of its CDN (by @jordiboehme in #7407)
- Say at once that Spotify is busy elsewhere instead of after loading the playlist (by @marcelveldt in #7408)
- Keep Spotify playing after a speaker drops a track instead of skipping through the queue (by @marcelveldt in #7409)
- Don't store a disabled state for providers that can't be disabled (by @marcelveldt in #7414)
- Fix iBroadcast tracks with additional genres being skipped during sync (by @flagoworld in #7415)
- Recognize the browser's own web player when opened from the Home Assistant sidebar (by @marcelveldt in #7418)
- Fix AriaCast receiver playback on a linked protocol player (by @meiser79 in #7425)
- Fix Music Quiz rounds stuttering at the start on Sendspin players (by @marcelveldt in #7433)
- Fix Spotify going silent for 20 s at a track change (by @marcelveldt in #7436)
- Fix abrupt Spotify song changes when your account has crossfade on (by @marcelveldt in #7442)
- Stop refreshing the YouTube Music session from Music Assistant (by @bbauti in #7448)
- Fix URL-encoded titles for untagged files on filesystem providers (by @OzGav in #7455)
- Fix the first Music Quiz round stuttering at the start (by @marcelveldt in #7466)
- Report the Sendspin playback position from when the audio is heard (by @ivbeck in #7467)
- Keep an artist's other folders when its artist.nfo changes (by @marcelveldt in #7475)
- Squeezelite: give the visualization setting a plain string default (by @lawrence-jeff in #7476)
- Accept whole numbers for float API arguments (by @pierosavi in #7477)
- Keep queue state and log unload errors when the server stops (by @marcelveldt in #7478)
- Show the group's now-playing metadata on bridged AirPlay players (by @malkstar in #7489)
- Give every player the whole track's duration for a flow stream (by @Simanias in #7498)
- Check player access for every player in a grouping command (by @marcelveldt in #7511)
- Play media on the player you picked when it is in a group (by @marcelveldt in #7518)
- Reconnect the MPD player when its connection drops silently (by @lucamartinetti in #7522)
- Reassemble chunked client messages on the remote access API channel (by @jozefKruszynski in #7537)
- Keep Spotify Connect playback positions to the millisecond (by @ivbeck in #7541)
- Fix missing covers in Music Assistant playlists (by @OzGav in #7546)
- Fix stale album links of local files whose album tag changed (by @OzGav in #7548)
- Back off AirPlay control reconnects for receivers that keep failing (by @MarvinSchenkel in #7554)
- Fix Cast speakers dropping out during longer playback (by @marcelveldt in #7559)
- Replace the HTTP profile setting with a fixed content length toggle (by @marcelveldt in #7560)
- Skip post load work for a provider unloaded while registering (by @jozefKruszynski in #7612)
- Reject oversized ID3 tags before scanning local audio files (by @marcelveldt in #7667)
- Fix bridged speakers ignoring their DSP and channel settings in a Sendspin group (by @piushartmann in #7692)
- Start YouTube Music Endless Mixes in seconds again (by @MarvinSchenkel in #7723)
- Keep AirPlay groups in sync after the audio source stalls (by @marcelveldt in #7730)
- Keep HEOS group members playing when an AirPlay speaker joins (by @marcelveldt in #7734)
- Ignore stale HEOS progress until the new stream plays (by @glintin50 in #7740)
- Bring Sonos speakers back into their group after an AirPlay speaker joins (by @marcelveldt in #7755)
- Fix smart playlist genre exclusions for mapped tracks and aliases (by @dmoo500 in #7769)
- Forget a Sendspin device's pairing when its player is removed (by @maximmaxim345 in #7773)
- Fix Cast bridge startup error when the bridge is removed during its opt-out (by @MarvinSchenkel in #7777)
- Raumfeld: restart for a joined room that cannot hook into the stream (by @Simanias in #7786)
- Fix Sendspin failing to start when port 8927 is taken (by @maximmaxim345 in #7792)
- Fix Jellyfin track Favorite writeback and cached playlist flags (by @tobernguyen in #7796)
- Fix detecting providers for similar autoplay (by @G74v3Dw31137 in #7816)
- Backfill artists when updating metadata for sparse albums in library (by @NasaGeek in #7820)
- Rename the Sonos "status light on remote control" option to "IR signal light" (by @fmunkes in #7822)
- Restart playback where it was when a speaker loses its stream connection (by @marcelveldt in #7828)
- Count tracks shorter than 5 seconds as played (by @MarvinSchenkel in #7835)
- Keep smart fades beatmatched through long blends (by @MarvinSchenkel in #7839)
- Clean up the Home Assistant provider when connecting fails unexpectedly (by @glintin50 in #7844)
- Hold the queue's position while an announcement plays (by @acuntex in #7847)
- Fix search skipping a selected account when a service has several accounts (by @digitalvir in #7848)
- Allow source-sharing clients to request guest recipients (by @digitalvir in #7849)
- Make the volume of a WiiM follow Music Assistant over squeezelite (by @marcelveldt in #7853)
- Guard the Home Assistant username auto-link (by @apophisnow in #7871)
- Don't treat Sendspin remotes, artwork screens and lights as speakers (by @marcelveldt in #7882)
- Raumfeld: a speaker moved to another room takes its outputs along (by @Simanias in #7911)
- Play the Apple Music live stations with a subsample per sample (by @jordiboehme in #7915)
- Keep Squeezebox players in a group playing after their stream restarts (by @marcelveldt in #7916)
- Keep the track on a Squeezebox Radio's display after its stream restarts (by @marcelveldt in #7918)
- Keep showing the stopped track on a Squeezebox when its group is stopped (by @marcelveldt in #7920)
- Let you clear your display name and avatar (by @marcelveldt in #7923)
- Stop a WiiM on squeezelite from playing too loud after a server restart (by @MarvinSchenkel in #7925)
- Keep a track's length when its source stops short (by @acuntex in #7926)
- Show the position in the track on a squeezelite speaker in a Sendspin group (by @marcelveldt in #7942)
- Keep AirPlay speakers with another sender after it takes them over from a Sendspin group (by @MarvinSchenkel in #7952)
- Keep Sonos playing when crossfading into a track added after playback started (by @marcelveldt in #7964)
- Report the position in the track for a squeezelite player after a seek (by @lawrence-jeff in #7987)
- Make the Audio Analysis settings page read less from disk on large libraries (by @MarvinSchenkel in #7991)
- Keep Spotify Connect playing when a speaker reopens its stream on start (by @MarvinSchenkel in #8001)
- Bring a squeezelite player back to the power state it had (by @lawrence-jeff in #8005)
- Use MP3 by default for most Google Cast speakers to prevent dropouts (by @marcelveldt in #8011)
- Line-in sources follow the player access of the user (by @marcelveldt in #8015)
- Restart playback when a speaker drops its stream and goes silent (by @marcelveldt in #8017)
- Fix AI Task image downloads in the Home Assistant app (by @dmoo500 in #8023)
- Don't abort a playlist migration or import when a music service rate limits (by @marcelveldt in #8026)
- Let speakers switch back to the AirPlay Receiver and play it once they are on (by @marcelveldt in #8028)
- Control each zone of a Sonos Amp Multi separately (by @marcelveldt in #8032)
- Keep the sleep timer when pausing a player that can't pause (by @fmunkes in #8033)
- Stop Sonos speakers going silent when a track repeats (by @marcelveldt in #8038)
- Keep AirPlay and Sendspin groups in sync when the server's clock runs fast or slow (by @marcelveldt in #8040)
- Fix Apple HomeView speakers staying silent on AirPlay 2 (airplay-cli v0.5.16) (by @musicassistant-bot[bot] in #8042)
- Show an error when no speaker of a universal group can play (by @marcelveldt in #8048)
- Resume a single AirPlay speaker by itself when its stream drops (by @willowkap in #8053)
- Fix the AirPlay Receiver sometimes not starting or stopping playback (by @marcelveldt in #8055)
- Show "auto" as the volume and mute control default when another protocol can take it (by @fmunkes in #8064)
- Keep old browser and app players hidden and out of Home Assistant (by @marcelveldt in #8066)
- Credit plays and progress to the user who added the item to the queue (by @fmunkes in #8068)
- Give a clear message for items that can not be favorites or library items (by @OzGav in #8069)
- Fix genre mapping scan failing on genres with a NUL character (by @MarvinSchenkel in #8074)
- Raumfeld: wait for the host after taking a room out of a group (by @Simanias in #8076)
- Fix Repeat One starting mid-track after a seek (by @maximmaxim345 in #8080)
- Don't show "LIVE" on Google Cast devices while a track plays (by @marcelveldt in #8087)
- Fix Bluesound player going unavailable when mDNS announces only IPv6 (by @MarvinSchenkel in #8102)
- Fix Spotify going silent for 20 s at the end of a track (by @marcelveldt in #8106)
- Offer the update of a community provider that does not run (by @marcelveldt in #8111)
- Show track info on Bose speakers from the start and fix AirPlay 2 NTP timing (airplay-cli v0.5.17) (by @musicassistant-bot[bot] in #8118)
- Follow volume changes made on a playing HomePod (by @marcelveldt in #8126)
- Stop searching music services for every local album in the background (by @marcelveldt in #8128)
- Spotify: halve the requests for opening and playing albums (by @MarvinSchenkel in #8136)
- Fix a WiiM stereo pair falling apart when added to another speaker's group (by @marcelveldt in #8140)
- Keep the position and playing state steady while an announcement plays (by @acuntex in #8142)
- Fix WAV playback on Sonos for hi-res tracks and with crossfade enabled (by @marcelveldt in #8148)
- Keep a sync group together when its Sonos speaker reports playback late (by @marcelveldt in #8162)
- Stop retrying a Sonos speaker that is part of another speaker's set (by @marcelveldt in #8170)
- Keep the queue on the track you jump to on a Sonos speaker (by @marcelveldt in #8174)
- Fix ARD Sounds failing on every request (by @OzGav in #8182)
- Use the speaker's own volume control by default again (by @marcelveldt in #8183)
- Keep a speaker at the volume its own control set while it plays over AirPlay (by @marcelveldt in #8187)
- Stop a Sonos in flow mode from replaying tracks at the end of a stream (by @MarvinSchenkel in #8194)
- Apply volume changes on a Sonos while it plays over AirPlay (by @marcelveldt in #8195)
- Fix the server stalling for minutes during the genre scan on large libraries (by @marcelveldt in #8199)
- Show why a WiiM stereo pair can not be added to another speaker's group (by @marcelveldt in #8203)
- Fix a sync group that keeps failing after its leader refused a member (by @marcelveldt in #8206)
- Fix missing now-playing info on Sendspin players for streams without a known length (by @marcelveldt in #8209)
- Show the right position when a DLNA player moves on to the next track (by @marcelveldt in #8214)
- Report an external streaming session on a WiiM as the active source (by @n-gras in #8233)
- Let Refresh item fix an artist that got another artist's MusicBrainz details (by @OzGav in #8267)
- Show the episodes of CBC Listen shows that are only available in Canada (by @VerbalP in #8279)
- Use the saved streaming mode of an AirPlay speaker whose AirPlay 2 record arrives late (by @Kyzcreig in #8284)
- Sync OpenSubsonic library and album tracks without per-track lyrics fetches (by @jDmacD in #8286)
- Keep a sync group from pulling speakers back after its leader switches to TV (by @axsuul in #8290)
- Fix tracks that stop before their end on Google Cast speakers (by @marcelveldt in #8309)
- Fix a DLNA speaker playing an old next track after an announcement (by @marcelveldt in #8315)
- Fix a speaker that won't turn off while its sync group changes leader (by @marcelveldt in #8317)
- Fix Cast speakers playing tracks again after the queue has ended (by @marcelveldt in #8322)
- Show the radio station's error message when it refuses to play (by @OzGav in #8344)
- Discover Sendspin speakers on every local network (by @maximmaxim345 in #8346)
- Fix AirPlay speakers stuck on "password required" after a busy pairing attempt (by @MarvinSchenkel in #8371)
- Stop the squeezelite queue from jumping back to the previous track after Next (by @MarvinSchenkel in #8372)
- Fix Home Assistant sign-in when the External URL is not reachable from the add-on (by @marcelveldt in #8379)
- Show the announcement volume setting a speaker really uses (by @marcelveldt in #8386)
- Fix the Sendspin position of sped up audiobooks and podcasts (by @maximmaxim345 in #8390)
- Keep a Sonos track playing when the speaker reports a hiccup it recovers from (by @marcelveldt in #8391)
- Keep the queue's progress when a second flow stream request drops (by @MarvinSchenkel in #8395)
- Clear a leftover AirPlay password when reconfiguring a player (by @MarvinSchenkel in #8396)
- Name a Sendspin group after the group player that holds it (by @chrisuthe in #8402)
- Keep the milliseconds of a Spotify Connect track's length (by @MarvinSchenkel in #8403)
- Keep queued tracks on an Endless Mix, and play a "Play next" album as a whole (by @marcelveldt in #8404)
- Retry connection if Jellyfin is initially unavailable (by @dmitryikh in #8408)
- Take the Pandora stream over when a station is looked up by id (by @chrisuthe in #8409)
- Fix a sync group staying 'playing' after another sync group takes its speakers (by @MarvinSchenkel in #8417)
- Keep guest accounts from changing their own username or password (by @MarvinSchenkel in #8418)
- Only serve SVG data for the SVG image format (by @MarvinSchenkel in #8419)
- WebDAV: only load artwork from inside the configured share (by @MarvinSchenkel in #8422)
- Fix Sendspin controls while Spotify Connect or a line-in plays (by @maximmaxim345 in #8423)
- Only add provider credentials to the provider's own artwork paths (by @MarvinSchenkel in #8425)
- Remove replaced Tidal tracks from the collection under their original id (by @jozefKruszynski in #8426)
- Fix a new sync group losing a speaker that leads a playing group (by @JavanPoirier in #8456)
- Fix empty Spotify playlists when using your own Client ID (by @marcelveldt in #8461)
- Fix YouTube Music artist albums not loading (by @MarvinSchenkel in #8467)
- Keep the Bose SoundTouch notification websocket open on latin-1 frames (by @maprolim in #8468)
- Skip tracks with the Bose SoundTouch remote while Music Assistant plays (by @maprolim in #8469)
- Spotify plays the next track gaplessly instead of briefly starting another song (by @marcelveldt in #8473)
- Keep only an explicit label from iHeartRadio (by @OzGav in #8477)
- Fix audio analysis waiting forever for providers that don't analyze tracks (by @MarvinSchenkel in #8480)
- Fix "Replace Pause with Stop" not stopping some DLNA players (by @MarvinSchenkel in #8485)
- Pressing play on a Sonos speaker after a pause continues the track instead of skipping it (by @marcelveldt in #8488)
- Fix Tidal tracks skipping a few seconds when a segment download fails (by @MarvinSchenkel in #8493)
- Fix pause on a Voice PE jumping back to the first track of a flow stream (by @MarvinSchenkel in #8494)
- Fix AirPlay audio going to the wrong speaker when two devices share a network name (by @marcelveldt in #8501)
- Bump `aiosendspin` to 12.1.1 to stop losing a sample when audio is resent (by @maximmaxim345 in #8503)
- Keep the tracks you pick together when shuffle is on (by @marcelveldt in #8509)
- Fix empty Spotify playlists when Spotify leaves out the album of its songs (by @marcelveldt in #8513)
- Stop showing long descriptions as the album (by @marcelveldt in #8515)
- Show the title of a radio stream when the listener hears it (by @jordiboehme in #8527)
- Fix mDNS devices not found again after a provider reload (by @MarvinSchenkel in #8529)
- Fix center and rear channels of Sendspin line-ins with 3 or 4 channels (by @maximmaxim345 in #8547)
- Find the next playlist song from an album saved without an artist (by @OzGav in #8548)
- Spotify Connect no longer gets stuck without sound on Soloist 2.0 (by @andriyor in #8549)
- Fix missing Sonos artwork in the web app for playback started outside Music Assistant (by @MarvinSchenkel in #8550)
- Spotify plays again after a track change or a resume on Soloist 2.0 (by @MarvinSchenkel in #8554)
- Play albums from their linked streaming service when only the album was linked (by @marcelveldt in #8570)
- Show only working playback controls on AirPlay screens such as the HomeView, and make scrubbing and stop work there (by @marcelveldt in #8571)
- Keep Guess the Song wrong answers from unrelated search results (by @marcelveldt in #8573)
- Fix some radio stations, like BBC from TuneIn, stopping after a few minutes (by @marcelveldt in #8575)
- Accept a pasted SSL certificate and key (by @marcelveldt in #8577)
- Fix ARD Sounds podcasts failing to open from search (by @marcelveldt in #8578)
- Show the artwork of Apple Music that an iPhone AirPlays to a HomePod (by @marcelveldt in #8579)
- Let an admin sync a music source that is not shared with them (by @marcelveldt in #8580)
- Show the current tracks of a Tidal mix (by @marcelveldt in #8581)
- Fix play doing nothing on a paused Home Assistant media player (by @marcelveldt in #8582)
- Show the new state of DLNA players right after play, pause or stop (by @marcelveldt in #8583)
- Fix Sendspin groups staying on playing after their stream failed (by @marcelveldt in #8584)
- Stop offering Sendspin on a Cast speaker that can't start it (by @marcelveldt in #8585)
- Show the current image of library items in recently played lists (by @pcc0x in #8588)
- Clear stale Chromecast playback after reconnect (by @StartupBros in #8590)
- Keep a fixed group playing while one of its speakers plays an announcement (by @marcelveldt in #8592)
- Rank Spotify tracks as lossless when Spotify plays them lossless (by @marcelveldt in #8595)
- Crossfade the first songs from Spotify and YouTube Music on Sendspin players (by @marcelveldt in #8596)
- Keep Music Assistant working on CPUs without x86-64-v2 (by @MarvinSchenkel in #8598)
- Faster playlist migration with Prefer local: skip streaming searches for songs found locally (by @marcelveldt in #8612)
- Show the fallback cover when an image's source is not loaded (by @marcelveldt in #8613)
- Show the current cover when a provider changes an album or track image (by @marcelveldt in #8617)
- Align the VRT MAX tracklist with the audio that is served (by @bollewolle in #8625)
- Serve the VRT MAX station logos at a rendition instead of full size (by @bollewolle in #8626)
- Reach an artist's older releases on Deezer by scrolling past the newest 100 (by @marcelveldt in #8634)
- Show dashboards again on Samsung TVs with Google Cast (by @marcelveldt in #8651)
- Keep Yandex Stations connected when they report an empty player state (by @marcelveldt in #8663)
- Fix AcoustID's minimum match score being saved as 1.0 (by @marcelveldt in #8665)
- Yield to the event loop while listing podcast feed episodes (by @balloobbot in #8672)
- Parse podcast feeds in a worker thread (by @balloobbot in #8689)
- Fix Alexa failing the first play after an idle gap (by @marcelveldt in #8697)
- Show the release year of tracks in Music Assistant playlists (by @marcelveldt in #8702)
- A wrong ISRC or MusicBrainz id in a file's tags no longer mixes up tracks and artists (by @marcelveldt in #8704)
- Keep LinkPlay speakers playing in a group that uses AirPlay (by @marcelveldt in #8718)
- Raumfeld: default a room to FLAC instead of uncompressed WAV (by @Simanias in #8736)
- Report every replay of a track to its music service (by @marcelveldt in #8741)
- Keep syncing an Apple Music library when one page keeps timing out (by @MarvinSchenkel in #8746)
- Show each audiobook once when searching the library (by @MarvinSchenkel in #8748)
- Show artist images in the statistics (by @stvncode in #8750)
- Keep syncing an Apple Music library when a rate limit follows a page that keeps timing out (by @MarvinSchenkel in #8758)
- Update Yandex Station provider to v1.8.1: skip link-local addresses when selecting Glagol host (by @trudenboy in #8760)
- Keep a Sendspin speaker that left its group out until the next play (by @maximmaxim345 in #8761)
- Show the new position on Sendspin displays after a seek in an external source (by @maximmaxim345 in #8762)
- Clear Sendspin artwork that belongs to another item (by @maximmaxim345 in #8763)
- Fix missing untrusted code warning when pairing Sendspin devices (by @maximmaxim345 in #8764)
- Report replays to the music service on speakers that fetch tracks as files (by @marcelveldt in #8766)
- Link album tracks added after the album was matched on MusicBrainz (by @OzGav in #8768)
- Keep a Sendspin stereo pair together when one speaker switches groups (by @maximmaxim345 in #8771)
- Keep a WiiM that plays over Squeezelite in its sync group (by @MarvinSchenkel in #8772)
- Play the opening intro and first transition of an AI Radio show (by @MarvinSchenkel in #8773)
- Drop playlist artwork the built-in provider refuses to serve (by @ryanmac8 in #8775)
- Measure radio stations again on every play with Automatic volume normalization (by @marcelveldt in #8778)
- Skip tracks in a Spotify Connect session on WiiM speakers (by @mjcumming in #8831)
- Identify more albums on MusicBrainz by their barcode (by @OzGav in #8832)
- Correct a WiiM start that steps after it was measured, instead of restarting its stream (by @MarvinSchenkel in #8835)
- Keep Sendspin line-in pitch steady after network stalls (by @maximmaxim345 in #8836)
- Keep the Sendspin stream running on seeks and skips (by @maximmaxim345 in #8842)
- Fix builtin playlist tracks playing from the wrong Local files source while a share is down (by @MarvinSchenkel in #8845)
- Keep Cast speakers in sync on the new Sendspin Cast receiver (by @maximmaxim345 in #8849)
- Keep an enabled admin when admins disable or delete each other (by @ashtonian in #8864)
- Find songs on your other local sources when migrating a playlist (by @marcelveldt in #8865)
- Keep the next track playing when a speaker group gets a new leader (by @marcelveldt in #8868)
- Point Sendspin pairing texts at setting the player up again (by @maximmaxim345 in #8876)
- Keep track names whole when a dash sits inside brackets (by @OzGav in #8877)
- Keep live radio now-playing info up to date on Sonos S1 (by @MarvinSchenkel in #8878)
- Ask password-protected Macs for their AirPlay password instead of a pairing code (by @MarvinSchenkel in #8879)
- Fix pause being ignored on WiiM while a track loads (by @MarvinSchenkel in #8880)
- Alexa: ask the skill to start in French instead of only naming it (by @arno0392 in #8881)
- Alexa: let alexapy restore the saved Amazon session (by @arno0392 in #8890)
- Keep an album's details when one of its tracks is refreshed (by @OzGav in #8893)
- Update Yandex Music provider to v3.8.31: UGC similar artists and ID3v2 seek fixes (by @trudenboy in #8897)
- Play Apple Music library songs whose catalog version was replaced (by @MarvinSchenkel in #8904)
- Keep 44.1 kHz Qobuz songs playable in migrated playlists (by @MarvinSchenkel in #8905)
- Update Yandex Music Connect (Ynison) provider to v4.6.7: fix repeated wave tracks and reuse Rotor batches (by @trudenboy in #8907)
- Match a combined artist credit to a track's separate artists (by @ryanmac8 in #8909)
- Avoid unnecessary Audible license requests when saving progress (by @ProjectProcrastinator in #8923)
- Prefer a library copy when resuming an audiobook (by @ProjectProcrastinator in #8927)
- Fix short gaps in Sendspin groups at the start of Spotify playback (by @marcelveldt in #8930)
- Keep audio flowing at crossfades into Spotify tracks (by @marcelveldt in #8931)
- Show album and track versions even when one music service fails (by @marcelveldt in #8935)
- Don't drop AirPlay speakers that are still on the network (by @marcelveldt in #8936)
- Fix slow artists list with the Album Artist filter (by @marcelveldt in #8937)
- Start an Endless Mix right away while a music service is rate limited (by @marcelveldt in #8938)
- Keep library views fast after a big sync or an unclean shutdown (by @marcelveldt in #8939)
- Fill in the release year for tracks already in your playlists (by @marcelveldt in #8947)
- Transferring an empty queue no longer clears the other player's queue (by @marcelveldt in #8948)
- Show a speaker in a Google Cast group as playing while the group plays (by @marcelveldt in #8953)
- Don't add this server's own AirPlay Receiver as a player while the host's addresses change (by @mariusdkm in #8961)
- Refresh item downloads the feed of an RSS podcast again (by @balloobbot in #8962)
- Show new podcast episodes right after a refresh or library sync (by @marcelveldt in #8979)
- Keep AirPlay groups in sync after resume when a speaker has a sync adjust (by @marcelveldt in #8983)
- Fix Sonos restarting a repeating track after a seek or resume with crossfade on (by @marcelveldt in #8988)
- Sleep timer stops at the end of the track without playing the next one (by @marcelveldt in #8989)
- Play every track of an album that is not in your library (by @OzGav in #8993)
- Fix rejected Airplay mDNS updates on Class B networks (by @BartoszKaszewczuk in #8996)
- Show the track version in the title sent to speakers (by @marcelveldt in #8997)
- Count the last track of a queue as played in flow mode (by @MarvinSchenkel in #8999)
- Fix live rewind for stations with different service IDs (by @kieranhogg in #9003)
- Keep a playlist in the Endless Mix header while its songs are still coming (by @marcelveldt in #9006)
- Start a radio station on Sonos without opening it twice (by @marcelveldt in #9007)
- Fix multi-file audiobooks in Local files showing up more than once (by @marcelveldt in #9008)
- Remove schedule item from Sounds menu (by @kieranhogg in #9009)
- Fix AI DJ breaks airing too often after the queue changes (by @MarvinSchenkel in #9014)
- Remove the empty Plex Connect divider label from the translation source (by @anatosun in #9015)
- Bandcamp: update bandcamp API library dependency to 0.4.0 (by @ALERTua in #9019)
- Don't log binary AirPlay metadata as text (by @mariusdkm in #9021)
- Refuse to play media on a light, screen or controller (by @marcelveldt in #9022)
- Stop hiding lights, screens and controllers by default (by @marcelveldt in #9023)
- Fix Local files audiobook chapters playing Part 10 before Part 2 (by @marcelveldt in #9024)
- Fix finding Qobuz albums by their barcode (by @marcelveldt in #9028)
- Show an error instead of playing an empty announcement when its file can't be loaded (by @marcelveldt in #9031)
- Keep your settings when Music Assistant is open in more than one tab (by @marcelveldt in #9033)
- Keep combined Sendspin speakers muted after a volume change (by @maximmaxim345 in #9041)
- Fix the last lines of a process log getting lost after it exits (by @MarvinSchenkel in #9042)
- Stop a Sendspin track change from replacing another group's music (by @maximmaxim345 in #9043)
- Fix the end of playback being cut off on some Sendspin speakers (by @maximmaxim345 in #9044)
- Keep a Sendspin speaker's own output delay when it connects (by @maximmaxim345 in #9048)
- Fix "(Unknown Album)" in Open Subsonic track titles (by @MarvinSchenkel in #9051)

### 🎨 Frontend Changes

- Add match policy option to playlist import (by @marcelveldt in [#2646](https://github.com/music-assistant/frontend/pull/2646))
- Fix playlist import match-policy version gate (by @marcelveldt in [#2675](https://github.com/music-assistant/frontend/pull/2675))
- Send issues opened on the frontend repo to the support repo (by @marcelveldt in [#2674](https://github.com/music-assistant/frontend/pull/2674))
- Update browser title with current track and artist (by @phiychai in [#2649](https://github.com/music-assistant/frontend/pull/2649))
- Keep the app on screen while it reconnects after being backgrounded (by @MarvinSchenkel in [#2689](https://github.com/music-assistant/frontend/pull/2689))
- Remove playlist import schema gate (by @marcelveldt in [#2692](https://github.com/music-assistant/frontend/pull/2692))
- Migrate playlists between providers (by @marcelveldt in [#2647](https://github.com/music-assistant/frontend/pull/2647))
- Correct the DSP help text about which filters need stereo (by @OzGav in [#2677](https://github.com/music-assistant/frontend/pull/2677))
- Keep sidebar shortcuts tidied up after a provider is removed (by @OzGav in [#2694](https://github.com/music-assistant/frontend/pull/2694))
- Bump eslint from 10.7.0 to 10.9.1 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2685](https://github.com/music-assistant/frontend/pull/2685))
- Bump reka-ui from 2.10.1 to 2.10.3 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2639](https://github.com/music-assistant/frontend/pull/2639))
- Bump lint-staged from 16.4.0 to 17.4.1 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2682](https://github.com/music-assistant/frontend/pull/2682))
- Bump oxlint and eslint-plugin-oxlint (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2684](https://github.com/music-assistant/frontend/pull/2684))
- Bump marked from 18.0.9 to 18.0.11 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2683](https://github.com/music-assistant/frontend/pull/2683))
- Bump typescript-eslint from 8.64.0 to 8.68.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2686](https://github.com/music-assistant/frontend/pull/2686))
- Show the right release year for tracks in time zones west of UTC (by @OzGav in [#2697](https://github.com/music-assistant/frontend/pull/2697))
- Bump vue-i18n from 11.4.8 to 11.4.10 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2701](https://github.com/music-assistant/frontend/pull/2701))
- Bump pnpm/action-setup from 6.0.9 to 6.1.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2699](https://github.com/music-assistant/frontend/pull/2699))
- Bump @internationalized/date from 3.12.3 to 3.12.4 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2705](https://github.com/music-assistant/frontend/pull/2705))
- Bump swiper from 14.1.0 to 14.2.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2700](https://github.com/music-assistant/frontend/pull/2700))
- Improve accessible names for icon controls (by @teancom in [#2569](https://github.com/music-assistant/frontend/pull/2569))
- Link to the audio analysis status page from the providers tab (by @OzGav in [#2708](https://github.com/music-assistant/frontend/pull/2708))
- Drop the plugin logo on built-in discover rows (by @marcelveldt in [#2719](https://github.com/music-assistant/frontend/pull/2719))
- Ask before removing a music source from the list (by @marcelveldt in [#2738](https://github.com/music-assistant/frontend/pull/2738))
- Welcome new household members with their own onboarding (by @marcelveldt in [#2750](https://github.com/music-assistant/frontend/pull/2750))
- Clearer sources and layout on the artist page (by @stvncode in [#2758](https://github.com/music-assistant/frontend/pull/2758))
- Gray accents on the now playing screen (by @MarvinSchenkel in [#2762](https://github.com/music-assistant/frontend/pull/2762))
- Give the add-provider dialog more room (by @marcelveldt in [#2788](https://github.com/music-assistant/frontend/pull/2788))
- Offer a short tour of the app after onboarding and from the profile menu (by @marcelveldt in [#2791](https://github.com/music-assistant/frontend/pull/2791))
- Tidy up the background tasks card view (by @marcelveldt in [#2795](https://github.com/music-assistant/frontend/pull/2795))
- Create the first admin account inside the setup wizard (by @marcelveldt in [#2799](https://github.com/music-assistant/frontend/pull/2799))
- Improve Player Group UX clarity (by @trisweb in [#2695](https://github.com/music-assistant/frontend/pull/2695))
- Share the remote access ID grouping (by @marcelveldt in [#2806](https://github.com/music-assistant/frontend/pull/2806))
- Show listeners a fitting AI Radio empty state (by @marcelveldt in [#2810](https://github.com/music-assistant/frontend/pull/2810))
- Stop the add-provider dialog fetching while hidden (by @marcelveldt in [#2822](https://github.com/music-assistant/frontend/pull/2822))
- Finish de-Vuetifying the background tasks card (by @marcelveldt in [#2825](https://github.com/music-assistant/frontend/pull/2825))
- Fix icon sizes ignored inside buttons (by @marcelveldt in [#2826](https://github.com/music-assistant/frontend/pull/2826))
- Tidy up the redesigned artist page (by @marcelveldt in [#2802](https://github.com/music-assistant/frontend/pull/2802))
- Favorites are yours, and you can dislike (by @marcelveldt in [#2834](https://github.com/music-assistant/frontend/pull/2834))
- Unify and refine Discover shelf scrolling (by @trisweb in [#2693](https://github.com/music-assistant/frontend/pull/2693))
- Use Escape for back navigation (by @teancom in [#2850](https://github.com/music-assistant/frontend/pull/2850))
- Pick where your music lives: folder picker and Storage settings (by @marcelveldt in [#2860](https://github.com/music-assistant/frontend/pull/2860))
- Refresh artist and album page rows when the library changes (by @marcelveldt in [#2876](https://github.com/music-assistant/frontend/pull/2876))
- Show the album type in an artist's Appears on row (by @marcelveldt in [#2879](https://github.com/music-assistant/frontend/pull/2879))
- Ask before removing a custom ambient sound (by @marcelveldt in [#2886](https://github.com/music-assistant/frontend/pull/2886))
- Add Podcast episode detail page (by @OzGav in [#2619](https://github.com/music-assistant/frontend/pull/2619))
- Keep the onboarding wizard from covering a setup dialog (by @marcelveldt in [#2897](https://github.com/music-assistant/frontend/pull/2897))
- Add the missing SVG app icon (by @marcelveldt in [#2903](https://github.com/music-assistant/frontend/pull/2903))
- Add a cover-size slider to the grid views (by @stellar-aria in [#2830](https://github.com/music-assistant/frontend/pull/2830))
- Don't repeat the album year on every track of an album page (by @MarvinSchenkel in [#2924](https://github.com/music-assistant/frontend/pull/2924))
- Manage a music source from its own page (by @marcelveldt in [#2887](https://github.com/music-assistant/frontend/pull/2887))
- Remove unused fallback from remote album art loading (by @marcelveldt in [#2935](https://github.com/music-assistant/frontend/pull/2935))
- Show where a Local files source reads its music from (by @marcelveldt in [#2948](https://github.com/music-assistant/frontend/pull/2948))
- Let a DJ segment talk over the intro of the next song (by @jpittelkow in [#2828](https://github.com/music-assistant/frontend/pull/2828))
- Show settings save errors only once (by @marcelveldt in [#2958](https://github.com/music-assistant/frontend/pull/2958))
- Add seek back and forward buttons for audiobooks and podcasts (by @OzGav in [#2901](https://github.com/music-assistant/frontend/pull/2901))
- Show where the playing track was played from (by @marcelveldt in [#2975](https://github.com/music-assistant/frontend/pull/2975))
- Stop the listing search from flickering while it opens (by @stvncode in [#2983](https://github.com/music-assistant/frontend/pull/2983))
- Show larger album art over a softly blurred backdrop (by @stvncode in [#2997](https://github.com/music-assistant/frontend/pull/2997))
- Add space above the featured artists on the playlist page (by @stvncode in [#3005](https://github.com/music-assistant/frontend/pull/3005))
- Add space above the featured artists on the playlist page (by @stvncode in [#3005](https://github.com/music-assistant/frontend/pull/3005))
- Add server-side listings and typed playback sorting (by @dmoo500 in [#2998](https://github.com/music-assistant/frontend/pull/2998))
- Add folder rule to the smart playlist editor (by @DerGary in [#2970](https://github.com/music-assistant/frontend/pull/2970))
- Give collection pages the detail page hero (by @fmunkes in [#3016](https://github.com/music-assistant/frontend/pull/3016))
- Bump zod from 4.6.5 to 4.6.6 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3045](https://github.com/music-assistant/frontend/pull/3045))
- Avoid background refresh to clear the name field in MusicQuiz (by @TimoPtr in [#2944](https://github.com/music-assistant/frontend/pull/2944))
- Show song progress in radio stream when available (by @culmat in [#3042](https://github.com/music-assistant/frontend/pull/3042))
- Show library sort, view and filters in the title bar (by @stvncode in [#3065](https://github.com/music-assistant/frontend/pull/3065))
- Merge thumbs view compact into thumbs view (by @pierosavi in [#2926](https://github.com/music-assistant/frontend/pull/2926))
- Expose selected-player volume commands to the companion app (by @teancom in [#3066](https://github.com/music-assistant/frontend/pull/3066))
- Replace the Vuetify Container wrapper with plain elements (by @pierosavi in [#3073](https://github.com/music-assistant/frontend/pull/3073))
- Show the item type icon when there is no artwork (by @OzGav in [#3084](https://github.com/music-assistant/frontend/pull/3084))
- Remember the Discover statistics row period across reloads (by @OzGav in [#3102](https://github.com/music-assistant/frontend/pull/3102))
- Use the library sort and filter controls on album, playlist, podcast and radio pages (by @OzGav in [#3110](https://github.com/music-assistant/frontend/pull/3110))
- Show who maintains each integration (by @marcelveldt in [#3115](https://github.com/music-assistant/frontend/pull/3115))
- Play the Music Quiz on the device that shows it (by @marcelveldt in [#3124](https://github.com/music-assistant/frontend/pull/3124))
- Offer to move Spotify playback here when another player holds it (by @marcelveldt in [#3122](https://github.com/music-assistant/frontend/pull/3122))
- Minimize the fullscreen player when a search result is opened (by @pierosavi in [#3131](https://github.com/music-assistant/frontend/pull/3131))
- Show the played state of audiobook collections and keep their covers when filtered (by @fmunkes in [#3034](https://github.com/music-assistant/frontend/pull/3034))
- Show the played state of audiobook collections and keep their covers when filtered (by @fmunkes in [#3034](https://github.com/music-assistant/frontend/pull/3034))
- Add optional copy text button in setup dialog (by @afeldman1 in [#2710](https://github.com/music-assistant/frontend/pull/2710))
- Use one subtle hover effect for clickable settings cards (by @pierosavi in [#3117](https://github.com/music-assistant/frontend/pull/3117))
- Make first-time setup clearer (by @marcelveldt in [#3169](https://github.com/music-assistant/frontend/pull/3169))
- Recolour the visualizer from the artwork palette (by @jozefKruszynski in [#3172](https://github.com/music-assistant/frontend/pull/3172))
- Show a music service's albums on the artist page when your library has none (by @marcelveldt in [#3184](https://github.com/music-assistant/frontend/pull/3184))
- Make setup wizard controls easier to reach (by @marcelveldt in [#3182](https://github.com/music-assistant/frontend/pull/3182))
- Marketplace: the same cards on every tab (by @marcelveldt in [#3190](https://github.com/music-assistant/frontend/pull/3190))
- Add a volume control for Music Quiz players in Remote mode (by @abb848 in [#2943](https://github.com/music-assistant/frontend/pull/2943))
- Show why a provider is suggested in the Marketplace lists, and list those first (by @marcelveldt in [#3200](https://github.com/music-assistant/frontend/pull/3200))
- Merge two players into one, or split an output off as its own player (by @marcelveldt in [#3228](https://github.com/music-assistant/frontend/pull/3228))
- System becomes a hub, with all log levels on Diagnostics (by @marcelveldt in [#3231](https://github.com/music-assistant/frontend/pull/3231))
- Redesign the setup wizard layout (by @marcelveldt in [#3280](https://github.com/music-assistant/frontend/pull/3280))
- Add share links for tracks, albums and artists (by @dmoo500 in [#3040](https://github.com/music-assistant/frontend/pull/3040))
- Find live sources by name in search (by @marcelveldt in [#3297](https://github.com/music-assistant/frontend/pull/3297))
- Search only when you press Enter in party, quiz and smart playlist search (by @marcelveldt in [#3302](https://github.com/music-assistant/frontend/pull/3302))
- Show where a live source comes from when it has no player (by @marcelveldt in [#3301](https://github.com/music-assistant/frontend/pull/3301))
- Leave the player out of the Live sources header (by @marcelveldt in [#3328](https://github.com/music-assistant/frontend/pull/3328))
- Move what clicking or playing an item does to its own Tap & play settings page (by @marcelveldt in [#3356](https://github.com/music-assistant/frontend/pull/3356))
- Playback quality: friendly names in the audio chain (by @marcelveldt in [#3368](https://github.com/music-assistant/frontend/pull/3368))
- Playback quality: a shorter format line in the audio chain (by @marcelveldt in [#3371](https://github.com/music-assistant/frontend/pull/3371))
- Pick the right plural form in background task schedule labels (by @OzGav in [#3372](https://github.com/music-assistant/frontend/pull/3372))
- Add a troubleshooter for playback problems to a player's settings (by @marcelveldt in [#3389](https://github.com/music-assistant/frontend/pull/3389))
- Show the crossfade button as unavailable when the player can not crossfade (by @marcelveldt in [#3404](https://github.com/music-assistant/frontend/pull/3404))
- Show long player names as far as they fit (by @stvncode in [#3486](https://github.com/music-assistant/frontend/pull/3486))
- Show the running Music Quiz game's settings from the Settings button (by @stvncode in [#3551](https://github.com/music-assistant/frontend/pull/3551))
- Help new users fill an empty library page (by @marcelveldt in [#3561](https://github.com/music-assistant/frontend/pull/3561))
- Choose in your profile what clicking an item does (by @marcelveldt in [#3566](https://github.com/music-assistant/frontend/pull/3566))
- Warn Guess the Song players to send their guess before time runs out (by @stvncode in [#3583](https://github.com/music-assistant/frontend/pull/3583))
- Show the log levels and Play & queue settings in columns on wide screens (by @OzGav in [#3602](https://github.com/music-assistant/frontend/pull/3602))
- Remove sidebar shortcuts to deleted items (by @MarvinSchenkel in [#3611](https://github.com/music-assistant/frontend/pull/3611))
- Use Discover's scroll rows for the marketplace suggestions (by @pierosavi in [#3606](https://github.com/music-assistant/frontend/pull/3606))
- Keep menus above the player bar (by @marcelveldt in [#3618](https://github.com/music-assistant/frontend/pull/3618))
- Show the sources of playlist tracks as an optional column (by @marcelveldt in [#3619](https://github.com/music-assistant/frontend/pull/3619))
- Show Autoplay tracks in their own section below the queue (by @marcelveldt in [#3621](https://github.com/music-assistant/frontend/pull/3621))
- Show what's new in a community provider update (by @marcelveldt in [#3633](https://github.com/music-assistant/frontend/pull/3633))
- Show what's new in the Marketplace details of a community provider (by @marcelveldt in [#3638](https://github.com/music-assistant/frontend/pull/3638))
- Stop the Music Quiz setup summary values competing with the Change buttons (by @stvncode in [#3649](https://github.com/music-assistant/frontend/pull/3649))
- Show discography releases your music services have in colour (by @marcelveldt in [#3628](https://github.com/music-assistant/frontend/pull/3628))
- Redesign the Music Quiz TV dashboard (by @stvncode in [#3654](https://github.com/music-assistant/frontend/pull/3654))

### Other Changes

- Revert "Pair Sendspin players on the Home Assistant host with their local token" (by @chrisuthe in #7370)
- Fix the Home Assistant player test that broke dev (by @marcelveldt in #7473)

### 🧰 Maintenance and dependency bumps

<details>
<summary>141 changes</summary>

- Prevent accidental stable auto-release while a release candidate is pending (by @MarvinSchenkel in #6047)
- Record why Spotify audiobook chapters cannot be fed ahead (by @marcelveldt in #6069)
- Fake Sendspin devices for testing the pairing screens (by @marcelveldt in #6085)
- Add cross-repo frontend awareness to the review instructions (by @chrisuthe in #6091)
- Add shared-models awareness to the cross-repo review instructions (by @chrisuthe in #6092)
- Send issues opened on the server repo to the support repo (by @marcelveldt in #6094)
- Add a PR-description-quality review check (by @chrisuthe in #6100)
- Ask about migrations when a change touches stored data (by @MarvinSchenkel in #6120)
- Yandex Station: remove the unused CSRF request path (by @MarvinSchenkel in #6125)
- Revoking all tokens for a user now disconnects every one of them (by @marcelveldt in #6133)
- Deleting a user now cleans up everything tied to it (by @marcelveldt in #6134)
- Simplify how websocket sessions are disconnected (by @marcelveldt in #6135)
- Finish the websocket session cleanup started in #6135 (by @marcelveldt in #6136)
- Refine the schema-bump and PR-description review instructions (by @chrisuthe in #6149)
- Move most webserver settings behind the advanced toggle (by @OzGav in #6168)
- One place to check whether Spotify is set up for Soloist (by @marcelveldt in #6175)
- Log Smart Fades ordering outcome at verbose level (by @MarvinSchenkel in #6186)
- Add critical-review-gate workflow to draft PRs with critical findings (by @chrisuthe in #6191)
- Stop flagging valid Python 3.14 syntax (PEP 758) in reviews (by @chrisuthe in #6193)
- Various code improvements and tests for BBC Sounds (by @kieranhogg in #6194)
- Switch critical-review gate to a scheduled poller (by @chrisuthe in #6201)
- Keep changes that did not ship out of the release notes (by @MarvinSchenkel in #6216)
- Remove settings migrations that were due to go after 2.9 (by @OzGav in #6221)
- Remove f-strings from logging calls in BBC Sounds provider (by @kieranhogg in #6226)
- Encode FLAC in the block size that is cheaper on both ends (by @marcelveldt in #6239)
- Fix an outdated docstring in the PulseAudio capture helper (by @marcelveldt in #6259)
- Expose the settings save as an awaitable (by @marcelveldt in #6262)
- Remove unused volume curve code from the PulseAudio capture helper (by @marcelveldt in #6263)
- Remove unused PulseAudio server discovery from the capture helper (by @marcelveldt in #6264)
- Document how to enable asyncio debug mode when running the server locally (by @marcelveldt in #6274)
- Refuse making a user a guest while it owns music sources (by @marcelveldt in #6282)
- Bring back the VS Code launch configuration (by @marcelveldt in #6283)
- Hand playback reports to scrobbler plugins through a plugin hook (by @marcelveldt in #6286)
- Pace the universal group stream like the flow stream (by @marcelveldt in #6288)
- Show the real reason when a music source action is refused (by @marcelveldt in #6290)
- Log what Sonos speakers ask the cloud queue for at debug level (by @marcelveldt in #6291)
- Refuse music source access that nobody could use (by @marcelveldt in #6300)
- Give the playlist owner refusal its own message and drop 'household' wording (by @marcelveldt in #6315)
- Remove the Squeezelite runtime patch for live stream buffering (by @marcelveldt in #6317)
- Test that removing a playlist from the library checks its owner (by @marcelveldt in #6322)
- Let members edit their own playlists (by @marcelveldt in #6323)
- Fetch Music Assistant playlists fresh when adding them to the library (by @marcelveldt in #6328)
- Skip the traceback when a scanned file is unreadable (by @balloob in #6331)
- Name the tasks created by mass.create_task (by @balloob in #6334)
- Validate a builtin playlist id before using it as a file name (by @marcelveldt in #6338)
- Fix auto-merge getting stuck on dependency updates that need a newer Python (by @MarvinSchenkel in #6339)
- Fix streams tests leaking a raised log level into other tests (by @marcelveldt in #6344)
- Show child process counts in the diagnostics dump (by @marcelveldt in #6346)
- Prevent moving a music source owner to a role that can't manage sources (by @marcelveldt in #6349)
- Only allow remote URLs in the built-in provider (by @marcelveldt in #6350)
- Reliably stop the crossfade mixer when a crossfade is interrupted (by @marcelveldt in #6352)
- Add tests for Home Assistant ingress sign-in (by @marcelveldt in #6367)
- Announce a loaded provider only after its commands are registered (by @marcelveldt in #6375)
- Add support for authors/ narrators as artists and collections to the test provider (by @fmunkes in #6396)
- Improve Sonos cloud-queue debug logging (by @marcelveldt in #6414)
- Update the provider manifest table in the developer docs (by @marcelveldt in #6415)
- Tidy up the Spotify Connect soloist backend check (by @marcelveldt in #6428)
- Add dark and monochrome icon variants for providers, audit and correct others (resolves backlog #158) (by @mnestrud in #6434)
- Add test coverage for Ingress username-match sign-in (by @marcelveldt in #6437)
- Deduplicate the streams controller test setup helper (by @marcelveldt in #6442)
- Dedupe virtual-player cleanup retry loops (by @marcelveldt in #6460)
- Request Copilot review only after CI passes (by @chrisuthe in #6462)
- Deduplicate webserver test scaffolding (by @marcelveldt in #6464)
- Tidy the native AirPlay start path after the spawn lock (by @marcelveldt in #6472)
- Add MusicBrainz identity lookups and provider link helpers (by @marcelveldt in #6481)
- Split Sonos cloud queue handling into its own module (by @marcelveldt in #6495)
- Keep provider mappings with their library item on multi-account services (by @marcelveldt in #6515)
- Fold Tidal's stream-time quality update into the shared backfill (by @marcelveldt in #6517)
- Keep runtime state of core modules when saving their settings (by @marcelveldt in #6519)
- Mark discography albums that are not in your library as not playable (by @marcelveldt in #6520)
- Tell Copilot the frontend ships in lockstep with the server (by @marcelveldt in #6523)
- Name the tasks whose coroutine does not identify them (by @balloob in #6526)
- Ungroup a powered-off sync leader only once (by @marcelveldt in #6531)
- Build the coroutine before handing it to create_task (by @balloob in #6533)
- Remove a leftover no-op in core settings save (by @marcelveldt in #6534)
- Use one rule to find which player owns a group's playback (by @marcelveldt in #6540)
- Favorites from the Home Assistant button go to the listening user (by @marcelveldt in #6543)
- Let Music Assistant discover its storage locations (by @marcelveldt in #6546)
- Add network shares from the Storage settings (by @marcelveldt in #6547)
- Show what uses a storage location and why one is unavailable (by @marcelveldt in #6553)
- Fix a test that failed at random after a library sync (by @marcelveldt in #6558)
- Allow adding a mounted drive or share as a storage folder (by @marcelveldt in #6559)
- Show which music sources read a storage location (by @marcelveldt in #6564)
- Connect network shares at the start of the Home Assistant app (by @marcelveldt in #6565)
- Keep source names up to date when a source is added or removed (by @marcelveldt in #6571)
- Consolidate how provider links are copied to other accounts of the same service (by @marcelveldt in #6574)
- Simplify clearing the artist cache of converted SMB/NFS sources (by @marcelveldt in #6580)
- Fix missing Local files tracks in folders named like the source folder (by @marcelveldt in #6581)
- Fetch Spotify liked songs only once (by @marcelveldt in #6585)
- Remove unused playlist collage code (by @marcelveldt in #6586)
- Send dependency bump PRs through the merge queue (by @MarvinSchenkel in #6594)
- Fix setup flow tests missing the streams controller (by @MarvinSchenkel in #6599)
- Spotify: pick up every playlist edit, including reordering (by @marcelveldt in #6601)
- Make web requests work from the very start of the server (by @marcelveldt in #6602)
- Retry metadata sooner after a metadata service failed for a moment (by @marcelveldt in #6604)
- Reset the queue's next item when the queue is cleared (by @marcelveldt in #6614)
- Remove two unused helpers (by @marcelveldt in #6616)
- Spotify: resume audiobooks where you left off in the Spotify app (by @marcelveldt in #6621)
- Remove leftover playlist collage images (by @marcelveldt in #6622)
- Pick up playlist renames and cover changes from music services (by @marcelveldt in #6623)
- Test that library favorites follow the impersonated user (by @marcelveldt in #6627)
- Clean up leftover background calls in player controller tests (by @marcelveldt in #6628)
- Retry Genius lyrics sooner after a temporary failure (by @marcelveldt in #6631)
- Fix flaky managed pool materialization test (by @marcelveldt in #6634)
- Fix a misleading comment about playlist artwork (by @marcelveldt in #6640)
- Make the backport workflow reliable under the merge queue (by @MarvinSchenkel in #6646)
- Remove unused MusicBrainz ISRC lookup (by @marcelveldt in #6648)
- Hide stored hashes from the token and login provider lists (by @marcelveldt in #6649)
- Refuse disabled accounts when signing in through Home Assistant (by @marcelveldt in #6651)
- Add documentation link to Rainy Mood manifest (by @OzGav in #6652)
- Tell a disabled user their account is disabled at login (by @marcelveldt in #6654)
- Clean up the connection when signing in through Home Assistant fails (by @marcelveldt in #6655)
- Show a clear error when the guest account is disabled (by @marcelveldt in #6656)
- Share the Home Assistant sign-in code between Ingress and the HA login (by @marcelveldt in #6657)
- Move Local files tests next to the provider they test (by @marcelveldt in #6662)
- Share one test fixture for system folder exclusion (by @marcelveldt in #6663)
- Fix stuck frontend/models update PRs in auto-merge (by @marcelveldt in #6665)
- Move the media methods shared by provider types into capability mixins (by @marcelveldt in #6667)
- Show a clear error when a username is already in use (by @marcelveldt in #6668)
- Keep Spotify podcast episodes playable during a rate limit (by @marcelveldt in #6669)
- Check usernames when renaming a user (by @marcelveldt in #6671)
- Only allow releases to be started from the dev branch (by @marcelveldt in #6673)
- Harden password login timing (by @marcelveldt in #6678)
- Make the volume normalization choices translatable (by @OzGav in #6685)
- Teach the review how data migrations are handled here (by @chrisuthe in #6733)
- Fix the critical-review gate never converting a PR to draft (by @chrisuthe in #6734)
- Stop asking for an API schema bump where no client can gate on it (by @chrisuthe in #6735)
- Widen the critical-review gate's window to two hours (by @chrisuthe in #6736)
- Verify the FFmpeg and Snapcast downloads in the base image (by @MarvinSchenkel in #6750)
- Keep audio flowing while a crossfade waits for the next track's source (by @marcelveldt in #6783)
- Remove duplicate mixer stand-ins from the realtime source tests (by @marcelveldt in #6785)
- Bring the webserver auth README in line with the code (by @marcelveldt in #6786)
- Clean up unused code in the login callback page (by @marcelveldt in #6793)
- Stop saving the album cover into a track's own images (by @marcelveldt in #6794)
- Choose a track's stream source with one deterministic ranking (by @marcelveldt in #6804)
- Keep GITHUB_TOKEN out of the PyPI download step in auto-merge (by @chrisuthe in #6811)
- Run CI tests in our own base image and split them over parallel jobs (by @marcelveldt in #6814)
- Tell the settings page which storage location a Local files source uses (by @marcelveldt in #6816)
- Stop re-reading every podcast episode on each Local files sync (by @marcelveldt in #6817)
- Remove an unused package from the base image (by @marcelveldt in #6820)
- Speed up CI test runs by using all runner CPUs (by @marcelveldt in #6824)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@ALERTua, @AirPlr, @BartoszKaszewczuk, @CDrummond, @Carunga, @CasperNaudts, @Cyanogenbot, @DButter, @DerGary, @EspenOst, @FSund, @Florin-Popescu, @G74v3Dw31137, @GoatsAndMonkeys, @JavanPoirier, @Kiranwin, @Kludgy4, @Kyzcreig, @LewisSmallwood, @MarvinSchenkel, @MizterB, @NasaGeek, @NeptuneHub, @OzGav, @PeterPablo, @ProjectProcrastinator, @Reznov6896, @RobinFrcd, @RyanAtTanagra, @Shi-553, @Simanias, @StartupBros, @StollD, @TimoPtr, @Tommatheussen, @Toverbal, @VerbalP, @Yagoor, @abb848, @acuntex, @afeldman1, @anatosun, @andriyor, @anthonws, @apophisnow, @arno0392, @arthurbre, @ashtonian, @axsuul, @balloob, @balloobbot, @bbauti, @bdunn44, @bollewolle, @caraar12345, @cateim, @chemelli74, @chicco-carone, @chrisuthe, @culmat, @danielrheinbay, @danijel1124, @digitalvir, @distante, @dmitryikh, @dmoo500, @dodog, @drawsmcgraw, @duanyudan86, @ecohash-co, @flagoworld, @fmunkes, @frankhommers, @genesispc, @glintin50, @hatharry, @igray, @imoamo72, @internationalized, @ivbeck, @iwismer, @jDmacD, @jdaberkow, @jerome-pouiller, @jetersen, @jgruber, @jonasbp2011, @jonesy827, @jordiboehme, @jozefKruszynski, @jpittelkow, @jpmenil, @justinladwig, @justinwoodland, @kalebakeits, @kees, @khers, @kieranhogg, @kneeyard126, @lawrence-jeff, @lcisconl, @leonkdk, @lucamartinetti, @m-a-r-k-e, @malkstar, @maprolim, @marcelveldt, @mariusdkm, @markjohnson303, @martinbuergi, @math625f, @maximmaxim345, @mcaulifn, @meiser79, @mikkelke, @mjcumming, @mnestrud, @muttleydosomething, @mwd102, @n-gras, @neqq3, @netmindz, @nyakaspeter, @pantsman0, @parski, @pcc0x, @phiychai, @pierosavi, @piushartmann, @remon1496, @robsonke, @rutj87, @ryanmac8, @scarrington76, @shadow38, @slukedev, @sonic1200, @sprocket-9, @stellar-aria, @stvncode, @sven-debug, @szsolt, @teancom, @tgorochowik, @theomega, @theravengroup, @thewillwilson, @tobernguyen, @tony-schellenberg, @trisweb, @trudenboy, @willowkap

---

_Some changes were omitted to fit these notes on the release. See the [full changelog](https://github.com/music-assistant/server/compare/2.10.16...2.11.0) for the complete list._

## 2.10.16
- Upstream Music Assistant server update to 2.10.16

### Upstream Release Notes
## ⚠️ Important Notes

This release fixes security issues in orjson, the JSON library Music Assistant uses, that were publicly disclosed today ([details](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)). Please update as soon as possible.

---

## 📦 Stable Release

_Changes since [2.10.15](https://github.com/music-assistant/server/releases/tag/2.10.15)_

### 🐛 Bugfixes

- Use the patched meteorjson fork in place of orjson (by @marcelveldt in #8883)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt

## 2.10.15
- Upstream Music Assistant server update to 2.10.15

### Upstream Release Notes
## ⚠️ Important Notes

This is the last patch release of 2.10! Version 2.11 lands on December 16th, and we're throwing a release party at 21:00 CET. Keep an eye on the socials to join.

---

## 📦 Stable Release

_Changes since [2.10.14](https://github.com/music-assistant/server/releases/tag/2.10.14)_

### 🐛 Bugfixes

- Keep a WiiM seek from jumping ahead by the previous stream's position (by @GoatsAndMonkeys in #7271)
- Give each self-titled album its own folder in Local files (by @OzGav in #8294)
- Fix WebDAV setup failing for a share served at the server root (by @OzGav in #8295)
- Turn Smart Fades off on systems below its recommended hardware (by @marcelveldt in #8369)
- Back off when refreshing the SoundCloud access token fails (by @MarvinSchenkel in #8434)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@GoatsAndMonkeys, @MarvinSchenkel, @OzGav, @marcelveldt

## 2.10.14
- Upstream Music Assistant server update to 2.10.14

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.13](https://github.com/music-assistant/server/releases/tag/2.10.13)_

### 🚀 Features and enhancements

- Sync uploaded YouTube Music music into the library (by @MarvinSchenkel in #8114)

### 🐛 Bugfixes

- Decode HTML entities in radio stream titles (by @zackwag in #7868)
- Stop an announcement to an AirPlay group from resuming the old queue (by @MarvinSchenkel in #7959)
- Sync Audible audiobooks that have no cover image (by @MarvinSchenkel in #7993)
- Keep HEOS groups in sync after the controller reconnects (by @MarvinSchenkel in #7994)
- Add a Bluesound player that doesn't answer at startup as unavailable (by @MarvinSchenkel in #7995)
- Keep adding Bluesound players when a stereo pair speaker has no presets (by @MarvinSchenkel in #7996)
- Don't create dashboard displays for Chromecast Audio and Home Mini speakers (by @MarvinSchenkel in #7997)
- Stop the queue when another device takes over Spotify playback (by @MarvinSchenkel in #8007)
- Keep a group playing when a play request on one of its speakers cannot start (by @marcelveldt in #8019)
- Keep Spotify Connect paused when a speaker reopens its stream (by @marcelveldt in #8049)
- Deezer: fix audiobooks stopping after the first chapter (by @jdaberkow in #8054)
- Fix missing last track when a CUE sheet lists one file per track (by @OzGav in #8057)
- Fix the AirPlay Receiver sometimes not starting or stopping playback (by @marcelveldt in #8065)
- MusicCast: don't show the previous track's info while on an input like TV (by @fmunkes in #8067)
- Fix Sendspin player takeover for legacy clients with a lowercase MAC id (by @MarvinSchenkel in #8073)
- Fix Apple Music start delay that grows with track length (by @MarvinSchenkel in #8099)
- Check a radio station again after its address could not be reached (by @OzGav in #8100)
- Fix playback stopping when the next track changes right after a track starts (by @maximmaxim345 in #8101)
- Stop an AirPlay play echo during group setup from resuming the old queue (by @MarvinSchenkel in #8103)
- Let Cast speakers in a Sendspin group play short sounds from the start (by @marcelveldt in #8119)
- Fix Spotify Connect hanging after a stop with go-librespot (by @marcelveldt in #8127)
- Fix Spotify Connect staying silent when playback starts outside the Spotify app (by @marcelveldt in #8129)
- Keep syncing YouTube Music tracks when an upload can't be resolved (by @chrisuthe in #8130)
- Keep yt-dlp up to date for YouTube Music (by @MarvinSchenkel in #8137)
- Fix short audio gaps in live inputs when the server briefly stalls (by @MarvinSchenkel in #8138)
- Keep WiiM and Bose SoundTouch speakers at their own volume when AirPlay starts (by @marcelveldt in #8176)
- Bump `aiosendspin` to 11.0.0 to fix silent line-in from idle Sendspin devices (by @maximmaxim345 in #8184)
- Play podcast episodes from Spotify playlists instead of failing on them as tracks (by @joepadmiraal in #8188)

### 🧰 Maintenance and dependency bumps

- Keep the control connection to HomePods and Apple TVs open (by @marcelveldt in #8145)
- Remove CodSpeed benchmarks (by @MarvinSchenkel in #8146)
- Update airplay-cli to v0.5.19 (by @musicassistant-bot[bot] in #8200)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @chrisuthe, @fmunkes, @jdaberkow, @joepadmiraal, @marcelveldt, @maximmaxim345, @zackwag

## 2.10.13
- Upstream Music Assistant server update to 2.10.13

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.12](https://github.com/music-assistant/server/releases/tag/2.10.12)_

### 🚀 Features and enhancements

- Explain in the log why the Sendspin Cast bridge is skipped for unsupported devices (by @MarvinSchenkel in #7775)

### 🐛 Bugfixes

- Fix AirPlay 1 speakers staying silent after a live input restarts (by @devon3000 in #6819)
- Keep album artwork on AirPlay when the next track shares the cover (by @MarvinSchenkel in #6912)
- Close the first-time setup 15 minutes after the server starts (by @chrisuthe in #7410)
- Fix ARD Sounds account login and sync subscriptions and progress (by @meiser79 in #7645)
- Fix removing several players from a Squeezelite group at once (by @marcelveldt in #7666)
- Keep the album cover on an Apple TV across tracks of the same album (airplay-cli v0.5.14) (by @musicassistant-bot[bot] in #7699)
- Reset repeat mode when entering dynamic mode (by @willowkap in #7754)
- Harden return URL validation and handle IdP errors at the auth callback (by @apophisnow in #7759)
- Accept ReplayGain gain tags without a space before dB (by @OzGav in #7767)
- Play gPodder and iTunes Podcasts episodes whose guid and stream url contain a space (by @fmunkes in #7768)
- Start fully played podcast episodes and audiobooks from the beginning (by @MarvinSchenkel in #7772)
- Fix tracks greyed out in a saved playlist when users share a provider type (by @MarvinSchenkel in #7774)
- Fix hi-res playback failing on gen 1 HEOS speakers (by @MarvinSchenkel in #7776)
- Delete only playlist art inside the provider's images folder (by @MarvinSchenkel in #7781)
- Fix Snapcast restoring a missing 'default' stream after an announcement (by @MarvinSchenkel in #7784)
- Fix sign-in being blocked by Cloudflare for Tailscale and CGNAT addresses (by @MarvinSchenkel in #7791)
- Don't quit Cast sessions that Music Assistant didn't start (by @benjamin-m-holden in #7811)
- Fix Smart Fades not recovering when its model download fails (by @OzGav in #7823)
- Ask to save the SSL certificate and key before Verify (by @MarvinSchenkel in #7832)
- Keep a muted WiiM speaker muted when its volume changes (by @MarvinSchenkel in #7834)
- Keep DLNA players available after a failed event subscription renewal (by @MarvinSchenkel in #7846)
- Fix the album cover on an Apple TV, Shairport Sync pause and seek, and HomePod group drift (airplay-cli v0.5.15) (by @musicassistant-bot[bot] in #7850)
- Hide provider tokens in the failed image fetch warning (by @MarvinSchenkel in #7855)
- Restart playback where it was when a speaker loses its stream connection (by @marcelveldt in #7878)
- Keep the queue on the new track after Next while the player still reports the old stream (by @MarvinSchenkel in #7955)
- Keep the duplicate album check from freezing a library with many same-title albums (by @MarvinSchenkel in #7956)
- Show a connection error instead of "no libraries" when Plex setup cannot reach the server (by @MarvinSchenkel in #7957)

### 🎨 Frontend Changes

- Fix the volume slider ignoring the mouse on touchscreen PCs (by @MarvinSchenkel in [#3242](https://github.com/music-assistant/frontend/pull/3242))

### Other Changes

- Use MP3 by default for most Google Cast speakers to prevent dropouts (by @marcelveldt in #8014)
- Show at most 100 releases of an artist on a music service (by @marcelveldt in #8018)

### 🧰 Maintenance and dependency bumps

- Stop repeated AirPlay Docker address warnings in the log (by @OzGav in #7829)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @apophisnow, @benjamin-m-holden, @chrisuthe, @devon3000, @fmunkes, @marcelveldt, @meiser79, @willowkap

## 2.10.12
- Upstream Music Assistant server update to 2.10.12

### Upstream Release Notes
## 📦 Stable Release

**Why this extra release?** Music Assistant was sending more requests to music services than needed, which made playback slow or unreliable, with Spotify in particular. This release brings those requests back down. It also fixes several AirPlay problems: pairing on OS 27.2 and silent HomePod mini 2 and Shairport Sync speakers. Updating is recommended for everyone who uses Spotify or AirPlay.

_Changes since [2.10.11](https://github.com/music-assistant/server/releases/tag/2.10.11)_

### 🐛 Bugfixes

- Reject control characters in concat file lists (by @chrisuthe in #7412)
- Strip control characters from AirPlay now-playing metadata (by @chrisuthe in #7413)
- Fix AirPlay group members drifting apart after a corrected cold start (by @cTopher in #7503)
- Bound ffprobe/ffmpeg tag probes with a timeout (by @OzGav in #7584)
- Keep playback within the request limits of music services (by @marcelveldt in #7599)
- Give up on a play request that takes longer than a minute (by @marcelveldt in #7601)
- Stop artists from fetching their whole catalogue when played or opened (by @marcelveldt in #7602)
- Fix silent HomePod mini 2 and failing AirPlay group starts (airplay-cli v0.5.10) (by @musicassistant-bot[bot] in #7615)
- Fix AirPlay pairing with Apple TV and HomeView on OS 27.2 (by @marcelveldt in #7632)
- Fix AirPlay pairing on OS 27.2 and show HomePod controls in the Home app (airplay-cli v0.5.11) (by @musicassistant-bot[bot] in #7633)
- Fix silent AirPlay 2 playback on Shairport Sync receivers (by @marcelveldt in #7662)
- Fix silent Shairport Sync speakers after the first AirPlay 2 stream (airplay-cli v0.5.12) (by @musicassistant-bot[bot] in #7668)

### 🎨 Frontend Changes

- Show an artist's top tracks on the party guest page when the service lists no artist tracks (by @marcelveldt in [#3168](https://github.com/music-assistant/frontend/pull/3168))

### 🧰 Maintenance and dependency bumps

- Stop playback from requesting music services that asked us to wait (by @marcelveldt in #7600)
- Stop a whole library folder from being played in one go (by @marcelveldt in #7604)
- Fix music files failing to import while the server is busy (by @marcelveldt in #7660)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @cTopher, @chrisuthe, @marcelveldt


## 2.10.11
- Upstream Music Assistant server update to 2.10.11

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.9](https://github.com/music-assistant/server/releases/tag/2.10.9)_

### 🚀 Features and enhancements

- Allow multiple Pocket Casts instances (by @OzGav in #7328)
- Subsonic setup refactor (by @khers in #7456)
- Make Subsonic provider use the last modified bookmark date (by @khers in #7536)

### 🐛 Bugfixes

- Keep the last Squeezelite volume when its cache entry expires (by @thelad-dev in #6944)
- Fix Home Assistant player updates failing on non-text media_content_id (by @MarvinSchenkel in #7152)
- Fix Bluesound multi-zone players missing on routed networks (by @MarvinSchenkel in #7159)
- Fix a speaker group staying silent after its leader drops offline (by @marcelveldt in #7320)
- Fix Apple TV pairing not working (by @cleverer in #7352)
- Re-form a speaker group faster and keep the next track ready when its leader drops (by @marcelveldt in #7356)
- Fix Sendspin output staying unavailable on some AirPlay and Cast speakers (by @maximmaxim345 in #7357)
- Keep a playing group on Sendspin when a Sendspin speaker joins (by @maximmaxim345 in #7358)
- Start at 0:00 when seeking to the start of an audiobook or episode (by @fmunkes in #7363)
- Add Legacy Auth option to subsonic setup flow (by @khers in #7439)
- Fix Sendspin group going silent after a leader switch with a visualizer member (by @MarvinSchenkel in #7461)
- Fix ARD Sounds search failing when a show or station has no social media links (by @OzGav in #7496)
- Prevent clipping when volume normalization raises a quiet track (by @marcelveldt in #7538)
- Stop Cast speakers replaying earlier tracks at the end of a queue (by @marcelveldt in #7549)
- Stop the end of a queue being cut off on Cast and Bluesound speakers (by @marcelveldt in #7550)
- Fix Cast speakers dropping out during longer playback (by @marcelveldt in #7568)
- Tidal: name album artists and playlist owners in search results (by @jozefKruszynski in #7585)

### 🧰 Maintenance and dependency bumps

- Bump CodSpeedHQ/action from 5.6.0 to 5.6.3 (by @dependabot[bot] in #7411)
- Install the frontend from its GitHub release instead of PyPI (by @marcelveldt in #7434)
- Complete onboarding when the setup wizard finishes, not when the first provider is added (by @marcelveldt in #7509)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @cleverer, @fmunkes, @jozefKruszynski, @khers, @marcelveldt, @maximmaxim345, @thelad-dev

## 2.10.9
- Upstream Music Assistant server update to 2.10.9

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.8](https://github.com/music-assistant/server/releases/tag/2.10.8)_

### 🚀 Features and enhancements

- Auto pair Sendspin clients through Home Assistant (by @arturpragacz in #7181)

### 🐛 Bugfixes

- Don't fail HEOS setup when one device's inputs can't be browsed (by @OzGav in #7114)
- Keep a track's length after its queue moves to another player (by @Simanias in #7136)
- Keep a Universal Player's id when a stale native player claims its protocol (by @MarvinSchenkel in #7156)
- Stop pushing metadata to legacy AirPlay receivers that advertise none (by @OzGav in #7168)
- Report no song position for a stream that gives its song's duration but no position (by @culmat in #7187)
- Show the station image when a Live365 station has no track cover (by @OzGav in #7188)
- Chromecast: offer a cast app the controls it can take (by @Simanias in #7196)
- Skip sonic analysis for audiobooks, podcasts and radio (by @OzGav in #7199)
- Fix Qobuz performer names, paging and artists known only by name (by @OzGav in #7211)
- Fix adding library audiobooks to builtin playlists (by @fmunkes in #7241)
- Fix Spotify on Soloist stopping the queue at the end of every track (by @MarvinSchenkel in #7244)
- Pick the Cast HTTP profile default per receiver model (by @MarvinSchenkel in #7245)
- Fix disconnected players showing as available and playing (by @MarvinSchenkel in #7249)
- Fix Snapcast queue not advancing to the next track (by @MarvinSchenkel in #7250)
- Fix Snapcast skipping music during an announcement (by @MarvinSchenkel in #7252)
- Fix Snapcast cutting off the end of short announcements (by @MarvinSchenkel in #7253)
- Fix Snapcast playing old audio when replaying after a stop (by @MarvinSchenkel in #7254)
- Fix a restarted Squeezelite group member staying silent (by @MarvinSchenkel in #7264)
- Stop showing a disconnected player's queue as playing (by @MarvinSchenkel in #7265)
- Fix WiiM position not updating for up to 30 s after playback starts (by @MarvinSchenkel in #7266)
- Fix Snapcast playing the old track for seconds after next (by @MarvinSchenkel in #7269)
- Fix Snapcast elapsed time after a native announcement (by @MarvinSchenkel in #7275)
- Fix Squeezelite group skipping the playing track after an announcement on a member (by @MarvinSchenkel in #7276)
- Fix resume restarting the track after a longer pause on players without native pause (by @MarvinSchenkel in #7277)
- Fix squeezelite position jumping ahead after resume or seek (by @MarvinSchenkel in #7280)
- Stop the Snapcast queue when its player goes unavailable (by @MarvinSchenkel in #7284)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @Simanias, @arturpragacz, @culmat, @fmunkes

## 2.10.8
- Upstream Music Assistant server update to 2.10.8

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.7](https://github.com/music-assistant/server/releases/tag/2.10.7)_

### 🐛 Bugfixes

- Release sync group members when an idle group dissolves (by @smellybellyy in #7008)
- Keep the queue position when a stopped player reports a new position (by @MarvinSchenkel in #7022)
- Fix QueueEmpty error when ungrouping a group leader with DSP enabled (by @MarvinSchenkel in #7035)
- Fix DSD in WavPack failing analysis due to wrong PCM size (by @MarvinSchenkel in #7041)
- Launch the Sendspin Cast app before the stream starts (by @Simanias in #7074)
- Limit Tidal to one concurrent stream per account (by @jozefKruszynski in #7082)
- Only count album artists of albums in the library (by @OzGav in #7088)
- Fix track numbers on multi-disc Tidal albums (by @OzGav in #7090)
- Fix Genius returning lyrics of the wrong song (by @MarvinSchenkel in #7094)
- Fix featured artists showing as album artists for Emby (by @MarvinSchenkel in #7095)
- Fix autoplay queueing the same tracks repeatedly (by @MarvinSchenkel in #7096)
- Keep the Spotify account when reconfiguring during a rate limit (by @MarvinSchenkel in #7098)
- Report playlist items that could not be added (by @MarvinSchenkel in #7099)
- Keep AirPlay receivers that share one IP on their own Universal Player (by @MarvinSchenkel in #7100)
- Fix local files album artist fallback for album folders in the share root (by @MarvinSchenkel in #7102)
- Bump `aiosendspin` to 10.2.1 to fix Opus stutter on ESP32 ESPHome speakers (by @maximmaxim345 in #7105)
- Keep a provider's progress sync on its own account (by @fmunkes in #7106)
- Pausing Spotify on the Soloist engine from the Spotify app no longer skips the track (by @MarvinSchenkel in #7117)
- Fix ARD Audiothek account login (by @MarvinSchenkel in #7118)
- Fix newer Google Cast speakers stopping after about 24 MiB (by @MarvinSchenkel in #7120)
- Start a transferred queue at the source's position (by @mnestrud in #7123)
- Fix Home Assistant plugin not recovering after a setup timeout (by @MarvinSchenkel in #7131)
- Fix flow streams holding back FLAC audio on quiet passages (by @MarvinSchenkel in #7132)
- Fix web players showing up in Home Assistant while not exposed (by @MarvinSchenkel in #7145)
- Keep a WiiM seek from moving the queue to the end of the item (by @MarvinSchenkel in #7149)
- Fix YouTube Music album links without a playlist ID (by @jetersen in #7158)
- Fix Apple Music failing to load with an expired stored app token (by @MarvinSchenkel in #7165)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @Simanias, @fmunkes, @jetersen, @jozefKruszynski, @maximmaxim345, @mnestrud, @smellybellyy

## 2.10.7
- Upstream Music Assistant server update to 2.10.7

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.6](https://github.com/music-assistant/server/releases/tag/2.10.6)_

### 🚀 Features and enhancements

- List Sendspin line-ins on their own player (by @maximmaxim345 in #7059)

### 🐛 Bugfixes

- Fix DLNA player showing up twice when the device advertises a relative presentation URL (by @MarvinSchenkel in #6597)
- Fix Spotify playlists missing from large libraries (by @MarvinSchenkel in #6613)
- Stop Plex Connect from logging unrelated items in the Plex history (by @MarvinSchenkel in #6705)
- Fix play doing nothing after the queue's current track was replaced (by @marcelveldt in #6796)
- Fix play reporting an empty queue when its position is past the last track (by @marcelveldt in #6800)
- Use the External URL for party and quiz QR codes (by @marcelveldt in #6812)
- Stop instead of pause while Music Assistant streams to a Bose SoundTouch speaker (by @fmunkes in #6821)
- Fix Home Assistant sign-in through the External URL or Remote Access (by @marcelveldt in #6826)
- Sonos: allow 24-bit playback on Play:1 and Connect (Gen 2) (by @orb9 in #6828)
- Show the podcast name as the artist for podcast episodes (by @OzGav in #6838)
- Stop Last.fm recommendations from re-searching music providers (by @Bazooper-blip in #6843)
- Stop Apple Music from sending item names to the API as ids (by @Bazooper-blip in #6844)
- Cut the Apple Music requests made per lookup and per Discover refresh (by @Bazooper-blip in #6845)
- Stop Apple Music from fetching the album again for its album tracks (by @Bazooper-blip in #6846)
- Fix Home Assistant sign-in from the mobile app through the External URL or Remote Access (by @marcelveldt in #6849)
- Fix MSX Bridge TVs going silent after the first track (by @marcelveldt in #6858)
- Release AirPlay speakers when a stream finishes instead of two minutes later (by @thatcoleyouknow in #6868)
- Push Sendspin progress when playback restarts on the same item (by @chrisuthe in #6900)
- Match play_media sort_by to the frontend's track sort (by @OzGav in #6906)
- Show the full episode description for podcast feeds (by @OzGav in #6908)
- Keep downloaded models in the Music Assistant cache dir (by @MarvinSchenkel in #6910)
- Show the custom Plex poster of a playlist instead of the generated grid (by @MarvinSchenkel in #6911)
- Report expired YouTube Music cookies instead of missing Premium (by @MarvinSchenkel in #6915)
- Fix the server running out of memory on large album covers (by @marcelveldt in #6919)
- Serve original-size JPEG artwork without re-encoding it (by @marcelveldt in #6920)
- Fix Sendspin players with DSP joining a group out of sync (by @maximmaxim345 in #6921)
- Fix Patreon podcast feeds blocked by a Cloudflare challenge (by @OzGav in #6922)
- Bump `aiosendspin` to 10.0.1 to fix audio gaps and sync drift (by @maximmaxim345 in #6923)
- Fix updated ESPHome Sendspin speakers reappearing as new players (by @maximmaxim345 in #6928)
- Fix a Spotify track stalling the queue when Soloist's sign-in fails (by @marcelveldt in #6930)
- Keep the queue going after an AI DJ clip (by @MarvinSchenkel in #6950)
- Fix a short dropout when a Sendspin player with DSP joins a group (by @maximmaxim345 in #6962)
- Fix more out-of-sync cases for Sendspin players with DSP (by @maximmaxim345 in #6965)
- Bump `aiosendspin` to 10.0.2 to fix slow reconnects of updated ESPHome speakers (by @maximmaxim345 in #6969)
- Fix AirPlay drifting out of sync with Sendspin players (by @maximmaxim345 in #6974)
- Soundcloud: play tracks only served as AAC (HLS) (by @BeeSouul in #6975)
- Skip album covers Tidal gives as artist pictures (by @OzGav in #6985)
- Sync the Apple Music library daily instead of every 12 hours (by @MarvinSchenkel in #6986)
- Cache the Apple Music song check of catalog-less library albums (by @MarvinSchenkel in #6987)
- Get Apple Music track sync relations from the library listing and count API requests (by @MarvinSchenkel in #6990)
- Fix YouTube Music podcast tasks failing on a podcast YouTube no longer serves (by @MarvinSchenkel in #6991)
- Reduce Apple Music rate limiting by sharing the catalog edge cache (by @MarvinSchenkel in #6992)
- Fix Apple Music asking to sign in again when the app token is rejected (by @MarvinSchenkel in #6995)
- Keep excluded genres off an item when the library syncs (by @OzGav in #7000)
- Let a universal player follow the name of its device (by @chrisuthe in #7010)
- Fix remote access retrying the signaling server every 10s when registration is refused (by @MarvinSchenkel in #7020)
- Name Sendspin inputs after their player (by @maximmaxim345 in #7023)
- Fix Sendspin pairing option missing after unpair (by @maximmaxim345 in #7027)
- Allow Sendspin sources to be used without pairing (by @maximmaxim345 in #7029)
- Keep the paused position in the Sendspin metadata (by @maximmaxim345 in #7030)
- Fix Sendspin progress jumping back to the track start (by @maximmaxim345 in #7033)
- Bump `aiosendspin` to 10.1.0 to fix Sendspin players disappearing with multiple servers (by @maximmaxim345 in #7034)
- Fail Sendspin over Cast at once when the receiver refuses the app (by @Simanias in #7037)
- Keep the Sonic Similarity index builds off the provider load path (by @chrisuthe in #7038)
- Stop a library reset from mixing up artist details (by @OzGav in #7052)
- Fix Tidal mixes missing beyond the first page of a module (by @jozefKruszynski in #7053)
- Resume Sendspin sources more reliably after a short network drop (by @maximmaxim345 in #7054)
- Fix Sendspin progress running ahead after pause and resume (by @maximmaxim345 in #7056)
- Allow playing a Sendspin input held by another server (by @maximmaxim345 in #7057)
- Fix a player showing the group's position after leaving it (by @maximmaxim345 in #7058)
- Allow setting up Sendspin devices with other servers on the network (by @maximmaxim345 in #7060)

### 🎨 Frontend Changes

- Hide Home Assistant sign-in on Remote Access without an External URL ([#2951](https://github.com/music-assistant/frontend/pull/2951))
- Keep sidebar shortcuts tidied up after a provider is removed ([#2694](https://github.com/music-assistant/frontend/pull/2694))
- Fix saving a cleared optional number setting ([#2957](https://github.com/music-assistant/frontend/pull/2957))
- Show the right release year for tracks in time zones west of UTC ([#2697](https://github.com/music-assistant/frontend/pull/2697))
- Fix item menu not updating position correctly ([#2715](https://github.com/music-assistant/frontend/pull/2715))
- Fix player covering sidebar ([#2906](https://github.com/music-assistant/frontend/pull/2906))
- Allow selecting text in read-only config label fields ([#2717](https://github.com/music-assistant/frontend/pull/2717))
- Allow selecting and copying text in the setup wizard ([#2839](https://github.com/music-assistant/frontend/pull/2839))
- Fix inert z-index classes on dialogs, popovers and selects ([#2803](https://github.com/music-assistant/frontend/pull/2803))
- Avoid duplicate media titles in screen reader announcements ([#2759](https://github.com/music-assistant/frontend/pull/2759))
- Fix missing accessible label on player mute button ([#2761](https://github.com/music-assistant/frontend/pull/2761))
- Fix redundant mobile sidebar announcements ([#2754](https://github.com/music-assistant/frontend/pull/2754))
- Remember the web player volume between sessions ([#2900](https://github.com/music-assistant/frontend/pull/2900))
- Prevent audio session dropping when paused ([#2721](https://github.com/music-assistant/frontend/pull/2721))

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Hide passwords and tokens in the API message log (by @marcelveldt in #6829)
- Search music services one at a time when resolving Last.fm recommendations (by @marcelveldt in #6863)
- Update airplay-cli to v0.5.8 (by @musicassistant-bot[bot] in #6984)
- Log the user that requested playback at INFO level (by @teancom in #7018)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Bazooper-blip, @BeeSouul, @MarvinSchenkel, @OzGav, @Simanias, @chrisuthe, @fmunkes, @jozefKruszynski, @marcelveldt, @maximmaxim345, @orb9, @teancom, @thatcoleyouknow

## 2.10.6-patch.2f8972e
- Merge pull request #8 from mikkelke/chunked-cache-download

## 2.10.6
- Upstream Music Assistant server update to 2.10.6

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.5](https://github.com/music-assistant/server/releases/tag/2.10.5)_

### 🚀 Features and enhancements

- Run manually triggered tasks next in the background task queue (by @OzGav in #6764)

### 🐛 Bugfixes

- Fix queue stalling after one track when current item is briefly unset (by @bcl79 in #6110)
- Pause, resume and skip Spotify Connect on DLNA speakers (by @MarvinSchenkel in #6609)
- Keep HEOS players playing while they restart on a new stream (by @MarvinSchenkel in #6611)
- Fix parsing of artists in YouTube Music recommendations (by @NasaGeek in #6677)
- Pick provider mappings by availability and priority in _select_provider_id (stable) (by @OzGav in #6679)
- Stop placeholder ISRCs from merging unrelated tracks (by @OzGav in #6691)
- Keep the last played position when a player pauses (by @fmunkes in #6693)
- Stop Apple Music from adding empty duplicates of albums that lack a catalog link (by @MarvinSchenkel in #6702)
- Fix sync group picking a lights-only member as leader (by @MarvinSchenkel in #6707)
- Play Sendspin audio at the music's own sample rate (by @marcelveldt in #6709)
- Drop thumbnails from YouTube Music less frequently (by @NasaGeek in #6721)
- Keep favorite tracks of multiple Tidal accounts apart in the library (by @MarvinSchenkel in #6726)
- Fix audiobooks not starting when resuming deep into a long mp3 (by @MarvinSchenkel in #6727)
- Fix personalized NetEase endpoints returning wrong data on some NCM API backends (by @Kiranwin in #6730)
- Revoke guest access when the party or music quiz plugin is disabled (by @MarvinSchenkel in #6747)
- Bind the playlog lookup parameters (by @MarvinSchenkel in #6751)
- Deezer: Fix Family profiles showing the admin's library (by @jdaberkow in #6753)
- Refuse CIFS usernames and shares that would add mount options (by @MarvinSchenkel in #6756)
- Fix Sendspin players not marking items played when playback starts near the end (by @maximmaxim345 in #6770)
- Restrict what the image loader hands to ffmpeg (by @MarvinSchenkel in #6771)
- Require the Supervisor as peer for Home Assistant Ingress requests (by @MarvinSchenkel in #6772)
- Show Apple Music names in the user's language (by @MarvinSchenkel in #6775)
- Stop a Sonos from playing music again after the queue has finished (by @marcelveldt in #6782)
- Fix album covers not loading when archive.org is slow or down (by @OzGav in #6787)

### Other Changes

- Only allow releases to be started from the dev branch (stable) (by @marcelveldt in #6674)

### 🧰 Maintenance and dependency bumps

- Fix release notes listing changes that did not ship in a stable patch release (by @marcelveldt in #6672)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Kiranwin, @MarvinSchenkel, @NasaGeek, @OzGav, @bcl79, @fmunkes, @jdaberkow, @marcelveldt, @maximmaxim345

## 2.10.5
- Upstream Music Assistant server update to 2.10.5

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.4](https://github.com/music-assistant/server/releases/tag/2.10.4)_

### 🚀 Features and enhancements

- Link existing libraries to MusicBrainz in the background (by @marcelveldt in #6496)

### 🐛 Bugfixes

- Fix OpenSubsonic credential preservation during reconfiguration (by @teancom in #6376)
- Stop the audio analysis background scan from spawning a task per track (by @balloobbot in #6384)
- Update py-opensonic to 10.4.1 (by @khers in #6388)
- Fix announcements on a speaker group playing out of sync (by @marcelveldt in #6392)
- Remove stale author/narrator links when an audiobook is overwritten (by @fmunkes in #6397)
- Fix shuffle/repeat failing on players playing a dynamic mix (by @marcelveldt in #6404)
- Move the ibroadcast item mapping to strings only (by @robsonke in #6405)
- Fix false permission error opening an artist page (by @marcelveldt in #6411)
- Updates token management to allow PlexHome users to import their own libraries (by @romain38 in #6426)
- Keep the stale mapping pass from emptying a library on mismatched ids (by @RyanAtTanagra in #6427)
- Fix resume position after fallback announcements (by @sickkick in #6429)
- Fix Snapcast volume/mute routing to idle native player when Sendspin is active (by @tortfeaser in #6432)
- Fix YTMusic album resolution crash on null audioPlaylistId (by @frosty-geek in #6435)
- Fix external auth consent banner being hidden by ad-blocker filters (by @lanquarden in #6443)
- Keep one failing provider from aborting album, artist and genre playback (by @teancom in #6446)
- Attribute synced progress to the reporting provider instance (by @fmunkes in #6450)
- Stop a group's queue when it is powered off outside Music Assistant (by @marcelveldt in #6452)
- Skip CUE sheets with a missing audio file when browsing (by @OzGav in #6463)
- Reconnect radio streams that go silent before playback gives up (by @OzGav in #6466)
- Allow a speaker to rejoin a group right after the group broke up (by @marcelveldt in #6473)
- Fix a speaker group going silent when one room is powered off while another joins (by @marcelveldt in #6474)
- Link ARD Audiothek episodes to their own podcast (by @OzGav in #6488)
- Fix Spotify dropping out on Sonos after resuming near the end of a track (by @marcelveldt in #6497)
- Keep manually linked genres when a music provider syncs (by @MarvinSchenkel in #6499)
- Only defer the next-track preload for realtime single-stream sources (by @marcelveldt in #6500)
- Fix an idle sync group dissolving in the middle of a member change (by @marcelveldt in #6501)
- Stop Apple Music from adding empty albums whose songs were withdrawn from the catalog (by @MarvinSchenkel in #6502)
- Resume audiobooks and podcast episodes at their saved position when the queue moves on (by @MarvinSchenkel in #6503)
- Acquire the narrators from book metadata in Audiobookshelf (by @fmunkes in #6504)
- Fix an announcement or play command on a grouped speaker locking up during a group change (by @marcelveldt in #6505)
- Fix a play command on a synced speaker locking up during a group change (by @marcelveldt in #6510)
- Fix Nicovideo feed artists not matching library items (by @marcelveldt in #6511)
- Fix Plex login for users the server is shared with (by @aevans0001 in #6513)
- Keep the library's housekeeping state when the music settings are saved (by @marcelveldt in #6514)
- Stop Cast flow playback from skipping an extra track after pressing next (by @MarvinSchenkel in #6518)
- Keep task schedules and run history when saving the Tasks settings (by @marcelveldt in #6522)
- Keep a group playing when the speaker leading it is powered off (by @marcelveldt in #6525)
- Fix static on Squeezelite sync groups when playing live sources like the AirPlay Receiver (by @MarvinSchenkel in #6529)
- Fix external playback not tracked after a player leaves a Sendspin group (by @MarvinSchenkel in #6530)
- Keep the WiiM queue on the right track when an event is missed (by @MarvinSchenkel in #6532)
- Keep filling a seed pool past one unproductive radio batch (by @balloob in #6535)
- Don't flag cleanly finished HTTP audio streams as failed (by @MarvinSchenkel in #6536)
- Fix filesystem sync not removing deleted files with an uppercase extension (by @OzGav in #6539)
- Fix scrobblers submitting a track twice (by @MarvinSchenkel in #6556)
- Keep DLNA players available when firmware sends a wrong Content-Length (by @MarvinSchenkel in #6557)
- Fix YouTube Music album versions failing on a zero-height thumbnail (by @MarvinSchenkel in #6561)
- Fix crossfades turning into hard cuts on players that buffer far ahead (by @marcelveldt in #6569)
- Honor HTTP proxy environment variables (by @MarvinSchenkel in #6572)
- Fix a stopped queue keeping a stream open at the music source (by @marcelveldt in #6573)
- Keep a track playable when its music source has no free stream (by @marcelveldt in #6576)
- Fix a paused player keeping its music source busy for minutes (by @marcelveldt in #6577)
- Fix Spotify app pairing not finding the device on hosts with Docker networks (by @MarvinSchenkel in #6578)
- Show Spotify top tracks when a custom client ID is set (by @marcelveldt in #6583)
- Fix Bandcamp requests returning an HTML challenge page instead of JSON (by @MarvinSchenkel in #6592)
- Deezer: fix resume from other devices and a missing timeout (by @jdaberkow in #6596)
- Resolve the current TuneIn stream url at playback time (by @MarvinSchenkel in #6606)
- Stop playback jumping back to the first track when a player reconnects (by @marcelveldt in #6608)
- Fix a universal player getting a new id on every restart (by @MarvinSchenkel in #6610)
- Show Spotify new releases and genres when a custom client ID is set (by @marcelveldt in #6615)
- Keep YouTube Music searches out of your YouTube search history (by @MarvinSchenkel in #6643)

### 🎨 Frontend Changes

- Use Escape for back navigation (by @teancom in [#2850](https://github.com/music-assistant/frontend/pull/2850))
- Press Space to play or pause (by @pierosavi in [#2714](https://github.com/music-assistant/frontend/pull/2714))
- Keep TanStack Form packages on the same version (by @marcelveldt in [#2858](https://github.com/music-assistant/frontend/pull/2858))
- Bump vue-i18n from 11.4.10 to 11.4.12 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2819](https://github.com/music-assistant/frontend/pull/2819))
- Bump typescript-eslint from 8.68.0 to 8.70.1 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#2816](https://github.com/music-assistant/frontend/pull/2816))
- Pick where your music lives: folder picker and Storage settings (by @marcelveldt in [#2860](https://github.com/music-assistant/frontend/pull/2860))
- Open the start page after logging out (by @marcelveldt in [#2873](https://github.com/music-assistant/frontend/pull/2873))

### Other Changes

- Fix Sonos speakers getting stuck on the wrong playback state (by @marcelveldt in #6395)

### 🧰 Maintenance and dependency bumps

<details>
<summary>8 changes</summary>

- Request Copilot review only after CI passes (by @chrisuthe in #6462)
- Update various code owners (by @OzGav in #6485)
- Keep runtime state of core modules when saving their settings (by @marcelveldt in #6519)
- Tell Copilot the frontend ships in lockstep with the server (by @marcelveldt in #6523)
- Update aioslimproto to 3.2.3 (by @MarvinSchenkel in #6570)
- Fix missing Local files tracks in folders named like the source folder (by @marcelveldt in #6581)
- Bind the Sendspin server to a free port in full-server test fixtures (by @teancom in #6590)
- Update airplay-cli to v0.5.5 (by @musicassistant-bot[bot] in #6637)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @RyanAtTanagra, @aevans0001, @balloob, @balloobbot, @chrisuthe, @fmunkes, @frosty-geek, @jdaberkow, @khers, @lanquarden, @marcelveldt, @pierosavi, @robsonke, @romain38, @sickkick, @teancom, @tortfeaser

## 2.10.4-patch.e030ffa
- Merge pull request #7 from darkzoul5/feat/provider-config-entries

## 2.10.4
- Upstream Music Assistant server update to 2.10.4

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.3](https://github.com/music-assistant/server/releases/tag/2.10.3)_

### 🚀 Features and enhancements

- Let the sample rates setting apply to Sonos players (by @RyanAtTanagra in #6356)

### 🐛 Bugfixes

- Keep provider item lookups scoped to their own media type (by @jdaberkow in #6203)
- Keep the duplicate track walk from freezing the library database (by @OzGav in #6236)
- Stop a hostname in the Published IP address setting from breaking playback (by @marcelveldt in #6305)
- Fill in unplayable album tracks from another provider (by @OzGav in #6310)
- Fix Squeezelite players sometimes playing static instead of music (by @marcelveldt in #6311)
- Fix Squeezelite players going silent when switching tracks quickly (by @marcelveldt in #6316)
- Keep retrying YouTube Music when the PO Token server is not up yet (by @CodeCommander in #6326)
- Log an unavailable player at debug level while polling (by @balloob in #6336)
- Let users control their own connected client player (by @MarvinSchenkel in #6340)
- Show Qobuz tracks played outside the library in Recently played (by @chrisuthe in #6347)
- Drop provider mappings for items the provider no longer has (by @RyanAtTanagra in #6355)
- Fix library artists and albums picking up an invalid provider link (by @marcelveldt in #6362)
- Ensure that the in-library view doesn't "lose" media items during a socket update in Audiobookshelf (by @fmunkes in #6363)
- Return HTTP 400 instead of 500 for a non-JSON login request body (by @MarvinSchenkel in #6371)
- Treat YouTube Music as a realtime source (by @MarvinSchenkel in #6373)

### Other Changes

- Fix library artists and albums picking up an invalid provider link (by @marcelveldt in #6366)

### 🧰 Maintenance and dependency bumps

- Fix memory build-up when a crossfade gets interrupted (by @marcelveldt in #6341)
- Clarify that manual button presses are needed for Spotify setup flow (by @remon1496 in #6383)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@CodeCommander, @MarvinSchenkel, @OzGav, @RyanAtTanagra, @balloob, @chrisuthe, @fmunkes, @jdaberkow, @marcelveldt, @remon1496

## 2.10.3
- Upstream Music Assistant server update to 2.10.3

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.2](https://github.com/music-assistant/server/releases/tag/2.10.2)_

### 🚀 Features and enhancements

- Align party and music quiz plugin icons with the frontend menu (by @MarvinSchenkel in #6258)
- Default the global autoplay setting to off (by @MarvinSchenkel in #6276)

### 🐛 Bugfixes

- Play the newest episode when you ask for the latest one (by @OzGav in #6178)
- Show ARD Audiothek episodes in the right order (by @OzGav in #6179)
- Deezer: keep cover art and artist on user-uploaded tracks (by @jdaberkow in #6202)
- Play a plain URL instead of a random track for users with a provider filter (by @MarvinSchenkel in #6205)
- Fix sidebar shortcuts stuck after a provider was removed (by @OzGav in #6207)
- Fix Deezer account isolation and clarify authentication failures (by @jdaberkow in #6213)
- Fix Plex Connect starting the wrong track in large queues (by @MarvinSchenkel in #6217)
- Fix Sonic Similarity not loading when the database holds a corrupt analysis row (by @MarvinSchenkel in #6218)
- Sort Apple Music library by the date you actually added items (by @MarvinSchenkel in #6219)
- Fix players not regrouping after an announcement on a synced player (by @MarvinSchenkel in #6220)
- Route generic LinkPlay OEM devices to the generic WiiM backend (by @OzGav in #6223)
- Plex provider - incorrectly accepts empty media container as lyrics (by @caraar12345 in #6229)
- Keep local playlist covers in subfolders instead of replacing them with a collage (by @OzGav in #6230)
- Stop TuneIn sync treating non-favourite stations as failed items (by @OzGav in #6231)
- Keep Sonos S1 playback events from blocking the event loop (by @OzGav in #6235)
- Skip corrupt audio files instead of crashing the play request (by @OzGav in #6242)
- Tidal: fix playback of tracks that have a Dolby Atmos version (by @jozefKruszynski in #6244)
- Fix Jellyfin 12 playback and artwork (by @MarvinSchenkel in #6251)
- Fix a single-track Endless Mix looping over the same few songs (by @MarvinSchenkel in #6254)
- Show the station logo instead of the previous track's artwork when a radio starts (by @OzGav in #6256)
- Fix preset slot assignment and xml encoding in Bose Soundtouch (by @fmunkes in #6260)
- Fix the Profiler plugin leaking memory during CPU profiling (by @marcelveldt in #6266)
- Keep the MilkDrop visualizer alive on tracks longer than the audio buffer (by @jozefKruszynski in #6272)
- Stop Sonos speakers cutting out a couple of tracks in (by @marcelveldt in #6278)

### 🧰 Maintenance and dependency bumps

<details>
<summary>7 changes</summary>

- Rename the DI provider to Digitally Imported (by @OzGav in #6197)
- Use the coloured Sendspin logo for the provider icon (by @MarvinSchenkel in #6225)
- Pace a stream by what is being served (by @marcelveldt in #6237)
- BBC Sounds: remove duplicated function (by @kieranhogg in #6245)
- Say so when a Sonos speaker cannot play a track (by @marcelveldt in #6246)
- Keep Sonos playing an album of short tracks (by @marcelveldt in #6247)
- Enabling debug logging no longer slows the server down (by @marcelveldt in #6265)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @caraar12345, @fmunkes, @jdaberkow, @jozefKruszynski, @kieranhogg, @marcelveldt

## 2.10.2
- Upstream Music Assistant server update to 2.10.2

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.1](https://github.com/music-assistant/server/releases/tag/2.10.1)_

### 🚀 Features and enhancements

- Align smart playlists similar music with Endless Mixes (by @MarvinSchenkel in #6121)
- Set a global default for the Autoplay and Crossfade switches (by @MarvinSchenkel in #6130)
- Clarify the global Autoplay and crossfade default toggles (by @MarvinSchenkel in #6187)

### 🐛 Bugfixes

- Fix filesystem scan crash on non-decimal digits in names (by @OzGav in #6102)
- Attach the parent album to imported album tracks (by @OzGav in #6111)
- Default the Fully Kiosk output codec to AAC (by @OzGav in #6112)
- Spotify: skip empty entries when syncing library albums (by @MarvinSchenkel in #6114)
- Fix missing tracks on albums for collaboration tracks in YouTube Music (by @MarvinSchenkel in #6115)
- Sonos speakers now play tracks you add to the queue (by @marcelveldt in #6116)
- Fix BBC Sounds recommendations not loading (by @MarvinSchenkel in #6117)
- Restore pairing token support in Sendspin setup flow (by @meiser79 in #6122)
- Apple Music: don't report purchase-only library items as available (by @anthonws in #6123)
- Clean up sidebar shortcuts when a music provider is removed (by @OzGav in #6124)
- Crossfades no longer shrink to a few seconds on slower sources (by @marcelveldt in #6128)
- Newly created tokens now show up in the token list (by @marcelveldt in #6131)
- Fix various issues with enqueuing the next track (by @marcelveldt in #6132)
- Fix raw PCM input being decoded with the source codec (by @OzGav in #6137)
- Fix crossfade on enqueue-capable speakers (like Sonos) when audio source is Spotify through Soloist (by @marcelveldt in #6141)
- AI DJ no longer goes quiet after the queue is cleared (by @MarvinSchenkel in #6142)
- Crossfade setting changes now apply at the next track on flow mode players (by @MarvinSchenkel in #6143)
- Keep core/tasks parsable when the scheduler persists its state (by @OzGav in #6145)
- Show why a Podcast Index login or episode lookup failed (by @OzGav in #6146)
- Fix BBC Sounds sometimes using library ID instead of provider ID for listenting status update (by @kieranhogg in #6150)
- Use artist top tracks when sampling genre and dynamic radio seeds (by @jozefKruszynski in #6155)
- Fix Internet Archive search missing Live Music Archive content (by @OzGav in #6157)
- Seeking within a track on Sonos now takes effect right away (by @marcelveldt in #6158)
- Allow up to 3 concurrent YouTube Music streams (by @MarvinSchenkel in #6160)
- Show library tracks in the Recently played playlist (by @MarvinSchenkel in #6161)
- Fix leaked aiohttp session when an AirPlay control connection drops (by @MarvinSchenkel in #6162)
- Fix broken nl-NL Alexa invocation phrase (by @R3inoudR in #6164)
- Deezer: fix multiple instances sharing the same account (by @jdaberkow in #6169)
- Skip a Spotify track Spotify refuses, instead of logging a crash (by @marcelveldt in #6171)
- Cheaper track changes: Spotify Soloist advertises its real single-stream limit (by @marcelveldt in #6172)
- Deezer: fix seeking landing short of the requested position (by @jdaberkow in #6174)
- Fix spotify soloist new download (by @aauren in #6176)
- AirPlay: fall back to the default port when discovery has no port (by @MarvinSchenkel in #6185)
- Make Music Trivia title questions answerable (by @MarvinSchenkel in #6189)
- Set Home for PulseAudio (by @aauren in #6190)

### 🧰 Maintenance and dependency bumps

- Treat the iBroadcast library the same as others that contain a user's tracks (by @OzGav in #6147)
- Quieter track changes: don't warn when the next track has to wait for a free Spotify slot (by @marcelveldt in #6170)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @R3inoudR, @aauren, @anthonws, @chrisuthe, @jdaberkow, @jozefKruszynski, @kieranhogg, @marcelveldt, @meiser79

## 2.10.1
- Upstream Music Assistant server update to 2.10.1

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.10.0](https://github.com/music-assistant/server/releases/tag/2.10.0)_

### 🚀 Features and enhancements

- Add bluetooth audio constants (by @mzellho in #6052)
- Make Sendspin on Cast devices opt-in and mark it experimental (by @marcelveldt in #6081)
- Let speakers with guest access play without a setup step (by @marcelveldt in #6088)

### 🐛 Bugfixes

- Snapcast: resume music after an announcement (by @MarvinSchenkel in #5968)
- Keep the AirPlay connection alive when seeking (by @marcelveldt in #6050)
- Fix an AirPlay speaker going silent when it joins a group (by @marcelveldt in #6051)
- Stop the CLAP weights download from timing out sonic_analysis setup (by @chrisuthe in #6053)
- Fix an AirPlay speaker going silent when two things start it at once (by @marcelveldt in #6054)
- Stop restarting an AirPlay speaker when a seek needs a moment (by @marcelveldt in #6055)
- Keep the queue on an audio player when a group leader drops out (by @marcelveldt in #6056)
- Fix a speaker staying silent after its group is joined with another one (by @marcelveldt in #6057)
- Stop AirPlay speakers in a group immediately on pause or stop (by @marcelveldt in #6058)
- Keep an AirPlay player's streaming mode under the user's control (by @marcelveldt in #6059)
- Make seeking forward in a slow source fast (by @marcelveldt in #6060)
- Add a 24-bit audio toggle for AirPlay players (by @marcelveldt in #6061)
- Fix a group member never re-joining after it drops off the network (by @marcelveldt in #6062)
- Fix a Spotify audiobook stopping when you seek to another chapter (by @marcelveldt in #6063)
- Fix Spotify not loading after updating to 2.10 (by @kiegsgroot in #6065)
- Fix the Apple TV progress bar disappearing after a track change (by @marcelveldt in #6067)
- Fix YouTube Music search finding nothing when the language is not English (by @marcelveldt in #6068)
- Fix grouping being unavailable while Spotify Connect plays (by @marcelveldt in #6070)
- Stop the music when you power off a speaker (by @marcelveldt in #6074)
- Stop random music playing after a notification clip (by @marcelveldt in #6075)
- Fix AirPlay player hanging when a seek fails to load its next stream (by @marcelveldt in #6076)
- Stop the music when a speaker is powered off outside Music Assistant (by @marcelveldt in #6077)
- Bump aioaudiobookshelf to 0.1.25 (by @fmunkes in #6078)
- Stop the music when a group dissolves around its leader (by @marcelveldt in #6083)
- Fix Spotify Connect group volume starting at 100% (by @OzGav in #6087)
- Decode percent-encoded usernames in Spotify account match checks (by @mescon in #6089)

### 🎨 Frontend Changes

- Scope audio sources in Browse to the selected player (by @marcelveldt in [#2660](https://github.com/music-assistant/frontend/pull/2660))
- Fix the mobile player blur on Chromium browsers (by @marcelveldt in [#2662](https://github.com/music-assistant/frontend/pull/2662))
- One shared code input for remote ID and pairing codes (by @marcelveldt in [#2661](https://github.com/music-assistant/frontend/pull/2661))
- Fix loading spinners showing up too small (by @marcelveldt in [#2669](https://github.com/music-assistant/frontend/pull/2669))
- Check the Python package builds in CI (by @marcelveldt in [#2668](https://github.com/music-assistant/frontend/pull/2668))
- Silence the setuptools warning about the assets directory (by @marcelveldt in [#2667](https://github.com/music-assistant/frontend/pull/2667))
- Clean up the Python packaging config (by @marcelveldt in [#2666](https://github.com/music-assistant/frontend/pull/2666))
- Remove the unused VS Code workspace file (by @marcelveldt in [#2665](https://github.com/music-assistant/frontend/pull/2665))
- Remove the unused webhint config file (by @marcelveldt in [#2664](https://github.com/music-assistant/frontend/pull/2664))
- Remove the unused browser targets config file (by @marcelveldt in [#2663](https://github.com/music-assistant/frontend/pull/2663))
- Tidy up the setup flow dialog (by @marcelveldt in [#2673](https://github.com/music-assistant/frontend/pull/2673))
- Keep artwork whose provider is no longer loaded (by @ChrisB85 in [#2670](https://github.com/music-assistant/frontend/pull/2670))
- Add a Copilot review instructions shard for frontend PRs (by @chrisuthe in [#2672](https://github.com/music-assistant/frontend/pull/2672))

### 🧰 Maintenance and dependency bumps

<details>
<summary>6 changes</summary>

- Keep a live source on its player when moving it to another one fails (by @marcelveldt in #6045)
- Keep translation syncs and backport PRs out of the release notes (by @marcelveldt in #6048)
- Update airplay-cli to v0.5.3 (by @musicassistant-bot[bot] in #6071)
- Tidy up the source lookup in the seek command (by @marcelveldt in #6072)
- Keep a stop from cutting off playback that already restarted (by @marcelveldt in #6082)
- Detach a stereo pair from its group when it is powered off (by @marcelveldt in #6084)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@ChrisB85, @MarvinSchenkel, @OzGav, @chrisuthe, @fmunkes, @kiegsgroot, @marcelveldt, @mescon, @mzellho

## 2.10.0-patch.e67b46f
- Merge pull request #4 from urs-eller/fix/yt-dlp-upgrade-on-load

## 2.10.0
- Upstream Music Assistant server update to 2.10.0

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.13](https://github.com/music-assistant/server/releases/tag/2.9.13)_

### ⚠ Breaking Changes

- Retire the local audio provider in favor of the Sendspin add-on (by @chrisuthe in #5965)

### 🚀 New Providers

- Add Sveriges Radio provider (by @romany in #2974)
- Add Pocket Casts Provider (by @yfhyou in #3127)
- Add AI Radio Plugin (by @swiftbird07 in #3407)
- Add Yandex Station player provider v1.5.1 — local Glagol control, Alice playback intercept (by @trudenboy in #3605)
- Add playlist_metadata plugin for auto-generating playlist artwork (by @dmoo500 in #3786)
- Add Mamma Mi Radio music provider (by @florianhorner in #3836)
- Add Rainy Mood provider (by @jlpouffier in #3844)
- Move library recommendations to plugin provider and add new folders (by @dmoo500 in #3890)
- Add Bose SoundTouch player provider (by @Odn0 in #3891)
- Add Storytel provider integration (by @jonasbp2011 in #4054)
- feat(provider): Add Amplipi provider (by @mcaulifn in #4110)
- Add Music Quiz plugin: multiplayer guess-the-song game (by @TimoPtr in #4572)
- Add Google Drive filesystem provider (by @OzGav in #4581)
- Add Profiler provider for on-demand performance diagnostics (by @marcelveldt in #4653)
- Add Ambient Sounds provider with locally generated noise loops (by @marcelveldt in #4676)
- Add teddycloud provider (by @yoyixms in #4776)
- Add OneDrive filesystem provider (by @OzGav in #4791)
- Add Overcast podcast provider (by @OzGav in #5151)
- Add OpenAI Compatible provider for the AI features (by @marcelveldt in #5261)
- Add OpenAI text-to-speech provider (by @marcelveldt in #5262)
- Add ABC Radio Network music provider (by @OzGav in #5321)
- Add Sendspin `source@v1` role support (by @maximmaxim345 in #5658)

### 🚀 Features and enhancements

- Improve stream URL handling with failover support (by @benklop in #2996)
- Add favorites support to Digitally Incorporated provider (by @benklop in #3458)
- Add support for audiobook collections (by @fmunkes in #3569)
- Adapt artist / audiobook controller for authors and narrators (by @fmunkes in #3570)
- Extend Local Audio Out provider with PulseAudio support (by @iVolt1 in #3724)
- Plex: Add extended recommendations with "Mixes For You" support (by @ajacobson in #3736)
- Plex: Add audiobook/podcast support with position sync (by @zenibako in #3748)
- Add CUE sheet support for filesystem providers (by @OzGav in #3751)
- Enhance play_media start_item parameter to allow latest podcast episode to be played and podcast/playlist to play from here (by @OzGav in #3832)
- Add birthday/memoriam recommendations via MusicBrainz (by @dmoo500 in #3833)
- Yandex Smart Home: update v1.4.x → v2.2.4 — playlists as sources, skill auto-create, shared auth layer (by @trudenboy in #3834)
- Use faster `stream/clear` for Sendspin track changes, behind a legacy toggle (by @maximmaxim345 in #3870)
- feat(audible): resume playback position from Audible Whispersync (by @scootaash in #3893)
- Rewrite Deezer provider with GraphQL client (by @jdaberkow in #3900)
- Adapt core methods to allow providing a username for item retrieval (by @fmunkes in #4015)
- Add explicit filter to smart playlist rules (by @dmoo500 in #4095)
- Provide Tracking and UX for AA Failures and Retries (by @chrisuthe in #4167)
- feat(spotify): add curated browse for new releases and genres (by @x-ingo in #4177)
- Add API command to get the color palette for any image (by @marcelveldt in #4193)
- Localize server-provided strings (by @marcelveldt in #4200)
- Localized-name search for genres and playlists (by @marcelveldt in #4212)
- Key media item translation names by media type (by @marcelveldt in #4216)
- Localize genre descriptions server-side (by @marcelveldt in #4227)
- Localize error messages sent to API clients (by @marcelveldt in #4228)
- Localize provider-sync background-task names server-side (by @marcelveldt in #4238)
- Wire up provider status reporting (structured errors + derived status) (by @marcelveldt in #4242)
- Localize UnsupportedSystemError messages (by @marcelveldt in #4255)
- Localize user-facing provider error messages (by @marcelveldt in #4259)
- Localize core module names & descriptions server-side (by @marcelveldt in #4261)
- Localize player option labels server-side (by @marcelveldt in #4262)
- Respect container cgroup memory limits when detecting system memory (by @marcelveldt in #4269)
- Persist playback speed for audiobooks and podcast episodes (by @OzGav in #4270)
- Localize Last.fm recommendation row titles and subtitles (by @marcelveldt in #4276)
- Translate nugs recommendation folder names (by @marcelveldt in #4277)
- Make NicoVideo recommendation labels translatable (by @marcelveldt in #4279)
- Make Audible root browse-folder labels translatable (by @marcelveldt in #4281)
- Make Bandcamp recommendation and collection folder labels translatable (by @marcelveldt in #4282)
- Localize NetEase Cloud Music recommendation and playlist labels (by @marcelveldt in #4283)
- Enable multi-instance support for Pandora (by @mcaulifn in #4284)
- Localize Deezer browse and virtual-playlist labels (by @marcelveldt in #4285)
- Localize Yandex Music browse labels via the server translation system (by @marcelveldt in #4286)
- Localize Podcast Index browse folder labels (by @marcelveldt in #4287)
- Make Phish.in browse-folder labels translatable (by @marcelveldt in #4288)
- KION Music: localize browse & recommendation labels via server translations (by @marcelveldt in #4289)
- Lazy-import chardet to lower idle memory (by @marcelveldt in #4291)
- Support common-string references in the translations build (by @marcelveldt in #4298)
- Guard against hardcoded ConfigEntry strings (by @marcelveldt in #4304)
- Extract CLAP scalar scoring into pure score_scalars() (by @chrisuthe in #4307)
- Import genres from Plex into media item metadata (by @lebdim in #4312)
- Skip dynamic playlists in refresh scan, sync provider-owned name/images (by @mcaulifn in #4326)
- Import additional metadata from Plex into media items (by @lebdim in #4338)
- Persist localized playlist names so they survive the library (by @marcelveldt in #4341)
- Fix config entry categories: use translation keys instead of raw English strings (by @marcelveldt in #4349)
- Parse "Track" by Artist radio stream titles and use album for artwork (by @OzGav in #4364)
- Move volume normalization target level to streams global setting (by @marcelveldt in #4369)
- Allow Bandcamp feed and wishlist to be playable. (by @rnewman in #4371)
- Move queue-scoped settings (crossfade, volume normalization) to the queue (by @marcelveldt in #4373)
- mcp: add set_repeat tool to queue controls (by @steamEngineer in #4377)
- Use ICY StreamUrl cover art for radio streams when it is an image (by @OzGav in #4379)
- mcp: add explicit pause/resume playback tools (by @steamEngineer in #4390)
- mcp: add players ungroup tool  (by @steamEngineer in #4391)
- Rename 'don't stop the music' to 'autoplay' (by @marcelveldt in #4404)
- Transfer playback to a new leader when unjoining a sync group leader (by @marcelveldt in #4412)
- Support `seek` Sendspin controller commands (by @maximmaxim345 in #4417)
- Resolve player palette only on the media owner, not per grouped member (by @marcelveldt in #4425)
- Make the demo player provider a groupable end-to-end test bed (by @marcelveldt in #4428)
- Adjust Sonic Similarity base scoring and pools to allow for better matching and more meaningful presets (by @chrisuthe in #4429)
- Improve Search results from Sonic Similarity Plugin (by @chrisuthe in #4430)
- Add native player sleep timers (by @teancom in #4432)
- Add content_type to Genre schema with migration (by @jozefKruszynski in #4435)
- Enhance and fix podcast metadata (episode descriptions, chapters, parent-podcast name) in gPodder, iTunes Podcast and Podcast RSS Feed (by @chrisuthe in #4444)
- Configurable Autoplay with similar / library / playlist modes (by @marcelveldt in #4446)
- Smart Playlist: Use library artwork from metadata providers (by @dmoo500 in #4447)
- BBC Sounds: refactor for auntie-sounds 2.0 (by @kieranhogg in #4450)
- Unload idle audio-analysis models to reclaim memory (by @marcelveldt in #4452)
- Seed Last.fm personalized rows from recent plays (by @OzGav in #4457)
- Add playlist metadata infrastructure to MetadataProvider (by @dmoo500 in #4460)
- Genre content-type awareness: create/edit safety + targeted restore (by @jozefKruszynski in #4474)
- Smart shuffle for player queues (by @marcelveldt in #4475)
- Add support for podcast chapters in Audiobookshelf (by @fmunkes in #4478)
- Bounded managed pool for radio mode (by @marcelveldt in #4479)
- fastmcp_server: update provider to v0.13.3 (queue, library-URI, and playback tools + localizable config) (by @trudenboy in #4486)
- Load Discover recommendation rows on demand and improve Recently Played (by @chrisuthe in #4487)
- Extend podcast (by @chrisuthe in #4492)
- Dynamic radio playlists (replacing radio mode) (by @marcelveldt in #4498)
- Honour the queue's recency windows in provider dynamic stations (by @marcelveldt in #4500)
- Use radio playlists in the MCP play_media tool (by @marcelveldt in #4501)
- Add played_only parameter to library_items methods (by @dmoo500 in #4502)
- Play finite sources in a dynamic queue through once instead of recycling them (by @marcelveldt in #4503)
- Turn a queue with any dynamic source into one bounded smart-shuffled pool (by @marcelveldt in #4513)
- Add duration and last_played filters to Smart Playlist (by @dmoo500 in #4520)
- Add support for authors and narrators to audiobookshelf (by @fmunkes in #4526)
- Avoid back-to-back artists in dynamic queues (by @marcelveldt in #4528)
- Smart crossfade: DJ-style bass swap EQ (by @MarvinSchenkel in #4536)
- Global defaults for queue settings with per-queue override (by @marcelveldt in #4537)
- Explain the queue Global option via a per-option description (by @marcelveldt in #4540)
- Only expose container items as player queue sources (by @marcelveldt in #4542)
- Add per-option help text to config selects (by @marcelveldt in #4546)
- Show unavailable player control and AirPlay protocol options as disabled (by @marcelveldt in #4551)
- Expose album artist on player current media (by @MarvinSchenkel in #4560)
- Suppress per-item media item events during library sync (by @marcelveldt in #4578)
- Make player state change detection exact and cheap (by @marcelveldt in #4579)
- Smart fades analyzer v2: frequency band envelopes, time signature and anti-aliased energy binning (by @MarvinSchenkel in #4580)
- Emby Music Provider: add last played date (by @hatharry in #4582)
- Reduce database commit overhead during library sync (by @marcelveldt in #4584)
- Remove per-track config rebuild overhead (by @marcelveldt in #4585)
- Resolve publish IP at startup instead of baking it into config entry defaults (by @marcelveldt in #4588)
- Smart crossfade: content-aware 3-band EQ from frequency band analysis (by @MarvinSchenkel in #4591)
- Add genre detection to playlist_metadata provider (by @dmoo500 in #4593)
- Implement SQL-based explicit filter for smart playlists (by @dmoo500 in #4594)
- Add explicit parameter to TracksController.library_items (by @dmoo500 in #4597)
- Populate derived_from on output protocols (by @marcelveldt in #4609)
- Add taxonomy genre icons, update genre icon image resolver (by @jozefKruszynski in #4611)
- Expose bpm, musical key and RMS waveform to the frontend (by @MarvinSchenkel in #4626)
- Speed up library matching with an indexed external ID lookup table (by @marcelveldt in #4628)
- Speed up library listings by streaming from the sort index (by @marcelveldt in #4629)
- Remove periodic garbage collection (by @marcelveldt in #4630)
- Avoid threadsafe dispatch overhead when signalling events (by @marcelveldt in #4631)
- Speed up library sync when nothing has changed (by @marcelveldt in #4632)
- Raise transient provider errors instead of caching them as negatives (by @marcelveldt in #4636)
- Fastmcp_server: Searchable log tail, whole-record tracebacks, log stats (by @trudenboy in #4640)
- Reduce image proxy-id overhead when serializing media items (by @marcelveldt in #4642)
- Make the external id lookup table the single source of truth (by @marcelveldt in #4645)
- Add diagnostics feature (by @marcelveldt in #4652)
- Add fixed genres to Phish.in tracks (by @OzGav in #4659)
- Add join code expiry lookup to auth controller (by @marcelveldt in #4663)
- Add virtual player support to the Sendspin provider (by @marcelveldt in #4666)
- Add support for sound effect media items (by @marcelveldt in #4669)
- Add convenience API for providers to send custom events to clients (by @marcelveldt in #4670)
- Faster and more robust global search with per-provider timeouts and caching (by @marcelveldt in #4671)
- Add audio overlay support to queue playback (by @marcelveldt in #4674)
- Faster library browsing: slim summary mode for list endpoints (by @marcelveldt in #4679)
- MusicBrainz recommendations: Person/band distinction (by @dmoo500 in #4687)
- Yandex Music: update to v3.8.2 — shared auth layer, localized device-code login (by @trudenboy in #4690)
- Library list endpoints return slim summary items by default (by @marcelveldt in #4693)
- Expose party join URL and playback mode to guests (by @marcelveldt in #4694)
- Persist auth token activity at most once per hour (by @marcelveldt in #4695)
- Reduce memory usage of large play queues (by @marcelveldt in #4697)
- Add difficulty levels and optional AI wrong answers to the Music Quiz (by @marcelveldt in #4705)
- Reword the Music Quiz AI setting (by @marcelveldt in #4707)
- Expose quiz type in game state (by @marcelveldt in #4713)
- Add reusable Music Quiz answer types (by @marcelveldt in #4714)
- Prepare Music Quiz rounds for more answer types (by @marcelveldt in #4718)
- Add timeline music quiz game (by @marcelveldt in #4722)
- Add Music Quiz player presence (by @marcelveldt in #4723)
- MSX Bridge: Party Mode QR on TVs, direct streamserver delivery, playback and CSRF hardening (by @trudenboy in #4734)
- Support more Music Quiz sources (by @marcelveldt in #4744)
- Add Music Quiz replay countdown (by @marcelveldt in #4751)
- Add language support to Music Trivia (by @marcelveldt in #4753)
- Add reveal flow to Music Trivia (by @marcelveldt in #4758)
- Improve Music Quiz AI distractors (by @marcelveldt in #4759)
- Add similar music to Music Quiz (by @marcelveldt in #4765)
- Choose Music Quiz playback for each game (by @marcelveldt in #4768)
- Improve smart shuffle variety (by @marcelveldt in #4773)
- Add vocal activity detection to Smart Fades (by @MarvinSchenkel in #4786)
- Return library tracks when browsing filesystem (by @teancom in #4792)
- Add complete audio processing details (by @marcelveldt in #4793)
- Preload lyrics in Music Quiz (by @marcelveldt in #4805)
- Allow collapsing of collections in base media controller (by @fmunkes in #4806)
- Allow any authenticated user on party and music quiz guest routes (by @teancom in #4808)
- Show AI availability in Music Quiz (by @marcelveldt in #4810)
- Smart Fades: vocal and energy aware transition planning (by @MarvinSchenkel in #4816)
- Vary songs when replaying Music Quiz (by @marcelveldt in #4817)
- Normalise synced (LRC) lyrics before storing or serving them (by @OzGav in #4823)
- Yandex Music Connect (Ynison): update to v3.4.2 — shared auth layer, lossless-safe fallback, stable stage (by @trudenboy in #4827)
- Ask Music Timeline bonuses after every placement (by @marcelveldt in #4830)
- FastMCP server: queue curation tools, agent ergonomics, opt-in simplified tool discovery (v0.17.0) (by @trudenboy in #4833)
- Include track duration and played duration in ListenBrainz submissions (by @tesmerjg in #4843)
- Add sendspin encryption support (by @arturpragacz in #4846)
- Add DSP gain and balance filters (by @OzGav in #4857)
- Support DSP filters that need a second audio input (by @OzGav in #4872)
- Migrate the Tidal provider to the official API where possible. (by @jozefKruszynski in #4875)
- AirPlay: unified cliairplay binary (native AirPlay 2, PTP, MediaRemote) (by @marcelveldt in #4879)
- Add native controls to AirPlay devices (by @marcelveldt in #4882)
- Cast dashboards to display devices (by @MarvinSchenkel in #4887)
- Fetch only needed Home Assistant entities instead of the full state dump (by @OzGav in #4890)
- Serve provider icons on demand instead of inlining them in the manifest (by @MarvinSchenkel in #4907)
- Make max_concurrent_tasks configurable (by @kiwipaulrob in #4914)
- Add announcement support for ESPHome-based Sendspin players (by @marcelveldt in #4916)
- Prevent importing Home Assistant players that are natively supported (by @marcelveldt in #4917)
- Keep player settings when a universal player is replaced by a native player (by @marcelveldt in #4921)
- ariacast_receiver: Add configurable Device Name (by @meiser79 in #4922)
- Smart fades: stop stranding the listener in silence on energy-drop transitions (by @MarvinSchenkel in #4926)
- Remote access: migrate WebRTC backend to libdatachannel (aiolibdatachannel) (by @MarvinSchenkel in #4930)
- Add start_from_beginning option for podcast playback (by @chrisuthe in #4934)
- Instant AirPlay seek, next-track and resume (by @marcelveldt in #4939)
- Start AirPlay groups after all players are ready (by @marcelveldt in #4942)
- Add High/Low-pass DSP filter (by @OzGav in #4944)
- Recommendations follow-ups: unload cleanup and Mood/Activity mix subtitles (by @marcelveldt in #4946)
- Add DSP convolution filter (by @OzGav in #4947)
- Support commanded AirPlay starts (by @marcelveldt in #4949)
- Keep all AirPlay groups connected while paused (by @marcelveldt in #4951)
- Add setup flow engine for interactive provider and player setup (by @marcelveldt in #4952)
- Improve grouped AirPlay pause fallback (by @marcelveldt in #4953)
- Reduce AirPlay debug log noise (by @marcelveldt in #4965)
- Make Open Subsonic provider use GET methods (by @khers in #4969)
- Add Stereo Width and Crossfeed DSP filters (by @OzGav in #4971)
- Instant AirPlay seek and next-track via flush-and-refill (by @marcelveldt in #4977)
- Add Apple TV dashboard support (by @marcelveldt in #4979)
- Expose current Music Quiz state to dashboard displays (by @marcelveldt in #4983)
- Add Safety Limiter and Compressor DSP filters (by @OzGav in #5004)
- Add transpose DSP filter (by @OzGav in #5005)
- Cast Party and Music Quiz to Apple TV (by @marcelveldt in #5006)
- Guided setup flows for providers and players (by @marcelveldt in #5010)
- Start the next Music Quiz song without a delay (by @MarvinSchenkel in #5015)
- Map Bose SoundTouch preset buttons on the provider instead of per player (by @marcelveldt in #5032)
- Reject ACTION-type entries in setup flow forms (by @marcelveldt in #5033)
- Surface the player reconfigure flow (by @marcelveldt in #5034)
- Automatically enable 24-bit AirPlay playback on devices that support it (by @marcelveldt in #5044)
- Name the token in the KION and Zvuk sign-in error (by @marcelveldt in #5058)
- Expose whether a provider has a setup/reconfigure flow (by @marcelveldt in #5061)
- Follow-up fixes and enhancements to author and narrator support (by @fmunkes in #5062)
- Add support for synchronized lyrics ID3 tags (by @medusalix in #5063)
- Reduce repeated discovery logging (by @marcelveldt in #5064)
- Show why a device output can't be selected (by @marcelveldt in #5071)
- Disable Mac AirPlay players by default (by @marcelveldt in #5080)
- Show Apple TV external playback artwork (by @marcelveldt in #5081)
- Add tests for Open Subsonic provider (by @khers in #5082)
- Announcements start faster and no longer get cut off (by @marcelveldt in #5115)
- Rename Radio Playlists plugin to Endless Mix Playlists (by @MarvinSchenkel in #5128)
- Allow configuring Snapcast TCP stream sample rate and bit depth (by @rwjack in #5140)
- Autoplay continues your podcast or audiobook instead of switching to music (by @marcelveldt in #5141)
- Autoplay is on by default for new players (by @marcelveldt in #5144)
- Support getting OpenSubsonic radio stations from music source (by @frjol in #5150)
- A finished queue keeps its tracks so you can play it again (by @marcelveldt in #5156)
- Expose external id lookup on the API (by @OzGav in #5160)
- Add Dutch to Alexa language commands (by @R3inoudR in #5166)
- Update Yandex Music provider to v3.8.8: shared playlist requests and current authentication (by @trudenboy in #5171)
- Establish and keep the duration of podcast episodes if their feed does not supply it (by @OzGav in #5178)
- Cache podcast episode listings and batch their resume lookups (by @distante in #5179)
- Gapless seeks and reliable group sync on AirPlay players (by @marcelveldt in #5181)
- Add external_until for poll-completed external steps (by @jozefKruszynski in #5184)
- Let corrected AirPlay joins heal themselves instead of re-joining (by @marcelveldt in #5194)
- Start AirPlay late joins as soon as the speaker is ready (by @marcelveldt in #5202)
- Report AirPlay speakers that stay silent while shown as playing (by @marcelveldt in #5217)
- Addendum to collection support: Enhance search ability and overwrite collection metadata on provider sync (by @fmunkes in #5226)
- Add party duration config option (by @lordhi in #5230)
- Let each provider pick which AI and text-to-speech engine it uses (by @marcelveldt in #5253)
- Let plugins and music providers describe audio the same way (by @marcelveldt in #5264)
- Let clients correct for a clock that is out of sync (by @marcelveldt in #5266)
- Change Home Assistant player controls without reconnecting (by @marcelveldt in #5268)
- Reuse the Home Assistant device list instead of re-fetching it constantly (by @marcelveldt in #5273)
- Enter text-to-speech voices as separate values (by @marcelveldt in #5278)
- Make radio M3U export/import survive its own round trip (by @chrisuthe in #5289)
- Generate AI Radio segments at airtime instead of at run start (by @MarvinSchenkel in #5301)
- Migration for new icons for picker (by @stvncode in #5306)
- Add artist name sorting for tracks and albums (by @dmoo500 in #5340)
- Smarter crossfade choices for quiet tails and backing vocals (by @MarvinSchenkel in #5357)
- Ask Music Quiz Trivia release year questions about compilation tracks (by @marcelveldt in #5373)
- Start audio overlays without a delay (by @marcelveldt in #5379)
- Date quiz songs without an ISRC by artist and title (by @marcelveldt in #5386)
- Apple Music: batch library sync requests to cut API usage (by @MarvinSchenkel in #5391)
- More accurate release years for Music Quiz songs (by @marcelveldt in #5413)
- More accurate release years for much reissued songs (by @marcelveldt in #5442)
- Drop the entity dropdown from the Home Assistant settings (by @marcelveldt in #5446)
- Update and improve Sendspin pairing (by @arturpragacz in #5472)
- Show the real reason when AirPlay pairing fails (by @marcelveldt in #5486)
- Always state the TTS pronunciation rules in AI Radio queries (by @OzGav in #5509)
- Add Milkdrop visualizer plugin (by @jozefKruszynski in #5511)
- Better default player icons (by @marcelveldt in #5521)
- Show dashboards on Fully Kiosk displays (by @MarvinSchenkel in #5531)
- Allow collapsing of collections when acquiring the audiobooks of an author or narrator (by @fmunkes in #5533)
- Support casting the Music Quiz dashboard (by @MarvinSchenkel in #5535)
- AI Radio: reusable hosts and an AI DJ for any queue (by @MarvinSchenkel in #5538)
- Clarify output protocol toggle (by @marcelveldt in #5550)
- Add a configurable volume step size to the players core config (by @quadcom in #5571)
- Rework and refine the Bose SoundTouch provider (by @fmunkes in #5573)
- Make the Spotify setup steps easier to follow (by @marcelveldt in #5575)
- Explain the background library import after adding a music provider (by @marcelveldt in #5576)
- Stop dating songs from hits compilations (by @marcelveldt in #5586)
- Pair the built-in web player automatically (by @maximmaxim345 in #5591)
- Use expanded_options for sendspin pairing method (by @arturpragacz in #5592)
- Date songs written for films by their soundtrack (by @marcelveldt in #5594)
- Play announcements over the music on AirPlay players (by @marcelveldt in #5598)
- Extend low-latency WAV default to Squeezelite and MPD live sources (by @marcelveldt in #5602)
- Hand a sync group over to a speaker that's still playing (by @marcelveldt in #5612)
- Send a spoken announcement by typing the text (by @marcelveldt in #5621)
- Allow adding custom ambient sounds by URL (by @jozefKruszynski in #5625)
- Speak an announcement with your microphone (by @marcelveldt in #5626)
- AI Radio: add host presets and a per-host language (by @MarvinSchenkel in #5627)
- Allow radio stations to play as dynamic stations (by @MarvinSchenkel in #5628)
- Speak an announcement in your own language (by @marcelveldt in #5630)
- AI Radio: send per-host TTS options to Home Assistant (by @MarvinSchenkel in #5634)
- Album art no longer holds up the app over a remote connection (by @marcelveldt in #5635)
- Album art uses far less data over a remote connection (by @marcelveldt in #5643)
- AI Radio hosts no longer sound quieter than the music (by @marcelveldt in #5669)
- A muted player stays muted when you change its volume (by @marcelveldt in #5706)
- AirPlay speakers no longer need a deepened buffer by default (by @marcelveldt in #5707)
- One streaming mode setting for AirPlay players, with automatic fallback for stubborn TVs (by @marcelveldt in #5721)
- Add generic LinkPlay speaker support to the WiiM provider (by @marcelveldt in #5729)
- Streaming mode escape hatch now also available on Apple devices (by @marcelveldt in #5730)
- Group WiiM and generic LinkPlay speakers together (by @marcelveldt in #5737)
- Shuffle no longer carries over into the next thing you play (by @marcelveldt in #5740)
- Queueing an album over a radio no longer plays it shuffled (by @marcelveldt in #5747)
- Add missing media click actions (by @marcelveldt in #5764)
- Filter default recommendation rows by provider (by @marcelveldt in #5768)
- Show which provider hit its stream limit when playback stops (by @marcelveldt in #5802)
- Play a track from another provider when its own provider is at the stream limit (by @marcelveldt in #5807)
- Add Spotify Soloist as official backend for Spotify Connect (by @marcelveldt in #5810)
- Add crossfade and loudness normalization settings to Spotify Connect (by @marcelveldt in #5833)
- Send track color over the MilkDrop visualizer relay (by @jozefKruszynski in #5839)
- Improve crossfade buffering and account for realtime streams (by @marcelveldt in #5848)
- Read the MilkDrop visualizer waveform from playback instead of Sendspin (by @jozefKruszynski in #5864)
- Start the next track's crossfade audio while the current one is still playing (by @marcelveldt in #5866)
- Control the Spotify Connect session's queue from Music Assistant (by @marcelveldt in #5880)
- Add a streaming quality setting for Spotify Connect (by @marcelveldt in #5882)
- Show episode descriptions and artwork for Pocket Casts (by @OzGav in #5898)
- Allow lower add to queue token limits and slower refill rates in Party plugin (by @Bulgus in #5904)
- Refuse Spotify accounts that cannot work during setup (by @marcelveldt in #5911)
- Keep your queue when an external source starts playing (by @marcelveldt in #5914)
- Play Spotify through Spotify's own playback engine (by @marcelveldt in #5918)
- Show fuller descriptions for BBC Sounds podcasts and shows (by @OzGav in #5924)
- Add task reports (by @marcelveldt in #5925)
- Improve local album and artist folder matching (by @marcelveldt in #5939)
- Let Music Assistant mix crossfades for Spotify and other realtime sources (by @marcelveldt in #5960)
- Show audio quality for external sources (by @marcelveldt in #5963)
- Support next/previous controls on Google Cast devices (by @MarvinSchenkel in #5970)
- Hide Sendspin token pairing method when PIN/code pairing is available (by @maximmaxim345 in #5975)
- Add per player HEOS playback transition configuration (by @Tommatheussen in #5978)
- Show bit-perfect playback for external sources (by @marcelveldt in #5983)
- Shuffle and repeat now work on a source your speaker runs itself (by @marcelveldt in #5993)
- Use album loudness only for albums you actually played (by @marcelveldt in #5994)
- Faster seeking on Spotify tracks played through Soloist (by @marcelveldt in #6000)
- Keep the home page in step when played state changes (by @OzGav in #6005)
- Add an icon for the `sendspin_source` provider (by @maximmaxim345 in #6023)
- Show pairing codes as dedicated input boxes (by @marcelveldt in #6028)
- Remove the retired local audio provider on installs that never played through it (by @chrisuthe in #6029)
- Give the server a configurable name and external URL (by @marcelveldt in #6031)
- Approve new Sendspin devices with a single click (by @maximmaxim345 in #6035)
- Enable Spotify Connect or AirPlay Receiver from the player's own settings (by @marcelveldt in #6042)
- Keep other players' Spotify Connect and AirPlay devices alive when one daemon fails (by @marcelveldt in #6043)

### 🐛 Bugfixes

- Surface Bandcamp label-released performers as their own artists (by @teancom in #3824)
- Mark players unavailable on controller disconnection for HEOS (by @MarvinSchenkel in #4068)
- Apple Music: Intelligent fallback for deprecated catalog tracks (by @dmoo500 in #4109)
- Smart Playlist: Enrich library tracks with database genres for filtering (by @dmoo500 in #4175)
- Plex: fix bugs, remove dead code and reduce repetition (by @anatosun in #4179)
- Fix translations in Audiobookshelf and iTunes podcasts (by @fmunkes in #4210)
- Translate RadioBrowser browse folder names (by @marcelveldt in #4223)
- Fix Sonos abrupt track switches when reordering an active queue (by @marcelveldt in #4237)
- Trim Provider.to_dict() to match the ProviderInstance schema (by @marcelveldt in #4239)
- Localize MusicMe browse and recommendation section labels (by @marcelveldt in #4278)
- Translate Zvuk Music browse/recommendation labels (by @marcelveldt in #4280)
- Localize hardcoded provider browse and recommendation labels (by @marcelveldt in #4290)
- Admit genuine 4GB hosts via a shared RAM reporting tolerance (by @marcelveldt in #4301)
- Remove stale Cast players that are actually passive multichannel endpoints (by @marcelveldt in #4302)
- Fix live metadata not refreshing for grouped AirPlay players (by @marcelveldt in #4303)
- Pace audio analysis and cap it to half the CPU cores (by @marcelveldt in #4311)
- fastMCP Server: Connect Wizard fixes for reverse-proxy deployments (by @Sawtaytoes in #4313)
- Localize injected protocol output config entries (by @marcelveldt in #4322)
- Fix WebDAV auth deprecation warning (by @OzGav in #4330)
- Fix next-track preload crash for fractional track durations (by @marcelveldt in #4380)
- Handle deleted image files with a typed not-found error (by @OzGav in #4400)
- Pause external sources instead of stopping them (by @marcelveldt in #4401)
- Don't switch a playing group's output protocol when joining a player (by @marcelveldt in #4419)
- Keep AirPlay sync group playing when the leader's stream process crashes (by @marcelveldt in #4424)
- Pre-import numpy in scoped-coverage CI to avoid py3.14 reduction break (by @chrisuthe in #4445)
- Give playback priority over realtime audio analysis (by @marcelveldt in #4449)
- Cap concurrent realtime audio analysis sessions (by @marcelveldt in #4451)
- Fix Local Audio pulse audio syncing, silence, and volume on intial playback (by @iVolt1 in #4453)
- Unsync a player when its power is turned off externally (by @marcelveldt in #4463)
- Fix discover page not loading due to MusicBrainz recommendation scan (by @marcelveldt in #4470)
- Prevent providers picking the same port when starting concurrently (by @marcelveldt in #4472)
- iBroadcast mapping issue with album id's and possible other id's (by @robsonke in #4482)
- Fix QUIC/HTTP-3 debug log spam caused by urllib3-future override (by @MarvinSchenkel in #4485)
- Fix lrclib plain lyrics written to the synced-LRC field (by @chrisuthe in #4489)
- Fix audiobook release_date parsed but never stored (by @chrisuthe in #4490)
- Fix deezer parse_streamable returning Any from a bool function (by @chrisuthe in #4491)
- Handle Spotify's refresh-token changes (by @OzGav in #4494)
- Catch only MusicAssistantError in playlist metadata enrichment (by @dmoo500 in #4499)
- Fix Squeezelite progress bar showing previous track position after track change (by @MarvinSchenkel in #4504)
- Detect stalled source streams when the connection drops mid-playback (by @MarvinSchenkel in #4505)
- Subsonic: Convert provider to StreamType.HTTP (by @khers in #4508)
- Fix first queued item being skipped when playing onto an idle queue (by @marcelveldt in #4514)
- Revert squeezelite-local media_position workaround (#4504) (by @MarvinSchenkel in #4517)
- Honour play-next under shuffle and set the current item when enqueuing onto an empty queue (by @marcelveldt in #4519)
- Don't auto-start playback when an ADD/NEXT onto an idle queue enters dynamic mode (by @marcelveldt in #4521)
- Keep the dynamic queue bounded when adding more sources (by @marcelveldt in #4522)
- Dedupe the queue's sources list so a repeated source shows once (by @marcelveldt in #4524)
- Preserve player queues and their settings across restarts (by @marcelveldt in #4529)
- Fix Spotify connect playback on some Sendspin players (by @maximmaxim345 in #4530)
- Fix smart fades falling back to a hard cut when the incoming track is short (by @MarvinSchenkel in #4535)
- Allow smart playlists through metadata enrichment (by @dmoo500 in #4545)
- Restrict the image palette API to an opaque image id (by @marcelveldt in #4550)
- Prevent path traversal outside the filesystem provider base directory (by @MarvinSchenkel in #4559)
- Stop exposing internal error details in Plex Connect responses (by @MarvinSchenkel in #4563)
- Match NetEase image CDN hostname exactly when upgrading to https (by @MarvinSchenkel in #4564)
- Fix smart playlist artwork not displaying in recommendations (by @dmoo500 in #4571)
- Don't reinstall provider requirements with extras on every startup (by @marcelveldt in #4577)
- Sanitize all control characters in icy-name stream header (by @OzGav in #4595)
- Improve error presentation for folder playback resolution (by @OzGav in #4598)
- Prevent duplicate versions of the same song in dynamic playlist queues (by @marcelveldt in #4603)
- Sample smart playlist seeds evenly in discover mode (by @MarvinSchenkel in #4621)
- Fix media position exceeding duration on squeezelite players (by @MarvinSchenkel in #4623)
- Shuffle smart playlist seed tracks before sampling (by @MarvinSchenkel in #4625)
- Prevent universal player settings loss on startup restore (by @marcelveldt in #4643)
- Advertise both IP families via mDNS and respect a specific bind IP when publishing (by @OzGav in #4646)
- Fix broken album artists filtering (by @OzGav in #4648)
- Fix stale active output protocol on sync group leader after group stop (by @MarvinSchenkel in #4650)
- Fix several bugs in the Jellyfin provider (by @OzGav in #4654)
- Block long-lived token creation for guest accounts (by @MarvinSchenkel in #4661)
- Don't crash DLNA player update on malformed device metadata XML (by @MarvinSchenkel in #4682)
- Fix Spotify authentication failing after recent token changes (by @marcelveldt in #4688)
- Fix guest listen-in race conditions in the party and quiz plugins (by @marcelveldt in #4700)
- Fix Spotify authentication failing until server restart (by @marcelveldt in #4711)
- Show re-authentication prompt when a provider's login fails (by @marcelveldt in #4717)
- Prevent Music Quiz errors with no active game (by @marcelveldt in #4720)
- Recover from corrupt audio analysis cache (by @marcelveldt in #4721)
- Keep provider config values current (by @marcelveldt in #4725)
- Prevent lost Podcast Index library changes (by @marcelveldt in #4726)
- Fix Music Quiz progress for late joiners (by @marcelveldt in #4728)
- Restrict Music Quiz guest queue access (by @marcelveldt in #4729)
- Hide Music Quiz answers until reveal (by @marcelveldt in #4733)
- Remove Music Quiz core privacy changes (by @marcelveldt in #4735)
- Let guests use the active experience (by @marcelveldt in #4737)
- Fix Hitster edge placement (by @marcelveldt in #4741)
- Fix album version parsing and album_versions for filesystem_local provider (by @allmazz in #4746)
- Fix Home Assistant AI and TTS defaults (by @marcelveldt in #4747)
- Fix Hitster answer and reveal flow (by @marcelveldt in #4748)
- Fix Home Assistant startup deadlock (by @marcelveldt in #4749)
- Speed up Music Timeline startup (by @marcelveldt in #4754)
- Reduce Spotify playlist loading requests (by @marcelveldt in #4755)
- Fix silent audio overlays (by @marcelveldt in #4757)
- Fix cancelled shared playback sessions (by @marcelveldt in #4762)
- Unify and simplify deezer flow track fetching (by @jdaberkow in #4766)
- Fix Guess the Song answer choices (by @marcelveldt in #4767)
- Improve Trivia question reliability (by @marcelveldt in #4774)
- Keep Music Quiz listen-in active between songs (by @marcelveldt in #4777)
- Improved SoundCloud artworks for playlists (by @robsonke in #4778)
- Speed up Apple Music radio startup (by @marcelveldt in #4780)
- Fix Plex Connect selecting the wrong track in long queues (by @MarvinSchenkel in #4783)
- Fix AirPlay Receiver losing startup metadata events (by @MarvinSchenkel in #4787)
- Prepare Music Quiz before starting (by @marcelveldt in #4788)
- Decrypt stored Google Drive client secret when re-authorizing (by @OzGav in #4797)
- Bulk-resolve Sonic Similarity candidates to stop event-loop stalls (by @chrisuthe in #4804)
- Fix Music Quiz speaker selection for groups (by @marcelveldt in #4809)
- Fix sync group stopping playback when members are removed mid-regroup (by @MarvinSchenkel in #4815)
- Fix translations in browse view of Audiobookshelf (by @fmunkes in #4820)
- Fix smart fades cutting off the outgoing track when vocal analysis data is stale (by @MarvinSchenkel in #4825)
- Fix squeezelite power control (by @allmazz in #4829)
- Improve remote connection stability (by @marcelveldt in #4831)
- Ignore WiiM's false PLAYING report while no media is loaded (by @marcelveldt in #4844)
- Improve webrtc key file creation (by @arturpragacz in #4847)
- Don't allow ffmpeg to try range requests when using POST data (by @khers in #4850)
- Include synchronized players in audio chains (by @marcelveldt in #4856)
- Report UGP MP3 quality correctly (by @marcelveldt in #4858)
- Sort filesystem browse results in natural order (by @OzGav in #4869)
- Fix: regression: cannot pause/play the Ariacast receiver stream on server side #5647 (by @AirPlr in #4871)
- Make subsonic provider check for extension it uses (by @khers in #4874)
- Fix flow-stream EOF recovery for universal-player-wrapped Cast devices (by @distante in #4878)
- Show AirPlay metadata immediately (by @marcelveldt in #4883)
- Never persist expiring Apple Music artwork URLs (by @teancom in #4884)
- Apply user provider filter to in-library album tracks (by @OzGav in #4885)
- Fix slow album art loading over remote connections (by @MarvinSchenkel in #4889)
- Fix 'Player xy disconnected prematurely...' in MusicCast on pause (by @fmunkes in #4893)
- Hide flow mode sample rate when disabled (by @marcelveldt in #4894)
- Enable 24-bit audio on supported Sonos players (by @marcelveldt in #4895)
- Fix cast group unreachable after leadership handover (by @kiegsgroot in #4896)
- fix(player_queues): reset elapsed_time with the item switch in play_index (by @teancom in #4898)
- Recover Sendspin bridge clients stuck in a stale disabled state (by @OzGav in #4899)
- Fix AirPlay 2 pairing credentials not persisted to live player config (by @Randalix in #4902)
- Restore Siri Remote playback controls (by @marcelveldt in #4903)
- Fix container build: pin numkong to 7.7.0 (7.7.1 ships no wheels) (by @MarvinSchenkel in #4904)
- Fix next-track enqueue after delayed player start (by @MarvinSchenkel in #4906)
- Fix next-track enqueue after dynamic queue reindex (by @MarvinSchenkel in #4911)
- Add priority flag to playlist import background task (by @kiwipaulrob in #4913)
- Fix spontaneous pairing prompts on Apple TVs (by @marcelveldt in #4927)
- Fix player settings being ignored when audio plays via a linked protocol (by @marcelveldt in #4928)
- Keep settings and group memberships when universal players merge or get replaced (by @marcelveldt in #4929)
- Clean up leftover universal player settings after a native player takes over (by @marcelveldt in #4931)
- Fix ghost players created by the server's own AirPlay receivers (by @marcelveldt in #4935)
- Release the active output protocol when a wrapped player's session ends (by @marcelveldt in #4937)
- Fix controls for bridged AirPlay groups (by @marcelveldt in #4950)
- Stop recurring Apple TV pairing prompts from control-channel flapping (by @marcelveldt in #4954)
- Setup flow callback: keep params as plain strings (by @marcelveldt in #4955)
- Drop the AirPlay --ptp-follow clock-follow path (by @marcelveldt in #4956)
- Keep AirPlay warm playback reliable (by @marcelveldt in #4957)
- AirPlay companion control follow-ups (by @marcelveldt in #4959)
- Preserve AirPlay cleanup cancellation (by @marcelveldt in #4960)
- Keep AirPlay bridge helpers ordered (by @marcelveldt in #4961)
- Fix missing AirPlay cover art (by @marcelveldt in #4984)
- Resume synced AirPlay groups after pausing (by @marcelveldt in #4985)
- Fix draft release lookup (by @marcelveldt in #5000)
- Add release recovery source SHA (by @marcelveldt in #5003)
- Fix draft release recovery (by @marcelveldt in #5007)
- Allow immutable draft discovery (by @marcelveldt in #5009)
- Allow draft asset recovery (by @marcelveldt in #5011)
- Ignore removed library artists (by @marcelveldt in #5014)
- Friendlier setup-flow errors (AirPlay pairing, Spotify dev step) (by @marcelveldt in #5019)
- Strip trailing NUL from MusicBrainz UFID recording MBID (by @geofffranks in #5020)
- Harden the setup flow engine (by @marcelveldt in #5022)
- Complete setup flow translations for late-migrated providers (by @marcelveldt in #5024)
- Fix AirPlay players being marked off while streaming (by @marcelveldt in #5029)
- Keep AirPlay protocol selection automatic (by @marcelveldt in #5031)
- Keep own config entries for control-only players (by @marcelveldt in #5036)
- Fix server hanging on startup (by @marcelveldt in #5040)
- Clarify Spotify developer key setup (by @marcelveldt in #5041)
- Fix bit-perfect AirPlay playback (by @marcelveldt in #5042)
- Update players immediately after setup (by @marcelveldt in #5043)
- Remove duplicate setup URL help (by @marcelveldt in #5046)
- Fix duplicate setup instructions (by @marcelveldt in #5049)
- Fix outdated Home Assistant token help text (by @marcelveldt in #5050)
- Fix HomePods muting themselves and ignoring volume changes (by @marcelveldt in #5051)
- Fix AirPlay speakers drifting out of sync in a group (by @marcelveldt in #5052)
- Fix providers that could no longer be added (by @marcelveldt in #5053)
- Fix playback on devices whose AirPlay output still needs pairing (by @marcelveldt in #5065)
- Don't start playing music after an announcement when nothing was playing (by @marcelveldt in #5068)
- Fix Spotify Connect multiple instances (by @marcelveldt in #5070)
- Fix provider setup flows (by @marcelveldt in #5072)
- Keep playback controls loading until the player really starts (by @marcelveldt in #5075)
- Handle remote storage going away during a library sync (by @OzGav in #5076)
- ariacast_receiver: fix tests (by @meiser79 in #5077)
- Fix pause failing on Cast devices streaming via Sendspin (by @MarvinSchenkel in #5083)
- Add icon for background tasks core module (by @stvncode in #5084)
- Fix bit-perfect status for lossy sources (by @marcelveldt in #5087)
- Fix Audiobookshelf configuration loading (by @marcelveldt in #5088)
- Play the track you selected when shuffle is on (by @marcelveldt in #5092)
- Fix AirPlay players joining a playing group out of sync (by @marcelveldt in #5098)
- Fix volume limit enforcement for players with redirected volume control (by @OzGav in #5102)
- Show protocol-connected speakers in the Music Quiz speaker picker (by @MarvinSchenkel in #5103)
- Don't apply volume normalization to sound effects (by @MarvinSchenkel in #5105)
- Keep AI Radio segments in order and add a shuffle toggle (by @MarvinSchenkel in #5106)
- Fix Yandex My Wave stopping after initial batch (by @alectogeek in #5107)
- Automatically re-join AirPlay group members after a brief connection loss (by @marcelveldt in #5112)
- Don't render announcements twice when a player sends a HEAD request (by @marcelveldt in #5113)
- Measure true peak during loudness analysis (by @MarvinSchenkel in #5118)
- Remove stale Audiobookshelf playback sessions to avoid repeated sync failures (by @foobarth in #5120)
- Reduce deezer-python-gql log verbosity to match provider level (by @foobarth in #5121)
- Don't start unrelated music when pressing play on an empty queue (by @marcelveldt in #5124)
- Fix remote access flooding the log with ICE and TURN warnings (by @MarvinSchenkel in #5125)
- Don't show the dashboard keepalive as active playback on cast players (by @MarvinSchenkel in #5127)
- Sendspin: freeze playback progress before tearing down the push stream (by @chrisuthe in #5129)
- Keep an AI Radio show and its queue in sync when either one stops (by @MarvinSchenkel in #5130)
- Snapshot Sendspin playback progress at natural end of stream (by @chrisuthe in #5131)
- Support password-protected AirPlay speakers (by @marcelveldt in #5134)
- Reconfiguring an AirPlay player can now redo or reset its pairing (by @marcelveldt in #5135)
- Detect password-protected AirPlay devices more reliably (by @marcelveldt in #5147)
- Use one source of truth for AirPlay password announcements (by @marcelveldt in #5148)
- Reduce WebRTC and WiiM log noise when debug logging is enabled (by @MarvinSchenkel in #5153)
- End dashboard sessions with a warning when the receiver dies unexpectedly (by @MarvinSchenkel in #5157)
- Fix Bose SoundTouch preset search and assignment (by @Odn0 in #5158)
- Fix startup provider failures and show which provider needs attention (by @marcelveldt in #5162)
- Fix Recently played dropping explicit track plays and logging empty containers (by @chrisuthe in #5163)
- Library item counts now respect the user's provider filter (by @chrisuthe in #5165)
- Mount the NFS export as configured and scan the Subfolder inside it (by @chrisuthe in #5167)
- Fix AirPlay noise bursts and group sync issues on Apple devices (by @marcelveldt in #5168)
- Pick a new go-librespot API port when the configured one is unavailable (by @OzGav in #5169)
- Clear stale library IDs in Audiobookshelf sync and validate cache on startup (by @foobarth in #5172)
- Stop log flooding and retry storms when artwork fails to download (by @marcelveldt in #5174)
- Stop re-sending unchanged album art around AirPlay track changes (by @marcelveldt in #5182)
- Fix late-joining AirPlay players starting out of sync (by @marcelveldt in #5186)
- Fix editability for owned YouTube Music playlists (by @seppegadeyne in #5187)
- Fix providers wrongly showing a setup error when they loaded fine (by @marcelveldt in #5190)
- Fix rejoining AirPlay players that start out of sync when their clock is slow to lock (by @marcelveldt in #5191)
- Fix SMB and NFS shares failing to reconnect after a reload (by @marcelveldt in #5192)
- Wait for a running library sync to stop before unloading a provider (by @marcelveldt in #5197)
- Show the full track length after seeking (by @marcelveldt in #5198)
- Fix providers that depend on another provider failing to start (by @marcelveldt in #5200)
- Stop one component's log level from flooding the log with unrelated messages (by @marcelveldt in #5203)
- Fix playability of plain stream URLs and handle verification of URIs gracefully (by @fmunkes in #5204)
- Do not update the playback position when we are not playing in MusicCast (by @fmunkes in #5205)
- Don't let one bad Home Assistant entity break the whole HA integration (by @OzGav in #5206)
- Fix squeezelite players stuck unavailable after restart  (by @gdesmott in #5207)
- Remove the extra delay when starting a single AirPlay speaker (by @marcelveldt in #5208)
- Keep the account login dialog in step with the browser (by @marcelveldt in #5209)
- Fix speakers joining a playing group out of sync (by @marcelveldt in #5210)
- Fix Music Timeline bonus questions running out of answer options (by @marcelveldt in #5212)
- Improve Music Timeline song variety and release years (by @marcelveldt in #5213)
- Show when a Music Quiz game is restarting (by @marcelveldt in #5214)
- Load the Home Assistant settings much faster on large setups (by @marcelveldt in #5216)
- Fix AirPlay 2 speakers playing silence on multi-homed hosts (by @marcelveldt in #5219)
- Fix AirPlay speakers playing behind when grouped with a Sendspin player (by @marcelveldt in #5220)
- Fix a group start recording an instant it never used (by @marcelveldt in #5223)
- Keep speakers playing when a group switches output (by @marcelveldt in #5225)
- Fix Flow Mode progress after abandoned stream probes (by @alectogeek in #5228)
- Fix seek progress snapback before stream restart (by @alectogeek in #5229)
- Redact authorization headers from request logs (by @teancom in #5236)
- Wait for every group member's clock before anchoring playback (by @marcelveldt in #5237)
- Fix one bad join code locking out all other guests (by @marcelveldt in #5243)
- Use original release years for Music Timeline songs (by @marcelveldt in #5250)
- Announce preset changes when an impulse response is removed (by @OzGav in #5256)
- Use whitelist for MusicBrainz artist types in recommendations (by @dmoo500 in #5260)
- Keep Music Quiz lyrics in step with the audio (by @marcelveldt in #5263)
- Fix Home Assistant connection drop on large entity registries (by @marcelveldt in #5270)
- Allow multiple sessions in Audiobookshelf - fixes autoplay behavior (by @fmunkes in #5275)
- Fix muting being blocked by the volume control setting (by @marcelveldt in #5285)
- Fix media details occasionally resolving to the wrong item (by @marcelveldt in #5288)
- Remove spurious error log entries for shared requests (by @marcelveldt in #5295)
- Align Spotify app volume with MA player volume on connection (by @OzGav in #5303)
- Ensure login providers endpoint doesn't crash when HA provider has no config URL (by @OzGav in #5304)
- Recover a bridged AirPlay speaker when its stream process dies (by @marcelveldt in #5311)
- Remove phantom concurrent task sliders (by @OzGav in #5317)
- Fix Sendspin setup flow (by @arturpragacz in #5318)
- Only show library sync deletions setting for providers with library sync (by @OzGav in #5320)
- Bring a bridged AirPlay speaker back into its group after a failed start (by @marcelveldt in #5323)
- Recover a local audio device when its output stream dies (by @marcelveldt in #5325)
- Fix AirPlay volume changes being lost around stream start (by @marcelveldt in #5328)
- Make the Mono output channels option work on all players (by @marcelveldt in #5329)
- Apple Music: recover from throttled requests in ~1s instead of stalling playback (by @MarvinSchenkel in #5333)
- Use original release years for Trivia questions (by @marcelveldt in #5350)
- Fail unconfirmed AirPlay starts and wait for every speaker's clock (by @marcelveldt in #5352)
- Fix bridged AirPlay speakers going silent or double-started (by @marcelveldt in #5354)
- Resolve OpenSubsonic playlist tracks without per-track album and lyrics fetches (by @GraysonCAdams in #5359)
- Fix mute command failing on group players (by @marcelveldt in #5364)
- Better crossfades on tracks with long outros, ambient blends and mastered fade-outs (by @MarvinSchenkel in #5365)
- Deepen the AirPlay buffer for LinkPlay devices instead of dropping PTP (by @marcelveldt in #5369)
- Fix missing mute control for universal group players (by @marcelveldt in #5375)
- Keep a mono sound effect at the same volume as a stereo one (by @marcelveldt in #5376)
- Fix guests keeping access after party guest access is switched off (by @marcelveldt in #5380)
- Fix playback stopping after the first track on grouped Sonos speakers (by @marcelveldt in #5385)
- Change ABC radio monochrome icon from black to white (by @OzGav in #5392)
- Keep the chosen metadata language when other settings are saved (by @marcelveldt in #5396)
- Fix Pocket Casts sync failing on episodes without a duration (by @OzGav in #5397)
- Keep manually set radio name and artwork in playlists (by @OzGav in #5404)
- Plex: fix artist top tracks always being empty (by @MarvinSchenkel in #5405)
- Fix Bluesound players cutting off the end of a track (by @marcelveldt in #5408)
- Fix playback from Home Assistant failing with a permission error (by @MarvinSchenkel in #5410)
- Fix cast dashboards freezing for players with reserved characters in their id (by @MarvinSchenkel in #5415)
- Fix playback stopping after an AI Radio announcement (by @MarvinSchenkel in #5416)
- Impersonate users by auth provider link (by @arturpragacz in #5417)
- Keep a synced pair of speakers muted when the group volume changes (by @marcelveldt in #5420)
- Fix Sonos connections lingering after a provider reload (by @marcelveldt in #5433)
- Say which type failed when JSON serialization fails (by @OzGav in #5439)
- Show player settings in your own language again (by @marcelveldt in #5447)
- Keep simulated-mute speakers muted when the group volume changes (by @marcelveldt in #5449)
- Remove the last spurious error log entries for shared work (by @marcelveldt in #5453)
- Fix AirPlay software volume attenuating stream when another control owns volume (by @OzGav in #5454)
- Fix slow Home Assistant logins when a provider fails to finish loading (by @OzGav in #5455)
- Fix a stray error in the log when a Cast speaker fails to join a group (by @marcelveldt in #5470)
- Play announcements on muted speakers (by @marcelveldt in #5474)
- Fix the OpenAI Compatible provider failing to load (by @marcelveldt in #5487)
- Fix playlists not loading in Home Assistant (by @marcelveldt in #5489)
- Fix Apple TV now-playing screen losing progress and artwork (by @marcelveldt in #5490)
- Report a clear error when AI Radio TTS generation fails (by @MarvinSchenkel in #5497)
- Skip the provider search for an empty search query (by @MarvinSchenkel in #5500)
- Ignore incoming media update events while starting HEOS playback (by @Tommatheussen in #5503)
- Fix filesystem sync never converging on changed files (by @MarvinSchenkel in #5506)
- Fix file shares importing nothing and hiding playlists (#6019) (by @OzGav in #5510)
- Skip unreachable IPv6 addresses when connecting to Cast devices (by @OzGav in #5513)
- Fix broken playlists page after upgrading from stable to beta (by @marcelveldt in #5515)
- Account for deleted metadata in a provider sync of audiobookshelf (by @fmunkes in #5516)
- Fix MusicCast zone2/main-sync players never refreshing outside UDP push (by @bsny in #5517)
- Report a failed Cast receiver app launch instead of ignoring it (by @OzGav in #5520)
- Keep the full duration of an audiobook when resuming mid-book (by @marcelveldt in #5524)
- Fix player not coming back after disabling and removing it (by @marcelveldt in #5525)
- Resolve OpenSubsonic search and top tracks without per-track lyrics fetches (by @GraysonCAdams in #5526)
- Make an author or narrator playable (by @fmunkes in #5532)
- Open Subsonic: Fix extension name (by @khers in #5536)
- Don't resolve a filesystem image path that points at a directory (by @chrisuthe in #5543)
- Play announcements on muted speakers that announce natively (by @marcelveldt in #5549)
- Enrich matched playlist entries with provider metadata during import (by @OzGav in #5554)
- Stop Sonos S1 speakers from dropping on a single missed request (by @OzGav in #5556)
- Fix missing artists on Apple Music playlist tracks (by @MarvinSchenkel in #5558)
- Universal Players no longer come back as a brand new player (by @OzGav in #5559)
- Keep events and settings working when a path is not valid UTF-8 (by @OzGav in #5563)
- Fix Spotify playback (by @marcelveldt in #5568)
- Fix minor typo in strings.json (by @dovy6 in #5569)
- Keep bridged AirPlay speakers in sync after a seek or track change (by @marcelveldt in #5570)
- Update strings for radio stations settings for OpenSubsonic Provider (by @frjol in #5572)
- Fix a brief audio hiccup on the first playback after starting the server (by @marcelveldt in #5577)
- Only return the Phish artist when the query matches its name (by @OzGav in #5583)
- Fix guests seeing another guest's web player (by @maximmaxim345 in #5590)
- Fix sync group not re-forming after a leader switch (by @marcelveldt in #5595)
- Fix Spotify pairing authorization (by @marcelveldt in #5599)
- Improve live source playback compatibility (by @marcelveldt in #5600)
- Fix sync group breaking up when the leader is removed during playback (by @marcelveldt in #5606)
- Restore OpenSubsonic track artwork in playlist listings (by @MarvinSchenkel in #5607)
- Fix music not resuming on WiiM speakers after a group change (by @MarvinSchenkel in #5609)
- Fix the new gPodder config flow (by @fmunkes in #5614)
- Fix the Audible provider's setup flow (by @fmunkes in #5616)
- Fix Edifier and other older LinkPlay speakers playing silently over AirPlay (by @marcelveldt in #5618)
- Fix Cast players ignoring media errors and the receiver app setting (by @OzGav in #5622)
- Report an expired YouTube Music cookie instead of a raw parse error (by @MarvinSchenkel in #5629)
- Fix smart playlist removal from recommendations and add auto-refresh (by @dmoo500 in #5641)
- Announcements no longer restart the Cast session (by @marcelveldt in #5644)
- Cast devices are freed up again when playback ends (by @marcelveldt in #5654)
- Fix AirPlay speaker joining a group at full volume (by @marcelveldt in #5668)
- Album art keeps showing when its provider has a hiccup (by @marcelveldt in #5671)
- Show why AI Radio speech generation failed (by @marcelveldt in #5680)
- Failed tracks are no longer requested twice from the same provider (by @marcelveldt in #5682)
- Music from a NAS comes back on its own after a short outage (by @marcelveldt in #5683)
- Sonos no longer restarts Spotify instead of your queue (by @marcelveldt in #5688)
- Restricted users no longer end up with an empty library (by @OzGav in #5690)
- Player settings that need a stream restart now apply right away (by @marcelveldt in #5691)
- Hue lights sync no longer restarts when you change brightness or colour mode (by @marcelveldt in #5698)
- Fix Spotify playlists failing to load (by @marcelveldt in #5703)
- AirPlay speakers no longer stay loud after an announcement (by @marcelveldt in #5704)
- Prevent WiiM errors with external group members (by @marcelveldt in #5708)
- Group volume no longer undoes a speaker you turned down yourself (by @marcelveldt in #5710)
- Fix Home Assistant players showing an external source while Music Assistant is playing (by @marcelveldt in #5713)
- Fix Cyrillic track and album names showing as question marks (by @marcelveldt in #5718)
- Stop asking for a password on AirPlay devices that never had one (by @marcelveldt in #5720)
- Apple TV players no longer get stuck on a paused app after losing their connection (by @marcelveldt in #5722)
- Read CUE sheets and playlists in legacy codepages more reliably (by @marcelveldt in #5724)
- Preserve flow source errors (by @teancom in #5725)
- Fix pause on Sonos S1 speakers stopping playback instead (by @marcelveldt in #5736)
- Skip DRM protected Soundcloud tracks on import (by @robsonke in #5738)
- Don't parse error pages as radio playlists (by @marcelveldt in #5739)
- Recover AirPlay playback after dropouts (by @marcelveldt in #5750)
- Make the MilkDrop visualizer work on players that reach Sendspin through a linked output (by @jozefKruszynski in #5751)
- Refresh CUE metadata after encoding fixes (by @marcelveldt in #5754)
- Prevent skipped tracks from resuming too far ahead (by @marcelveldt in #5757)
- Radio shuffle resets after queue transfer (by @marcelveldt in #5758)
- Prevent hidden audio stream failures (by @marcelveldt in #5759)
- Fix radioparadise metadata flapping (by @teancom in #5762)
- Prevent track loss when merging duplicates (by @marcelveldt in #5769)
- Improve library matching across providers (by @marcelveldt in #5770)
- Improve album edition matching (by @marcelveldt in #5771)
- Match album editions across providers (by @marcelveldt in #5776)
- Repair duplicate albums automatically (by @marcelveldt in #5780)
- Tidal: fix search against the new filter[query] endpoint (spec 1.10.101) (by @jozefKruszynski in #5781)
- Improve duplicate detection across music providers (by @marcelveldt in #5783)
- Fix web players losing their queue when they switch role (by @marcelveldt in #5784)
- Keep player access restrictions intact when a player is replaced (by @marcelveldt in #5785)
- Fix sporadic stutter when playing live audio sources (by @marcelveldt in #5789)
- Stop adding the same album twice when providers disagree on the details (by @marcelveldt in #5790)
- Match artists across providers more reliably (by @marcelveldt in #5791)
- Repair duplicate tracks that are already in the library (by @marcelveldt in #5792)
- Keep a player usable when its saved queue cannot be read (by @marcelveldt in #5793)
- Repair albums that are already duplicated in your library (by @marcelveldt in #5798)
- Keep a library sync going when one item fails (by @marcelveldt in #5799)
- Fix white noise when playing DTS 5.1 audio packed inside WAV (by @vintvinst in #5803)
- Fix marking podcast episodes and audiobooks as played from the Discover rows (by @chrisuthe in #5825)
- Fix the flow-mode 'next' command item for Cast children of Universal Players (by @OzGav in #5836)
- Keep line breaks in metadata out of builtin M3U playlist files (by @OzGav in #5837)
- Fix AI Radio weather segments announcing wrong or invented weather (by @MarvinSchenkel in #5838)
- Fix AI Radio DJs reporting weather in Celcius when the country uses Fahrenheit (by @MarvinSchenkel in #5841)
- Fixes an issue where tracks from Niconico Provider cannot be played (by @Shi-553 in #5842)
- Fix Plex Connect duplicating tracks on play queue refresh (by @chrisuthe in #5852)
- Stop a track refresh from wiping its album and artist details (by @marcelveldt in #5855)
- Fix ABC Radio Network documentation URL typo in manifest.json (by @OzGav in #5857)
- Include genre_aliases in genre summary listings (by @jozefKruszynski in #5858)
- Fix a resume seeking far past the track end after an output protocol handover (by @MarvinSchenkel in #5860)
- Fix static on hi-res AirPlay speakers in compatibility mode (by @OzGav in #5862)
- Fix play count going negative when marking an unfinished item as unplayed (by @chrisuthe in #5865)
- Keep shuffle on when you play something new (by @marcelveldt in #5867)
- Ensure gapless playback in MusicCast after security hardening (by @fmunkes in #5871)
- Signal a position jump when an incomplete anchor becomes complete (by @jozefKruszynski in #5872)
- Don't empty the queue while loading what you picked next (by @marcelveldt in #5873)
- Release Spotify Connect when you clear the queue (by @marcelveldt in #5875)
- Restore setup values that were dropped before they could be migrated (by @OzGav in #5878)
- Keep autoplay running when a provider fails (by @marcelveldt in #5885)
- Hide capture-only devices from universal groups (by @marcelveldt in #5886)
- Keep capture-only Sendspin devices out of groups (by @marcelveldt in #5889)
- Honor playback speed in the visualizer tap and cancel stale beat hydration (by @jozefKruszynski in #5891)
- Fix WiiM players not reporting state after a restart (by @MarvinSchenkel in #5893)
- Fix misleading errors when Home Assistant TTS fails (by @MarvinSchenkel in #5897)
- Fix nugs.net playback for promo and trial subscriptions (by @OzGav in #5899)
- Fix Audible podcast sync skipping Periodical series (by @OzGav in #5907)
- Dissolve sync group when a playback start never materializes (by @OzGav in #5908)
- Fix Audible querying the old marketplace after a locale change (by @OzGav in #5909)
- Keep the Spotify session alive when it moves to another player (by @marcelveldt in #5910)
- Improve Audible sign-in setup (by @marcelveldt in #5915)
- Don't parse playlist items already in the database (by @OzGav in #5916)
- Add Symfonisk Table Lamp to Non-Hi Res models (by @OzGav in #5917)
- Fix missing played status on podcast episode details page (by @OzGav in #5927)
- Fix podcast episodes showing in the wrong order (by @OzGav in #5929)
- Fix AirPlay players stuck 'playing' from a stale snapshot (by @teancom in #5938)
- AI DJ no longer announces the wrong day of the week (by @MarvinSchenkel in #5947)
- Smart fades no longer discards every plan on tracks with a mastered fade-out (by @MarvinSchenkel in #5949)
- 'Play next' now really plays the chosen track next on a dynamic queue (by @MarvinSchenkel in #5950)
- Fix Flow Mode sample rate setting being locked for players with enforced flow mode (by @vintvinst in #5955)
- Fix Spotify Connect playback not starting (by @marcelveldt in #5957)
- Fix slow player response after pausing an external source (by @marcelveldt in #5961)
- Announcements use the speaker's own announcement feature first (by @marcelveldt in #5974)
- Fix mid-track silence on AirPlay receivers that need an explicit progress anchor (by @MarvinSchenkel in #5976)
- Fix announcement volume and mute handling on AirPlay speakers (by @marcelveldt in #5977)
- Use album loudness only when tracks really play as part of an album (by @marcelveldt in #5981)
- Notice when Spotify playback loses its pairing (by @marcelveldt in #5987)
- Seeking or resuming a Spotify track no longer cuts it off mid-song (by @marcelveldt in #5992)
- Add dark theme icon for MilkDrop Visualizer (by @jozefKruszynski in #6007)
- Spotify Connect no longer disappears when a different account connects (by @marcelveldt in #6019)
- Selecting a source no longer takes five seconds to start playing (by @marcelveldt in #6021)
- Cancel in-flight finalizes before freeing analysis models (by @chrisuthe in #6024)
- Retry Sonic Analysis when a track loses its CLAP windows (by @chrisuthe in #6034)

### 🎨 Frontend Changes

- Add scroll to description dialog for long descriptions (by @dmoo500 in [#1908](https://github.com/music-assistant/frontend/pull/1908))
- Add field icons to smart playlist rules (by @dmoo500 in [#1866](https://github.com/music-assistant/frontend/pull/1866))
- Fix settings breadcrumb for disabled provider instances (by @OzGav in [#1909](https://github.com/music-assistant/frontend/pull/1909))
- Consume server-resolved translations for server-provided strings (by @marcelveldt in [#1911](https://github.com/music-assistant/frontend/pull/1911))
- Add explicit_only filter to smart playlist rules (by @dmoo500 in [#1865](https://github.com/music-assistant/frontend/pull/1865))
- Remove server-resolved strings from the locale files (by @marcelveldt in [#1912](https://github.com/music-assistant/frontend/pull/1912))
- Use ExplicitIcon for explicit content field in smart playlist rules (by @dmoo500 in [#1924](https://github.com/music-assistant/frontend/pull/1924))
- Use server-provided genre descriptions (by @marcelveldt in [#1923](https://github.com/music-assistant/frontend/pull/1923))
- Reconnect the built-in player after a dropped connection (by @marcelveldt in [#1910](https://github.com/music-assistant/frontend/pull/1910))
- Use server-resolved background-task names (drop client-side translation) (by @marcelveldt in [#1925](https://github.com/music-assistant/frontend/pull/1925))
- Render player option and sound mode labels localized by the server (by @marcelveldt in [#1932](https://github.com/music-assistant/frontend/pull/1932))
- Use toast notifications for config flow errors instead of browser alerts (by @marcelveldt in [#1929](https://github.com/music-assistant/frontend/pull/1929))
- Provider status indicator and clearer error reporting (by @marcelveldt in [#1927](https://github.com/music-assistant/frontend/pull/1927))
- Drop server-stripped translation fields from frontend types (by @marcelveldt in [#1931](https://github.com/music-assistant/frontend/pull/1931))
- Remove leftover and dead translation keys from the frontend (by @marcelveldt in [#1933](https://github.com/music-assistant/frontend/pull/1933))
- fix(i18n): replace edit by save (by @kissu in [#1856](https://github.com/music-assistant/frontend/pull/1856))
- Move "refresh" button to the toolbar for playlists (by @ijc in [#1930](https://github.com/music-assistant/frontend/pull/1930))
- Localize frontend-injected config entry categories (by @marcelveldt in [#1938](https://github.com/music-assistant/frontend/pull/1938))
- Stop play button animation with external source (by @OzGav in [#1935](https://github.com/music-assistant/frontend/pull/1935))
- Always expand players when clicking the player button from the 'now playing' screen ([#60](https://github.com/music-assistant/frontend/pull/60)) (by @joperafe in [#1944](https://github.com/music-assistant/frontend/pull/1944))
- Pnpm switch (by @stvncode in [#1951](https://github.com/music-assistant/frontend/pull/1951))
- Lokalise translations update (by @[github-actions[bot]](https://github.com/apps/github-actions) in [#1955](https://github.com/music-assistant/frontend/pull/1955))
- Add Start Radio to the queue item menu and drop redundant move up/down (by @marcelveldt in [#1963](https://github.com/music-assistant/frontend/pull/1963))
- Add Lucide icon picker with custom MA device icons for player settings (by @dmoo500 in [#1779](https://github.com/music-assistant/frontend/pull/1779))
- Fix drodpdown offset + width (by @stvncode in [#1968](https://github.com/music-assistant/frontend/pull/1968))
- Restore the player settings entry in the player menu (by @marcelveldt in [#1969](https://github.com/music-assistant/frontend/pull/1969))
- Lokalise: Translations update (by @marcelveldt in [#1971](https://github.com/music-assistant/frontend/pull/1971))
- Include icon aliases in IconPicker search results (by @dmoo500 in [#1972](https://github.com/music-assistant/frontend/pull/1972))
- Add smart shuffle indicator to the player (by @marcelveldt in [#1987](https://github.com/music-assistant/frontend/pull/1987))
- Restore timeline progress bar spacing in the player bar (by @MarvinSchenkel in [#1994](https://github.com/music-assistant/frontend/pull/1994))
- Restore progress bar fill thickness and time-label spacing (by @MarvinSchenkel in [#1997](https://github.com/music-assistant/frontend/pull/1997))
- Show per-option description in config-entry select (by @marcelveldt in [#2003](https://github.com/music-assistant/frontend/pull/2003))
- Convert player protocol section to a shadcn accordion (by @marcelveldt in [#2011](https://github.com/music-assistant/frontend/pull/2011))
- Extract the player protocol section into a dedicated component (by @marcelveldt in [#2015](https://github.com/music-assistant/frontend/pull/2015))
- Show the base protocol for bridged outputs and explain their locked toggle (by @marcelveldt in [#2017](https://github.com/music-assistant/frontend/pull/2017))
- Exclude parent directory ("..") item from selection in browse mode (by @MarvinSchenkel in [#2029](https://github.com/music-assistant/frontend/pull/2029))
- Lokalise translations update (by @[github-actions[bot]](https://github.com/apps/github-actions) in [#2032](https://github.com/music-assistant/frontend/pull/2032))
- Show track BPM and musical key on the track details page (by @MarvinSchenkel in [#2034](https://github.com/music-assistant/frontend/pull/2034))
- Add issue chooser redirecting to the support repo (by @marcelveldt in [#2040](https://github.com/music-assistant/frontend/pull/2040))
- Add Music Quiz game interface (by @TimoPtr in [#2010](https://github.com/music-assistant/frontend/pull/2010))
- Make release workflows aware of stable patch builds (by @marcelveldt in [#2058](https://github.com/music-assistant/frontend/pull/2058))
- Keep Music Quiz players connected (by @marcelveldt in [#2066](https://github.com/music-assistant/frontend/pull/2066))
- Lokalise: Translations update (by @marcelveldt in [#2093](https://github.com/music-assistant/frontend/pull/2093))
- Fix diagnostics settings breadcrumb (by @MarvinSchenkel in [#2097](https://github.com/music-assistant/frontend/pull/2097))
- Choose where Music Quiz plays (by @marcelveldt in [#2107](https://github.com/music-assistant/frontend/pull/2107))
- Improve Music Quiz playback flow (by @marcelveldt in [#2122](https://github.com/music-assistant/frontend/pull/2122))
- Share party and quiz invitations (by @marcelveldt in [#2125](https://github.com/music-assistant/frontend/pull/2125))
- Lokalise translations update (by @[github-actions[bot]](https://github.com/apps/github-actions) in [#2138](https://github.com/music-assistant/frontend/pull/2138))
- Also send updates when artist or title changes (by @joostlek in [#2152](https://github.com/music-assistant/frontend/pull/2152))
- Show complete audio processing details (by @marcelveldt in [#2127](https://github.com/music-assistant/frontend/pull/2127))
- Polish audio processing details (by @marcelveldt in [#2156](https://github.com/music-assistant/frontend/pull/2156))
- Lokalise translations update (by @[github-actions[bot]](https://github.com/apps/github-actions) in [#2175](https://github.com/music-assistant/frontend/pull/2175))
- Load provider icons on demand via the providers/icon command (by @MarvinSchenkel in [#2178](https://github.com/music-assistant/frontend/pull/2178))
- Refactor recommendations to be lazy loaded (by @chrisuthe in [#2141](https://github.com/music-assistant/frontend/pull/2141))
- Remote access: reassemble chunked HTTP-proxy responses (by @MarvinSchenkel in [#2183](https://github.com/music-assistant/frontend/pull/2183))
- Reduce PWA startup precache (by @MarvinSchenkel in [#2185](https://github.com/music-assistant/frontend/pull/2185))
- Register transport listeners before connecting (by @MarvinSchenkel in [#2187](https://github.com/music-assistant/frontend/pull/2187))
- Support dashboards on older Cast runtimes (by @MarvinSchenkel in [#2191](https://github.com/music-assistant/frontend/pull/2191))
- Fix TV dashboard rendering (by @MarvinSchenkel in [#2194](https://github.com/music-assistant/frontend/pull/2194))
- Use bot for automated releases (by @marcelveldt in [#2193](https://github.com/music-assistant/frontend/pull/2193))
- Guided setup flow UI for providers and players (by @marcelveldt in [#2192](https://github.com/music-assistant/frontend/pull/2192))
- Fix Android TV dashboard rendering and tidy the now-playing layout (by @MarvinSchenkel in [#2200](https://github.com/music-assistant/frontend/pull/2200))
- Config action buttons use the dedicated invoke_action commands (by @marcelveldt in [#2204](https://github.com/music-assistant/frontend/pull/2204))
- Core config action buttons use the invoke_action command (by @marcelveldt in [#2209](https://github.com/music-assistant/frontend/pull/2209))
- Fix setup flow dialog stuck on spinner after launch (by @marcelveldt in [#2210](https://github.com/music-assistant/frontend/pull/2210))
- Keep setup-required players readable (by @marcelveldt in [#2212](https://github.com/music-assistant/frontend/pull/2212))
- Fix login behind Home Assistant ingress (by @marcelveldt in [#2216](https://github.com/music-assistant/frontend/pull/2216))
- Larger now-playing dashboard text on small cast displays (by @MarvinSchenkel in [#2218](https://github.com/music-assistant/frontend/pull/2218))
- Remove the horizontal scroll on discover page in mobile (by @stvncode in [#2221](https://github.com/music-assistant/frontend/pull/2221))
- Revert "Add convolution DSP filter with impulse response library" (by @stvncode in [#2222](https://github.com/music-assistant/frontend/pull/2222))
- Lokalise translations update (by @[github-actions[bot]](https://github.com/apps/github-actions) in [#2226](https://github.com/music-assistant/frontend/pull/2226))
- Drop the AI Radio clear-queue-on-start option (by @MarvinSchenkel in [#2230](https://github.com/music-assistant/frontend/pull/2230))
- Show that a queue finished playing (by @marcelveldt in [#2234](https://github.com/music-assistant/frontend/pull/2234))
- Add support for Audiobook collections (by @fmunkes in [#2155](https://github.com/music-assistant/frontend/pull/2155))
- Fix untranslated text in the interface (by @marcelveldt in [#2244](https://github.com/music-assistant/frontend/pull/2244))
- Add convolution DSP filter with impulse response library (by @OzGav in [#2223](https://github.com/music-assistant/frontend/pull/2223))
- Fix the media session progress bar throwing on every position update (by @MarvinSchenkel in [#2267](https://github.com/music-assistant/frontend/pull/2267))
- Adapt fe and icon picker with the new icon set (by @stvncode in [#2264](https://github.com/music-assistant/frontend/pull/2264))
- Show the party guest now-playing marker on the track that is playing (by @marcelveldt in [#2278](https://github.com/music-assistant/frontend/pull/2278))
- Fix skip forward/backward in the OS media notification (by @marcelveldt in [#2271](https://github.com/music-assistant/frontend/pull/2271))
- Add Timeline view for MusicBrainz artist events (by @dmoo500 in [#2042](https://github.com/music-assistant/frontend/pull/2042))
- Search for a Home Assistant entity to use as a player control (by @marcelveldt in [#2316](https://github.com/music-assistant/frontend/pull/2316))
- Make test fixtures match the real API models (by @marcelveldt in [#2337](https://github.com/music-assistant/frontend/pull/2337))
- Improve player control spacing (by @marcelveldt in [#2349](https://github.com/music-assistant/frontend/pull/2349))
- Music Quiz dashboard for TVs and casting (by @MarvinSchenkel in [#2352](https://github.com/music-assistant/frontend/pull/2352))
- Roboto (by @stvncode in [#2376](https://github.com/music-assistant/frontend/pull/2376))
- Fix Music Quiz getting stuck for non-English users (by @marcelveldt in [#2366](https://github.com/music-assistant/frontend/pull/2366))
- Add a pull request template so contributors know which label to pick (by @marcelveldt in [#2343](https://github.com/music-assistant/frontend/pull/2343))
- Compact the mobile player in settings (by @marcelveldt in [#2428](https://github.com/music-assistant/frontend/pull/2428))
- Play an announcement from the player menu (by @marcelveldt in [#2458](https://github.com/music-assistant/frontend/pull/2458))
- Lay a phone out as a phone when it is turned on its side (by @marcelveldt in [#2473](https://github.com/music-assistant/frontend/pull/2473))
- One favourites menu on the player bar and full screen player (by @marcelveldt in [#2499](https://github.com/music-assistant/frontend/pull/2499))
- Album art loads faster over a remote connection (by @marcelveldt in [#2507](https://github.com/music-assistant/frontend/pull/2507))
- Same page heading on Browse as on Settings (by @marcelveldt in [#2520](https://github.com/music-assistant/frontend/pull/2520))
- Settings page no longer reloads when nothing changed (by @marcelveldt in [#2523](https://github.com/music-assistant/frontend/pull/2523))
- Localize faceted filter labels (by @teancom in [#2528](https://github.com/music-assistant/frontend/pull/2528))
- Choose what happens to grouped playback (by @marcelveldt in [#2531](https://github.com/music-assistant/frontend/pull/2531))
- Play an album or playlist shuffled straight from the play menu (by @marcelveldt in [#2537](https://github.com/music-assistant/frontend/pull/2537))
- Add management of custom ambient sounds to the audio overlay provider settings (by @jozefKruszynski in [#2472](https://github.com/music-assistant/frontend/pull/2472))
- Add audiobook and podcast chapter-based progress (by @teancom in [#2548](https://github.com/music-assistant/frontend/pull/2548))
- Show which source is playing in the player (by @marcelveldt in [#2567](https://github.com/music-assistant/frontend/pull/2567))
- Enhance inline search and change dropdown for menu and icons (by @stvncode in [#2585](https://github.com/music-assistant/frontend/pull/2585))
- Call the group picker's visualizers section "Screens" (by @marcelveldt in [#2590](https://github.com/music-assistant/frontend/pull/2590))
- Move the MilkDrop visualizer settings into a menu popout (by @jozefKruszynski in [#2603](https://github.com/music-assistant/frontend/pull/2603))
- Enter in mobile search hides the keyboard instead of opening the first result (by @stvncode in [#2607](https://github.com/music-assistant/frontend/pull/2607))
- Show task reports (by @marcelveldt in [#2613](https://github.com/music-assistant/frontend/pull/2613))
- Show when a music service handles loudness and crossfade itself (by @marcelveldt in [#2621](https://github.com/music-assistant/frontend/pull/2621))
- Swiping back no longer shows the previous page twice (by @stvncode in [#2606](https://github.com/music-assistant/frontend/pull/2606))
- Safer browser media controls (by @marcelveldt in [#2626](https://github.com/music-assistant/frontend/pull/2626))
- Show audio quality for external sources (by @marcelveldt in [#2628](https://github.com/music-assistant/frontend/pull/2628))
- Select a player once its setup/pairing flow finishes (by @maximmaxim345 in [#2642](https://github.com/music-assistant/frontend/pull/2642))
- Continue setup as soon as you pick an option (by @maximmaxim345 in [#2643](https://github.com/music-assistant/frontend/pull/2643))
- Surface retired providers correctly in the settings UI (by @chrisuthe in [#2644](https://github.com/music-assistant/frontend/pull/2644))
- Show pairing codes as dedicated input boxes (by @marcelveldt in [#2657](https://github.com/music-assistant/frontend/pull/2657))
- Show server name, addresses and remote access on the About page (by @marcelveldt in [#2658](https://github.com/music-assistant/frontend/pull/2658))

### Other Changes

- Lokalise translations update (by @github-actions[bot] in #4219)
- Lokalise translations update (by @github-actions[bot] in #4252)
- Lokalise translations update (by @github-actions[bot] in #4296)
- Lokalise translations update (by @github-actions[bot] in #4340)
- Lokalise translations update (by @github-actions[bot] in #4357)
- [Backport to stable] 2.9.4 (by @github-actions[bot] in #4399)
- Lokalise translations update (by @github-actions[bot] in #4411)
- Lokalise translations update (by @github-actions[bot] in #4454)
- [Backport to stable] 2.9.5 (by @github-actions[bot] in #4469)
- Lokalise translations update (by @github-actions[bot] in #4497)
- Lokalise translations update (by @github-actions[bot] in #4639)
- Add CodSpeed performance benchmarks and CI integration (by @codspeed-hq[bot] in #4656)
- Lokalise translations update (by @github-actions[bot] in #4756)
- Lokalise translations update (by @github-actions[bot] in #4795)
- Lokalise translations update (by @github-actions[bot] in #4886)
- Lokalise translations update (by @github-actions[bot] in #5096)
- Lokalise translations update (by @github-actions[bot] in #5292)
- Lokalise translations update (by @github-actions[bot] in #5581)
- Lokalise translations update (by @github-actions[bot] in #5676)
- Lokalise translations update (by @github-actions[bot] in #5778)
- Lokalise translations update (by @github-actions[bot] in #5966)

### 🧰 Maintenance and dependency bumps

<details>
<summary>455 changes</summary>

- Refactor MusicBrainz provider into multi-file package (by @dmoo500 in #3905)
- Fix release notes for minor releases skipping most changes (by @MarvinSchenkel in #4171)
- Remove Dashie Kiosk player provider (by @jwlerch78 in #4192)
- Use threading.get_ident() instead of asyncio's private _thread_id (by @marcelveldt in #4205)
- Lokalise translations update (by @github-actions[bot] in #4209)
- Adapt QQ Music provider to qqmusic-api 0.6 (by @xiasi0 in #4211)
- Don't lint downloaded translation files for spelling/EOF (by @marcelveldt in #4215)
- Lokalise translations update (by @github-actions[bot] in #4221)
- Replace broad except in scrobbler with per-client exceptions (by @OzGav in #4226)
- Remove stale Deezer disc/track number TODO (by @OzGav in #4229)
- Target Python 3.14 for lint and type-checking (by @marcelveldt in #4254)
- Refactor player_queues controller into a package (by @marcelveldt in #4263)
- Refactor metadata controller into a package (by @marcelveldt in #4265)
- Refactor music controller into its own package (by @marcelveldt in #4266)
- Move player_queues config-entry strings into the controller's strings.json (by @marcelveldt in #4267)
- Revert "Respect container cgroup memory limits" (#4269) (by @marcelveldt in #4274)
- Avoid loading aiortc/PyAV when remote access is disabled (by @marcelveldt in #4292)
- Cut repeated reflection on hot cache-hit and event-dispatch paths (by @marcelveldt in #4295)
- Move core-owned strings out of the common translations (by @marcelveldt in #4299)
- Use bare keys for all translation_key overrides (ConfigEntry + media) (by @marcelveldt in #4310)
- Fix unreachable statement in player_queues controller (by @Copilot in #4320)
- Remove ffmpeg install from lint CI job (by @marcelveldt in #4324)
- Speed up CI test jobs (split ffmpeg tests + skip on non-code PRs) (by @marcelveldt in #4325)
- Deduplicate strings via common-string references (by @marcelveldt in #4327)
- Add Amplipi SVGs (by @OzGav in #4331)
- Fix test suite hanging without ffmpeg + cap test jobs at 30min (by @marcelveldt in #4334)
- Run only affected providers' tests on PRs (HA-style), with Codecov (by @marcelveldt in #4335)
- Clarify the audio-analysis CPU requirement (AVX2 on x86, NEON on ARM) (by @marcelveldt in #4336)
- Mirror the source tree in tests/ (controller tests → folders, utils → tests/helpers/) (by @marcelveldt in #4337)
- Smarter CI test selection: scope coverage on partial runs + skip translation-only PRs (by @marcelveldt in #4339)
- Add provider-focused lint checks to pre-commit and CI (by @marcelveldt in #4343)
- Enforce multi-line docstring summary on the second line (by @marcelveldt in #4347)
- Enforce private methods at the bottom of a class (by @marcelveldt in #4350)
- Validate ConfigEntry.category against strings.json in pre-commit check (by @marcelveldt in #4351)
- Use the shared datetime helpers instead of calling datetime directly (by @marcelveldt in #4352)
- Move private methods to the bottom of the class in a few small providers (by @marcelveldt in #4353)
- Move private methods to the bottom of the class in the music media controllers (by @marcelveldt in #4354)
- Fix incorrect docstrings and comment in the music media controllers (by @marcelveldt in #4355)
- Move private methods to the bottom of the class in the webserver controllers (by @marcelveldt in #4356)
- Move private methods to the bottom of the class in the streams controllers (by @marcelveldt in #4358)
- Move private methods to the bottom of the class in the music controller (by @marcelveldt in #4359)
- Move private methods to the bottom of the class in the player queues controller (by @marcelveldt in #4360)
- Move private methods to the bottom of the class in the players controller (by @marcelveldt in #4361)
- Move private methods to the bottom of the class in the tasks controller (by @marcelveldt in #4362)
- Move private methods to the bottom of the class in core misc files (by @marcelveldt in #4363)
- Move private methods to the bottom of the class in team-maintained providers (by @marcelveldt in #4365)
- Fix Auto Release workflow failing at startup due to missing PR permission (by @marcelveldt in #4368)
- Update BASE_IMAGE_VERSION for beta and nightly (by @marcelveldt in #4387)
- Enable RUF006 and fix unstored asyncio tasks (by @OzGav in #4393)
- Enable RUF012 (by @OzGav in #4394)
- Enable PYI034 (return Self from __aenter__/__new__) (by @OzGav in #4395)
- Enable S307 rule - possibly insecure function (by @OzGav in #4397)
- Extract library-sync config-entry building into a helper (by @zenibako in #4414)
- Move private methods to the bottom in the PocketCasts provider (by @OzGav in #4418)
- Dynamically update group leader capability on a zone player in MusicCast (by @fmunkes in #4423)
- Enhance Audio Analysis Logging (by @chrisuthe in #4440)
- Share UPnP source-IP resolution across AirPlay and WiiM (by @rwlove in #4443)
- Document provider_mappings database structure (by @dmoo500 in #4466)
- Auto-sync provider manifests on Dependabot PRs (by @marcelveldt in #4471)
- Replace obfuscated app_vars with build-time secret injection (by @marcelveldt in #4473)
- Clarify supported installation methods in README (by @marcelveldt in #4480)
- Split config controller into a package (by @MarvinSchenkel in #4484)
- Refactor player-queues controller (by @marcelveldt in #4509)
- Fix stale docs in the player-queues package (by @marcelveldt in #4518)
- Refactor smart fades into a plan/render architecture (by @MarvinSchenkel in #4532)
- Validate auto-merge dependency PRs via GitHub API instead of checkout (by @MarvinSchenkel in #4566)
- Isolate the hermetic e2e fixture from host audio devices (by @marcelveldt in #4583)
- Make Sendspin bridges first-class derived transports (by @marcelveldt in #4596)
- Fix test-ordering flake caused by a leaked models global cache (by @marcelveldt in #4602)
- Fix mypy no-any-return error in Plex lyrics fetch (by @marcelveldt in #4604)
- Add typed get_config_value helper to the config-owning base models (by @marcelveldt in #4606)
- Local Audio: promote attribution stubs to regular visible players (by @marcelveldt in #4607)
- Isolate the unit-test `mass` fixture from host audio and default providers (by @marcelveldt in #4608)
- Add test coverage for local audio bridge-manager edge cases (by @marcelveldt in #4610)
- Scope based authorization for API commands and centralized user impersonation (by @marcelveldt in #4613)
- Cache negative results in @use_cache and avoid the SWR double read (by @marcelveldt in #4616)
- Slim cache indexes, upsert in place, and clean up stale SWR rows (by @marcelveldt in #4617)
- Run dependency security checks without an untrusted privileged checkout (by @MarvinSchenkel in #4618)
- Bump API schema version for scope based authorization (by @marcelveldt in #4622)
- Auto-approve automated frontend/models bump PRs in dependency security gate (by @MarvinSchenkel in #4638)
- Use shared port helpers in Plex Connect port allocation (by @MarvinSchenkel in #4647)
- Add performance benchmark suite (by @marcelveldt in #4651)
- Improve Sendspin proxy error handling and quieter websocket command logging (by @marcelveldt in #4664)
- Add shared playback session and guest access helpers for plugins (by @marcelveldt in #4672)
- Add diagnostics sections for core controllers and common providers (by @marcelveldt in #4675)
- Add full-text search index for search (by @marcelveldt in #4681)
- Stabilize CodSpeed benchmark runs (by @marcelveldt in #4689)
- Remove non-deterministic macro benchmarks from CodSpeed (by @marcelveldt in #4691)
- Add issue chooser redirecting to the support repo (by @marcelveldt in #4696)
- Reduce server startup time and memory usage (by @marcelveldt in #4702)
- Speed up artwork loading and refresh artwork when local files change (by @marcelveldt in #4703)
- Remove HTTP diagnostics download endpoint (by @marcelveldt in #4709)
- Make audio overlays audible immediately (by @marcelveldt in #4715)
- Lock in the provider config store/snapshot consistency guarantee (by @marcelveldt in #4716)
- Add note about using server ID to validate servers (by @seadowg in #4742)
- Rename quiz game to Music Timeline (by @marcelveldt in #4750)
- Bump aioaudiobookshelf and use its typed marker (by @fmunkes in #4763)
- Remove outdated note that AirPlay 2 can't group (by @Kyzcreig in #4821)
- Smart Fades: verbose logging for candidate-selection tuning (by @MarvinSchenkel in #4824)
- Organize metadata controller methods (by @marcelveldt in #4838)
- Tidal: reliability fixes, API client cleanup and faster tests (by @jozefKruszynski in #4842)
- Remove redundant client disconnect loop from Sendspin provider unload (by @arturpragacz in #4848)
- Add Traditional Chinese to locales (by @OzGav in #4870)
- Deduplicate yandex_music device-code page strings into common (by @OzGav in #4873)
- Reuse cached AirPlay artwork (by @marcelveldt in #4880)
- Fetch AirPlay binaries during image builds (by @marcelveldt in #4881)
- Add descriptive error body to imageproxy 400 rejections (by @OzGav in #4897)
- Remove the fixed output limiter (by @OzGav in #4901)
- AirPlay: use one clock identity for multi-room timing (by @marcelveldt in #4915)
- Remove unused get_device_by_connection from Home Assistant provider (by @marcelveldt in #4920)
- Move base image to Debian trixie (by @marcelveldt in #4933)
- Make remote-access ma-api bridge tests deterministic (no real WebRTC handshake) (by @MarvinSchenkel in #4938)
- Restore provider method ordering (by @marcelveldt in #4948)
- Install Git for temporary aiolibdatachannel source build (by @MarvinSchenkel in #4962)
- Chromecast and Sonos: apply verbose logging changes without a restart (by @marcelveldt in #4967)
- Fix AirPlay provider sometimes failing to reload (by @marcelveldt in #4968)
- Make CI tests faster and more reliable (by @marcelveldt in #4975)
- Show clearer errors for invalid media files (by @marcelveldt in #4978)
- Make server releases immutable-safe (by @marcelveldt in #4988)
- Fix release startup permissions (by @marcelveldt in #4991)
- Replace legacy GitHub credentials (by @marcelveldt in #4992)
- Allow bot dependency updates to auto-merge (by @marcelveldt in #4997)
- Simplify config options contract after setup flows (by @marcelveldt in #5017)
- Retire the AUTH_SESSION auth-popup mechanism (by @marcelveldt in #5030)
- Align core-module config actions with invoke_action (by @marcelveldt in #5035)
- Clean up a duplicated setting in the built-in provider (by @marcelveldt in #5060)
- Promote LRC formatted text in the plain lyrics tag to lrc_lyrics (by @OzGav in #5066)
- Align PR review instructions with current context engineering guidance (by @MarvinSchenkel in #5097)
- Move announcement handling into its own module (by @marcelveldt in #5133)
- Catch duplicate keys in translation source files (by @marcelveldt in #5145)
- Fix failing protocol play/pause tests on dev (by @marcelveldt in #5146)
- Clean MusicBrainz identifiers from OpenSubsonic and Plex servers (by @OzGav in #5149)
- Add CI checks for pull request titles and descriptions (by @MarvinSchenkel in #5155)
- Align minimum ffmpeg version requirements in the codebase  (by @OzGav in #5159)
- Check out the base branch, and never post a bare mention (by @chrisuthe in #5164)
- Fix noisy 'Task exception was never retrieved' errors in the log (by @marcelveldt in #5177)
- Add an Automated PR Review bot (manual pilot) (by @chrisuthe in #5185)
- Keep Apple TV protocol chatter out of AirPlay debug logs (by @marcelveldt in #5199)
- Remove unused track info lookup from the MSX Bridge player (by @marcelveldt in #5201)
- Remove unused authentication middleware (by @marcelveldt in #5211)
- Log the resolved interface and publish IP when starting cliairplay (by @marcelveldt in #5215)
- Remove an unused, empty helper function (by @marcelveldt in #5218)
- Reduce unexpected Snapcast debug logging (by @marcelveldt in #5238)
- Enable Zeroconf discovery logging (by @marcelveldt in #5239)
- Fail faster when an AirPlay start or flush is rejected (by @marcelveldt in #5240)
- Improve AirPlay late-join buffering (by @marcelveldt in #5241)
- Keep the AirPlay track position correct after a timing correction (by @marcelveldt in #5242)
- Log which AirPlay speaker failed to start (by @marcelveldt in #5244)
- Correct outdated comments about Sendspin stream buffering (by @marcelveldt in #5245)
- Skip an AirPlay speaker that would only play silence (by @marcelveldt in #5246)
- Report AirPlay artwork rejections instead of hiding them (by @marcelveldt in #5247)
- Report the real AirPlay timing state in diagnostics (by @marcelveldt in #5248)
- Clarify a comment about how AirPlay playback is anchored (by @marcelveldt in #5249)
- Migrate the podcast providers to the shared Overcast patterns (by @OzGav in #5254)
- Point the SiriusXM labels at the common strings (by @OzGav in #5255)
- Remove dead code from the AirPlay provider (by @marcelveldt in #5257)
- Name the plugin each AI/TTS engine comes from in the picker (by @marcelveldt in #5258)
- Test the instant an AirPlay start actually schedules (by @marcelveldt in #5259)
- Name the speaker on every cliairplay log line (by @marcelveldt in #5265)
- Fix remote access failing to reach the built-in Sendspin server (by @marcelveldt in #5267)
- Search Home Assistant entities to use as player controls (by @marcelveldt in #5271)
- Also test IPv6 when listening on all network interfaces (by @marcelveldt in #5276)
- Use one shared definition for wildcard bind addresses (by @marcelveldt in #5277)
- Play AI Radio TTS clips that are rendered to a local file (by @marcelveldt in #5279)
- Let players fall back when a control is taken away (by @marcelveldt in #5280)
- Advertise all server addresses for AirPlay remote control (by @marcelveldt in #5281)
- Stop tests from failing on a port another process took (by @marcelveldt in #5282)
- Fix AriaCast receiver being unreachable on networks without internet access (by @marcelveldt in #5283)
- Correct how remote access builds its local websocket address (by @marcelveldt in #5284)
- Clean up unreachable checks in player control commands (by @marcelveldt in #5286)
- Split voices pasted into a single value (by @marcelveldt in #5287)
- Advertise all server addresses for Snapcast and Sendspin discovery (by @marcelveldt in #5293)
- Fix duplicate requests and tasks outliving shutdown (by @marcelveldt in #5296)
- Add tests for external player control power and volume commands (by @marcelveldt in #5297)
- Turn guest access into a normal on/off setting (by @marcelveldt in #5298)
- Fix remote access failing to reach the Music Assistant API (by @marcelveldt in #5299)
- Keep bridged AirPlay speakers in sync after an audio dropout (by @marcelveldt in #5300)
- Run the Test workflow on merge groups (by @MarvinSchenkel in #5305)
- Remove duplicated config stub from the player controller tests (by @marcelveldt in #5307)
- Stop logging spurious errors when an artwork request is cancelled (by @marcelveldt in #5308)
- Notice when AI Radio loses its AI or text-to-speech engine (by @marcelveldt in #5309)
- Stop AI Radio and Smart Playlist from hanging on a stalled AI engine (by @marcelveldt in #5310)
- Stop AirPlay speaker starts from logging a false warning (by @marcelveldt in #5312)
- Keep grouped AirPlay speakers on the same clock (by @marcelveldt in #5313)
- Update documentation links (by @OzGav in #5314)
- Add how to contribute documentation link to PR template (by @OzGav in #5315)
- Follow-up fixes for the AirPlay status contract and solo starts (by @marcelveldt in #5316)
- Apply a changed stream server address without a restart (by @marcelveldt in #5324)
- Wait for a full audio pipe to drain instead of erroring out (by @marcelveldt in #5326)
- Keep AirPlay speakers on the same clock when they start at different times (by @marcelveldt in #5327)
- Show the right address when the SSL certificate can't be loaded (by @marcelveldt in #5330)
- Add MSX Bridge regression coverage for seeking and Sendspin URLs (by @trudenboy in #5331)
- Report the address the webserver actually bound to (by @marcelveldt in #5332)
- Publish the address the streamserver is actually bound to (by @marcelveldt in #5335)
- Keep the Character index intact when the server stops during a refresh (by @marcelveldt in #5337)
- Don't start an AirPlay session that is already outdated (by @marcelveldt in #5338)
- Run the test suite in parallel (by @MarvinSchenkel in #5341)
- Update auntie-sounds requirement to version 2.0.3 (by @OzGav in #5342)
- Remove an unused internal URL from the webserver helper (by @marcelveldt in #5343)
- Make the discovery tests independent of the host platform (by @marcelveldt in #5344)
- Only rewrite the settings file on shutdown when something changed (by @marcelveldt in #5345)
- Only fail the dependency security check on vulnerabilities a PR introduces (by @marcelveldt in #5346)
- Don't remember a mute that never happened (by @marcelveldt in #5347)
- Protect the cached Home Assistant entity list and reduce its memory use (by @marcelveldt in #5348)
- Show the real SSL status in the webserver settings (by @marcelveldt in #5349)
- Prevent short server freezes when similarity indexes are saved (by @marcelveldt in #5351)
- Keep the settings file safe when a save is cancelled on shutdown (by @marcelveldt in #5360)
- Fix mono audio playing too quietly and stalling some players (by @marcelveldt in #5362)
- Fix surround sound sources being misread as stereo (by @marcelveldt in #5363)
- Name FFmpeg channel layouts in one place (by @marcelveldt in #5367)
- Look for a caller's own audio filter graph in every argument list (by @marcelveldt in #5368)
- Avoid duplicate provider requests for the same uncached data (by @marcelveldt in #5370)
- Use less memory for the cached Home Assistant entity registry (by @marcelveldt in #5371)
- Make the group mute command work on any player (by @marcelveldt in #5374)
- Reattach a player control after it comes back (by @marcelveldt in #5377)
- Only refetch the Home Assistant entity registry when a change can affect it (by @marcelveldt in #5378)
- Keep a protocol's own setting dependencies when shown on a player (by @marcelveldt in #5382)
- Add test coverage for protocol settings shown next to a player's own (by @marcelveldt in #5383)
- Fix mismatched default when reading the preferred output protocol setting (by @marcelveldt in #5384)
- Ard sounds rebrand (by @OzGav in #5389)
- Show the real buffer depth default per device (by @marcelveldt in #5390)
- Keep group players up to date regardless of who triggers the update (by @marcelveldt in #5393)
- Avoid redundant Sonos S1 speaker polls after commands (by @marcelveldt in #5394)
- Accept AI quiz answers that arrive wrapped in a code fence (by @marcelveldt in #5395)
- De-duplicate the metadata controller test fixture (by @marcelveldt in #5398)
- Make the Home Assistant registry-race tests wait for the actual fetch (by @marcelveldt in #5399)
- Bound the Trivia quiz AI response the same way as the distractor parser (by @marcelveldt in #5400)
- Use one shared rule for trusting album release info in Music Quiz (by @marcelveldt in #5401)
- Show what a settings action did instead of redrawing the form (by @marcelveldt in #5402)
- Don't demand a setup setting the user cannot fill in (by @marcelveldt in #5403)
- Keep ffmpeg's per-input read options with the input they belong to (by @marcelveldt in #5407)
- Only announce the publish IP for network discovery (by @marcelveldt in #5411)
- Remove unused extra_args parameter from ffmpeg helpers (by @marcelveldt in #5412)
- Stop stream options from piling up on repeated plays of the same item (by @marcelveldt in #5414)
- Fix playback position being dropped from the player state (by @marcelveldt in #5421)
- Make player test config mocks behave like the real config (by @marcelveldt in #5422)
- Fix a misleading comment about player output settings (by @marcelveldt in #5423)
- Catch vulnerabilities a dependency update pulls in indirectly (by @marcelveldt in #5424)
- Make the streamserver's internal address list private (by @marcelveldt in #5425)
- Stop tests crashing at random on a shared compile cache (by @marcelveldt in #5426)
- Tidy up where the Music Quiz AI limits live (by @marcelveldt in #5428)
- Document the native libraries needed to run the tests locally (by @marcelveldt in #5429)
- Share playlist track requests again on Yandex Music and KION Music (by @marcelveldt in #5430)
- Report Sonos S1 grouping failures as proper player errors (by @marcelveldt in #5431)
- Load the AcoustID fingerprinting library only when it is needed (by @marcelveldt in #5434)
- Stop providers from reloading twice after a lost connection or settings change (by @marcelveldt in #5435)
- Keep all members of a cached tuple value intact (by @marcelveldt in #5437)
- Keep the PR label in sync when the description changes (by @marcelveldt in #5441)
- Clean up unused leftovers in the Sonos S1 player (by @marcelveldt in #5443)
- Keep the fake AcoustID fingerprinter in sync with the real one (by @marcelveldt in #5444)
- Clean up unused code in the Sonos S1 error handling (by @marcelveldt in #5445)
- Share the Music Quiz AI limit checks between quiz types (by @marcelveldt in #5448)
- Fix wrong playback position and track length for HEOS players (by @marcelveldt in #5450)
- Tidy up duplicated fixtures in the controller tests (by @marcelveldt in #5451)
- Tidy up duplicated fixtures in the provider tests (by @marcelveldt in #5452)
- Fix failing cache controller test on dev (by @marcelveldt in #5456)
- Correct the cache docs on what single_flight=False does (by @marcelveldt in #5457)
- Limit the length of AI-written smart playlist descriptions (by @marcelveldt in #5458)
- Tidy up the duplicated Tidal test fixtures (by @marcelveldt in #5459)
- Tidy up the API value parser (by @marcelveldt in #5460)
- Keep a playback position of zero instead of treating it as unknown (by @marcelveldt in #5461)
- Stop the dependency check from blaming a PR for a vulnerability it did not introduce (by @marcelveldt in #5462)
- Remove duplicated code around waiting for shared work (by @marcelveldt in #5463)
- Share My Wave and My Mix track requests between listeners (by @marcelveldt in #5464)
- Keep a muted speaker working normally after it leaves a group (by @marcelveldt in #5465)
- Make the Tidal ISRC lookup test check the real API URL (by @marcelveldt in #5466)
- Show which vulnerability findings the dependency check set aside (by @marcelveldt in #5467)
- Tidy up the helper order in the API helpers module (by @marcelveldt in #5468)
- Stop confusing an unknown DLNA position or volume with zero (by @marcelveldt in #5469)
- Name the argument in dictionary parse errors (by @marcelveldt in #5471)
- Fix volume changes when unmuting a speaker (by @marcelveldt in #5473)
- Make shared-request deduplication reliable for media item arguments (by @marcelveldt in #5475)
- Fix pre-commit hooks failing when committing from a git worktree (by @marcelveldt in #5476)
- Fix DLNA players reporting a position that runs ahead of the audio (by @marcelveldt in #5477)
- Stop Sonos S1 discovery from freezing the server (by @marcelveldt in #5478)
- Prevent Sonos S1 speakers from reconnecting after a provider reload (by @marcelveldt in #5479)
- Clean up pending Sonos speaker setups when the provider is removed (by @marcelveldt in #5480)
- Stop Sonos S1 from scanning for speakers after it is turned off (by @marcelveldt in #5481)
- Keep speaker grouping correct for every user (by @marcelveldt in #5482)
- Clean up disabled players when a player provider is unloaded (by @marcelveldt in #5483)
- Keep unloading a provider when one of its players fails to shut down (by @marcelveldt in #5484)
- Add test coverage for removing a player provider (by @marcelveldt in #5485)
- Use consistent line endings in the pre-commit config file (by @marcelveldt in #5488)
- Tidy up the Sonos S1 error handling helper (by @marcelveldt in #5491)
- Stop a player registration that was cancelled halfway (by @marcelveldt in #5492)
- Stop speakers from reappearing while their provider is shutting down (by @marcelveldt in #5493)
- Adjust Snapcast and Soundcloud code owners (by @OzGav in #5494)
- Auto-merge dependency bumps without manual conflict resolution (by @MarvinSchenkel in #5499)
- Use consistent line endings in provider icon files (by @marcelveldt in #5504)
- Fix dependency auto-merge workflow env contract test (by @MarvinSchenkel in #5507)
- Stop AirPlay from re-sending unchanged artwork on every seek (by @marcelveldt in #5508)
- Fix local code checks failing on some numba versions (by @marcelveldt in #5512)
- Document the database schema-version divergence between dev and stable (by @marcelveldt in #5518)
- Name the right speaker when Sonos S1 grouping fails (by @marcelveldt in #5519)
- Clean up library items left behind without a provider (by @marcelveldt in #5522)
- Remove an unused internal helper from the music controller (by @marcelveldt in #5523)
- Let dependency bump merges trigger the stale-PR refresh (by @MarvinSchenkel in #5529)
- Remove leftover unused audio reading code from the streams controller (by @marcelveldt in #5544)
- Clean up queue settings when a player is removed (by @marcelveldt in #5545)
- Keep protocol players working when their parent player is removed (by @marcelveldt in #5546)
- Start playback at the saved position on Media Station X players (by @marcelveldt in #5547)
- Never leave a library item without a playable source (by @marcelveldt in #5548)
- Make failing background tasks fail the announcement tests (by @marcelveldt in #5551)
- Clean up player settings when a player provider is removed (by @marcelveldt in #5552)
- Change Google Filesystem monochrome icon to white (by @OzGav in #5561)
- Bump ytmusicapi to 1.12.2 (by @MarvinSchenkel in #5562)
- Update One Drive icon_monochrome.svg (by @OzGav in #5564)
- Add mined review precedents as Copilot code-review instructions (by @chrisuthe in #5582)
- Remove a redundant library from the test setup (by @marcelveldt in #5587)
- Add Zvuk version metadata, ordering cleanup, and regression coverage (by @trudenboy in #5588)
- Keep sync group playing when the lead speaker is removed (by @marcelveldt in #5608)
- Keep sync groups on the right protocol when a speaker can't play natively (by @marcelveldt in #5610)
- Don't move a sync group onto a speaker's offline protocol (by @marcelveldt in #5613)
- Only hand a sync group over to a speaker that can still be reached (by @marcelveldt in #5615)
- Add false-positive guards to the review-instructions shard (by @chrisuthe in #5620)
- Rebuild the dev add-on when a new nightly is released (by @marcelveldt in #5636)
- Fix outdated AirPlay late-join timing comments (by @marcelveldt in #5638)
- Document the AirPlay audio buffer depth setting (by @marcelveldt in #5639)
- Document the data channels used by remote access (by @marcelveldt in #5642)
- Correct stale and inaccurate rules in the review-instructions standards (by @chrisuthe in #5645)
- Remove the superseded bespoke PR-review workflow (by @chrisuthe in #5646)
- Fix outdated AirPlay comments about how warm playback boundaries work (by @marcelveldt in #5647)
- Remote connections keep large messages within what the client accepts (by @marcelveldt in #5648)
- Report a Cast group playback error once instead of once per speaker (by @marcelveldt in #5649)
- Rename the player media-updated callback for consistency (by @marcelveldt in #5650)
- Protocol links no longer carry a stale availability flag (by @marcelveldt in #5651)
- Log the right size when a remote connection drops a message (by @marcelveldt in #5655)
- Explain why a silent AirPlay speaker is handled differently on the Sendspin bridge (by @marcelveldt in #5656)
- Move private Sendspin player methods to the bottom of the class (by @marcelveldt in #5657)
- Fix silent AirPlay playback after breaking up a paused group (by @marcelveldt in #5659)
- Explain why recovered protocol links are added in place (by @marcelveldt in #5660)
- Explain why an AirPlay speaker's clock reading is a cycle old at a re-anchor (by @marcelveldt in #5661)
- Document that an AirPlay pause park outlives the sync group (by @marcelveldt in #5662)
- Restore saved speaker connections through the normal update path (by @marcelveldt in #5663)
- Clearer AirPlay debug line when a speaker's clock is already usable (by @marcelveldt in #5664)
- Ungrouping an AirPlay group leader now releases the whole group (by @marcelveldt in #5665)
- Keep Cast playback working when a device release is already on its way (by @marcelveldt in #5666)
- Document how AirPlay group removals are expected to be requested (by @marcelveldt in #5667)
- Split up the Chromecast media status handler (by @marcelveldt in #5670)
- Tidy up the protocol grouping code (by @marcelveldt in #5672)
- Keep AirPlay speakers from starting at full volume or silent when a device has several interfaces (by @marcelveldt in #5674)
- Tidy up the protocol linking code (by @marcelveldt in #5675)
- Sendspin-driven AirPlay speakers keep the volume they are playing at across a track change (by @marcelveldt in #5677)
- Play announcements through the speaker's usual output (by @marcelveldt in #5678)
- Announcements no longer play at the wrong volume on AirPlay speakers with several interfaces (by @marcelveldt in #5679)
- Announcements now respect the configured volume on speakers whose volume is handled elsewhere (by @marcelveldt in #5681)
- Remove unused scandir wrapper from the local filesystem provider (by @marcelveldt in #5684)
- AirPlay speakers on a Sendspin bridge now report the volume and mute they are really at (by @marcelveldt in #5685)
- Simplify the Chromecast media-status tests (by @marcelveldt in #5686)
- Non-UTF-8 filename tests no longer fail on macOS (by @marcelveldt in #5687)
- Group volume no longer settles on the wrong value after a drag (by @marcelveldt in #5692)
- Remote access: one stuck client can no longer stall album art for the rest of the session (by @marcelveldt in #5693)
- AirPlay speakers keep the volume they are set to (by @marcelveldt in #5694)
- Set C.UTF-8 locale in Docker base image (by @testuser7 in #5695)
- Test the Chromecast media-status state updates (by @marcelveldt in #5696)
- Volume and mute always come from the control that owns them (by @marcelveldt in #5697)
- Repeated volume up/down presses no longer lose steps (by @marcelveldt in #5699)
- Give up on a streaming app that was left paused, on more speakers (by @marcelveldt in #5701)
- Explain how volume reaches a Sendspin-bridged AirPlay speaker (by @marcelveldt in #5705)
- Replace magic strings with constants in smart playlist provider (by @dmoo500 in #5709)
- Keep WiiM speaker state in sync when updates stop arriving (by @marcelveldt in #5711)
- Announcements no longer leave older AirPlay speakers at the announcement volume (by @marcelveldt in #5715)
- Use the WiiM SDK volume command now that the upstream fix has shipped (by @marcelveldt in #5716)
- Fix the base image build failing to download its client files (by @marcelveldt in #5719)
- Read the AirPlay password flag the same way on every device (by @marcelveldt in #5726)
- Playlists from stations with an unusual charset no longer fail to load (by @marcelveldt in #5727)
- Stop flagging safe dependencies as having no license (by @marcelveldt in #5728)
- Add test coverage for remote playlist fetching (by @marcelveldt in #5732)
- Clean up unused source options on Sonos S1 speakers (by @marcelveldt in #5733)
- Handle servers that declare an unusable character set (by @marcelveldt in #5735)
- Stop approving dependency licenses on a partial name match (by @marcelveldt in #5741)
- Hide the volume controls on Sonos speakers with fixed line-out (by @marcelveldt in #5748)
- Only download a radio station's playlist once (by @marcelveldt in #5749)
- Volume and mute controls no longer reappear on players that cannot use them (by @marcelveldt in #5752)
- Add typosquatting safety tests (by @marcelveldt in #5755)
- Recognize version-less HLS radio streams (by @marcelveldt in #5756)
- Prevent flaky parallel test failures (by @marcelveldt in #5760)
- Fix speakers showing twice when they get a native player (by @marcelveldt in #5772)
- Limit concurrent provider streams (by @marcelveldt in #5773)
- Bump stages for various providers (by @OzGav in #5775)
- Switch on the pathlib lint rules and tidy up the remaining os.path calls (by @OzGav in #5777)
- Use pathlib to get the last part of a path (by @OzGav in #5779)
- Enable TRY002, PERF402, ANN201 and B007 rules (by @OzGav in #5782)
- Keep a bridged output with the speaker connection it runs on (by @marcelveldt in #5786)
- Keep a player's queue when it switches role (by @marcelveldt in #5787)
- Explain why a player becoming a speaker output is not stopped first (by @marcelveldt in #5788)
- Let a player recover when its setup fails during registration (by @marcelveldt in #5795)
- Clean up group memberships when a player is removed (by @marcelveldt in #5796)
- Add shared groundwork for Spotify Soloist support (by @marcelveldt in #5797)
- Keep a shared output from showing up on two players at once (by @marcelveldt in #5801)
- Prepare Spotify Connect for multiple backends (by @marcelveldt in #5804)
- Close MPD connections when connecting fails partway through (by @marcelveldt in #5805)
- Fix missing and incorrect album details from TheAudioDB (by @marcelveldt in #5806)
- Keep a speaker's outputs with the speaker they belong to (by @marcelveldt in #5808)
- Keep albums that differ only by a symbol from being merged (by @marcelveldt in #5809)
- Clarify a comment in the speaker output linking code (by @marcelveldt in #5811)
- Keep the Plex library sync going when one item cannot be read (by @marcelveldt in #5812)
- Skip empty Spotify saved tracks instead of stopping the sync (by @marcelveldt in #5813)
- Finish replacing a universal player that lists the speaker itself (by @marcelveldt in #5814)
- Include search-only providers in cross-provider matching (by @marcelveldt in #5815)
- Stop test server background work from disturbing other tests (by @marcelveldt in #5816)
- Match duplicate tracks across a spelled-out EP or single title (by @marcelveldt in #5817)
- Match an EP or single title however the service writes the format (by @marcelveldt in #5818)
- Harden the stream server session handling (by @marcelveldt in #5819)
- Enable rule TRY 401 to stop logging the same error twice (by @OzGav in #5820)
- Hand out preview clips through a short-lived url (by @marcelveldt in #5821)
- Write down what Music Assistant is and is not for (by @marcelveldt in #5822)
- Hand a single track to a player at a listening pace (by @marcelveldt in #5823)
- Cover the universal player handover with a regression test (by @marcelveldt in #5824)
- Refresh stale dependency bump PRs after every dev push (by @MarvinSchenkel in #5828)
- Test single titles the same way as EP titles (by @marcelveldt in #5829)
- Mark players that are private to one device (by @marcelveldt in #5831)
- Fix the Docker base image build (pipewire vs pulseaudio conflict) (by @marcelveldt in #5834)
- Keep a duplicate merge repairable when it is cut short (by @marcelveldt in #5840)
- Update base image to 1.6.2 (go-librespot 0.9.0) (by @marcelveldt in #5843)
- Document the pipewire-alsa workaround in the base image (by @marcelveldt in #5844)
- Never leave a library track without an artist (by @marcelveldt in #5845)
- Repair library tracks that are missing their artist (by @marcelveldt in #5846)
- Keep a duplicate stream request from confusing the queue's progress (by @marcelveldt in #5847)
- Require a token to fetch audio from the MSX Bridge (by @marcelveldt in #5849)
- Never leave a library album without its artists (by @marcelveldt in #5850)
- Make future changes to the album title suffix list safer (by @marcelveldt in #5854)
- Keep the rest of a Tidal list when one item cannot be read (by @marcelveldt in #5859)
- Stop a library item a provider cannot read from being removed from the library (by @marcelveldt in #5861)
- Surface Spotify Connect queue and playback options from the Soloist engine (by @marcelveldt in #5874)
- Keep malformed provider responses from emptying libraries (by @marcelveldt in #5877)
- Stabilize Yandex login timeout tests (by @marcelveldt in #5879)
- Keep raw Soundcloud API responses out of the log (by @MarvinSchenkel in #5894)
- Use the logged-in account for YouTube Music searches (by @MarvinSchenkel in #5896)
- Make next/previous/seek on live audio sources work the same from every API (by @marcelveldt in #5901)
- Show episode descriptions for Audiobookshelf and Plex podcasts (by @OzGav in #5912)
- Track a live external audio source on the player (by @marcelveldt in #5913)
- Keep the full details of Spotify episodes when fetched (by @OzGav in #5923)
- Drop the audio format comparison workaround (by @marcelveldt in #5936)
- Show when a music service handles loudness and crossfade itself (by @marcelveldt in #5937)
- Skipping a Spotify track no longer starts with a moment of the previous one (by @marcelveldt in #5940)
- Report what a music service did to the audio per queue and per track boundary (by @marcelveldt in #5941)
- Report the audio quality Spotify serves, not a conversion Music Assistant did not make (by @marcelveldt in #5942)
- Stop fighting the Spotify app over a Soloist playback session (by @marcelveldt in #5943)
- Prevent stale live source releases (by @marcelveldt in #5944)
- Fix a missing import in the Audible setup flow (by @MarvinSchenkel in #5948)
- Simplify Spotify Connect setup (by @marcelveldt in #5951)
- Apply compact backend choice pattern to Spotify music provider (by @marcelveldt in #5952)
- Fix Spotify Connect quality reporting and a leftover audio process (by @marcelveldt in #5954)
- Make publish IP tests reliable (by @marcelveldt in #5958)
- Fix flaky AirPlay announcement timing tests (by @marcelveldt in #5967)
- Speed up the slowest AirPlay announcement test (by @marcelveldt in #5971)
- Let audio analysis notice players that are not served over HTTP (by @marcelveldt in #5972)
- Keep tracks of the same album gapless when crossfade is on (by @marcelveldt in #5973)
- Tidy up process cleanup code (by @marcelveldt in #5980)
- Count album plays started from a streaming service's own listings (by @marcelveldt in #5984)
- Count an album as played once, however its tracks are ordered in the queue (by @marcelveldt in #5991)
- Keep the position shown for a live source in step with the player (by @marcelveldt in #5995)
- Document which Spotify Soloist pairing failures are detected (by @marcelveldt in #5996)
- Show the right bit-perfect badge when two speakers share one live source (by @marcelveldt in #5997)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@AirPlr, @Bulgus, @Copilot, @GraysonCAdams, @Kyzcreig, @MarvinSchenkel, @Odn0, @OzGav, @R3inoudR, @Randalix, @Sawtaytoes, @Shi-553, @TimoPtr, @Tommatheussen, @ajacobson, @alectogeek, @allmazz, @anatosun, @arturpragacz, @benklop, @bsny, @chrisuthe, @codspeed-hq[bot], @distante, @dmoo500, @dovy6, @florianhorner, @fmunkes, @foobarth, @frjol, @gdesmott, @geofffranks, @hatharry, @iVolt1, @ijc, @jdaberkow, @jlpouffier, @jonasbp2011, @joostlek, @joperafe, @jozefKruszynski, @jwlerch78, @khers, @kiegsgroot, @kieranhogg, @kissu, @kiwipaulrob, @lebdim, @lordhi, @marcelveldt, @maximmaxim345, @mcaulifn, @medusalix, @meiser79, @music-assistant-machine, @quadcom, @rnewman, @robsonke, @romany, @rwjack, @rwlove, @scootaash, @seadowg, @seppegadeyne, @steamEngineer, @stvncode, @swiftbird07, @teancom, @tesmerjg, @testuser7, @trudenboy, @vintvinst, @x-ingo, @xiasi0, @yfhyou, @yoyixms, @zenibako

---

_Some changes were omitted to fit these notes on the release. See the [full changelog](https://github.com/music-assistant/server/compare/2.9.13...2.10.0) for the complete list._

## 2.9.13
- Upstream Music Assistant server update to 2.9.13

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.12](https://github.com/music-assistant/server/releases/tag/2.9.12)_

### 🐛 Bugfixes

- Fix Spotify playback authorization (by @marcelveldt in #5601)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt

## 2.9.12
- Upstream Music Assistant server update to 2.9.12

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.11](https://github.com/music-assistant/server/releases/tag/2.9.11)_

### 🐛 Bugfixes

- Fix Sonos S1 speakers no longer reacting instantly after a network hiccup (by @marcelveldt in #5432)
- Keep the full duration of an audiobook when resuming mid-book (by @marcelveldt in #5524)
- Fix YouTube Music episode description breaking player state (by @andrei-marinache in #5560)
- Fix Spotify playback (by @marcelveldt in #5568)
- Fix Spotify playback (by @marcelveldt in #5574)

### Other Changes

- Keep the full duration of an audiobook when resuming mid-book (by @marcelveldt in #5534)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@andrei-marinache, @marcelveldt

## 2.9.11
- Upstream Music Assistant server update to 2.9.11

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.10](https://github.com/music-assistant/server/releases/tag/2.9.10)_

### 🐛 Bugfixes

- Fix one bad join code locking out all other guests (by @marcelveldt in #5243)
- Sonos speakers now recover on their own after a network interruption (by @MarvinSchenkel in #5322)
- Fix Sonos S1 speakers hanging after a failed subscription (by @marcelveldt in #5406)

### Other Changes

- Stop one bad join code from locking out everyone at a party (by @marcelveldt in #5269)
- Fix playback from Home Assistant failing with an admin permission error (by @MarvinSchenkel in #5409)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @marcelveldt

## 2.9.10
- Upstream Music Assistant server update to 2.9.10

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.9](https://github.com/music-assistant/server/releases/tag/2.9.9)_

### 🐛 Bugfixes

- Fix flow mode not switching sample rate between tracks on wrapped players (by @MarvinSchenkel in #4685)
- Fix AirPlay Receiver losing audio after quick reconnects (by @MarvinSchenkel in #4785)
- Fix sync group stopping playback when members are removed mid-regroup (by @MarvinSchenkel in #4815)
- Fix fake mute never reporting muted state (by @OzGav in #4839)
- Send progress metadata on Sendspin playback-state transitions (by @chrisuthe in #4876)
- Upgrade SiriusXM stream artwork URLs to https (by @OzGav in #4891)
- Fix ffmpeg stderr log flood on corrupted/malformed audio streams (by @chrisuthe in #4908)
- Raise API throttler to measured safe rate (by @jozefKruszynski in #4923)
- Release the active output protocol when a wrapped player's session ends (by @marcelveldt in #4940)
- Preserve HEOS now-playing metadata during MA-controlled playback (by @geofffranks in #5021)
- Handle invalid MusicBrainz identifiers in file tags gracefully (by @OzGav in #5073)
- Fix podcast playback on feeds that list a cover image before the audio (by @MarvinSchenkel in #5078)
- Play the track you selected when shuffle is on (by @marcelveldt in #5093)
- Fix lyrics and other optional values breaking on cached empty results (by @MarvinSchenkel in #5099)
- Restore player state when an announcement fails (by @marcelveldt in #5114)
- Apple Music: signing in a second account no longer breaks the first (by @MarvinSchenkel in #5122)
- AirPlay playback no longer starts muted after the speaker was in standby (by @marcelveldt in #5139)

### Other Changes

- [Backport to stable] Don't crash DLNA player update on malformed device metadata XML (#4682) (by @OzGav in #4840)
- Fix sync group stopping playback when members are removed mid-regroup (#4815) (by @marcelveldt in #4845)

### 🧰 Maintenance and dependency bumps

- Fix smart playlist documentation URL (by @Matthew-Kilpatrick in #5012)
- Remove Mother Earth Radio (by @OzGav in #5104)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @Matthew-Kilpatrick, @OzGav, @chrisuthe, @geofffranks, @jozefKruszynski, @marcelveldt

## 2.9.9
- Upstream Music Assistant server update to 2.9.9

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.8](https://github.com/music-assistant/server/releases/tag/2.9.8)_

### 🐛 Bugfixes

- Show artwork for SiriusXM radio streams (by @MarvinSchenkel in #4684)
- Fix album artists for Apple Music compilations (by @MarvinSchenkel in #4764)
- Fix YouTube Music podcast shows being parsed as albums (by @MarvinSchenkel in #4781)
- Safely serialize OAuth callback values (by @MarvinSchenkel in #4796)
- Fix legacy Smart Fades centroid corruption (by @MarvinSchenkel in #4798)
- Fix radio station image passed as raw provider path in stream metadata (by @OzGav in #4800)
- Fix ORF Radiothek provider staying unloaded when startup coincides with network unavailable (by @OzGav in #4801)
- Offer fake mute control for players with protocol-provided volume (by @OzGav in #4802)
- Keep metadata scan tasks running when a library row has corrupt metadata JSON (by @OzGav in #4803)
- Fix Sonos S1 enqueue failing with UPnP error 701 (by @OzGav in #4813)
- Allow adding players to a dynamic sync group when all members are offline (by @OzGav in #4814)
- Fix OOM in Smart Fades centroid repair migration (by @MarvinSchenkel in #4819)
- Fix album track order for YT Music tracks without disc info (by @MarvinSchenkel in #4826)

### 🧰 Maintenance and dependency bumps

- Prefer AirPlay 2 for known JBL models in automatic protocol selection (by @OzGav in #4822)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav

## 2.9.8
- Upstream Music Assistant server update to 2.9.8

### Upstream Release Notes
* Bumped the base image to fix the Spotify Connect plugin

## 2.9.7
- Upstream Music Assistant server update to 2.9.7

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.6](https://github.com/music-assistant/server/releases/tag/2.9.6)_

### Other Changes

- Remove HTTP diagnostics download endpoint (by @marcelveldt in #4710)

### 🧰 Maintenance and dependency bumps

- ⬆️ Update music-assistant-frontend to 2.17.186.post2 (by @music-assistant-machine in #4739)
- ⬆️ Update music-assistant-frontend to 2.17.186.post3 (by @music-assistant-machine in #4752)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt

## 2.9.6
- Upstream Music Assistant server update to 2.9.6

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.5](https://github.com/music-assistant/server/releases/tag/2.9.5)_

### 🐛 Bugfixes

- Sync groups: keep slaved followers in group member dropdown after removal (by @MarvinSchenkel in #4036)
- Improve global search reliability and database query parameter logic (by @SyedaAnshrahGillani in #4207)
- Fix AirPlay receiver advertising on the wrong network interface (by @marcelveldt in #4543)
- Remove Home Assistant musllinux wheel index from package install (by @MarvinSchenkel in #4549)
- Pace background audio analysis to stop it saturating the CPU (by @oldrobotdev in #4568)
- Fix builtin Snapserver failing to load on busy MA startup (by @OzGav in #4586)
- Prevent Qobuz credentials leaking into logs on HTTP error responses (by @OzGav in #4587)
- Snapcast fixes (by @OzGav in #4633)
- Fix Plex artist albums not loading on servers without filter metadata (by @OzGav in #4657)
- Don't auto-sync all Phish.in playlists to the library (by @OzGav in #4660)
- Fix Spotify authentication failing after recent token changes (by @marcelveldt in #4692)

### Other Changes

- Allow the Home Assistant system user to filter listings by user and remove players (by @marcelveldt in #4641)
- Add downloadable diagnostics report (backport) (by @marcelveldt in #4699)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @SyedaAnshrahGillani, @marcelveldt, @oldrobotdev

## 2.9.5
- Upstream Music Assistant server update to 2.9.5

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.4](https://github.com/music-assistant/server/releases/tag/2.9.4)_

### 🚀 Features and enhancements

- Add AirPlay DACP replay tests and verbose traffic capture (by @MarvinSchenkel in #4507)

### 🐛 Bugfixes

- Avoid syncing native parent volume to AirPlay protocols (by @jyundt in #3980)
- Audiobookshelf: tolerate out-of-range podcast episode dates (by @OzGav in #4458)
- Fix smart playlist genre AND logic (by @dmoo500 in #4459)
- Fix min/max volume scaling lost on protocol/external volume redirect (by @Hopperpop in #4461)
- Improve Hue entertainment start reliability for slow DTLS handshakes (by @steamEngineer in #4467)
- Fix the podcast's title not being used in Audiobookshelf's episode parser (by @fmunkes in #4477)
- Prevent a crash when a CPU can't execute on-device analysis (by @marcelveldt in #4483)
- Fix startup crash from provider config entry missing 'domain' (by @chrisuthe in #4488)
- Fix negative elapsed_time crashing clients (by @teancom in #4495)
- Mark Snapcast players offline when abruptly powered off (by @MarvinSchenkel in #4506)
- Fix first queued item being skipped when playing onto an idle queue (backport) (by @marcelveldt in #4515)
- Handle expired/revoked Spotify refresh tokens and missing rotation - stable branch (by @OzGav in #4516)

### Other Changes

- Allow Don't stop the music with metadata/plugin similar-track providers (by @OzGav in #4512)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Hopperpop, @MarvinSchenkel, @OzGav, @chrisuthe, @dmoo500, @fmunkes, @jyundt, @marcelveldt, @steamEngineer, @teancom

## 2.9.4-patch.7bc6925
- Merge pull request #3 from 76696265636f646572/yt-caching

## 2.9.4
- Upstream Music Assistant server update to 2.9.4

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.3](https://github.com/music-assistant/server/releases/tag/2.9.3)_

### 🐛 Bugfixes

- Validate return_url before appending JWT token (by @s0yd4RK in #4272)
- Fix Spotify playback failing on broken Spotify CDN URLs (by @marcelveldt in #4398)
- Fix unjoining a syncgroup member that joined the leader externally (by @marcelveldt in #4405)
- Recover flow stream restart on Cast groups (players that don't report idle) (by @OzGav in #4406)
- Keep universal player when its protocol links can't migrate to the native player (by @maximmaxim345 in #4413)
- Fix Home Assistant control of universal players running an external source (by @maximmaxim345 in #4415)
- Keep radio/live streams restartable after a mid-stream disconnect (by @marcelveldt in #4421)
- Reconnect ICY radio streams on disconnect (by @marcelveldt in #4422)
- Fix WiiM UPnP event-callback binding on multi-homed / containerized hosts (by @rwlove in #4434)
- fix(snapcast): fix ~65s stop delay caused by spurious inactivity timer (by @vintvinst in #4436)
- Make live audio analysis a passive observer so it can never stall playback (by @chrisuthe in #4442)

### 🧰 Maintenance and dependency bumps

- Bump ytmusicapi from 1.11.5 to 1.12.1 (by @dependabot[bot] in #4235)
- Bump zeroconf from 0.149.12 to 0.149.16 (by @dependabot[bot] in #4408)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @chrisuthe, @marcelveldt, @maximmaxim345, @rwlove, @s0yd4RK, @vintvinst

## 2.9.3
- Upstream Music Assistant server update to 2.9.3

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.2](https://github.com/music-assistant/server/releases/tag/2.9.2)_

### 🐛 Bugfixes

- Fix Tidal DASH playback stuttering by serving manifests as HTTP routes (by @libre-7 in #4062)
- Pace audio analysis and cap it to half the CPU cores (by @marcelveldt in #4311)
- Fix protocol player settings not reverting to their default value (by @marcelveldt in #4314)
- Fix WebDAV sync failing on folder names with special characters (by @marcelveldt in #4315)
- Fix podcast episode lookup and a queue preload crash on a drained queue (by @marcelveldt in #4318)
- Preserve percent-encoding when fetching radio/HTTP stream URLs (by @OzGav in #4319)
- Fix podcast episode lookup in gpodder (by @fmunkes in #4323)
- Fix playback of multipart files with apostrophes in path (by @OzGav in #4329)
- Raise open-file soft limit at startup (by @OzGav in #4332)
- Fix Party URL when webserver URL has trailing / (by @OzGav in #4375)
- Fix white noise bug in Jellyfin (by @OzGav in #4378)
- Fix elapsed time drift for live sources played to a sync group (by @marcelveldt in #4385)
- Plex: fix track sync re-scanning the whole library on every page (by @marcelveldt in #4386)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @fmunkes, @libre-7, @marcelveldt

## 2.9.2
- Upstream Music Assistant server update to 2.9.2

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.1](https://github.com/music-assistant/server/releases/tag/2.9.1)_

### 🚀 Features and enhancements

- Relax resource requirements for audio analysis providers (by @marcelveldt in #4249)
- Relax 'Maximum' buffer tier to 7GB RAM (by @marcelveldt in #4268)

### 🐛 Bugfixes

- Alexa: Fix restore saved session after aiohttp update (by @Joshi425 in #4181)
- Add correct playlog information when retrieving audiobooks in audiobooks controller (by @fmunkes in #4199)
- Fix Cast Group mDNS for Nest Mini stereo pairs (cast_port/leader rename) (by @goodlucknow in #4224)
- Skip multichannel files in AcoustID scan instead of crashing (by @OzGav in #4230)
- Fix progress report when transitioning from idle or paused (by @fmunkes in #4236)
- Fix image download from CDNs that reject our User-Agent (by @OzGav in #4243)
- Backfill missing album on provider album tracks (by @OzGav in #4244)
- Fix standard crossfade falling back to a hard cut on some tracks (by @marcelveldt in #4253)
- Bound audio-analysis CPU usage and silence NNPACK spam on ARM (by @marcelveldt in #4257)
- Record explicit album/artist/track plays as user-initiated (by @chrisuthe in #4260)
- Release drained audio buffers in the inactivity monitor (by @marcelveldt in #4294)

### 🧰 Maintenance and dependency bumps

<details>
<summary>5 changes</summary>

- Vectorize weighted distance in the sonic similarity provider (by @marcelveldt in #4203)
- Bump aiohttp from 3.14.0 to 3.14.1 (by @dependabot[bot] in #4241)
- Type ytmusic search filter as a Literal (unblock ytmusicapi 1.12.1 mypy) (by @OzGav in #4245)
- Accept Python 3.14 syntax in backports without reformatting stable (by @marcelveldt in #4256)
- Make SQLite page-cache and mmap RAM-aware (by @marcelveldt in #4293)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Joshi425, @OzGav, @chrisuthe, @fmunkes, @goodlucknow, @marcelveldt

## 2.9.1
- Upstream Music Assistant server update to 2.9.1

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.9.0](https://github.com/music-assistant/server/releases/tag/2.9.0)_

### 🚀 Features and enhancements

- Improve smart crossfade audio quality: true frequency sweep and equal-power curves (by @MarvinSchenkel in #4158)
- Automatically check if CPU is supported for Audio Analysis (by @chrisuthe in #4166)

### 🐛 Bugfixes

- Fix Universal Group Player producing no audio on some members (by @OzGav in #4116)
- fix(alexa): include track metadata in the initial play_media push (by @croll83 in #4168)
- Fix Sendspin grouping with Cast devices (by @maximmaxim345 in #4170)
- Restore 'ignore volume reports' setting for AirPlay players (by @MarvinSchenkel in #4172)
- Fix track duration shrinking when seeking near the end with smart crossfade (by @MarvinSchenkel in #4176)
- Fix invalid scope error when adding a custom Spotify client ID (by @marcelveldt in #4182)
- Remove local providers without wiping the entire library (by @marcelveldt in #4183)
- Fix ISRC lookups failing for Last.fm track MBIDs (by @OzGav in #4185)
- Fix Last.fm Discover rows showing owned tracks under a different version name (by @OzGav in #4186)
- Derive Last.fm genre rows from listening history, not manual tags (by @OzGav in #4187)
- Fix now-playing artwork showing a solid background for transparent logos (by @OzGav in #4188)
- Fix sync group member playing out of sync after concurrent group changes (by @marcelveldt in #4189)
- Drop per-track MusicBrainz ISRC lookups from Last.fm recommendations (by @OzGav in #4190)
- Skip stale artist paths during filesystem track parsing (by @chrisuthe in #4191)
- Fix high idle memory usage (by @marcelveldt in #4198)

### 🧰 Maintenance and dependency bumps

- Reduce idle memory usage by tuning jemalloc (by @marcelveldt in #4213)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @chrisuthe, @croll83, @marcelveldt, @maximmaxim345

## 2.9.0
- Upstream Music Assistant server update to 2.9.0

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.9](https://github.com/music-assistant/server/releases/tag/2.8.9)_

### 🚀 Features and enhancements

- Separate library artist views from per-provider artist listings (by @marcelveldt in #4039)
- Add Settings to allow Control of default similar_track action (by @chrisuthe in #4053)
- Add album_type filter to smart playlist rules (by @dmoo500 in #4059)
- Cache recommendations() for sonic_similarity and audiobookshelf (by @MarvinSchenkel in #4099)
- Speed up YouTube Music recommendations loading (by @MarvinSchenkel in #4120)
- Spread metadata maintenance schedule across the day (by @MarvinSchenkel in #4126)
- Add get_artist_toptracks to lastfm recommendations provider (by @OzGav in #4141)
- Enable WiiM and Last.fm Recommendations by default (by @MarvinSchenkel in #4142)
- Smart playlists: optional AI-generated descriptions (by @MarvinSchenkel in #4144)
- Lastfm improvements (by @OzGav in #4148)
- Improve playlog for artists and albums (by @chrisuthe in #4149)
- ACoustID Switch to shared API key by default (by @OzGav in #4154)
- Default artist fix (by @chrisuthe in #4163)
- Add unofficial-integration disclaimer to streaming provider settings (by @marcelveldt in #4164)

### 🐛 Bugfixes

- Plex Connect: refactor and fixes plugin (by @anatosun in #3510)
- Make universal player merge deterministic when link counts tie (by @sdhomecode in #4017)
- Fix AcoustID scan coverage stalling (by @OzGav in #4070)
- Fix smart playlist dedup for streaming (non-library) tracks (by @MarvinSchenkel in #4082)
- Fix genre icons disappearing after install path changes (by @MarvinSchenkel in #4083)
- Fix YouTube Music search() signature (by @OzGav in #4085)
- Fix WiiM volume_set by using HTTP command instead of UPnP (by @MarvinSchenkel in #4086)
- Reconcile smart playlist library entries on load to recover after DB reset (by @dmoo500 in #4088)
- Apple Music: stream library tracks and harden transient-error handling (by @teancom in #4089)
- Fix YTMusic provider not retrying when PO Token server is slow to start (by @CodeCommander in #4093)
- Fix radio station logos rendering as black or failing to load (by @OzGav in #4094)
- Phishin Change fallback album image URL (by @OzGav in #4097)
- AirPlay: fix mDNS cross-match when device name is substring of another device name (by @MarvinSchenkel in #4098)
- Fix None handling in music controller track/resume lookups (by @OzGav in #4102)
- Avoid event loop block in YouTube Music recommendations and skip SoundCloud default avatar (by @MarvinSchenkel in #4104)
- Only advertise extended ICY headers on flow stream when ICY metadata is requested (by @mcaulifn in #4105)
- Fix Apple Music library-only album artwork by caching blobstore URLs (by @dmoo500 in #4106)
- Added None guard (by @anatosun in #4107)
- Fix library-only tracks/albums showing as unavailable in shared playlists (by @dmoo500 in #4108)
- Fix transfer_queue losing position when source queue is paused/idle (by @OzGav in #4115)
- AirPlay: Ignore mDNS address updates that replace a routable IP with a Docker bridge address (by @MarvinSchenkel in #4117)
- Re-add configurable output buffer for AirPlay 1 (RAOP) players (by @MarvinSchenkel in #4118)
- Fix version parsing for titles with nested parentheses (by @OzGav in #4119)
- Audio analysis: re-scan stale-version tracks in background scan (by @chrisuthe in #4123)
- Don't enqueue next track onto a stopped queue (by @MarvinSchenkel in #4127)
- Bump `aiosendspin` to 6.0.2 to fix spec conformance issues (by @maximmaxim345 in #4128)
- Fix volume jump when crossfade intro and body normalize differently (by @MarvinSchenkel in #4129)
- Send Sendspin album artwork for radio and Spotify Connect streams (by @maximmaxim345 in #4130)
- Adjust Chromecast playback defaults (HTTP Profile 3 + flow mode) (by @MarvinSchenkel in #4133)
- Fix misleading smart-crossfade FFmpeg failure log message (by @MarvinSchenkel in #4139)
- Separate Phish.in artist tracks from top tracks (by @OzGav in #4140)
- Fix disappearing Sendspin Visualizer clients (by @maximmaxim345 in #4143)
- Align MusicBrainz throttler with mirror rate limit (by @MarvinSchenkel in #4146)
- Fix Sendspin not playing when grouping ESPHome devices (by @maximmaxim345 in #4147)
- end of queue results in track being reported as played twice (by @chrisuthe in #4150)
- Fix sendspin unmute (by @OzGav in #4151)
- Cap concurrent MusicBrainz ISRC lookups in Last.fm recommendations (by @OzGav in #4155)
- Fix cache cleanup missing most records and skip needless startup vacuum (by @MarvinSchenkel in #4156)
- Last.fm provider search bug fixes (by @OzGav in #4159)
- Fix 30s delay when grouping some Sendspin devices (by @maximmaxim345 in #4160)
- Prevent out-of-memory crash when compacting the library database (by @MarvinSchenkel in #4161)

### 🎨 Frontend Changes

- Show Smart Playlist provider in playlists provider filter (by @dmoo500 in [#1848](https://github.com/music-assistant/frontend/pull/1848))
- Fanart for top picks (by @stvncode in [#1854](https://github.com/music-assistant/frontend/pull/1854))
- Fix play button centering + banner behind tile (by @stvncode in [#1852](https://github.com/music-assistant/frontend/pull/1852))
- Prune stale provider ids from stored listing filters (by @OzGav in [#1727](https://github.com/music-assistant/frontend/pull/1727))
- Derive library membership from in_library flag (by @OzGav in [#1810](https://github.com/music-assistant/frontend/pull/1810))
- fix(theme): fix dark-mode rendering (by @teancom in [#1811](https://github.com/music-assistant/frontend/pull/1811))
- Show catalog providers in library provider filter (by @OzGav in [#1851](https://github.com/music-assistant/frontend/pull/1851))
- Fix album/playlist track order when played directly from a list (by @OzGav in [#1850](https://github.com/music-assistant/frontend/pull/1850))
- Lower smart playlist dedup_hours max to 2160h (90 days) (by @MarvinSchenkel in [#1861](https://github.com/music-assistant/frontend/pull/1861))
- Always show lights and visualisers in the group list (by @OzGav in [#1860](https://github.com/music-assistant/frontend/pull/1860))
- Add link to background analysis Concurrency Setting (by @chrisuthe in [#1830](https://github.com/music-assistant/frontend/pull/1830))
- Add back provider icon in discover pge + fix fanart (by @stvncode in [#1859](https://github.com/music-assistant/frontend/pull/1859))
- Add back provider icon in discover pge + fix fanart (by @stvncode in [#1859](https://github.com/music-assistant/frontend/pull/1859))
- Fix genre display in smart playlist rule picker (by @dmoo500 in [#1864](https://github.com/music-assistant/frontend/pull/1864))
- Put play button to the right for consistency (by @stvncode in [#1868](https://github.com/music-assistant/frontend/pull/1868))
- Hide/Show top picks and replace v-btn by shadcn one (by @stvncode in [#1867](https://github.com/music-assistant/frontend/pull/1867))
- Add album type filter to smart playlist rules (by @dmoo500 in [#1847](https://github.com/music-assistant/frontend/pull/1847))
- Fix server spam for fresh recommandation with debounce (by @stvncode in [#1869](https://github.com/music-assistant/frontend/pull/1869))
- Fix erroneous underline on Audio Analysis concurrency link (by @chrisuthe in [#1872](https://github.com/music-assistant/frontend/pull/1872))
- Only refetch recommendations on track end, not periodic progress (by @stvncode in [#1870](https://github.com/music-assistant/frontend/pull/1870))
- Lokalise: Translations update (by @marcelveldt in [#1875](https://github.com/music-assistant/frontend/pull/1875))
- Fix queue items disappearing in fullscreen player (by @MarvinSchenkel in [#1874](https://github.com/music-assistant/frontend/pull/1874))
- Single artist detail view with provider filter (by @marcelveldt in [#1829](https://github.com/music-assistant/frontend/pull/1829))
- Fix: Update overflow menu on shortcuts change and album tracks on navigation (by @dmoo500 in [#1892](https://github.com/music-assistant/frontend/pull/1892))
- Add refresh top picks + Fix two shorcut bugs (by @stvncode in [#1901](https://github.com/music-assistant/frontend/pull/1901))
- Store some settings per user (by @OzGav in [#1335](https://github.com/music-assistant/frontend/pull/1335))
- Lokalise: Translations update (by @marcelveldt in [#1904](https://github.com/music-assistant/frontend/pull/1904))

### 🧰 Maintenance and dependency bumps

<details>
<summary>37 changes</summary>

- Bump stages on 2.9 release (by @OzGav in #3942)
- Treat Retry-After as a floor for rate limits, not an exact target (by @rnewman in #4067)
- Some Typing fixes for Apple Music (by @OzGav in #4073)
- Final Typing fixes for Bluesound provider (by @OzGav in #4074)
- Add PGH003 mypy rule (by @OzGav in #4075)
- ⬆️ Update music-assistant-models to 1.1.129 (by @music-assistant-machine in #4076)
- ⬆️ Update music-assistant-frontend to 2.17.175 (by @music-assistant-machine in #4077)
- Further typing fixes for Apple Music (by @OzGav in #4078)
- Bump aiohttp from 3.13.5 to 3.14.0 (by @dependabot[bot] in #4079)
- Remove ignore from Bluesound player.py (by @OzGav in #4080)
- Type throttle_with_retries via Protocol instead of Provider bound (by @OzGav in #4081)
- Final typing fixes for Apple Music (by @OzGav in #4084)
- Some typing fixes for the YouTube Music provider (by @OzGav in #4087)
- Final typing fixes for YouTube Music (by @OzGav in #4090)
- Type-check plex and plex_connect providers, treat plexapi as untyped (by @OzGav in #4091)
- Typing fixes for the music controller - stage 1 (by @OzGav in #4092)
- ⬆️ Update music-assistant-frontend to 2.17.176 (by @music-assistant-machine in #4096)
- ⬆️ Update music-assistant-frontend to 2.17.177 (by @music-assistant-machine in #4100)
- Typing fixes for the music controller stage 2 (by @OzGav in #4101)
- Enable ruff UP043 and drop unnecessary default type arguments (by @OzGav in #4103)
- ⬆️ Update music-assistant-frontend to 2.17.178 (by @music-assistant-machine in #4111)
- ⬆️ Update music-assistant-frontend to 2.17.179 (by @music-assistant-machine in #4113)
- Final typing fixes for the Music controller (by @OzGav in #4114)
- Add translation_key to builtin playlists (by @OzGav in #4122)
- ⬆️ Update music-assistant-frontend to 2.17.180 (by @music-assistant-machine in #4125)
- Pin Sendspin Cast app id to the frozen `ma-2.9` channel (by @maximmaxim345 in #4131)
- ⬆️ Update music-assistant-frontend to 2.17.181 (by @music-assistant-machine in #4132)
- Bump pyblu from 2.0.7 to 2.0.8 (by @dependabot[bot] in #4134)
- Bump lyricsgenius from 3.11.0 to 3.12.2 (by @dependabot[bot] in #4136)
- ⬆️ Update music-assistant-frontend to 2.17.182 (by @music-assistant-machine in #4137)
- Add more translation keys (by @OzGav in #4138)
- ⬆️ Update music-assistant-frontend to 2.17.183 (by @music-assistant-machine in #4145)
- Use the standalone hue-entertainment library in the Hue Lights Sync plugin (by @marcelveldt in #4152)
- Fix guard_single_request type-var bound so media controllers don't need ignores (by @OzGav in #4153)
- ⬆️ Update music-assistant-frontend to 2.17.184 (by @music-assistant-machine in #4157)
- ⬆️ Update music-assistant-frontend to 2.17.185 (by @music-assistant-machine in #4162)
- ⬆️ Update music-assistant-frontend to 2.17.186 (by @music-assistant-machine in #4165)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@CodeCommander, @MarvinSchenkel, @OzGav, @anatosun, @chrisuthe, @dmoo500, @marcelveldt, @maximmaxim345, @mcaulifn, @rnewman, @sdhomecode, @stvncode, @teancom

## 2.8.9
- Upstream Music Assistant server update to 2.8.9

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.8](https://github.com/music-assistant/server/releases/tag/2.8.8)_

### 🐛 Bugfixes

- Resolve universal_player wrappers in UGP stream handler (by @OzGav in #3952)
- Skip DSP-triggered playback restart when DSP was and remains disabled (by @MarvinSchenkel in #3988)
- Fix Deezer playback stalling on tracks with insufficient rights (error 2002) (by @MarvinSchenkel in #4048)
- Phishin fixes and optimisations (by @OzGav in #4066)
- Fix Bluesound ungroup crashing on non-existent pyblu client attributes (by @OzGav in #4072)

### 🧰 Maintenance and dependency bumps

- Revert "Resolve universal_player wrappers in UGP stream handler" (by @OzGav in #3956)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav

## 2.8.8
- Upstream Music Assistant server update to 2.8.8

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.7](https://github.com/music-assistant/server/releases/tag/2.8.7)_

### 🚀 Features and enhancements

- Support German radio station metadata (by @OzGav in #3881)

### 🐛 Bugfixes

- Fix protocol recovery with missing cached parent (by @prydie in #3829)
- Fix output bit depth ignoring supported sample-rate/bit-depth pairs in player settings (by @OzGav in #3842)
- Fix imageproxy URL encoding for paths containing only spaces (by @OzGav in #3863)
- Tolerate non-UTF-8 metadata in DLNA SOAP/NOTIFY responses (by @OzGav in #3864)
- Disable zone handling for a disabled player in MusicCast (by @fmunkes in #3872)
- Fix media progress retrieval for open sessions in Audiobookshelf (by @fmunkes in #3879)
- Fix Airplay not stopping stream on some devices. (by @MarvinSchenkel in #3903)
- Squeezelite: Honor per-player output_codec in multi-client sync URL (by @MarvinSchenkel in #3924)
- Sonos S1: Implement select_source for line-in support (by @MarvinSchenkel in #3925)
- Streams: Handle empty supported_sample_rates in get_output_format (by @MarvinSchenkel in #3926)
- Fix HEOS showing incorrect Now Playing (by @Tommatheussen in #3928)
- Close coroutines when submitted in rapid succession (by @MarvinSchenkel in #3929)
- Fix HEOS queue cleanup slowing down other commands (by @Tommatheussen in #3932)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @Tommatheussen, @fmunkes, @prydie

## 2.8.7
- Upstream Music Assistant server update to 2.8.7

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.6](https://github.com/music-assistant/server/releases/tag/2.8.6)_

### 🚀 Features and enhancements

- Emby Music Provider: add audio format to stream details (by @hatharry in #3796)

### 🐛 Bugfixes

- Workaround for "Youtube Music playlist stalls on uploaded music" music-assistant/support#4469 (by @whitty in #3156)
- Fix volume of Sendspin bridge players defaulting to 100% (by @maximmaxim345 in #3782)
- Suppress `StreamStoppedError` when skipping tracks with Sendspin (by @maximmaxim345 in #3783)
- Fix YTMusic stream format selection (by @greenmansuperhero in #3784)
- Update MASS_LOGO_ONLINE URL to raw GitHub link (by @h4de5 in #3797)
- Fix library sync deletion for non-streaming providers (by @OzGav in #3806)
- bbc_sounds: use LiveStation.id for station identifier (by @MacTheFork in #3807)
- YTMusic: Add auto mixes to recommendations. (by @MarvinSchenkel in #3816)
- Airplay: Add debounce to prevent-playback=1 commands (by @MarvinSchenkel in #3817)
- Fix Spotify playlists failing when track count is a multiple of 50 (by @gitviola in #3818)
- Snapcast: Adopt orphaned snapserver streams on name collision instead of misreporting as no-free-port (by @PeterPalenik in #3830)
- Fix output bit depth ignoring supported sample-rate/bit-depth pairs in player settings (by @OzGav in #3842)

### 🧰 Maintenance and dependency bumps

- Use /playlists/{id}/items endpoint (Spotify Feb 2026 API change) (by @Yipsh in #3436)
- Spotify: Update get_artist_albums limit, log error messages, guard methods (by @delatt in #3762)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MacTheFork, @MarvinSchenkel, @OzGav, @PeterPalenik, @Yipsh, @delatt, @gitviola, @greenmansuperhero, @h4de5, @hatharry, @maximmaxim345, @whitty

## 2.8.6
- Upstream Music Assistant server update to 2.8.6

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.5](https://github.com/music-assistant/server/releases/tag/2.8.5)_

### 🐛 Bugfixes

- Fix ffmpeg process leak in smart fades mixer on aborted playback (by @marcelveldt in #3725)
- Harden AirPlay STOP command delivery and add teardown logging (by @marcelveldt in #3729)
- Prevent concurrent flow-stream producers from corrupting the playlog (by @marcelveldt in #3731)
- Guard Sonos volume attribute update against uninitialized state (by @marcelveldt in #3732)
- Fix ORF Radiothek browse reverting to top level (by @OzGav in #3733)
- Preserve multi-value album type across all tag parsers (by @OzGav in #3743)
- [Soundcloud]: improving search (by @fionn-r in #3745)
- Fix enqueue action 'replace' stopping the music (by @MarvinSchenkel in #3753)
- Qobuz: fix credential leak on 401 and populate date_added (by @OzGav in #3754)
- Implement power control function for squeezelite (by @MarvinSchenkel in #3755)
- Fix manual genres disappearing after a cleanup run (by @MarvinSchenkel in #3757)
- Force imageproxy over streamserver for Airplay artwork (by @MarvinSchenkel in #3763)
- Fix tidal recommendations (by @jozefKruszynski in #3767)
- Change heartbeat of websocket and sendspin proxy socket to 25s (by @MarvinSchenkel in #3769)
- Fix 30s delay after switching tracks on Sendspin (by @maximmaxim345 in #3777)

### 🧰 Maintenance and dependency bumps

- Bump auntie-sounds to 1.1.8 (by @kieranhogg in #3723)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @fionn-r, @jozefKruszynski, @kieranhogg, @marcelveldt, @maximmaxim345

## 2.8.5
- Upstream Music Assistant server update to 2.8.5

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.4](https://github.com/music-assistant/server/releases/tag/2.8.4)_

### 🚀 Features and enhancements

- Apple Music: Add Unicode NFC normalization for artist/album/track names (by @jasonhollis in #2631)
- Apple Music: Add content rating check for explicit tracks (by @LosCV29 in #3514)
- Apple Music: Add content rating check for explicit tracks (by @LosCV29 in #3669)

### 🐛 Bugfixes

- Fix AirPlay DACP volume control for Sonos speakers (by @marcelveldt in #3654)
- Fix queue items showing zero/unknown duration (by @marcelveldt in #3668)
- Tweak imageproxy (by @MarvinSchenkel in #3671)
- Several fixes for synced playback stability (by @marcelveldt in #3672)
- Filter stale podcast episodes (by @OzGav in #3673)
- Sendspin: guard against negative track_progress in metadata (by @marcelveldt in #3681)
- Fix sync group session lifecycle and AirPlay late joiner sync (by @marcelveldt in #3682)
- Automatically clean up loudness measurements on media item deletion (by @MarvinSchenkel in #3687)
- Fix multiple (virtual) devices on the same host being merged. (by @MarvinSchenkel in #3688)
- Fix sync group dissolve+reform race with async providers (by @marcelveldt in #3691)
- Fix Jellyfin multidisc albums with same named tracks (by @MarvinSchenkel in #3692)
- Fix Volume control for Bluesound native devices (by @MarvinSchenkel in #3693)
- Fix race condition in AirPlay stream session client removal (by @marcelveldt in #3698)
- Improve loudness measurement robustness (by @marcelveldt in #3703)
- Fix smart fades mixer sometimes choking up the flow stream + Smart Fades provider not starting on ARM (by @MarvinSchenkel in #3706)
- Bump aiohttp to 3.13.5 and ibroadcastaio to 0.6.0 (by @staticdev in #3707)
- Fix syncgroup state derivation and tighten lifecycle handling (by @marcelveldt in #3709)
- Fix duration parsing for M3U playlist items (by @marcelveldt in #3714)
- Fix AirPlay cleanup idling re-added clients (by @marcelveldt in #3716)
- Fix sync leader child state forwarding (by @marcelveldt in #3717)
- Forward syncgroup join/unjoin to the syncgroup player (by @marcelveldt in #3718)
- Fix audiobook controller not using userid in library_items call (by @fmunkes in #3719)

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- [Backport to stable] 2.8.2 (by @marcelveldt in #3564)
- Add diagnostics for AirPlay stream stalls and increase flow buffer (by @marcelveldt in #3696)
- Remove temporary airplay diagnostics (by @marcelveldt in #3720)
- Fix power control for squeezelite (by @marcelveldt in #3721)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@LosCV29, @MarvinSchenkel, @OzGav, @fmunkes, @jasonhollis, @marcelveldt, @staticdev

## 2.8.4
- Upstream Music Assistant server update to 2.8.4

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.3](https://github.com/music-assistant/server/releases/tag/2.8.3)_

### Other Changes

- [Backport to stable] 2.8.4 (by @github-actions[bot] in #3634)


## 2.8.3
- Upstream Music Assistant server update to 2.8.3

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.2](https://github.com/music-assistant/server/releases/tag/2.8.2)_

### 🐛 Bugfixes

- Rewrite tidal stream behaviour to avoid premature cutoff (by @jozefKruszynski in #3369)
- YT Music: Fix syncing 'Episodes for later' in podcast library sync (by @teancom in #3582)
- Fix flow stream playlog pre-count and use 50/50 crossfade split (by @marcelveldt in #3587)
- Fix sync group player desynchronization and add dynamic leader switching (by @marcelveldt in #3591)
- Revert "Rewrite tidal stream behaviour to avoid premature cutoff (#3369)" (by @jozefKruszynski in #3593)
- Fix sync group regressions: proper locking and dynamic leader switch (by @marcelveldt in #3594)
- Include missing description in automatic artist metadata scan (by @OzGav in #3595)
- Add protocol awareness and transition guards to sync group player (by @marcelveldt in #3600)
- Fix party duplicate prevention race (by @marcelveldt in #3601)
- Subsonic: Fix structured lyrics yet again (by @khers in #3604)
- Fix player/queue deadlock on multiple simultane (play) actions (by @marcelveldt in #3624)
- Fix AirPlay late joiner out-of-sync when joining a sync group (by @marcelveldt in #3625)
- Fix flow mode queue tracking drift on AirPlay dynamic leader switch (by @marcelveldt in #3628)

### 🧰 Maintenance and dependency bumps

- Consolidate smart fades analyzer thread calls to fix asyncio slow-task warning (by @marcelveldt in #3588)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @jozefKruszynski, @khers, @marcelveldt, @teancom

## 2.8.2
- Upstream Music Assistant server update to 2.8.2

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.1](https://github.com/music-assistant/server/releases/tag/2.8.1)_

### 🚀 New Providers

- Add Coverart Archive metadata provider (by @OzGav in #3523)

### 🚀 Features and enhancements

- Allow use of a personal client id for Spotify (by @marcelveldt in #1536)
- Try parsing track number from the filename (by @marcelveldt in #1663)
- A few small bugfixes and enhancements to playback and enqueuing  (by @marcelveldt in #1670)
- Fix IPv6 support across core and providers (by @fmurodov in #3235)
- Support playback of radio station PLS playlist URLs with query parameters (by @OzGav in #3419)
- Open Subsonic Lyric support (by @khers in #3424)
- Add optional timestamp to get_resume_position (by @fmunkes in #3505)
- Add Socks proxy option for Pandora (by @TermeHansen in #3513)
- Dynamic playlist queue support for is_dynamic playlists (by @dmoo500 in #3527)
- Fix group volume balance drift with interpolation-based scaling (by @marcelveldt in #3548)
- Add config for show progress bar in party mode (by @Awashcard0 in #3549)
- Add Canada in UI for Alexa provider (by @EricLabranche in #3568)
- Add duplicate track prevention and empty default for party name/QR text (by @apophisnow in #3576)

### 🐛 Bugfixes

- Apple Music: Various fixes (by @MarvinSchenkel in #1652)
- Fix cast/dlna player stops playing after 1 or 2 tracks of a playlist (by @marcelveldt in #1658)
- Bluesound: fixed deprecated enqueue next issue, announcements removed (by @Cyanogenbot in #1659)
- Create new session so Pandora fetches fresh tracks (by @OzGav in #3493)
- Fix podcasts from filesystem source not appearing in library (by @teancom in #3494)
- Fix Bandcamp provider not having pagination (by @teancom in #3496)
- Fix output format reporting for protocol and sendspin players (by @marcelveldt in #3498)
- Fix player controls configuration (by @marcelveldt in #3503)
- Improve audio buffering in streams controller (by @marcelveldt in #3507)
- Improve Qobuz API rate limiting, backoff, and sync efficiency (by @teancom in #3515)
- Fix jellyfin get_artist_albums always returning empty list (by @TastyPi in #3521)
- Several small bugfixes and stability enhancements related to streaming (by @marcelveldt in #3522)
- Fix Sonos not unmuting when playing via Airplay (by @MarvinSchenkel in #3529)
- Bump aioslimproto to 3.1.8. (by @MarvinSchenkel in #3530)
- Subsonic: Include bookmark creation date if available (by @khers in #3531)
- Fix player controls for non-native players (by @marcelveldt in #3532)
- Fix: select_source should ungroup a player if its grouped/synced (by @marcelveldt in #3534)
- Guard against non-UTF-8 filenames in file system providers (by @OzGav in #3539)
- Fix syncgroup ungroup command silently ignored due to stale state (by @marcelveldt in #3540)
- Fix AirPlay mDNS discovery race between RAOP and AirPlay services (by @marcelveldt in #3546)
- Fix AirPlay Sendspin bridge audio sync and re-enable AirPlay2 (by @marcelveldt in #3547)
- Fix filesystem provider sync config checkboxes not being respected (by @teancom in #3550)
- Fix plugin source volume feedback loop with group players (by @marcelveldt in #3556)
- Fix player queue stuck on play_action_in_progress (by @marcelveldt in #3557)
- Subsonic: Bump py-opensonic for lyrics fix (by @khers in #3559)
- A few fixes for audio streaming (by @marcelveldt in #3560)
- Plex: fix streaming of newly added Plex tracks (by @anatosun in #3561)
- Fix Universal Group Player playback issues (by @marcelveldt in #3562)
- Fix high CPU usage during audio streaming on low-power devices (by @marcelveldt in #3567)
- Fix external source reporting on Universal Players (by @marcelveldt in #3571)
- Fix sync group player features not available when idle (by @marcelveldt in #3572)
- Fix scheduled sync task settings not persisting across restarts (by @marcelveldt in #3574)
- Fix plugin source players stuck in PLAYING state after disconnect (by @marcelveldt in #3579)
- Fix AirPlay late-join timing and remove oversized pipe buffers (by @marcelveldt in #3581)
- Fix AirPlay late-join sync: start_at must match first byte stream position (by @marcelveldt in #3583)
- Restore flow stream buffering for smart fades headroom (by @marcelveldt in #3584)
- Fix flow stream UI showing next track too early during crossfade (by @marcelveldt in #3586)

### 🎨 Frontend Changes

- Accept frameless query param without requiring a value (by @apophisnow in [#1650](https://github.com/music-assistant/frontend/pull/1650))
- Fix Party dashboard QR color and track sizing (by @apophisnow in [#1649](https://github.com/music-assistant/frontend/pull/1649))
- Add import playlist feature (by @chrisuthe in [#1662](https://github.com/music-assistant/frontend/pull/1662))
- Add progress bar for current track in party mode (by @Awashcard0 in [#1664](https://github.com/music-assistant/frontend/pull/1664))
- Disable shuffle and repeat buttons for dynamic playlists (by @dmoo500 in [#1667](https://github.com/music-assistant/frontend/pull/1667))
- Add favorite button to player bar (by @dmoo500 in [#1666](https://github.com/music-assistant/frontend/pull/1666))
- Player menu enhancements (by @radiohe4d in [#1536](https://github.com/music-assistant/frontend/pull/1536))
- Add translation strings for player options (by @fmunkes in [#1663](https://github.com/music-assistant/frontend/pull/1663))
- Add track action menu to player bar (by @dmoo500 in [#1669](https://github.com/music-assistant/frontend/pull/1669))
- Party duplicate prevention (by @apophisnow in [#1670](https://github.com/music-assistant/frontend/pull/1670))
- Party duplicate prevention (by @apophisnow in [#1670](https://github.com/music-assistant/frontend/pull/1670))

### Other Changes

- Fix: Handle radio stations providing non utf-8 in streamtitle (by @marcelveldt in #1664)
- Adding missing icon for the Soundcloud music provider (by @robsonke in #1665)
- Fix loading state from cache when connecting to slimproto players (by @kepstin in #1666)

### 🧰 Maintenance and dependency bumps

<details>
<summary>34 changes</summary>

- Split up build workflow to use intermediate base image (by @marcelveldt in #1647)
- Bump zeroconf from 0.133.0 to 0.134.0 (by @dependabot[bot] in #1656)
- Bump ruff from 0.6.4 to 0.6.5 (by @dependabot[bot] in #1667)
- Bump pyblu from 0.4.0 to 1.0.2 (by @dependabot[bot] in #1669)
- Bump lyricsgenius from 3.7.5 to 3.11.0 (by @dependabot[bot] in #3405)
- Bump ruff from 0.14.13 to 0.15.6 (by @dependabot[bot] in #3406)
- Add support for dynamic playlists to the Queue controller (by @dmoo500 in #3432)
- AirPlay improvements for pre-4K devices and interface resolution in Docker (by @dmoo500 in #3434)
- Rename music provider to source (by @OzGav in #3480)
- Add pkce to spotify_connect (by @SuperSandro2000 in #3485)
- ⬆️ Update music-assistant-frontend to 2.17.135 (by @music-assistant-machine in #3500)
- Bump cryptography from 46.0.5 to 46.0.6 (by @dependabot[bot] in #3501)
- ⬆️ Update music-assistant-models to 1.1.109 (by @music-assistant-machine in #3502)
- ⬆️ Update music-assistant-frontend to 2.17.136 (by @music-assistant-machine in #3504)
- ⬆️ Update music-assistant-frontend to 2.17.137 (by @music-assistant-machine in #3517)
- ⬆️ Update music-assistant-models to 1.1.110 (by @music-assistant-machine in #3519)
- Add PTH119 and PTH116 mypy rules (by @OzGav in #3526)
- Remaintain jellyfin (by @staticdev in #3528)
- Bump aiohttp from 3.13.3 to 3.13.4 (by @dependabot[bot] in #3533)
- fix(alexa): Fix issue with language on alexa skills for french and english canada (by @EricLabranche in #3535)
- ⬆️ Update music-assistant-frontend to 2.17.139 (by @music-assistant-machine in #3536)
- Standardise icons for remote filesystem providers (by @OzGav in #3537)
- Replace blind asyncio.sleep calls with event-based state waiting (by @marcelveldt in #3541)
- Fix cache controller to enforce consistent JSON serialization (by @marcelveldt in #3542)
- Stream smart fades FFmpeg output instead of buffering (by @marcelveldt in #3543)
- Bump hass client to 1.2.3. (by @MarvinSchenkel in #3544)
- Bump docker/login-action from 4.0.0 to 4.1.0 (by @dependabot[bot] in #3545)
- Copy queue items list before mutation in delete_item for consistency (by @teancom in #3551)
- Bandcamp: fix Liskov substitution violation in get_artist signature (by @teancom in #3552)
- ⬆️ Update music-assistant-frontend to 2.17.140 (by @music-assistant-machine in #3553)
- Clean up leaked throttlers, command locks, and protocol evaluations on player unregister (by @teancom in #3554)
- Add MusicCast player options translation keys (by @fmunkes in #3558)
- ⬆️ Update music-assistant-frontend to 2.17.141 (by @music-assistant-machine in #3565)
- ⬆️ Update music-assistant-frontend to 2.17.142 (by @music-assistant-machine in #3578)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Awashcard0, @Cyanogenbot, @EricLabranche, @MarvinSchenkel, @OzGav, @SuperSandro2000, @TastyPi, @TermeHansen, @anatosun, @apophisnow, @chrisuthe, @dmoo500, @fmunkes, @fmurodov, @kepstin, @khers, @marcelveldt, @radiohe4d, @robsonke, @staticdev, @teancom

## 2.8.1-patch.f02c3bf
- Better playback, format selection, retry logic

## 2.8.1-patch.47be7c5
- Upstream pipeline fix

## 2.8.1
- Upstream Music Assistant server update to 2.8.1

### Upstream Release Notes
## 📦 Stable Release

_Changes since [2.8.0](https://github.com/music-assistant/server/releases/tag/2.8.0)_

### 🐛 Bugfixes

- Fix race condition when calling stop/pause on an already stopped Universal Player (by @MarvinSchenkel in #3481)
- Emby Music Provider: fix artist endpoint, image remote accessibility and album artwork (by @hatharry in #3482)
- Fix plex SSL warning polluting the log (by @MarvinSchenkel in #3486)
- Fix filesystem playlists not showing up in the library (by @MarvinSchenkel in #3487)
- Fix not being able to edit Apple Music playlist tracks (by @MarvinSchenkel in #3488)
- Fix tracks from Sonos not being reported as played (by @MarvinSchenkel in #3489)
- Fix dlna not playing on some devices (by @MarvinSchenkel in #3490)

### 🎨 Frontend Changes

- Fix widget rows reloading when toggling the player bar (by @MarvinSchenkel in [#1646](https://github.com/music-assistant/frontend/pull/1646))

### 🧰 Maintenance and dependency bumps

- ⬆️ Update music-assistant-frontend to 2.17.134 (by @music-assistant-machine in #3491)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @hatharry

## 2.8.0-patch.ecf1b23
- Fix workflow for upstream updates, add changelog

## 2.8.0
- Upstream Music Assistant server update to 2.8.0
