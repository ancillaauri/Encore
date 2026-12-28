# DECISIONS.md

Dated log of decisions and why. Newest at the bottom. Never delete entries; mark them superseded.

## 2026-10-31: Separate app, own repo
Encore is its own app, separate from the companion clip editor. The two connect through the file
format and a shared folder first; an API only if a real use appears.

## 2026-10-31: Features in scope
Manual recording and instant replay (ShadowPlay-style). Separate audio tracks: full mix, mic,
one per app. Target: Windows 11 only (per-app audio needs it).

## 2026-10-31: Three-layer architecture
Interface / shell / engine with fixed contracts (ARCHITECTURE.md). Reason: lets us change the shell
or capture method later after measuring real performance, without rebuilding the app. Cost is one
extra small process and a few MB of RAM; no measurable CPU or FPS cost because video never crosses layers.

## 2026-10-31: Shell = Tauri 2 (provisional, review after batch 1)
Over Electron: much smaller install and idle RAM, which matters for an app that runs in the
background during games. Over C#/.NET: Tauri keeps a web interface, matching the companion editor's
style. Electron remains a fallback; switching means rewriting the shell and bridge.js only.

## 2026-10-31: Engine = Rust + FFmpeg + WASAPI
FFmpeg for GPU encoding and building the MP4. FFmpeg cannot capture per-app audio, so audio capture
is native WASAPI in Rust.

## 2026-10-31: Track layout
Full mix, then Microphone, then one track per app (named). Full mix first so files play normally
everywhere (players and Discord use the first audio track).

## 2026-10-31: Design
Own stylesheet in the Discord "Midnight" style used by the companion editor, so the two look like
a set. No code copied from the editor.

## 2026-10-31: Capture modes, Game window or Desktop
Users can record only the detected game's window or the whole desktop. Capture uses FFmpeg's
`gfxcapture` source (Windows Graphics Capture, FFmpeg 8.1+), which handles both a single window
and a whole monitor, keeping frames on the GPU. Supersedes the earlier `ddagrab` (desktop-only) plan.
No game injection/hooking (OBS-style game capture) because of anti-cheat risk.
Consequence: we bundle our own FFmpeg 8.1+ build (the companion editor bundles FFmpeg 6.1.1, which lacks `gfxcapture`).

## 2026-10-31: Feature backlog agreed
All "core" features and all "later" features from the competitor review accepted, except HDR
recording (not wanted). Full list and build-step slots in FEATURES.md.

## 2026-10-31: Monitor selection and mid-recording swaps
Desktop mode offers Follow the game (default) / Follow the mouse / Primary / Named monitor.
Monitors tracked by stable ID, shown by name. Mid-recording swaps (monitor, mode, Auto fallback)
work by overlapping the new capture and cutting over at a segment boundary, with fixed output size.
Hitch at the swap point to be measured in batch 3.

## 2026-10-31: Name, builds and licence
- Name: Encore (a moment played again).
- Builds: GitHub Actions on Windows produces the installer; nobody needs a local toolchain to test.
  CI cannot test capture (no GPU/monitor/audio), so each batch ends with a hands-on test.
- Licence: MIT for Encore's own code.
- FFmpeg: use an LGPL build (we only need hardware encoders, not GPL-only ones like x264), run as a
  separate program, with its licence text and source link shipped in THIRD_PARTY_NOTICES.md.
- Build notes, commits and docs do not name individuals or the tools used to write the code.

## 2026-10-31: Mode toggle and minimised windows (defaults, can be revisited after testing)
- Toggle has three positions: Auto (default) / Game / Desktop. Auto records the game if one is
  detected, otherwise the desktop.
- Minimised game window: black frames for that stretch. Freezing the last frame could suggest the
  game was still being played.

## 2026-10-31: Batch 1 findings
- Segment files must reset their timestamps (`-reset_timestamps 1`). Keeping the originals made a
  7-second test recording join into a 342-second file full of gaps. With the reset: 7.03 s, 60 fps,
  no gaps across joins, decodes cleanly.
- Crash recovery tested: leftover segments are joined into a "Recovered" file on the next start.
- The Windows build machine found an LGPL FFmpeg 8.1+ build with `gfxcapture` (BtbN).
- "Show mouse cursor", quality and resolution settings apply per recording; locked while recording.
- The source picker offers Desktop or One window for now. The Auto / Game / Desktop toggle needs
  game detection and arrives in batch 3.

## 2026-10-31: Bitrate kept as is
First real test (2560x1440, 120 fps, H.264, High) looked excellent. The High preset targets about
133 Mbps at those settings (about 1 GB per minute of fast gameplay); file size is acceptable for now.
Later: a Custom bitrate option and an expected-size-per-minute readout beside Quality.

## 2026-10-31: Batch 2 (audio) design and findings
- Each source (full mix, mic, each app) captured on its own thread via WASAPI, written to its own
  file and placed by packet timestamp. App tracks are found by watching active audio sessions every
  half second and grouped by app (Chrome's helper processes count as Chrome).
- Sync by shared clock (see ARCHITECTURE.md). End-to-end test: a flash at 2.000 s in the video and
  a beep in the audio files offset by 0.35 s came out at 2.000 s and 2.000 s in the saved file.
- Found in that test: B-frames shifted video 33 ms late after joining segments (constant, not
  cumulative). B-frames are now off in every encoder; timing exact afterwards.
- MP4 keeps each track's name in `handler_name`, not `title`. The companion editor reads either.
- Mic is recorded by default; it is its own track, so it can be muted when editing.
- More than 8 apps: extras are only in the Full mix (no "Other" track for now).

## 2026-10-31: App icon
Dark tile with a glowing blue-white E over a faint waveform, matching the companion editor's
icon style (dark background, blue accents, glowing bars). The waveform is tallest in the middle,
curves down and fades outwards, then rises back slightly near the edges. Generated by
`scripts/make-icon.py`, which holds every parameter, so it can be adjusted and regenerated.

## 2026-10-31: Automatic updates
Tauri's updater, checking `releases/latest/download/latest.json` on GitHub 10 seconds after start
and every 4 hours. A newer version downloads quietly; a green "Update ready" button installs it and
restarts Encore (refused while recording; the engine saves any recording before the installer runs).
Updates are signed with Encore's own key: the public half is in tauri.conf.json, the private half is
the TAURI_SIGNING_PRIVATE_KEY repository secret (never committed). Builds without the secret still
work but can't be delivered as updates. Test releases are now published as normal "latest" releases,
because GitHub's "latest" link skips pre-releases.

## 2026-10-31: Updates are the person's choice (supersedes "Automatic updates" above)
No background downloads unless chosen. Settings → Updates offers: "Tell me when there's an update"
(default: a quiet check, nothing downloads until they click), "Download updates automatically"
(they still choose when to install), and "Never check for updates (not recommended)".
"Check for updates" (≡ menu and Settings) works in every mode. Stored as `update_mode` in the
engine's settings file; the shell reads it before each check.

## 2026-10-31: Layout matched to the companion editor
≡ menu top-left (Settings, Check for updates, Changelog, About Encore); "What to record" panel on the
left, collapsible to an icon rail; Settings, Changelog and About open as dialogs. Measurements and
colours follow the editor's (title bar, menu, dialog, radio options, tinted "Update" button); the
code is Encore's own. Versions stay 0.x and the app is labelled Beta until 1.0; the changelog
(CHANGELOG.md and ui/changelog.js) starts at 1.0 and is empty until then.

## 2026-10-31: Design rule, identical to the editor
Encore and the companion clip editor are made as a pair, so Encore must look exactly like it,
not just similar. Recorded as a hard rule in DEVELOPMENT.md. First known gap: the editor's custom
merged title bar (backlogged, not started yet at the owner's request).

## 2026-10-31: First real audio test (0.3.0)
Desktop recording, 2560x1440 at 120 fps, Spotify and YouTube (Edge) playing, mic on. File had the
expected tracks; per-app separation and mic isolation confirmed by measurement; inter-track offset
1.5–4.2 ms, constant. Issues were in playback: VLC plays Full mix (no mic, by design), and the
companion editor doesn't yet read per-app tracks. See FEATURES.md "Found in testing".

## 2026-10-31: Full mix includes the mic; Desktop audio track added
Players and Discord use the first track, so it is now everything, mic included. System sound
without the mic is a new "Desktop audio" track (only when a mic is recorded). Mixing happens when
the file is saved, at full level (no automatic lowering).

## 2026-10-31: File format marker bumped to rec-format:2 (corrects the entry above)
The entry above kept `rec-format:1`, which was wrong: files from 0.3.x carry the same marker but
their Full mix has no mic, so the editor could not tell the two layouts apart and an untouched
export of an old file would lose the voice. Raised by the companion editor's side. From 0.4.1
files are `rec-format:2`; the editor treats `:1` files as "Full mix + Microphone".

## 2026-10-31: Own title bar and audit against the editor (0.4.0)
The window has no Windows frame; Encore draws the title bar and the minimise / maximise / close
buttons, sized and coloured like the editor's (46×40, Windows' own glyph font, the editor's
colours). Side-by-side audit fixed every difference found (FEATURES.md "Match the editor
exactly"). Known gap: snap layouts on the Maximise button.

## 2026-10-31: Desktop recording follows the screen you click on
"Monitor with the mouse" only picked a monitor when recording started; switching mid-recording
was never built. Decided: Desktop recording switches to the monitor of the window you click on
(the focused window), not where the mouse is, so glancing at a second screen doesn't move the
recording. One behaviour, no setting. Built with the layout redesign (monitor picker under the
record button, settings and this session's recordings in the left panel).
Built in 0.5: overlapping FFmpeg runs, joined at the measured takeover time (ARCHITECTURE.md).
End-to-end test: cut lands at exactly 3.500 s, flashes and a mic beep stay on their frames.
Clicking a monitor in the picker pins it ("Always"); clicking it again goes back to following.

## 2026-10-31: Layout A chosen
From three mock-ups: settings and "Saved this session" in the left panel; under the record button,
the monitors as holograms laid out as in Windows, then "One app" and "Game" tiles. The monitor
being recorded glows red. "Game" shows "Coming soon" until game detection is built.

## 2026-10-31: Window size matches the editor
Opens at 1500x920 (shrunk to fit smaller screens), minimum 1100x700 (was 980x640), and reopens at the size and
place it was closed at, as the editor does. The monitor picker stays on one line at any size.

## 2026-10-31: In-game stutter, save folder, audio size (0.5.2)
- Stutter: three clips showed only 0–10 new frames a second while the game was in front; Task
  Manager showed the game at 90.8 % GPU. The capture (inside FFmpeg) was being starved. FFmpeg now
  gets raised GPU scheduling priority (realtime when Encore runs as administrator, otherwise high)
  and above-normal CPU priority, as other recorders do. Capping the game's frame rate also helps.
- Save folder: recordings go in `<chosen folder>\Encore\<category>\`. The default chosen folder
  becomes Videos, so the default location is unchanged. A folder already named Encore is used as it
  is. The folder is checked for write access when the setting changes.
- Audio size: measured at 1–3 % of the file, so the file size is the video. Extra tracks drop to
  128 kbps (Full mix stays 192). Bigger savings: custom bitrate, HEVC/AV1.
- Apps whose details can't be read are named after their program file instead of "App <number>".

## 2026-10-31: First-run setup and the real Videos folder (0.5.3)
- Setup on first start (three steps: save folder, video, sound) in the editor's small-dialog style.
  Closing it counts as done; Help → Run Setup Again reopens it. `setup_done` in settings; files
  saved before it existed show it once.
- Tests: Warframe capped at 30 fps captured every frame (30 new a second); capped at 120 with no
  V-Sync, the capture froze for 9 s. Confirms GPU starvation; the setup's video step tells people
  that capping the game's frame rate keeps recordings smooth.
- Default save folder is Windows' real Videos folder (known-folder lookup), not
  %USERPROFILE%\Videos, which may not exist when Videos was moved. A setting still on an old guessed
  default is moved to it once, before setup is done.

## 2026-10-31: Folder check creates nothing; menus above dialogs (0.5.4)
Picking a save folder only tests a write in the nearest existing folder and removes the test file;
the Encore folder is made when setup finishes or at the first recording. Menus sit above every
dialog (dropdowns in the setup opened behind it). The top bar names the encoder actually used
(NVIDIA, then AMD, then Intel), since PCs with a processor's built-in graphics list two.

## 2026-11-01: Feature name; Discord voice split dropped
The per-app audio feature is called **Split App Tracks**. Splitting Discord voice chat into a
track per person is dropped at the companion editor's request (none of the available methods
suited it). Discord user ID stays in the backlog until its purpose is confirmed.

## 2026-11-01: Confirmed on the editor developer's PC (0.5.4)
Three monitors shown in the right order and sizes, picker on one line with five tiles, and the
real Videos folder found on another drive (F:\Videos\Encore).

## 2026-11-01: Tray, hotkeys and sounds (0.6.0)
- Closing the window keeps Encore in the tray by default (like other game recorders), so hotkeys
  and later instant replay keep working; a setting switches it to quitting. Exit and the tray's
  Quit always quit. One Windows notification the first time it hides.
- Default record hotkey Ctrl+Alt+R: clear of NVIDIA's Alt+F9/F10 and overlay keys. Editable in
  Settings → Hotkeys (press the keys); plain letters and digits need a modifier.
- Short start/stop sounds (on by default) confirm a hotkey worked without looking.
- Single instance: launching Encore again brings the running one back.

## 2026-11-01: Instant replay design (0.7.0)
- One capture at a time: with replay on, a recording is cut from the replay capture (Start to
  Stop) instead of starting a second capture, which would double the load on the graphics card.
- Audio is kept in 10-second pieces so old audio can be deleted while capturing; video uses the
  existing 2-second segments. Saves start at a keyframe (up to 2 s early) and need no re-encoding.
- Saving runs on a worker thread; the buffer never stops. End-to-end test: a 5.3–11 s window over
  a monitor switch came out 7.0 s long, switching at 3.0 s, flash and beep together at 5.0 s.
- Default length 2 minutes; save hotkey Ctrl+Alt+S; the side panel shows the disk it uses.
- Replay stays on next time if it was on when Encore closed.

## Open items
- Confirm zero-copy GPU capture works on real NVIDIA/AMD/Intel cards (fallback path exists if not).
- Test exclusive-fullscreen games for black capture; define the fallback.
- Default hotkeys: pick ones that do not clash with NVIDIA ShadowPlay (Alt+F9 / Alt+F10).
- Real-world sync accuracy of the progress-report method: confirm with a clap test (batch 2).
- Switching the default output device mid-recording is not handled yet.
- Installer is not code-signed: Windows SmartScreen will warn on first run.

## Performance log
Record idle RAM, CPU while recording, and game FPS (with and without recording) after batches 1, 2 and 3.

Test PCs (from DxDiag, 2026-11-01):

| PC | Graphics | Processor | RAM | Monitors (in use) | Windows |
|---|---|---|---|---|---|
| Owner's | NVIDIA RTX 3060 Ti, 8 GB | Intel Core i9-9900K | 32 GB | ED323QUR 2560×1440 at 75 Hz; LS32AG55x 2560×1440 at 120 Hz (supports 165 Hz) | 11 Pro 23H2 (22631) |
| Companion editor developer's | NVIDIA RTX 5080, 16 GB (+ AMD Radeon graphics in the processor) | AMD Ryzen 7 9800X3D | 64 GB | AORUS FI27Q-P 2560×1440 at 165 Hz; ZOWIE XL 1920×1080 at 120 Hz; ZOWIE RL 1920×1080 at 60 Hz | 11 Pro (26200) |

Both have hardware-accelerated GPU scheduling on.

| Date | Batch | Game / test | Idle RAM | CPU recording | FPS off / on | Notes |
|---|---|---|---|---|---|---|
| 2026-10-31 | 0.5.1 | Warframe, 1440p, owner's PC | | | | Capture starved while the game is in front: V-Sync on, no cap → 0–10 new frames/s; capped 30 → every frame captured; capped 120, no V-Sync → froze ~9 s. Game at 90.8 % GPU. |
| 2026-10-31 | 0.4.x | Deadlock, 1440p 60 fps, editor developer's PC | | | | Smooth: ~47 new frames/s (the game's own rate) |

## 2026-11-01: Graphics priority needs administrator (0.7.1)
- The logs showed "GPU priority refused" on every capture: without administrator rights Windows
  refuses both the realtime and the high level, so the 0.5.2 stutter fix never applied. The earlier
  note that high works without admin was wrong.
- Administrators hold the right to raise priority, but it starts switched off. Encore now switches
  it on before asking. The log records whether Encore is running as administrator, whether the
  right is on, and the error code for each refused level.
- When priority is refused, Encore says so once per run instead of only logging it.
- ≡ → File → Restart as Administrator closes Encore and opens it again elevated (Windows asks
  first; if the answer is no, it opens normally). The new copy waits for the old one to finish
  saving and exit. Hidden when already elevated.
- Setting "Run as administrator" in the program's Properties doesn't apply when the updater or
  the tray copy starts Encore, so the in-app restart is the reliable route for testing.

## 2026-11-01: Graphics priority is set once FFmpeg has opened the card (0.7.2)
- Run as administrator with the right switched on, Windows still refused both levels with
  0xC000000D (invalid parameter). Encore asked the moment FFmpeg started, before FFmpeg had opened
  the graphics card; Windows has nothing to attach a graphics priority to until then. Other
  recorders set it after creating their graphics device, which fits.
- Encore now raises CPU priority at once and retries the graphics priority every 0.2 s for up to
  10 s, logging how long it took. The warning only shows if every try fails.
- With Windows' hardware-accelerated GPU scheduling on, Encore asks for high rather than realtime,
  as realtime can make the whole system stutter in that mode.

## 2026-11-01: Stutter fixed; starting as administrator without prompts (0.7.3)
- 0.7.2 test (Warframe capped at 120, run as administrator): all 24 seconds had 60 of 60 new frames.
  Before, the same test dropped to 0–6 a second. Graphics priority, set once FFmpeg has opened the
  card, is the fix; it needs administrator rights.
- "Start Encore as administrator" uses a scheduled task approved once, rather than asking on every
  launch (the "Run as administrator" box) or relaunching with a prompt each time. Setup offers it,
  on by default for new installs, with one line on why. Off removes the task.
- Update checks retry once after 3 s; the error says GitHub couldn't be reached instead of showing
  the raw network error.

## 2026-11-01: Notes for game detection (League of Legends)
- League runs as two programs. The client (LeagueClient.exe with LeagueClientUx.exe and
  LeagueClientUxRender.exe: lobby, champion select, end-of-game screen) stays open, and each match
  starts a separate program, League of Legends.exe, in its own window. When the match ends that
  window closes and the client comes back. (Seen in the logs as "League of Legends" and
  "League of Legends (TM) Client", then "… Client 2" when a second game process started.)
- So: the match window is the game; the client is a launcher, not a game. Both should save under
  one folder, "League of Legends". When the match window appears, capture and instant replay
  should move to it on their own, and move back (or stop) when it closes. Several games use this
  launcher-then-game pattern, so detection should go by the game window, not the first program
  that opened.
- Hotkeys didn't work in a League match. Other recorders report the same, fixed by running as
  administrator (the match most likely runs with raised rights, which blocks keys from a non-admin
  app). To confirm with "Start Encore as administrator" on.

## 2026-11-01: Save-length hotkeys (0.7.4)
- As well as Save replay (the whole replay length), three hotkeys save just the last 30 seconds
  (Ctrl+Alt+1), the last minute (Ctrl+Alt+2) or a custom length (Ctrl+Alt+3, default 90 seconds,
  5 seconds to 20 minutes, set in seconds or minutes). A save never goes past the replay length;
  Settings says so when the custom length is longer. All four save from the same buffer.

## 2026-11-01: Sound choices (0.7.5)
- Settings → Sounds: a sound and a volume for recording started, recording stopped and replay
  saved, with Play to hear it, plus the existing on/off switch (moved here from General). Eight
  sounds plus "No sound", made in the interface with Web Audio, so there are no sound files to
  license. Volume 50 is the level the old fixed sounds used.
- Known: the sounds come out of Encore's own window, so the desktop-audio track (and an
  "Encore"/WebView2 app track) can pick them up. To do: leave Encore's own audio out of recordings
  (Windows can capture "everything except this app").

## 2026-11-01: Hotkeys read the key state (0.7.6)
- Hotkeys still didn't work in a League match with Encore running as administrator, so the rights
  weren't the cause. Windows' RegisterHotKey message never arrives while some games read the
  keyboard directly. The shell now checks the key state every 10 ms instead (the approach other
  recorders use), which works whatever is in front. Trade-off: the keys also reach the game (they
  were swallowed before), so Settings says to pick keys the game doesn't use. A combination set
  for two actions is reported. Every press is written to the engine log.
- While a new hotkey is being chosen in Settings, presses don't trigger actions.
- Replay messages now give the length actually saved ("Saving the last 30 seconds", "Saved replay
  (30 seconds)"), not the replay length.

## 2026-11-01: Encore's own sounds left out of recordings (0.7.7)
- Desktop audio is now captured as "everything except Encore" (Windows process loopback in
  exclude mode, aimed at the Encore app and everything it started), so the start/stop/save sounds
  aren't recorded. On a Windows too old for that, it falls back to recording the whole output
  device, as before, and says so in the log.
- Split App Tracks skips every process Encore started (its window's WebView2 processes included),
  so there's no "Microsoft Edge WebView2" track any more.

## 2026-11-01: Ultra quality, working folder, start with Windows, settings contents (0.8.0)
- Quality: the old High (0.30 bits per pixel) is now **Ultra** and stays the default. A new
  **High** (0.24) sits between it and Medium (0.18). Settings files from before are moved over
  once (`settings_version` 1): a saved "high" becomes "ultra", so nobody's quality changes.
- Defaults stay as they are; people tune to their own PCs.
- Working folder (`work_dir`, Settings → Saving): where recordings in progress and the instant
  replay buffer go. Empty = %LOCALAPPDATA%\Encore\temp. A chosen folder gets an "Encore temp"
  folder inside. Leftovers from a crash are recovered from both. Can't change while recording;
  instant replay restarts in the new place.
- Start with Windows: a value in the current user's Run key starting Encore with `--autostart`,
  which keeps the window hidden (tray only). With "Start as administrator" on, the hand-over to the
  elevated copy passes this on through a short-lived marker file.
- Settings has a contents list on the left: click a section to jump to it; the section in view is
  highlighted. Hidden on narrow windows.

## 2026-11-01: Game detection plan, and the picker changes that come first (0.8.1)
Agreed design for game detection (to build next):
- Game detection is its own on/off switch, separate from the monitor choice. With no game
  running, Encore records the chosen monitor (or follows clicks), shown in green to say detection
  is still on. A game opening takes over; when all games close it goes back to the fallback.
- League: only the match window counts; the client never does, so between matches it's the
  fallback monitor.
- Several games: newest wins by default (setting: "Newest game" or "The game I'm playing").
  "Record this game" hotkey (Ctrl+Alt+G), clicking a game in the Game tile, or the tray menu locks
  onto one; the lock holds while other games open and is released when that game closes.
  "Next game" hotkey (Ctrl+Alt+N) moves between open games.
- Select Application is separate; picking it pauses game detection; picking a screen resumes it.
- Games are captured as their window only (Alt+Tab and the desktop never appear). If a game in
  exclusive full screen comes out black, Encore says to use borderless.
- A manual recording when the game closes either carries on with the fallback or stops and saves
  (setting).
- Instant replay stays one global switch; "Keep replay on the desktop" off means it only buffers
  while a game runs.
- Detection: Always/Never lists, known launchers/clients/browsers excluded, game-library folders,
  then full screen with heavy graphics use as the last guess. Names from Steam's records where
  possible; "(TM) Client" style endings cleaned.
- After that: Encore's own notices (never captured, hologram position picker, Do not disturb in
  the main panel), designed together first.

0.8.1 (first step):
- "Follow" is its own tile in the picker (the screen you click on). Picking a monitor always
  records it (no more click-again-to-follow or "ALWAYS" badge); when following, the screen in use
  has a lighter highlight and "In use".
- "One app" is renamed "Select Application".
- On narrow windows the picker tiles shrink so it stays on one line.
- 0.8.2: the record button sits higher (top of the stage, not centred), and Select Application
  and Game moved to a second row under the screens. The picker shrinks to fit the window's height
  as well as its width.
- 0.8.3: the top area has three parts. Left, **Switches** (Instant replay, moved from the side
  panel; Game detection and Do not disturb shown greyed until they arrive). Middle, a plain round
  record button (dot, or square while recording) with the timer and "Start recording · hotkey"
  under it. Right, **Status**: one line per feature with a coloured light (Standing by /
  Recording / Saving; Following you / Locked to screen / Application; Instant replay; audio tracks
  while recording; Saving to). A divider that fades at both ends separates it from What to record.
- 0.8.4: the monitors are centred on the page, with Follow just to their left (it no longer
  pulls them off centre). The Game tile is gone: Game detection is the switch at the top, and
  when it finds games they'll appear as tiles next to Select Application, to see and lock.
- Layout (with the game detection build): Instant replay's controls moved to the top-left panel;
  Do not disturb is a single button at the bottom of the side panel (moon glows soft red when
  on); Game detection is a bar under the screens whose controller icon is the button (glows soft
  purple), with the games it finds as chips beside it. Select Application sits right of the
  monitors, mirroring Follow. Status lines are one line each. In small windows Follow and Select
  Application shrink before the monitors do.
- Minimum window size 1100x700: the smallest at which everything fits without scrolling with three
  monitors, a recording running and two games found (checked in a browser at each size).
- Side panel audio (with the game detection build): Video and Audio are split by a line. Each audio
  option has an icon whose lines glow: Full System Audio (was "Desktop audio"; PC and monitor)
  and Split Application Audio (was "Split App Tracks"; mixer sliders) glow blue when on and soft
  red when off; Microphone glows green when on and red, with a line through it, when off. Split
  Application Audio has an (i) explaining it on hover. The icons are the switches (no sliders):
  click the icon to turn the option on or off. Other switches use the monitors' lighter blue.
  Only the labels changed: the tracks in the files keep their names ("Desktop audio" etc.), so the
  editor's handling is unchanged.
- **Full System Audio** keeps its name and gets an (i): all sound in one track including Windows'
  own; off keeps only the apps (with Split Application Audio) or, with all three off, gives a
  silent recording. ("Everything You Hear" was tried and dropped: the explanation does the job.)

## 2026-11-01: Health check (old names and leftovers)
- Interface names now: Follow, Select Application, Game detection, Full System Audio,
  Microphone, Split Application Audio, Do not disturb. Old names ("One app", "Split App Tracks",
  "Desktop audio" as a label, the "ALWAYS" pin, the Game tile) are gone from
  the interface, README, FEATURES and ARCHITECTURE; DECISIONS keeps them as history. `Desktop
  audio` stays as a track title inside files (file contract with the editor).
- Removed leftover styles (old second picker row, separator, "coming soon" switch, unused helper
  classes) and an unused bridge call. Every setting the interface uses exists in the engine, and
  every engine setting is used. README's feature list brought up to date.

## 2026-11-01: Game detection built (0.9.0)
- As agreed above. Details in ARCHITECTURE.md ("Game detection").
- A closing game ends its capture a moment before the screen's capture takes over. Rather than
  shift everything after it, the joined video holds the game's last frame for that moment, so
  audio stays in sync (checked with FFmpeg: a 4 s part handing over at 5 s gives a 9 s file with
  the next part starting at 5.0 s).
- The output size is set once at the start (from the screen), so a windowed game is scaled to fit
  rather than changing the file's size part-way.
- League of Legends, VALORANT and a few others are recognised by program name, because their
  install folder may not be readable while they run.

## 2026-11-01: Instant replay is now called Echoes (0.9.1)
- The feature is **Echoes**; saving one is **Save an Echo**; a saved clip is **an Echo** (tagged
  "Echo" under Saved this session). Hotkeys: "Save an Echo", "Save an Echo: last 30 seconds" etc.
  Status: "Echoes: keeping the last 2 minutes" / "waiting for a game". Tray: "Save an Echo".
  Internally (code, settings keys, temp folders) it is still "replay"; nothing changes on disk.
- Calmer panel (top left): the title with a glowing icon button (blue when on), one line saying
  what it's doing, "Keeps the last [length]", and "Save an Echo" with its hotkey inside the button.
  Disk use moved to the length's tooltip.
- "Also when no game is open" moved to Settings → Games as "Only keep Echoes while a game is
  running" (the opposite way round, so it says what it limits); same setting underneath.
- First-run setup gets a fourth step introducing Echoes ("Never miss a moment"), with a switch
  (on) and the length.
- 0.9.2: while Echoes restarts for a settings change, its status line and panel turn amber
  ("Restarting with your new settings"), and the icon stays on. Do not disturb is no longer in the
  status panel (its button is always visible); it may come back in a small always-on-top remote.
- 0.9.3: first-run setup is a short tour, 7 steps with progress dashes: Welcome (save folder),
  Video, Sound, What to record (Follow / a monitor / Select Application), Game detection (switch,
  on for new installs), Echoes (switch and length), You're all set (the main hotkeys, the tray,
  Do not disturb, and a Start with Windows switch). Every page fits the minimum window. Settings →
  Games wording simplified (no bracketed asides; "The game I'm playing" explained plainly).

## 2026-11-01: PC freeze while recording Warframe; Lightshot taken for a game (0.9.4)
- Report: Warframe recorded by game detection (realtime graphics priority, GPU scheduling off),
  an Echo saved, the editor opened, and about a minute later the whole PC froze. The log just stops,
  so the cause can't be proven, but realtime graphics priority can let the capture crowd out
  everything else, including the desktop. Encore now asks for **high** only (never realtime). To
  confirm in testing that games stay smooth with high.
- The log also showed realtime priority being granted without administrator rights, so 0.7.1's
  refusal was only the timing problem fixed in 0.7.2.
- Lightshot (a screenshot tool) was detected as a game: it covers the screen while you pick an
  area. Screenshot and screen tools are now on the not-a-game list, and a window that only looks
  like a game because it fills the screen must stay 4 seconds before it counts.
- The "Couldn't switch…" warning came from those Lightshot switches. Failed switches now wait
  before trying that target again (10 s, doubling, up to 2 minutes), so a window that can't be
  captured can't set off a stream of FFmpeg starts; the warning is plain ("Couldn't start
  recording Warframe, so Encore carried on…") and shown once; FFmpeg's full reason goes to the log.
- A recording made while Echoes is on picks its file name when saved (it could, rarely, take the
  name of an Echo saved in the same second and overwrite it).

## 2026-11-01: Making "What to record" obvious, and a games-only choice (0.9.5)
- Worry: someone who just wants Echoes may think they have to set up a monitor. So: a line under
  "What to record" ("Used for recordings and Echoes. Leave it on Follow…"), Follow labelled
  "Recommended", and the Echoes panel says what it's keeping ("…the last 2 minutes of Warframe").
- For people who only want games recorded: the game detection bar has "Until a game opens:
  Record my screen / Wait for a game". Wait for a game sets `replay_on_desktop` off (Echoes waits)
  and `game_end` to stop (a recording ends with its game); the screens dim and the line above them
  says they're only used if you press record with no game open. Also offered in setup ("Only
  record games"). The Settings → Games options stay as the fine-grained version.
- Background on the earlier freeze (for later): the PC had the same kind of crash before Encore
  existed: 27/10 LiveKernelEvent 117 and 141, then BlueScreen 116 (VIDEO_TDR_FAILURE, insufficient
  resources) on the RTX 3060 Ti. Suggested a clean driver install, removing any GPU overclock,
  checking temperatures and power cables. If a freeze happens on 0.9.4+ with no hardware error
  logged, look at Encore again.

## 2026-11-01: Desktop Capture (0.9.6)
- "Until a game opens: Record my screen / Wait for a game" was a mode hidden inside the game bar.
  It's now **Desktop Capture**, an icon switch heading the screens section (where "What to
  record" was). "Manual mode" was considered and dropped: you can still press record by hand with
  it off. Setting `desktop_capture` (reads the old `replay_on_desktop`).
- Off (games only, needs game detection): screens and Select Application dimmed and disabled;
  Echoes waits for a game; a recording always ends with its game; record is greyed out with no
  game open ("Start a game to record (or turn on Desktop Capture)"), and the engine refuses it
  too; status "Desktop Capture: Off · waiting for a game".
- Game detection off forces Desktop Capture on (both off would record nothing), in the engine
  and the switch's tooltip.
- The Settings option "Only keep Echoes while a game is running" is gone (same thing); "when the
  game closes" now only applies with Desktop Capture on. Setup's switch is "Desktop Capture".
- Every glowing icon switch now sits on a faint tile (a tinted one when on), so it reads as a
  button: audio, Echoes, Desktop Capture, game detection, Do not disturb.
- 0.9.7: setup is 6 pages (the "What to record" page went: the main screen explains itself).
  Game detection page rewritten for Desktop Capture (its switch greys out without game detection).
  Echoes headline "Shadow every play" (a nod to ShadowPlay). Every key shown in setup is the one
  actually set ("no key set" otherwise). Last page: the moon line went; "Change any of them in
  Settings → Hotkeys" with an Open hotkey settings button.

## 2026-11-01: Notifications over the game (0.9.8)
- A small window of their own, drawn by the shell: transparent, always on top, click-through,
  never takes focus, no taskbar button, and marked so Windows' screen capture leaves it out
  (`SetWindowDisplayAffinity`, `WDA_EXCLUDEFROMCAPTURE`, Windows 10 2004+). They never appear in
  recordings or Echoes, nor in screen sharing or screenshots. Hidden when there's nothing to show.
- Two looks, picked by the spot: the **hologram card** in the corners and at top and bottom
  centre, its timer line on the side facing into the screen (along the bottom at the top, along
  the top at the bottom); the **edge tab** at the middle of the left or right edge, sliding in from
  that edge, its timer bar on the inner side draining downwards. Eight spots in all.
- Up to three stacked; a fourth pushes the oldest out. The newest sits nearest the screen edge.
- Settings → Notifications: on/off, screen (the one in use, or a chosen one), the spot on a
  monitor diagram, time on screen (2 to 10 seconds, default 5), Show a test, and which events
  show (Echo saved, recording started, recording saved, game detection, problems). Setup has a
  Notifications page (now 7 pages) with the diagram and the time.
- Not shown while Encore's own window is in front (its messages show there) or with Do not
  disturb on. A test always shows.
- Games in exclusive fullscreen draw over every window, so they can't show there. No warning:
  Settings and setup say so instead.
- Defaults: on, top right, 5 seconds, the screen in use, every event.
- 0.9.9, from the first test (Warframe): one Echo saved, then every save failed with "Nothing has
  been recorded for that moment yet", and the game lagged as notifications came and went.
  - Encore was not running as administrator: after every update it came back without it. The
    updater restarts Encore with the old copy's arguments, so the new copy carried
    `--from-admin-task` and skipped the hand-over. Now the flag only counts when the copy is
    elevated or a hand-over happened in the last 20 seconds (`admin-handover` file); otherwise it
    hands over as usual.
  - The game capture fell behind (the game stalled): segments were written up to about 100 s
    late, then in a burst. A save looks up segments by time, found none for the last 30 s, and
    failed. Now it saves the newest moments that are written, the same length, and logs how far
    behind the capture was.
  - Notifications now log when the window is shown (where, and how long it took), when each one
    is drawn, and when the window hides, to see whether they line up with the stalls.

## 2026-11-01: Top graphics priority, and noticing a capture that falls behind (0.9.10)
- The 10:00 and 10:04 Echoes held 28 s and 10 s of video for a 60 s save: real frames at a
  steady 60 fps, but the capture ran at a fraction of real time for the first minutes in
  Warframe. Every Warframe capture since 0.9.4 ran at high graphics priority; the smooth ones
  before that were realtime. High isn't enough when a game uses all of the graphics card.
- Realtime comes back as a choice: Settings → **Advanced** (last section) → **Top graphics
  priority**, off by default, with an always-visible amber "Use with care" note (black screen or
  freeze on an unstable driver; works best as administrator) and a confirmation when turning it
  on ("Turn on top graphics priority?"). No restart needed: the priority is set as each capture
  starts, and Echoes restarts itself; a recording picks it up from its next part. Setting
  `gpu_realtime`. If realtime is refused, high is used and the log says so.
- The engine now compares FFmpeg's progress with the clock. More than 3 s behind for 4 s: logged
  and the `capture_behind` event sent once per capture part; logged again when it catches up. The
  interface warns once per game: "Recording is falling behind. <Game> is using all of your
  graphics card, so Encore can't keep up. Capping the game's frame rate a little below your
  monitor's usually fixes it." (plus "Settings → Advanced has a stronger option." in Encore when
  it's off), and as a Problems notification.
- 0.9.11, notifications seen only some of the time (Warframe): the log showed every one sent and
  drawn, but (1) nearly all went to the other screen: "the screen you're using" came from the
  window in front, which wasn't always Warframe; and (2) twice the page waited 3.3 s to draw,
  paused because WebView2 thought the window hidden, so the card never faded in. Now the screen
  in use is the screen of the game being recorded (its window, from game detection), then the
  window in front. Both windows run WebView2 with native occlusion and background throttling off
  (same arguments on both, so they share one WebView2). The window only hides when the page has
  had every notification sent (a new one arriving as the last faded could be hidden).
- 0.9.12, from the 10:31–10:35 test: on high priority the Warframe capture caught up after the
  loading screen (8 s), then slipped again in play and drifted to about 28 s behind, so 60 s
  Echoes held 42 s and 32 s (smooth 60 fps, just cut short). The warning didn't come again (once
  per part). On top priority it stayed caught up. Repeated frames: 1.8% on high, 0.2% on top.
  - Every slip of more than 3 s for 4 s is now logged, each time, with when it catches up. The
    interface is told once per part, only when it matters: still behind after 30 s, or more than
    10 s behind (the person's rule: catching up within 30 s and staying caught up is fine).
  - Waiting at save time for the missing seconds was considered and left out for now.
  - The same hotkey pressed twice within 1.5 s counts as one press (a double tap saved two
    identical Echoes); the second press is logged.
- 0.9.13: with top priority from a cold start, no slips at all and every Echo full length. Yet
  the notifications were seen once in seven saves although each was placed on Warframe's screen
  and drawn within 10 ms; Warframe is borderless, so something sits above the window. While
  notifications show, the window is now put back on top every 200 ms, and 0.4 s after it appears
  any visible window still above it is logged by program ("covered by …"). Also: the "Saving the
  last 1 minute…" message drew as a tiny circle: a toast's kind "info" clashed with the (i) icon's
  `.info` class. Toast kinds are now `t-info`, `t-ok`, `t-warning`, `t-error`.
- 0.9.14: confirmed by test. With top priority on, notifications were placed, on top and drawn
  (nothing covered them) but never reached the screen; with it off, every one showed (the timer a
  little laggy). The WebView2 drawing them runs at normal graphics priority, behind both a game
  using all of the card and a top-priority capture. The engine now gives Encore's own
  msedgewebview2.exe processes high graphics priority (checked every 3 s for new ones; only the
  one using the graphics card accepts it, the others get 20 tries). High is above the game, below
  the top-priority capture. Same test showed high priority isn't enough for Warframe on this PC
  even capped at 120 fps: 63 s behind, 123 s to catch up, a 60 s Echo of 7.6 MB.
- 0.9.15: the 0.9.14 test showed Encore's WebView2 at high graphics priority still didn't get the
  notifications on screen with the capture at realtime. Notifications are now drawn by Encore on
  the processor (resvg into a picture) and shown in a native layered window
  (`UpdateLayeredWindow`), so they need no graphics card time from Encore at all; Windows only
  places the finished picture. Same looks, timers, stacking, spots and settings; the web page
  (ui/notify.html), its WebView2 options and the engine's WebView2 priority boost are gone. Before
  this change: branch `backup/0.9.14` and release v0.9.14.
- Same test: on high priority (no top priority) Warframe Echoes came out short (44 s of 60, 34 of
  60, 80 of 120) with 2-second freezes (up to 37 % repeated frames); with top priority 0.2 %. So
  top priority is needed for games that use the whole card on this PC. The microphone track was
  silent because the headset's mute switch was on.
- 0.9.15 tested: 2 of 2 notifications seen, smooth timer, drawn in about 60 ms; Echoes clean (60
  fps, 0.2 % repeated). A stream on the other screen nearly froze while Warframe ran with top
  priority: realtime capture plus an uncapped game leave other programs little graphics card time.
- 0.9.16: Settings → Notifications → Size: Normal (1×), 1.25×, 1.5×, 1.75×, 2× (`notify_size`,
  percent), on top of the screen's own scale; Show a test uses it. The notification appearing a
  few seconds after the save sound (it waits for the file) is left as it is for now.

## 2026-11-01: Priority Capture (0.9.17)
- Top graphics priority is now called **Priority Capture**, with a switch in the side panel above
  Do not disturb (lightning bolt, glowing amber when on, "On: recording comes first"), an (i),
  and a bolt in the collapsed side panel. The Settings → Advanced switch is the same setting.
- Wording names no game: for games that put a heavy load on the graphics card, or less powerful
  graphics cards; and says what actually happens to other programs: those that use the graphics
  card, on any screen, may slow down or freeze.
- The first time it's turned on (from either place) a dialog explains it and "Turn on" stays
  greyed out until "I understand" is ticked (`priority_capture_understood`); after that it
  switches straight away. This replaces the old ask-every-time confirmation in Settings.
- The falling-behind message now ends "Priority Capture (bottom left) fixes it."

## 2026-11-01: Health check (after notifications and Priority Capture)
- Interface: no unused styles (`t-error` is built at run time), no unused bridge calls; the unused
  element ids are labels kept on purpose.
- Windows build warnings: `Timeline::frames_written` is now test-only; an unused import in
  notify.rs removed. The priority helper split (`try_gpu_priority_at`), left from the removed
  WebView2 boost, is undone.
- Names: the engine's log and comments say Priority Capture; the changelog example says Echoes.
- README and FEATURES list notifications and Priority Capture; third-party notices list resvg,
  usvg, tiny-skia, fontdb and rustybuzz (which draw the notifications).

## 2026-11-01: Priority Capture made safe after a driver update (0.9.18)
- After a clean install of graphics driver 621.01 and a restart, Encore (0.9.15, started with
  Windows) began its Echoes capture of the main screen with Priority Capture still on: the
  screens blacked out and came back every few seconds and a yellow capture border showed, until
  Encore was closed (log: 20:32:40 to 20:34:47). Priority Capture and Echoes were switched off in
  the person's settings file so Encore opens safely.
- Chosen: option A. Priority Capture never starts on: it's switched off whenever Encore starts.
  It also turns itself off once no game has been detected for a minute (the game closed, or none
  was found after turning it on), and when a capture stops with an error, or fails to start with a
  graphics card error, while it's on. The interface is told (`priority_capture_off`): a message
  and a Problems notification. The (i), Settings and the first-time dialog say so.
- Turning it on or off now changes the running capture's priority in place
  (`Active::reprioritise`), so Echoes no longer restarts and keeps what it had.

## 2026-11-01: Better use of the bitrate, and saying what Quality does (0.9.19)
- Back on driver 617.42 (621.01 broke drawing in Chromium-based apps on this PC and has known
  problems), with Discord Clips and Steam recording off and Warframe capped: Priority Capture
  off, High quality, the capture never fell behind and Echoes were full length.
- Tests at several qualities: Low at 1440p 60 aimed for 22 Mbps but used 11.4 (52 %), Medium 71 %,
  High at 30 fps 100 %. Low's keyframes were about 685 KB and the frames between about 18 KB, so the
  picture turned smeary between keyframes; it looked "barely watchable" in motion.
- NVIDIA encoding now aims for a quality level per preset (`-cq`: Ultra 19, High 21, Medium 24,
  Low 27) with the preset's bitrate (plus a quarter) as the ceiling (`-b:v 0 -maxrate`), and
  spatial adaptive quantisation (`-spatial-aq 1`; every NVIDIA generation has it; temporal AQ
  left out because older cards refuse it). AMD and Intel are unchanged. The quality is set per
  capture (`CaptureSpec::quality`).
- Presets are detail per pixel per frame (0.30 / 0.24 / 0.18 / 0.10 bits), so their bitrate
  follows resolution and frame rate; this wasn't obvious, so: each Quality option shows its
  bitrate right now ("Ultra: 66 Mbps"), an (i) explains it, Settings shows "Ultra at 1440p 60 fps:
  66 Mbps, about 500 MB per minute", changing frame rate or resolution says the new bitrate and
  size, and setup notes that more resolution or frame rate uses more space so every frame stays as
  sharp. Low's "(smaller files)" label went (the number says it).
- Next: a Low against Medium test in motion to decide whether Low stays (maybe as "Small files"),
  then a "Set the bitrate myself" slider with the presets marked on it.

## 2026-11-01: Clips: rename and delete with undo; "Saving an Echo…"; side panel scrolling (0.9.20)
- Saved this session: right-click a clip for Show in folder, Rename and Delete; a small bin in
  each clip's bottom right corner (shown on hover) deletes it. Deleting dims the clip, shows Undo in
  its middle and a 5-second timer line; each clip has its own timer, so several can be on their way
  out at once. After 5 seconds the clip goes to the Recycle Bin (engine `delete_clip`, Windows'
  undoable delete), so it can still be got back. Rename edits the name in place (Enter saves,
  Escape cancels, clicking away saves), cleans characters Windows doesn't allow, and refuses a
  name already taken (engine `rename_clip`). Both only touch .mp4 files inside Encore's folder.
  A clip still counting down when Encore closes is kept.
- The notification used to arrive 4–5 seconds after the save sound (it waited for the file). Now
  "Saving an Echo…" shows the moment the save starts (no timer line), and turns into "Echo saved"
  (or the error) in the same place when the file is done: notifications with the same id replace
  each other in place.
- The side panel's scrollbar ran past Priority Capture and Do not disturb: now only the middle of
  the panel scrolls; the top and the bottom row stay put.

## 2026-11-01: Main Menu, sidebar naming, Priority Capture can be hidden (0.9.21)
- The ≡ menu is called the Main Menu. Settings is at its top level instead of under File.
- The left panel is called the Sidebar (View → Sidebar, Ctrl+B). Its heading says "Capture"
  rather than repeating "Encore" from the title bar; it holds what drives the capture (video,
  audio, what to record) and what it made (saved this session).
- Priority Capture's switch can be hidden from the sidebar: Settings → Advanced → "Show
  Priority Capture in the sidebar", or Main Menu → View → Priority Capture in Sidebar
  (setting `pcap_in_sidebar`, on by default). Hiding it doesn't turn it off; Settings still has it.
- Bug reports: left for now. The plan is an in-app form that sends to a small hosted worker,
  which files a GitHub issue, so reporters don't need a GitHub account.

## 2026-11-01: Small wording and colour fixes (0.9.22)
- Settings → Audio no longer has a line under the heading; Split Application Audio already says
  what separate tracks are for.
- With Desktop Capture off, the note under the screens says Encore waits for the next game when
  the game closes, instead of saying the highlighted screen is used again.
- The "Echo" tag on clips in Saved this session is purple with a soft glow, not yellow.

## 2026-11-02: The microphone is found by name; a warning when it isn't plugged in (0.9.23)
- Settings keep the chosen microphone's name (`mic_name`) as well as its Windows id. If the id
  isn't there any more (a driver update, another USB port) but exactly one microphone has the
  same name, Encore uses that one: the engine checks before every capture starts (event
  `mic_found`), and the interface checks every 4 seconds while the microphone is on. Two
  microphones with the same name are never guessed between.
- When the chosen microphone isn't plugged in (or there's none at all), a yellow warning icon
  with a soft glow shows next to Microphone in the sidebar, and a notification says recordings
  have no microphone. Clicking the icon lists Windows' default and the microphones that are
  plugged in. Older settings get the name filled in the first time the microphone is seen.
- When it's plugged back in, Echoes start again so the microphone track comes back (Windows
  ends the old track when a device is unplugged). A recording in progress isn't restarted; it
  stays without the microphone until it's stopped.

## 2026-11-02: Opening clips in Clip Editor or a video player; edge-tab timer inside the curve (0.9.24)
- Settings → Clips → "When I click a clip": show it in its folder (as before, the default),
  play it in Windows' video player, or open it in Clip Editor. Right-click a clip for all three.
- Clip Editor already opens a video it's started with (and hands it to the copy that's open), so
  Encore starts `Clip Editor.exe "<clip>"`; nothing was needed on the editor's side. Locate looks
  in Windows' list of installed apps (InstallLocation or the uninstaller's folder of anything
  named "Clip Editor"), then the usual install folders; Browse picks the .exe by hand. Choosing
  "Open it in Clip Editor" locates it straight away, and the first click locates it if needed.
  Only .mp4 files are opened, and only an .exe is started.
- Edge tabs: the timer is a rounded line inside the curved edge (inset 5 px, clear of the
  corners), with a rail in the same place, instead of a straight bar along the edge itself.

## 2026-11-02: Settings sections spaced apart (0.9.25)
- Each section in Settings now starts below a line, with more room above and below, and its
  heading is larger with a short accent bar, so the sections don't run together.

## 2026-11-02: Settings reorganised; Save an Echo's hotkey can be changed in place (0.9.26)
- Save an Echo's hotkey is its own part of the button, on the right: clicking it lets you
  press a new key ("Esc to cancel" while it waits); clicking the rest saves an Echo. People
  clicked the shown key expecting to change it.
- No browser right-click menu anywhere (only clips and the game buttons have their own), and
  the browser's reload, print and back/forward keys are off: a reload would reset the window.
- Alt + F4 can't be a hotkey (it closes windows).
- Echoes shows how big a saved Echo is, as "up to about": the most at the current settings;
  real clips are usually smaller.
- Settings: a new Echoes section (the switch, Keeps the last, the custom save length); Game
  detection and Desktop Capture switches at the top of Games; Saving and Clips merged as Files
  (with "Saved this session" for the clip rows); Start Encore as administrator moved to
  Advanced, next to Priority Capture. The lock-game key in Games' text is the one actually set.
- The version shows next to Encore in the title bar.
- The hidden manual audio offset (always 0, no control) is removed. Sync is automatic, and any
  track can be moved in the editor. Old settings files that still have it load normally.

## 2026-11-02: Clip pictures; choosing a hotkey doesn't act on it (0.9.27)
- Each clip in Saved this session gets a picture from its middle (the first frame is often a
  menu or a fade), with its length in the corner. FFmpeg makes a 256-pixel-wide JPEG after the
  clip is saved, on a separate thread, so saving is never slowed down; it's sent to the
  interface as a data URL (event `clip_thumbnail`) and kept only for the session, so no extra
  files are made. If it can't be made, the placeholder stays.
- A clip's name shortens before its Echo/recovered tag does.
- Choosing a hotkey (Settings or the Save an Echo button) no longer also acts on it: the
  background keyboard watcher sees the keys a moment after the page does, so hotkeys are
  ignored for a second after choosing ends.

## 2026-11-02: Microphone noise reduction; a Voice heading in the sidebar
- Off / Light / Strong (setting `mic_denoise`, off by default), in the sidebar under a new
  Voice heading (with the Microphone switch) and in Settings → Audio.
- RNNoise (the nnnoiseless crate, BSD-3-Clause, model built in) runs when a clip is saved, on
  the Microphone source only, so it can never make the capture fall behind and game sound, music
  and voice chat are untouched. The cleaned microphone is used for both the Microphone track and
  the Full mix. No extra "original" track. The recorded audio stays untouched until the save.
- RNNoise returns each 10 ms frame one frame late: that delay is taken off (tested to the
  sample), so the voice stays in time with the video. The voice is cleaned as one channel and
  written to both. Light mixes 30 % of the original back in (more natural, removes less).
- Speed: about 135× real time on a slow two-core test machine, so a 2-minute Echo gains well
  under a second; a one-hour recording roughly 10–25 seconds. If cleaning fails, the clip saves
  with the microphone as recorded.
- On a real clip's microphone (no speech in it), background noise fell about 10 dB (Light) and
  25 dB (Strong). Hearing it on real speech is the hands-on test.
- THIRD_PARTY_NOTICES.md now ships in the install folder (BSD notices must go with the program).

## 2026-11-02: Set the bitrate myself
- Settings → Video → "Set the bitrate myself" (`bitrate_custom`, off) swaps Quality for a slider
  (`bitrate_mbps`, 5–150 Mbps, default 30) in Settings and the sidebar. A small mark every 5 Mbps,
  a longer one every 25, numbers at 5, 50, 100 and 150. No preset marks: people decide.
- 5 Mbps is about the least that still looks right at 720p 30 fps; 150 Mbps is more than any game
  recording needs and within what every hardware encoder accepts (the presets top out there too).
- The bitrate is used exactly, whatever the resolution or frame rate. NVIDIA aims for it as an
  average (VBR, ceiling 1.5×, spatial AQ, no quality target); AMD and Intel as before.
- Echo sizes, the working-folder estimate and the readout ("45 Mbps, about 340 MB per minute")
  follow the slider. Changing frame rate or resolution doesn't change it.

## 2026-11-02: Warning when a game in exclusive fullscreen records black
- Only when both are true: Windows reports a program in exclusive fullscreen (Direct3D), and
  the game being recorded has given three 2-second segments in a row under 100 KB each. Every
  segment starts with a full picture, so even a still menu is several hundred KB; under 100 KB
  means black. Checked every 2 seconds, while a game window is being recorded.
- Nothing can be drawn over exclusive fullscreen, so: a warning sound (three falling notes,
  twice: not one of the save sounds; follows "Play sounds"), Encore's taskbar button flashes,
  and a message waits in Encore until clicked. When the game leaves fullscreen, a notification
  says it recorded black and to choose Borderless. Once per game per session.

## 2026-11-02: Problem reports, with replies in Encore
- Main Menu → Help → Report a problem: what happened, what you were doing (optional), and
  (ticked by default) Encore's log (last 300 lines) and PC details: Windows version, encoders,
  a one-line settings summary. "See what's sent" shows all of it first. User names are taken
  out of paths (`C:\Users\<user>\...`) in the engine, and again by the server.
- Sent to a Cloudflare Worker (report-worker/), which files an issue in the PRIVATE repository
  ancillaauri/Encore-reports with a fine-grained token (Issues only, that repository only)
  kept in the Worker's secrets. Nothing secret is in the app.
- The Worker returns the issue number and a key (HMAC of the number with a server secret), so
  only the PC that sent a report can read its replies. Encore keeps them in settings
  (`reports`) and asks for replies 20 s after start and every 30 minutes; new replies give a
  message with Read, and Help shows "My Reports (n new)". Comments starting with "//" are
  private notes, never shown.
- At most 3 reports a minute per address, 200 KB per report. Reports can't be sent until the
  Worker's address is put in Encore (REPORTS_URL).

## 2026-11-02: My Reports checks when opened (0.9.29)
- Opening My Reports asks for replies there and then (it shows "Checking…" for a moment, or
  "Couldn't check" when the server can't be reached). Encore also checks when its window comes
  back to the front, at most every 5 minutes, on top of 20 s after start and every 30 minutes.

## 2026-11-02: Encore's own look
- Purple #9B6BFF replaces Discord's blue everywhere it was used (and in the Echo notification
  cards); backgrounds stay. Keyboard focus keeps its blue so it's always visible. Game detection
  notifications keep their lavender.
- Switch: "Square slide" (squared track, a block that slides and glows). Slider: "Bar handle"
  (thin line, a glowing bar instead of a round knob, bigger when hovered). Chosen from three
  of each in mock-ups; the diamond handle is kept as an idea.
- Everything clickable brightens when hovered and more when pressed. Dialogs have 4 px corners,
  a thin glowing purple line along the top, and a darker strip for their buttons. The record
  button's dot glows.
- "Waiting for you" above Priority Capture and Do not disturb: an update to install (Restart to
  update / Later; the title-bar Update button is gone), replies to reports (Read / Mark as read),
  a game that recorded black (Dismiss). With the sidebar collapsed, a button with a purple dot
  stands for it.
- Written down in DESIGN.md for anyone building next to Encore.

## 2026-11-02: Replying to the developer from Encore; Discord notices
- My Reports shows each report as a conversation and has a reply box. The Worker posts the reply
  as a comment starting with a hidden marker (`<!-- encore:reporter -->`) and a "Reply from the
  person who reported this" line, and reopens the report if it was closed. `GET /replies` now
  returns `messages` (each with `from`: developer or you) as well as the developer's `replies`
  for older Encore versions; unread counts only the developer's.
- Correction: GitHub doesn't notify the token's owner about issues and comments made with their
  own token, so the setup guide's promise of GitHub notifications was wrong. The Worker posts new
  reports and replies to an optional Discord webhook (secret DISCORD_WEBHOOK) instead.

## 2026-11-02: Echoes keeps trying when Encore opens
- A tester's Echoes stayed off after a PC restart or reopening Encore. Encore made one attempt to
  turn Echoes back on when it opened; if that failed (most likely: the graphics card check not
  finished within 20 s straight after a restart, while the driver loads and antivirus scans
  FFmpeg), it stayed off for the session, and the message was shown in a window that starts
  hidden in the tray.
- Now: Encore tries again every 10 seconds for 3 minutes, writing each failed try (and the one
  that worked) to its log. If it still can't, "Waiting for you" shows "Echoes couldn't start"
  with the reason and Try again. Switching Echoes on or off by hand stops the retries.
- The engine says "Encore is still checking your graphics card" (and logs it) when the check
  hasn't finished, instead of "No graphics card video encoder was found".

## 2026-11-02: Clip Editor is now Backstage; screen recordings go in the game's folder
- The companion editor was renamed Backstage (1.48.0): Backstage.exe, "Backstage" in Windows'
  list of installed apps, installed in Programs\backstage. Locate looks for both names and
  prefers Backstage; if the saved path has gone (its installer removes Clip Editor), opening a
  clip looks again by itself. The interface says Backstage. Backstage still opens a clip it's
  started with, so nothing else changed.
- A save that would go in "Desktop" (the screen was being recorded) goes in the open game's
  folder, named after it, when a game is open: the game in front, else the one used most
  recently. With game detection off, only programs Encore knows are games count (not ones that
  just fill the screen). No game open: Desktop, as before.

## 2026-11-02: Echoes is now Replay (0.9.33)
- The instant replay is called **Replay** everywhere people see it: the feature is "Replay"
  ("Replay is on", "Turn on Replay"), a saved clip is "a replay" ("Save a replay", "Replay
  saved"), and clips carry a "Replay" tag. Setup, Settings, the sidebar, Main Menu, the tray,
  notifications, messages from the engine, the release notes (shown as the Changelog) and the
  docs all follow. Earlier entries in this file keep the name used at the time.
- Code names follow too (`replayRetry`, `replay-btn`, `Kind::Replay`, notification kind
  `replay`). The setting `notify_echo` is now `notify_replay`; the old name is still read, so
  nobody's choice is lost. The notification overlay also still accepts the old kind `echo`.


## 2026-11-03: The primary monitor is the default, and a still screen isn't "falling behind"
- Desktop Capture now records the primary monitor by default, and the picker recommends it
  (`monitor: "primary"`: whichever monitor Windows calls primary at the time). Follow stays as
  a choice. A choice already saved is kept.
- "Recording is falling behind" fired with nothing running. Windows sends no new frames while a
  screen doesn't change, so the video written stops while real time goes on: on a monitor where
  only the taskbar clock changed, that read as up to 60 s behind, every minute. Encore now excuses
  any lag built up while the video isn't moving (FFmpeg reports progress every 0.05 s, so a
  still screen shows as no movement), and the catching up after it. A game really using the
  whole graphics card still warns. FFmpeg's newer `dup_frames` option would also fix this, but
  FFmpeg 9.0, which Encore ships, doesn't have it.

## 2026-11-04: Files say whether they're a replay or a recording, and which game
- The clip editor asked to tell replays from recordings. Every saved file now carries
  `encore_kind` (`replay` or `recording`) and, when it's of a game, `encore_game` (the editor
  groups by it instead of the folder name). Names and folders are unchanged; no `.json` file next
  to each clip (it would clutter the folder and get lost when a video is moved on its own).
- Written with `-movflags +use_metadata_tags`: without it, MP4 drops tags of our own without a
  word (checked). Audio track names come through the same way with it.
- `rec-format` stays at 2: the tags are extra, nothing about the layout changed, and the editor
  reads files either way. Older files, and recovered ones, have no tags; the editor shows those
  under Recordings.

## 2026-11-04: More file tags, and rules for adding them
- Added to the tags above: `encore_source` (`game`, `screen`, `app`: tells a Select Application
  recording from a screen one), `encore_game_exe` (the game's program, steadier than its name for
  grouping), `encore_id` (a v4 UUID, so the editor can follow a clip through renames and moves),
  `encore_version` (to recognise files from a version with a known problem) and the standard
  `creation_time` (joining the pieces left it empty).
- Rules, written down in BACKSTAGE.md for the editor: every tag starts with `encore_`, plain
  one-line text, a tag's meaning never changes, unknown tags are ignored. Names kept for later:
  `encore_markers`, `encore_monitor`.
- The ID is made from the system's random hashing seed, the time and a counter, rather than
  adding a crate for it.

## 2026-11-04: Minecraft is found by its window, and games can be renamed
- Java games were named "OpenJDK Platform binary" (Java's own description) and Minecraft wasn't
  found at all: it runs in a window, through Java, from whichever launcher. Java (`javaw.exe`,
  `java.exe`) is now a "runtime": its games are named after their window, and a Java window whose
  title starts with "Minecraft" is a known game, named Minecraft (vanilla, Prism Launcher, mods,
  single and multiplayer titles alike).
- Any game can be renamed (right-click it under the screens → Rename), kept in the setting
  `game_renames` by program file name. The name is used on screen and for clip folders and
  files from then on; clips already saved keep theirs. Settings → Games lists the names chosen,
  each with × to go back to Encore's. A rename is by program, so renaming `javaw.exe` names
  every Java game that way.

## 2026-11-10: Faster saves, whole clips only, no silent app tracks
From the clip editor's measurements (Ryzen 9800X3D, NVMe, 2-minute replays):
- **Join:** each file in the join list gets `option probesize 65536` and `option analyzeduration 0`.
  FFmpeg's concat demuxer studied every 2-second piece in depth first, most of a save's time
  (6.5 s down to 2.1 s there). Checked here: byte-identical output for H.264, HEVC and AV1,
  including a part cut with `outpoint` and one stretched with `duration`.
- **Saving out of sight:** files are written in a hidden `.saving` folder inside Encore's own
  recordings folder (same drive, so moving out is a rename) and moved into place when complete.
  This replaces the empty placeholder file that claimed a name: the file in `.saving` claims it.
  Not Encore's temp folder on C:, which may be another drive (a slow copy, half-visible again).
- **Silent app tracks:** an app track is left out when every sample in the moment is exactly zero.
  No threshold (real tracks can peak at 1,078 of 32,767). Kept if they'd be the only sound.
- Not done: joining MPEG-TS pieces byte for byte (0.4 s instead of 2.1 s) can't carry AV1 and
  can't cut a piece at a part change, so it isn't worth it yet. Keeping `faststart` and the
  default AAC encoder: each costs under a second and they matter more.

## 2026-11-28: The game always gets an audio track
- A report: no game sound in a Deadlock replay. Encore records up to 8 apps on tracks of their
  own, and every app that had made a sound that session kept its place even after closing: Discord,
  Edge twice, World of Warcraft three times (each relaunch a new process), Battle.net and Spotify
  had used all 8 before Deadlock started. With Full System Audio off, the game's sound was in no
  track at all. (The silent-track rule from 0.9.38 wasn't involved: Deadlock never had a track.)
- Now only apps still running count towards the 8, and the app whose window is in front (the
  game being played) always gets a track, even past the limit. A skipped app is logged, and the
  warning says to turn on Full System Audio to keep everyone's sound.

## 2026-11-29: No white flash when Encore starts with Windows
- A report of the screen flashing white at start-up. The main window was created visible and
  then hidden in setup when Encore started with Windows, so for a moment it showed at full size,
  white because the page hadn't loaded yet. Desktop Capture wasn't involved.
- The window is now created hidden with Encore's dark background colour (`visible: false`,
  `backgroundColor: #0a090c`) and shown in setup only when not starting to the tray. The window
  state plugin no longer restores visibility, so it can't show the window either.
- Problem reports now include whether Full System Audio is on.

## 2026-12-27: A closed app's track stops recording
- A report that a closed app's track kept recording silence until the replay stopped: its capture
  only ended with the whole session. With apps opened and closed hundreds of times, 281 tracks built
  up, writing about 50 MB/s to the temp folder. Its process ID also stayed marked as recorded, so a
  new program given the same ID by Windows got no track and counted towards the 8.
- Each app track now has its own stop. Every scan, a track whose app has closed is told to stop,
  ends at that moment and closes its file, and its process ID is forgotten. In the replay its pieces
  stay while they're inside the replay window, then go, and the track is removed from the session.
  In a manual recording a closed app's track is kept in full, as it's part of the recording.
- Saving now checks for any of a track's pieces inside the moment, not only the first and last, so
  an app that played and closed in the middle of a saved moment is still included.

## 2026-12-28: Audio that recovers, and fewer tracks from reopened apps
- A microphone or desktop audio recording that failed (a headset unplugged, a Bluetooth mic
  dropping out) stayed silent until the session restarted. It now tries again every 2 seconds and
  carries on when the device is back, with one warning.
- A closed app is now checked by its process start time as well as its ID, so an ID Windows hands
  to a new program within the half-second between checks isn't mistaken for the old app.
- The same program opening again carries on its old track instead of adding a new one each time,
  so a manual recording doesn't end up with a track per launch. The gap is silence.
- Closed apps' replay pieces are deleted by number rather than by listing the session folder,
  and finished recording threads are let go of straight away.
- engine.log is now checked for size every 500 lines, not only at start, as Encore can run in
  the tray for days.
