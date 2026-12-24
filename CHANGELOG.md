# 0.1.11 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Three new formats, a handful of fixes under the hood — and a mobile sibling: Adrasteia for Android goes out as a preview alpha under the same version number.

Tag: `0.1.11`  
Title: `0.1.11`
Released: 2026-12-24


### Added
- Formats: AIFF and AIFC, WavPack (`.wv`) and APE (Monkey's Audio) are scanned into the library and played. WavPack: hybrid files and DSD inside WavPack are not supported. APE: files made by Monkey's Audio older than 3.99 are not supported (a different entropy coding).
- Mobile version: Adrasteia for Android — a preview alpha, released together with this version on the same engine. What it can do today and what is still in development is listed in the [feature status table](README.md#feature-status); the app itself lives in [its own repository](https://github.com/aevahonin/Adrasteia).
- Feature status table in the README: what works today on Linux, Windows and Android, and what is in development.

### Fixed
- "Now Playing": the waveform could stay flat at zero when the track's data arrived after the page had opened, or when the track changed on the open page.
- The waveform is now prepared in the background from the moment a track starts, so it is ready — or nearly — when you open "Now Playing". Before, opening the page started the analysis itself, and on long hi-res files the wave appeared very slowly (a 33-minute 192 kHz mix took about half a minute). The result is cached on disk, so the next plays are instant.
- Artist page: opened as a spread from the artist's card, it now closes with the same cascade even after you scrolled it — before, scrolling turned the closing into a plain fade. Covers that came into view while the page was open now join the flight back.
- Artist page: closing always folds back into the card, whatever happened while it was open — the window was resized, the library rescanned, an album opened in between. Before, any of these replaced the animation with a fade, and a card that had changed its place got the wrong target.
- The first switch to the mini player no longer stutters: the graphics stack is no longer rebuilt when the window is swapped.
- If the graphics driver fails to present a frame, the app now recovers calmly instead of spinning in a loop that flooded the log with thousands of errors per second and froze the window.
- With the equalizer on, a file with a broken header (a sample rate of 22 Hz or less) could crash the audio thread. It no longer does.


# 0.1.10 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Tag: `0.1.10`  
Title: `0.1.10`
Released: 2026-12-08


### Added
- Interface translations: the player now speaks eight languages — Russian, English, German, French, Spanish, Italian, Portuguese and Polish. The language is picked in Settings; lyrics and artist bios fetched from the web follow the interface language.
- Glass islands: a separate "Glass" toggle in the "Translucent islands" settings. It turns on independently of the blur amount and replaces it: the background under the islands bends as if seen through thick glass. The higher the "Translucency amount", the more visible the glass. The blur amount row dims while glass is on.
- Updates in the Flathub build now go through the Flatpak update portal itself: the app asks the system whether a new version exists and can install it right from the "About" card (click "A new version is available" — the portal downloads and installs the update, then the app asks to restart). Checking GitHub releases made no sense there, because the Flathub build does not have to match them one to one. Outside Flatpak everything works as before.
- New "Library grouping" setting, a card right after "Smooth transitions". On (the default) — the top island works as before: the library sections hide behind the "Library" label and unfold into a sub-row. Turn it off — and all the sections stand in a single row at once: "Home / Queue / Albums / Artists / Tracks / Folders / Playlists", with no drill-down. The island rebuilds on the fly, and the choice is remembered.
- The Home page at app startup: the page now arrives whole, and the cards of the "Continue" and "Most played" sections light up in a wave from left to right. The page first waits briefly for the sections' data (no longer than three tenths of a second) and slides in already assembled; before, it appeared empty, the sections unfolded one after another on top of its appearance, the second one slid down, and the stats strip jumped into place. This happens once, at startup; when you come back to Home from another tab, the page enters as usual.
- When you open an album, its cover flies from the card to its place in the page header, and the rest of the page appears only after it has landed. Going back mirrors this: first the content leaves, then the cover flies back into the card. The flight works from Albums and from the artist page, from Home (the cards of both sections and the covers of the "Fun facts" block), from Folders and Playlists (the mosaic melts into the header's cover), from the Tracks tab (album separators) and from the Now Playing page — via the "Album · year" line; the page leaves with an animation under the flying cover, in fullscreen too. Back or Esc during the flight cancels the opening. When there is no cover to fly from (for example, when opening from the queue) or the card is beyond the window edge, the page opens and closes with the usual smooth transition.
- The artist page opens as a spread out of the artist's card. A card in the Artists list is a mosaic of four covers; on click these covers fly off to their places on the opening page, and under each cover that has flown off the next cover queued behind that tile shows through and follows it — in waves, until every album of the first screen has landed; for a prolific artist all of them fly. Going back takes the same route: the grid folds back into the card. An album without cover art flies together with the rest. If by then the window has been resized, the library rescanned or the list scrolled, the page closes with the usual smooth transition — there is nothing left to fold into. From search and from the Now Playing page the artist page opens as before, without the spread; on closing, its grid no longer shifts under the departing cover.
- Live tiles in the Artists list: for an artist with five or more covers, the mosaic of their card turns over now and then — in one of the tiles a new cover slides in from below over the old one. The tiles live each on their own, at random moments and unhurried: no more than two flips run at once across the whole screen, the card under the cursor does not flip, and nothing flips beyond the window edge. After the window has been minimized or covered, nothing catches up in a burst: a card whose turn did not come simply flips later.


### Changed
- Windows: the window is now always moved and resized by Windows itself. Previously there was a "System window dragging" toggle in Settings: on — animations inside the window froze for the duration of the drag; off — the drag itself lagged. The toggle is gone from Settings — it is no longer needed; the saved old value is simply ignored, there is nothing you need to do.
- Scrolling lists: the glide after a wheel click or a touchpad swipe is smoother now — the motion no longer stops dead at an even pace but fades out gently all the way to a standstill. The acceleration and the distance of a scroll are unchanged.
- The pill of the active tab in the top island and the "Lyrics / Artist" switch on the Now Playing page move in a new way: the pill stretches from its old place to the new one and contracts on the target, like a capsule. Before, it slightly overshot the target, and on long trips the edge of the island clipped it for a moment.


### Fixed
- Windows: animations no longer stop while the window is being moved or resized — scrolling text, the spectrum, the progress bar and everything else keep moving, both while you drag the window and while you hold it in place with the mouse button pressed.
- Windows: while the window is being resized, its contents no longer lag behind the frame — grids and lists reflow smoothly, as on Linux.
- Windows: switching to fullscreen and back (the Now Playing page, the visualization) no longer stretches the old picture over the new window size for a few frames — the frame for the new size is ready before the window changes. Dragging and resizing the window also load the processor less.
- With loudness normalization on, the seam and the crossfade between tracks are refined: the next track's loudness kicks in exactly when it starts to sound. Before, the last stretch of the previous track managed to play at the next track's loudness, and with native output a loudness jump was audible at the end of a track.
- Multichannel audio (5.1, quad) is no longer mixed up when downmixed to stereo: before, the left, right and center channels went into the left output and the subwoofer and rear speakers into the right one, so the vocals sounded on the left and the bass on the right. Now every channel is mixed by its role, and the stereo image is preserved.
- Tracks without an exact duration in their tags (VBR without a Xing header, for example) are no longer cut off at the end: their length comes from the decoder rather than from an estimate made at scan time.
- Broken tracks in the queue are no longer skipped endlessly: the limit on automatic skips now actually works — before, it could never be reached.
- At the seam between two tracks the progress bar no longer flickers with the previous track's position, and the next track's bit depth is shown as its own right away; after seeking, the position no longer drifts by a few milliseconds.
- A track with a slow start (network drive, waking hard drive) is no longer restarted right after it opens; once the queue has been cleared and assembled again, the first automatic move to the next track is no longer late; dragging the volume bar can no longer bring the app down when the system runs out of threads.
- In a CUE file with a broken first track line, that track's title and artist are no longer assigned to the whole disc.
- The tracks of a CUE rip now use the image's loudness normalization tags: before, with normalization on, such tracks were left without it.
- Tracks of a CUE disc that are no longer in the CUE file (or the file itself is deleted) disappear from the library after a rescan instead of staying forever. And when the music lies in nested folders and the CUE file is in the parent one, rescanning the nested folder no longer turns the disc's tracks back into a single file and no longer sweeps them out of favourites and playlists.
- Scanning no longer hangs on a CUE file with hundreds of thousands of junk lines.
- Home: the order of the cards no longer changes from launch to launch when albums have the same weight.
- When you add an artist to the queue or to a playlist by a collaboration credit such as "Mary Gu, OG Buda", all the lead artist's tracks are collected — as on their page, not only the collaborations.
- Playlists: adding several tracks no longer fails as a whole because of one file that has vanished from disk; when not a single track of an imported playlist is found in the library, an empty playlist is no longer created — a message is shown instead.
- Mouse capture and highlighting no longer stick. If you switch to another window without releasing the scroll bar, the list does not follow the cursor with the button released when you come back. When a row disappears from under the cursor (removing an album from the queue, clearing the queue, unliking a track on the favourites page), the highlight goes out instead of keeping the window redrawing and lighting up a foreign row.
- A database read error while reconciling the queue no longer empties the whole queue and stops playback — the queue is simply left untouched.
- Covers: after a library rescan, albums without covers are not read again, and a file that is temporarily unreadable (antivirus, tag editor) no longer causes ready-made covers to be deleted.
- After an internal error while accessing the library database or the player, the app keeps working instead of answering "internal error" until a restart.
- Windows: folding the window into the mini player and unfolding it back are more reliable — the former main window gets its own system procedure back every time; before, the procedure was overwritten, and closing the old window was handled by a foreign one.
- App startup is no longer delayed by small things: on Linux the window does not wait for the system's icon cache update (up to a few seconds on a slow disk on first launch or after an update), and the cover for the mini player is picked up in the background without waiting for a busy cover cache.
- On large libraries, search and collecting an artist's or album's tracks into the queue or a playlist no longer hold the database's shared lock while the results are sorted — favourites, the session and cover loading do not queue up behind them.
- "On this day in music" on Home: after switching the interface language and coming back, the block is no longer downloaded again.
- Scrolling: lists no longer jerk at the end of a scroll — before, the picture stood still for several frames just before stopping and then jumped by a pixel.
- Covers at a fractional display scale (125 %, for example) no longer drift in stripes and shimmer while scrolling, most visibly on its slow tail: every cover now lands exactly on screen pixels, as it does at 100 %.
- While Albums and Artists are scrolling, the rows of covers rolling into view no longer show up blurry only to change into sharp ones in waves after the stop — sharp covers are prepared in advance, along the way.
- During a long scroll through the library, memory no longer keeps growing and the stutter no longer builds up from frame to frame: the space taken by covers that the player managed to show before they were finally ready is now handed back at the end of each frame.
- The player no longer redraws the window for nothing while idle: after switching tabs, searching, hovering over cards and changing tracks, redrawing stops as soon as the animations are over. Before, after many of these actions it could go on until you opened "Tracks" or "Queue", with the processor and the graphics card working for nothing. Along the way, a card's highlight no longer stays on without the cursor when you leave a tab and come back without moving the mouse.
- Home: hovering over an album cover now works as it does in Albums — the cover zooms slightly, and the play, add-to-queue and add-to-playlist buttons appear on it. And if you scroll the page with the wheel without moving the mouse, the highlight of a card that has slid away from under the cursor goes out.
- On the visualization page, the Esc key and the mouse Back button now close the visualization itself first and only then the page that was open under it. In fullscreen, the first press leaves fullscreen and keeps the visualization, the next one closes it, and only then does the page under it go away. Before it was the other way round: the page under the visualization closed, while the visualization stayed where it was.
- The mini player no longer shows through: the mini bar and the synced-lyrics line above it stay opaque, like the big window, even with "Translucent islands" turned on — before, the desktop was visible through the mini bar. While the window is folded into the mini bar, an open visualization is no longer drawn invisibly and no longer wastes processor time; on returning to the big window it is back on screen.
- With loudness normalization on, pausing and resuming during a transition between tracks (a gapless seam or a crossfade) no longer spoils the loudness of the next track: before, it could sound at the previous track's loudness and then change it abruptly in the middle of the song.
- Volume: two saves in a row — while dragging the volume bar and on releasing it — can no longer run out of order and leave the old volume in the settings.
- Clicking "Check for updates" immediately shows the "Checking…" indicator, and the result arrives as a message: you're on the latest version, a new version is available, or the check failed. Before, the check could run for several seconds without any response. Along the way, indicator messages like "Searching for lyrics…" and the lyrics picker island can no longer freeze before ever appearing on an idle page.
- Updates in the Flathub build: if an installation takes longer than usual (more than 15 minutes), it is no longer cancelled — before, the message said the installation was continuing in the background while the player was in fact calling it off. Clicking "Check for updates" during the background check at startup is no longer swallowed without a trace: the "Checking…" indicator appears, followed by the result.
- Translations: the quality line on the track page ("FLAC · 44.1 kHz · 16 bit") had Russian units in every language — the units are translated now and change together with the interface language, and the 22 050 Hz rate is shown exactly (22.05 kHz) instead of being rounded to 22 kHz. In French and Portuguese a numeral is now followed by "bits" rather than "bit"; the message about an oversized playlist file on import is translated into all languages. The "couldn't fetch the lyrics" message no longer mixes an untranslated technical reason into the translated text.
- Artist and album descriptions from Wikipedia now arrive in the interface language: before, for every language the Russian text was fetched first and the English one only after it. When there is no description in your language's Wikipedia, the English one is taken, and Russian as the last resort; already downloaded Russian descriptions are not downloaded again. After the interface language changes, the descriptions on the open track page are refreshed, and the group headers on the Tracks tab are recalculated right away — before, they stayed in the previous language until the next library rescan.


# 0.1.9 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Tag: `0.1.9`  
Title: `0.1.9`
Released: 2026-11-24


### Added
- Mini player mode: a button in the right cluster of the bottom player folds the big window into a compact bar — cover art, scrolling title and artist, previous / play / next buttons, and a progress bar that rides along the bar's top contour, curving around its rounded corners at both ends just like the player itself. Above the bar sits the same synced lyrics line as in the big player: it slides out from behind the bar's edge, cross-fades between lines and hides on pause (works with the "Lyrics island" toggle; long lines are clipped by the edge). Click the cover or the expand button inside the bar to unfold the big window back. On Windows the window folds and unfolds with a smooth animation; on Wayland the system does not let a window resize itself, so the player swaps windows instead (the mini bar appears as its own taskbar entry, with the placement decided by the system). If the player was maximized, it first returns to the normal window. Drag the mini bar from anywhere: start moving and the window follows the cursor without triggering clicks (buttons and the cover act on release); press and release in place for a normal click.
- The progress bar in the main player now rides along the top contour of the island too, curving around its rounded corners at both ends.
- New "Remember window positions" toggle in Settings (it appears only in a KDE session): KWin memorizes where the big window and the mini player stood and puts them back in the same spot the next time they open or fold — including after the app is restarted. Turning the toggle on adds the rules to KWin's window rules and applies them right away, no restart needed; turning it off removes them. Any other window rules you may have in KWin are left untouched. The Flatpak build is granted access to just that one rules file, so the toggle works there too.
- Diagnostics logging: the app now records warnings (graphics, network, cloud) and panics — on Windows into a crash.log file next to the app's data, on Linux into stderr (visible in the system journal) and into crash.log on a panic. The level of detail is controlled by the RUST_LOG variable (for example RUST_LOG=debug turns on all debug messages; the older NEMESIS_DEBUG still works too). In normal mode the app stays quiet.
- Translucent islands: a new setting makes the "islands" — the player, tabs, settings cards — translucent with the app background blurred behind them. One toggle and two sliders: how much the islands let the background through and how strongly they blur it (blur has a 5 % minimum so text stays readable). Islands that fade away on their own (toasts and hints) fade their blur together with themselves.


### Fixed
- Seeking: the progress bar no longer jumps back for a moment right after you seek.
- Rapidly switching tabs in a row no longer highlights a row of the wrong list.
- Albums credited to several artists (collaborations) now show their real cover in the queue, the player and on pages instead of a note placeholder.
- The tail of a CUE track after seeking is no longer cut off.
- A slow track start (network drive, waking HDD) no longer sent the queue into auto-skip.
- With loudness normalization on, the crossfade transition no longer flashes in volume.
- A cover embedded into tags by editing the file in place (folder unchanged) now appears without an app restart.
- Music behind symlinks and drive-junction glue is imported once, not twice.
- Bit-perfect: crossfade no longer pushes the progress bar about half a second ahead of what you hear.
- Cover preloading no longer stalls after the window is minimized.
- Clicking the heart or "+" on huge libraries is now instant.


# 0.1.8 (release)

Everything goes here after the Cargo version switches to `0.1.8`, until the tag is published.

Tag: `0.1.8`  
Title: `0.1.8`
Released: 2026-11-09


### Fixed
- Linux: media keys and system media widgets (MPRIS) now register under the standard player name derived from the application ID.


# 0.1.7 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Everything goes here after the Cargo version switches to `0.1.7`, until the `v0.1.7` tag is published.

Tag: `v0.1.7`  
Title: `0.1.7`


### Added
- The top island has turned into a menu: "Home / Queue / Library". Clicking "Library" smoothly unfolds a sub-row — "‹ Library / Albums / Artists / Tracks / Folders / Playlists" — and the arrow takes you back to the root.
- A new "Home" page — the app now opens on it. Two sections of album cards, "Continue" and "Most played", eight albums each; the cards stretch and shrink with the window, so the row always fills its full width, and when the window is resized they glide to their new places, just like in the library. Above the sections sits a stats strip: how many tracks and albums the library holds, and how many of them you have played in total and over the last seven days. In the header there is a "Random album" die — one click starts playing a random album from your whole library. Until history builds up, a hint stands where the numbers will be.
- The player keeps a listening history: a track counts as played after half of its length or four minutes — whichever comes first; repeats and manual restarts count too. This history feeds "Continue", "Most played" and the stats strip.
- Fact blocks at the very bottom of "Home": "Fun facts" — a card about a random artist from your library (homeland, years, genres, awards), with their album covers on the right — each one opens its album; the facts rotate on their own every two minutes, and the cover row smoothly fills up as you resize the window. And "On this day in music", with the musicians born on this day and the events of the date. The blocks work after turning on the "Artist info from the internet" toggle in Settings and follow the app language.
- The same toggle brings an "Artist" tab to the "Now Playing" page: a "Lyrics / Artist" switch appears above the lyrics, the tab shows the artist's biography from Wikipedia with the album description below it and a "Source: Wikipedia" line at the bottom. Descriptions are remembered, so next time they open without the network.
- The "About" page gained a copyright line, "© 2026 Антон Вахонин", and a clickable link to the project's GitHub.

### Changed
- Linux: under heavy GPU load (for example, while a game is running) the player renders more smoothly — the most recent ready frame is presented now, instead of an older one waiting in the queue.

### Fixed

- Albums without playable tracks no longer appear in the library: only working ones remain, and the stats counters and playlists count what is actually playable.
- After launching the app, the mini-player could remain without the playing album's cover art until the track changed — the cover is now in place right away.
- A broken or abnormally bloated CUE file can no longer hang library scanning or exhaust memory, and gigantic tags in audio files no longer bloat the library database.
- Two rips of the same album (say, a regular edition and a Deluxe) no longer double the tracks on the album card and in "Play all": each song stays in a single copy, and the deluxe edition's bonus tracks remain.
- The playing album's cover now reaches the queue cards too — it used to appear only in the player itself.
- After scrolling the library with the mouse wheel, a card's highlight no longer sticks once the card has slid away from the motionless cursor: the hover fades by itself, and the plus button and the slight cover zoom no longer stay on.
- A replaced cover picture (folder.jpg) in a CUE rip is now picked up by the app — the album no longer keeps showing the old picture.
- The "[offset:]" timing shift in .lrc files now applies to the whole lyrics, wherever it stands in the file.
- Pressing Play exactly at the moment a track changes no longer starts the new track at the previous one's position.


---

# 0.1.6 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

The `0.1.6` release, on top of the `0.1.5` release: the settings page is rebuilt around tidy cards, the equalizer looks cleaner, the window corners are noticeably smaller, and the Flatpak build regains its desktop integration — on top of a Windows window-restore fix.

Tag: `v0.1.6`  
Title: `0.1.6`  
Released: 2026-10-23


### Changed
- Settings are rebuilt around cards: labels no longer scroll as marquees but stay put; every card sizes itself to its content (descriptions cap at three lines). "Equalizer" became a parent card with a master toggle, and dependent visualization settings now dim and come back with a smooth fade.
- Equalizer: the fill under the curve is now a single flat tone with a clean break exactly at the zero axis — no stair-steps, no stray lines, no on-screen artifacts.
- Linux: window corners are rounded noticeably less — the 16 px radius gave way to 8 px, matching modern apps (Steam, Discord). Maximized and fullscreen windows have square corners.
- Linux: the "No transcoding" (PipeWire) setting is actually applied now — it used to be written in a form PipeWire silently ignored.

### Fixed
- Windows: restoring the window from a minimized state could draw the title bar stretched across the whole screen — after restoring, the window now paints its full contents right away.
- Linux (Flatpak): in the Flatpak build, external control of the player did not work — keyboard media keys and track information in the desktop shell: the player's D-Bus name was not covered by the sandbox permissions, and the service thread crashed. It works now.


---

# 0.1.5 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

The `0.1.5` release, on top of the `0.1.4` release: a sound processing page with an equalizer, the app arrives at Microsoft Store, the Flatpak bundle is back, crossfade now works in bit-perfect mode, and library rescans plus startup covers got much faster — on top of another long pass of scrolling, covers and stability fixes.

Tag: `v0.1.5`  
Title: `0.1.5`  
Released: 2026-10-04


### Added
- A "Sound processing" page: the faders button in the top island opens a graphic equalizer (10 bands) with seven presets — Flat, Bass, Vocal, Rock, Pop, Jazz, Classical — and a preamp (−12…+12 dB). Picking a preset is heard immediately, and the band markers reshape themselves to follow the curve.
- Microsoft Store (Windows): the app now also ships as an MSIX package for the Store. In a Store installation the in-app update check is hidden — keeping the app up to date is the Store's job, so the two never update over each other.
- Flatpak builds are back: a `.flatpak` bundle is attached to the release on GitHub and installs with `flatpak install`.

### Changed
- Crossfade works in bit-perfect mode now: the "smooth transitions" setting no longer stands idle there, and manual switching to the next/previous track also glides over with a crossfade instead of cutting the stream.
- Library rescans are noticeably faster: files that have not changed (checked by modification time and size) are skipped instead of being re-read and re-parsed.
- The app redraws itself less when nothing is happening — a lighter idle load, especially on pause.
- Linux: the app now installs under a new application identifier, `io.github.aevahonin.Nemesis` (previously `com.nemesis.player`) — the applications menu entry and the icon are tied to it. For already installed versions: an icon pinned to the taskbar will reset after the update — pin it again.

### Fixed
- Track repeat: when the same track repeated (or two identical tracks played in a row), the title in the player could switch to the next track a couple of seconds before it actually began — the title now changes exactly at the junction.
- Volume: when the system could not spare resources for the volume helper thread, changing the volume could freeze playback for seconds — the volume now applies quickly and as well as possible in that case.
- Pausing right at the junction between two tracks no longer breaks the playback position and no longer clips the beginning of the next track.
- Settings: running two copies of the app at the same time can no longer corrupt the window-size and theme settings files, and temporary truncated files left behind in the data folder after a crash are cleaned up on startup.
- Scrolling: no more twitching and rhythmic "bumps" at the end of a scroll — the motion now glides gently into place and stops, with the whole tail within half a second.
- Covers no longer "swim" or "rebuild themselves" near the end of a scroll: cards are drawn with exactly-sized images, without re-scaling on every step.
- Covers no longer take many times longer to load at startup: the first screen fills in through the fast path again (warmed up in several threads), and a rescan no longer makes every visible cover reload.
- Rescanning no longer creates duplicate tracks when the same folder arrives under a different letter case (Windows), and libraries carried over from older versions no longer double their CUE tracks on a rescan.
- When one audio file has two .cue sheets, the first one wins instead of mixing segments from both.
- Tracks with legacy non-UTF-8 file names (old CP1251 rips) no longer end up in the library under broken names they cannot be opened from.
- A whole drive (`C:\`, `/`) can be added as a scan folder.
- The letter "ё" no longer sorts after "я": an artist like "Ёлка" now stands between Е and Ж.
- Unsynced lyrics on the "Now Playing" page no longer jump back to the beginning after a manual scroll; Esc and mouse-back close the lyrics variants popup instead of the whole page.
- The lyrics island above the player now disappears immediately when turned off in settings — before, it only went away after restarting the app — and its state is remembered between launches.
- Old .lrc files saved in the CP1251 encoding are read again, and .lrc files saved by the app open in Windows text editors without mojibake.
- The remembered window position now works on monitors to the left of or above the primary one (negative coordinates used to be discarded), and minimizing the window no longer corrupts its saved size.
- Windows: dragging and resizing the window no longer freeze animations; if you prefer the even smoother system drag, a new Settings toggle, "System window dragging", returns it (in-app animations pause while the system drags).
- Windows: files under paths longer than 260 characters (deep NAS collections) are no longer silently skipped when scanning.
- Plus another round of small fixes: m3u playlists written on the other OS (with forward slashes) find their files, files for CUE and playlists are found regardless of Cyrillic letter case on Windows, removing a scan folder during a rescan no longer leaves ghost tracks, and clicking the heart can no longer bring the app down on machines starved for resources.


---

# 0.1.4 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

The `0.1.4` release, on top of the `0.1.3` release: song lyrics with the live line above the player, a real Windows installer, a "Now Playing" page with the track's waveform, track change notifications on Linux, honest resampling for mismatched sample rates — plus another stability pass and a cheaper, smoother frame.

Tag: `v0.1.4`  
Title: `0.1.4`


### Added
- Song lyrics: text from local .lrc files and audio tags; the current line shows above the player in a small pill, and the "Now Playing" page shows the full lyrics following the playback — with section markers ("Chorus", "Verse"). A text can also be searched for manually, with a choice between variants; everything works with CUE rips too, where every segment gets its own times. A master Settings toggle turns lyrics off entirely, and the network download can be switched off separately.
- A Windows installer: the app on Windows now installs through a real setup.exe — "for the current user", without administrator rights. The installer itself comes in English and Russian, the app gains an icon in Explorer and on the taskbar plus proper version information, and an upgrade or uninstall gently closes a running player (the app also exits cleanly when Windows shuts down). The portable zip is still there — both options are available, plus builds for Windows on ARM.
- A "Now Playing" page: opens by clicking the track title in the player island. The cover, the track's waveform across the full window width (left and right channels drawn apart, bar heights follow the loudness), click or drag the wave to seek, transport buttons, an "Up next" line, and the artist/album lines open their pages. The page follows the playing track; Esc closes it and the pages opened from it.
- Track change notifications (Linux): an optional system notification with the title, artist and album (a Settings toggle). On Windows they will arrive in a future update.

### Fixed
- Large album covers and artist posters no longer crash the app while rendering: full-size pictures are scaled down to a reasonable size (1600 px) before they are drawn.
- Spectrum: the first low-frequency bars no longer twitch in lockstep with each other (each bar now measures its own frequencies); the peak caps no longer disappear on quiet bars and fall off smoothly while paused.
- The Settings page starts right below the top island (it used to sink far down), and on Windows its scrolling reaches the very bottom.
- The lyrics panel on the "Now Playing" page keeps its scroll anchored: the start of the text no longer scrolls above the middle and the end still reaches it, and after a manual scroll the text holds its place for 3 seconds instead of 5.
- Mismatched sample rates: a track whose sample rate differs from the output (a 48 kHz file on a 44.1 kHz device and so on) no longer plays as full-volume static with bit-perfect off — it is honestly resampled to the output.
- Rare clicks on tracks whose sample rate differs from the output (a FLAC at 44.1 kHz on a 48 kHz device, for example) when played through the regular output path.
- An unavailable network storage no longer wipes the library on rescan: folders that cannot be read are skipped instead of being treated as empty.
- Covers: the covers of an album that has disappeared are removed from the cache for real, and temporary files no longer pile up as garbage after a crash.
- Playback: "Previous" on pause no longer leaves the player silent with a Play button that does nothing.
- A damaged file with a degenerate container can no longer freeze the decoder — and the whole player with it — for good.
- Windows: switching the output device now applies on the fly, without restarting the app; dragging the window no longer freezes marquees and animations; scrolling feels the same as on Linux.
- Lots of small fixes from another bug-hunt pass: row selection no longer jumps between tabs and search, the queue and sorting behave, and failed library and playlist operations show clear messages.

### Changed
- The update check is now enabled by default (it can still be turned off in Settings).
- Smoother and faster: every frame costs less (the mouse and scrolling respond faster), and metadata scanning of large libraries now uses all CPU cores in parallel.


---

# 0.1.3 (release)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

The `0.1.3` release, on top of the `0.1.2` release: a visualization screen, ReplayGain volume normalization, sorting for the Tracks list, translucent islands, playlist import, Opus and ALAC decoding, a real crossfade — and a big stability campaign, with more than a hundred fixes from six independent bug-hunt passes.

Tag: `v0.1.3`  
Title: `0.1.3`


### Added
- Visualization screen: a spectrum around the cover of the playing track right on the player island, and an expand button that takes it fullscreen — bars rise from the bottom edge of the screen, with peak-hold caps above them that fall back to the base while paused. The fullscreen mode shows a large cover (a click sends it to the background) and hides the cursor after 3 seconds of inactivity; a Settings toggle turns the cover display on or off.
- ReplayGain volume normalization: from tags, with a target loudness (−24…−12 LUFS, −18 by default) and a switchable clipping guard; an indicator next to the player shows the normalization status (it gets crossed out when normalization is off).
- Sorting for the Tracks list: a card with Artist/Album/Genre/Year buttons — several keys at once, applied in the order they were pressed; after sorting is applied, the rows fade in as a cascade. Favorites always keeps its adding order.
- Translucent islands: a "Translucent islands" setting — the amount of transparency is set with −/+ buttons (5% steps), 5% by default.
- Playlists: import of `m3u`/`m3u8`/`pls` (old m3u files in CP1251 are decoded too).
- Opus and ALAC decoding.
- A "−" button instead of the "×" on queue and playlist tracks and on the playlist cover in the grid: the minus means "remove from this list", while the cross stays for real deletion and closing.
- Reworked Settings: uniform cards with descriptions, two columns on wide screens, scrolling with the same physics as the lists; the system language is picked automatically (English as the fallback); new toggles default to off.

### Fixed
- Crossfade: the transition now really lasts as long as the setting says (before, the old track was cut off after about 0.7 s, so every transition came out short); switching tracks in the middle of an unfinished transition no longer produces clicks or volume jumps.
- Bit-perfect: seamless joints between tracks without clicks (the next track is stitched into the same stream); changing the crossfade length mid-transition no longer "blows up" the volume of the outgoing track.
- Gapless: a slowly reading disk no longer skips the next track at the joint; the seamless hand-off no longer breaks shuffle (every second joint used to start unprepared); quickly pressing next/prev no longer loses the prepared next track.
- Opus: the click at the start position after a seek and at the beginning of a CUE segment is gone; Opus files with more than two channels give an honest error instead of scrambled channels.
- Row highlighting no longer "jumps" to other tabs: when the track changes, the queue is cleared, a rescan runs, sorting is applied or a heart is removed, the selection stays where you put it.
- Favorites: removing a track no longer shows a wrong track in the sidebar; an empty Favorites page appears right away, without a lingering gray panel.
- Covers: a failed thumbnail write no longer caches a broken picture forever; two copies of the app writing the cache at the same time no longer corrupt each other's files.
- Library and data: on Windows, scan folders find files regardless of letter case; damaged database records (infinite durations, giant track numbers) no longer crash the player; deleting a scan folder or a playlist is atomic; a session with a broken position is restored safely.
- Overall stability: six independent bug-hunt passes fixed more than a hundred defects in audio, data and the interface — from rare hangs in the cover pipeline to a lost position when switching tracks quickly.

### Changed
- The default volume is now 100% (was 80%).
- Noticeably faster on large libraries: sorting and search run tens of times faster (instant on tens of thousands of tracks), metadata scanning uses all CPU cores in parallel, scrolling huge lists is smoother, and the idle load is lower.
- Updated icons: the normalization indicator (volume bars / crossed-out), the visualization "expand" button, and the "remove from list" minus.


---

# 0.1.2-rc (release candidate)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Release candidate on top of `0.1.2-beta2`: Windows resize and wheel, stable animation loop, smarter covers, artist poster background, centered empty states.

Tag: `v0.1.2-rc`  
Title: `0.1.2-rc`


### Added
- Artist poster background: a new Settings toggle uses the band photo from the artist folder as the page background on artist pages (a hint in Settings explains where to put the photo).
- Windows: the app now uses the immediate presentation mode by default — scrolling and animations lost the small stutter of the vsync queue; the mode can still be overridden with the `ICED_PRESENT_MODE` environment variable.

### Fixed
- Animations no longer freeze when the mouse leaves the window: card caption marquees, the tab pill and every other animated element keep running without pointer movement (a hit-testing gate was eating window redraw events; the frame arbiter counts every animation source, and content pages always keep their frame loop).
- Media keys no longer act "every other press": the system media overlay is told the playback status immediately after each action (it decides which button to send next based on the status we report), and repeated quick presses are no longer collapsed into one action.
- Windows: resizing by any edge or corner is smooth — the resize keeps the mouse captured (fast pulls no longer break off), window geometry is applied atomically so there are no distorted intermediate frames, and the edge follows the true cursor position instead of oscillating. Grids keep their morph animation while resizing.
- Windows: mouse-wheel scrolling reaches the scroll physics — discrete wheel clicks get their own gentle timing instead of the fast trackpad curve, and each click travels further (176/140 px for grids/lists).
- 24-bit audio is no longer truncated to 16 bit during decoding in the gapless mode — the bit-perfect indicator shows the real file depth.
- Cover picking prefers the real front artwork: inserts, booklets, vinyl backs and "Back" files no longer beat the front cover; large vinyl scans up to 64 MB are accepted (was 20 MB).
- Artist posters are normalized to a true JPEG when cached — photos stored as WebP bytes under a .jpg name no longer break the renderer (the background of some artists did not show).
- Scrolling huge grids no longer touches the disk for every visible cover (lookups are cached), and a full rescan now cleans up orphaned files in the covers cache.
- Removing the last track from Favorites now crossfades to the empty page right away — no lingering gray cover ghost, and the hint text appears in time.
- Leaving a tab with an open album or artist page fades the whole panel cleanly — no one-frame flash of the artist poster or the page veil.
- The tab pill spring returns smoothly on the leftmost tabs and always settles exactly on target (no snap-jump when the other animations sleep); the toast slides out from under the player island instead of fading in place.

### Changed
- Empty states are centered: the empty queue (logo + hints), empty album/artist/folder/playlist grids, and the "nothing found" search page.
- The "new version available" status line appears with a smooth height/alpha animation, and clicking it opens the releases page again.
- Release archives for all platforms are built with unified names (`nemesis-<version>-<platform>-<arch>`) from the Linux Docker pipeline.


---

# 0.1.2-beta2 (released)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Ветка `0.1.2-beta2` — развитие поверх `0.1.2-beta` (влитого в master). Пометки появятся при оформлении релиза — пока идёт рефактор и улучшение качества.

Tag: `v0.1.2-beta2`  
Title: `0.1.2-beta2`


### Added
- Search page: a magnifier button in the top island (next to the theme toggle) opens a dedicated search tab. The field morphs from a "Search" label; matching against title/artist/album is case-, spacing- and Cyrillic-insensitive (fold-key matching).
- Search results are full track rows (as on the Tracks tab: number, title, tech columns, duration) with hover +/list buttons, accent now-playing streak, scroll with the shared rail, and double-click plays the results as a queue starting from the picked track.
- AppImage packaging target: built in the Debian container (glibc 2.36 floor); bundles the binary, desktop file, icon and libasound.
- Volume diagnostics: `NEMESIS_VOLUME_LOG=1` traces every volume application — UI requests, worker commands, pactl/WASAPI writes, fades, watchdog restarts.

### Fixed
- Grid scroll no longer lags or stutters during wheel and inertia.
- End-of-scroll jitter removed — smooth stop instead of tiny bounce.
- In-app volume no longer resets to a stale value: the app no longer mirrors volume into MPRIS nor accepts desktop SetVolume events, so PipeWire stream restore cannot overwrite the slider — and the volume no longer drops mid-track when the system recreates the audio stream.
- Album/artist/folder/playlist pages no longer stutter when scrolling long lists (2000+ tracks): per-frame O(n) work (facts, row offsets, now-playing lookup, plus-states) is cached or made allocation-free.
- The invisible underlay grid is no longer rebuilt or repainted every frame while a page is open.
- Removing the last track from the queue now plays the same smooth leave animation as the Stop button (the page and cover fade out instead of snapping to the empty state).
- Playback no longer gets stuck: if sound stops, the player recovers by itself and moves on to the next track.
- Tracks keep switching automatically even when the window is minimized.
- When you switch tracks, the player immediately shows the new one — no leftovers from the previous track on screen.
- Deleting a playlist now goes smoothly, without the list jumping.
- Saving a large queue as a playlist no longer freezes the app.
- The queue page scrolls just as easily with thousands of tracks as with a short one.
- Windows: grid rebuild animation no longer freezes while resizing by the window edge (winit#3272 — the event loop does not resume during the modal resize loop, so `RedrawRequested` ticks stop; a fallback tick timer keeps the morph running until it settles). Minimize/restore no longer replays the grid rearrangement: degenerate minimized sizes are ignored and the animation restarts only on a real viewport change.
- Windows build fixed: the WASAPI output thread was left on the old 8-argument signature.

### Changed
- Scroll wheel speed increased by 30% for all grids, queues, and album pages.
- “Save queue as playlist” on the queue page now looks and animates exactly like the “New playlist” button in the playlist picker island (accent label, morph into the name field, same confirm/cancel chips), sized to the queue panel.
- Many reliability improvements under the hood: the app starts faster, handles its music database and covers more carefully, and stays stable in situations that previously could cause glitches or a hang.


---

# 0.1.2-beta (unreleased)

> Русская версия: [CHANGELOG_ru.md](CHANGELOG_ru.md)

Сюда пишем всё после смены Cargo на `0.1.2-beta`, пока тег `v0.1.2-beta` не выложен. При оформлении релиза копировать английский блок в GitHub Release.

Tag: `v0.1.2-beta`  
Title: `0.1.2-beta`

### Added
- Windows support: the same app now runs on Windows — system media keys and media overlay (SMTC), system light/dark theme, regular window with rounded corners, and native format output through WASAPI.
- Playlists tab: covers grid and page like albums — create, add tracks from a cover or a track menu, delete with the same smooth collapse as the queue, rename by clicking the title.
- Interface in Russian and English — switch in Settings, defaults to the system language.
- CUE sheets: cue-based albums play as one album with CD1/CD2 and side labels.
- "About" page with app info, links, and a once-a-day update check with a badge on the settings button.
- Fullscreen cover screen (the cover button in the player), separate from window fullscreen.
- Bit-perfect indicator in the player with the file's bit depth and rate.
- Artist pages open on a large poster from the artist's folder, in the same rounded style as covers.
- Queue improvements: album covers and dividers in the queue, a colored bar for the playing track, and removing tracks/albums with a small × (the list smoothly closes the gap).
- Session memory: shuffle, repeat, and the open tab survive an app restart.
- Ready-to-install builds for Linux (deb, rpm, Arch, AppImage, tar.gz) and a zip for Windows.

### Fixed
- The app no longer breaks after a long minimize — the queue keeps playing and stays intact; closing the app is instant.
- Tracks keep auto-advancing when the window is minimized.
- Bit-perfect mode no longer produces clicks and pops; the queue no longer desyncs on a damaged track.
- Native format on Windows no longer rejects files whose sample rate differs from the system mix — the file plays as is (the system mixer may resample in shared mode).
- The Windows volume slider in native format changes the actual WASAPI session volume.
- All-tracks list groups CD1/CD2 and sides like the queue and album page, instead of mixing them by track number.
- The "in queue" checkmark on album and artist cards follows the canonical card, so featured artists and CD1/CD2 no longer hide it.
- Next/prev no longer flings the queue past the playing track if the list was scrolled away.
- The library no longer collects files the player can't decode (for example, opus).
- The spectrum renders at the correct width; Stop→Play and shuffle/repeat behave as expected.

### Changed
- Scrolling feels smoother everywhere: no rubber-band bounce, smooth decay at the end of a fling, and faster wheel response across grids, the queue, and album pages.
- The "+" and "×" buttons on tracks and covers appear only on hover.
- Album, artist, and folder grids slide cards to their new cell on window resize, same as playlists.
