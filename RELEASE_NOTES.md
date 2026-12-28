## Encore 0.9.41 (beta), test build 62: closed apps stop recording

### Fixed
- **A closed app's track kept recording silence** until the replay stopped. With apps opened and
  closed many times, this could add hundreds of tracks and write a lot to the temp folder. A
  closed app's track now stops, and is cleared once it's outside the replay.
- **A new program could be left without a track** if Windows gave it the ID of an app that had
  closed. Encore now tells them apart.
- **The microphone went silent for the rest of the session** if its device dropped out (a headset
  unplugged, a Bluetooth mic disconnecting). Encore now picks it up again when it's back. The
  same goes for Desktop audio.
- **An app playing sound in the middle of a saved clip** and then closing could be left out of it.

### Changed
- An app you close and open again carries on its old track instead of adding a new one.
- Encore's log is kept to size while it runs, not only when it starts.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.40 (beta), test build 61: no white flash at start-up

### Fixed
- **The screen flashed white when Encore started with Windows.** Its window briefly appeared
  before hiding in the tray. It now starts hidden, and opens on a dark background when you do
  open it.

### Changed
- Problem reports now say whether Full System Audio is on.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.39 (beta), test build 60: the game always gets its sound

### Fixed
- **A game's sound could go missing** when lots of apps had made sound earlier in the session.
  Apps that had closed kept their place among the 8 app tracks, so a game started later could
  be left without one. Now closed apps free their place, and the game you're playing always gets
  a track. Turn on Full System Audio as well if you want every sound kept in one track too.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.38 (beta), test build 59: faster saves, notifications from the tray

### Fixed
- **Notifications didn't show when Encore had started with Windows** and stayed in the tray.
  They do now, whether or not you've opened the window.

### Changed
- **Replays save faster:** joining the recorded pieces takes about a third of the time.
- **A clip only appears in its folder once it's complete.** It's written in a hidden `.saving`
  folder first, so other apps (Backstage included) never see a half-saved file.
- **App tracks that were completely silent are left out** of replays. Any sound at all keeps
  a track, and Full mix is unchanged.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.37 (beta), test build 58: Minecraft, and renaming games

### What's new
- **Rename a game:** right-click it under the screens and choose Rename. The name is used on
  screen and for new clips' folders and files. Settings → Games lists the names you've chosen,
  with × to go back to Encore's.

### Fixed
- **Minecraft is found by itself**, from any launcher (Prism Launcher included), and is called
  Minecraft instead of "OpenJDK Platform binary". Other Java games are named after their window.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.36 (beta), test build 57: clips say what they are

### What's new
- **Every saved clip now says what it is**, for Backstage and other apps that read it: replay or
  recording; game, screen or app; the game and its program; when it was recorded; the Encore
  version; and an ID that stays with the clip if it's renamed or moved. File names and folders
  don't change. Clips saved before this update don't have it.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.35 (beta), test build 56: Recommended stays on the primary monitor

### Changed
- The primary monitor keeps its **Recommended** label in the screen picker while you're on
  Follow ("In use · Recommended" when it's the screen you're using).

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.34 (beta), test build 55: no false "falling behind", primary monitor first

### Fixed
- **"Recording is falling behind" showed up with nothing running.** A screen where nothing
  changes sends no new frames, and Encore took that for falling behind. It now only warns when
  a game really is using all of your graphics card.
- The warning no longer says "your game" when no game is open, and points to Settings →
  Advanced for Priority Capture when it's hidden from the sidebar.

### Changed
- **Desktop Capture records your primary monitor by default**, and the picker recommends it.
  Follow is still there. If you'd already picked a screen, nothing changes.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.33 (beta), test build 54: Echoes is now Replay

### Changed
- **Echoes is now called Replay**, everywhere: the main screen, the sidebar, Settings, setup,
  Main Menu, the tray, notifications and the tag on clips saved this session. A saved clip is
  "a replay" ("Save a replay", "Replay saved"). Nothing else changes: your settings, hotkeys
  and clips carry over as they are.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.32 (beta), test build 53: Backstage, and clips in the game's folder

### Changed
- **Clip Editor is now Backstage.** Encore finds it under either name (Settings → Files →
  Locate), and finds it again by itself if it moved.

### Fixed
- Recording your screen while a game is open now saves the clip in that game's folder, named
  after it, instead of in Desktop.

### Install
Update from inside Encore (Restart to update in the sidebar).

## Encore 0.9.31 (beta), test build 52: answer the developer, Replay after a restart

### What's new
- **Reply to the developer** from Help → My Reports: each report shows as a conversation,
  with a box to answer.

### Fixed
- **Replay stayed off after a PC restart or reopening Encore** if it couldn't start straight
  away. Encore now keeps trying for 3 minutes, and if it still can't, says why in Waiting for you.
- A report removed by the developer no longer sits in My Reports saying "Couldn't check".

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.31).

## Encore 0.9.30 (beta), test build 51: Encore's own look

### What's new
- **A look of its own:** purple instead of the old blue, a new squared on/off switch, and
  sliders with a bar handle that's easy to grab. Buttons and links brighten when you point at
  them, dialogs have squarer corners, and the record button glows.
- **Waiting for you** in the sidebar, above Do not disturb: updates ready to install, replies to
  your problem reports, and games that recorded black wait there until you deal with them.
  The update button that used to be at the top right lives here now.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.30).

## Encore 0.9.29 (beta), test build 50: replies straight away

### Fixed
- **My Reports** now checks for replies as soon as you open it, instead of up to 30 minutes
  later. Encore also checks when you come back to it, and says so if it can't reach the report
  server.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.29).

## Encore 0.9.28 (beta), test build 49: noise reduction, your own bitrate, problem reports

### What's new
- **Noise reduction for your microphone** (Off, Light or Strong), under a new **Voice** heading
  in the sidebar and in Settings → Audio. Keyboard, fan and room noise are turned down when a
  clip is saved; game sound, music and voice chat aren't touched. Off by default.
- **Set the bitrate myself** (Settings → Video): a 5–150 Mbps slider replaces Quality, in
  Settings and the sidebar. Encore uses exactly the bitrate you pick.
- **Report a problem** (Main Menu → Help): tell us what went wrong, with Encore's log attached
  if you like (see exactly what's sent first). Replies show up in **Help → My Reports**.
- **A warning when a game records black** because it's in exclusive fullscreen: a sound, Encore
  flashes in the taskbar, and a notification once you leave the game. Switch the game to
  Borderless to fix it.

### Fixed
- Error messages pointed to the old Settings sections (General, Clips).
- Right-clicking a clip while renaming it opened its menu.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.28).

## Encore 0.9.27 (beta), test build 48: clip pictures

### What's new
- **Pictures for your clips** in Saved this session, taken from the middle of each clip, with
  its length in the corner.

### Fixed
- Pressing the Save a replay keys to set them as its hotkey no longer saves a replay too.
- The Replay tag on a clip with a long name no longer gets cut off.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.27).

## Encore 0.9.26 (beta), test build 47: tidier Settings, hotkey you can click

### What's new
- **Click the hotkey on Save a replay to change it.** It shows "Esc to cancel" while it waits
  for your keys. Clicking the rest of the button saves a replay as before.
- **Replay shows how big each replay is**, under Keeps the last.
- **The version** shows next to Encore in the title bar.

### Changed
- Settings has a **Replay** section, **Game detection** and **Desktop Capture** switches in
  Games, **Files** (where recordings go, and what clicking a clip does), and **Start Encore as
  administrator** under Advanced.
- No more browser menu when you right-click, and the browser's reload and print keys do nothing.

### Fixed
- The lock-game key mentioned in Settings → Games is the one you've actually set.
- Alt + F4 can no longer be chosen as a hotkey.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.26).

## Encore 0.9.25 (beta), test build 46: easier to read Settings

### Changed
- The sections in Settings are spaced apart, with a line between each and clearer headings.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.25).

## Encore 0.9.24 (beta), test build 45: open clips your way

### What's new
- **Choose what clicking a clip does** (Settings → Clips): show it in its folder, play it in
  your video player, or **open it in Clip Editor** ready to edit. Right-click a clip for all
  three. **Locate** finds Clip Editor for you; **Browse** if it's somewhere unusual.

### Fixed
- The timer on edge notifications now sits inside the rounded edge instead of running across it.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.24).

## Encore 0.9.23 (beta), test build 44: your microphone, found again

### What's new
- **Your microphone is found by name** if Windows gives it a new id after a driver update or a
  different USB port, so it doesn't silently drop out of your recordings.
- **A warning when your microphone isn't plugged in**: a yellow icon next to Microphone in the
  sidebar, and a notification. Click the icon to use another microphone.
- When you plug it back in, Replay picks it up again by itself.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.23).

## Encore 0.9.22 (beta), test build 43: small fixes

### Fixed
- With Desktop Capture off, the note under the screens no longer says the highlighted screen is
  used again when the game closes. It says Encore waits for the next game.
- Removed a line under Settings → Audio that repeated what Split Application Audio says.
- The **Replay** tag on saved clips is now purple.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.22).

## Encore 0.9.21 (beta), test build 42: menu and sidebar tidy-up

### Changed
- The ≡ menu is now the **Main Menu**, with **Settings** at the top instead of under File.
- The left panel is the **Sidebar** (View → Sidebar, Ctrl+B), headed **Capture**.
- **Priority Capture can be hidden from the sidebar**: Settings → Advanced, or Main Menu → View.

### Install
Update from inside Encore (Main Menu → Help → Update to 0.9.21).

## Encore 0.9.20 (beta), test build 41: tidy up your clips

### What's new
- **Rename and delete clips** under Saved this session: right-click a clip, or use the small bin
  in its corner. A deleted clip dims with an **Undo** button and a 5-second timer; delete several
  at once, each with its own timer. Deleted clips go to the Recycle Bin.
- **"Saving a replay…"** appears the moment you press the hotkey and turns into "Replay saved" when
  the file is ready.

### Fixed
- The side panel's scrollbar no longer runs over Priority Capture and Do not disturb.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.20).

## Encore 0.9.19 (beta), test build 40: sharper video for the same space

### Changed
- **NVIDIA graphics cards: better picture for the same file size,** especially on Medium and Low.
  Encore now aims for a quality level, with each preset's bitrate as the most it can use, and
  spends more of it where your eyes notice (dark areas, edges, movement). Low no longer goes
  smeary between sharp moments.
- **Quality shows its bitrate:** each option shows what it uses at your resolution and frame rate
  (for example "Ultra: 66 Mbps"), with an (i) explaining it. Settings shows the size per minute,
  and changing frame rate or resolution tells you the new bitrate.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.19).

## Encore 0.9.18 (beta), test build 39: Priority Capture made safe

### Changed
- **Priority Capture is always off when Encore starts,** including when it starts with Windows.
  Turn it on for the session when you need it.
- **It turns itself off** once no game has been detected for a minute, and if the capture hits an
  error while it's on. You're told when it does.
- **Switching it on or off no longer restarts Replay,** so you keep what's already saved up.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.18). This update also includes 0.9.16 and
0.9.17 (notification size, the Priority Capture switch, and a tidy-up).

## Encore 0.9.17 (beta), test build 38: Priority Capture

### What's new
- **Priority Capture,** at the bottom of the side panel above Do not disturb. It's the same as
  Settings → Advanced (now called Priority Capture there too): it puts the recording first on
  the graphics card, for games that put a heavy load on it or less powerful graphics cards.
  The (i) explains what it does.
- **The first time you turn it on,** Encore explains what it does and asks you to tick "I
  understand". After that it switches on and off straight away.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.17).

## Encore 0.9.16 (beta), test build 37: notification size

### What's new
- **Settings → Notifications → Size:** Normal, 1.25×, 1.5×, 1.75× or 2×. Show a test uses the
  size you pick.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.16).

## Encore 0.9.15 (beta), test build 36: notifications drawn by Encore

### Changed
- **Notifications are now drawn by Encore itself,** not by a web page. They look the same, but
  they no longer need the graphics card, so they appear even when a game is using all of it and
  Top graphics priority is on.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.15).

## Encore 0.9.14 (beta), test build 35: notifications with top priority

### Fixed
- **Notifications didn't appear with Top graphics priority on.** They were drawn but the
  graphics card never got round to showing them while the game and the capture had it busy.
  Encore's own windows now get a higher place on the graphics card (above the game, still below
  the capture), so notifications appear, and their timers run smoothly.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.14).

## Encore 0.9.13 (beta), test build 34: notifications stay on top

### Fixed
- **Notifications hidden behind the game.** While a notification is showing, Encore keeps its
  window on top, so a borderless game can't cover it. If something still covers it, Encore's log
  says which program.
- **The "Saving the last 1 minute…" message drew as a small circle** with squashed text. Plain
  messages now look right.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.13).

## Encore 0.9.12 (beta), test build 33: fewer false alarms, no double saves

### Changed
- **The "Recording is falling behind" warning** now only appears when it affects your replays:
  the capture is still behind after 30 seconds, or more than 10 seconds behind. A short slip
  while a game loads no longer sets it off. Every slip is still noted in Encore's log.
- **Pressing a save hotkey twice by accident** (within a second and a half) saves one replay, not
  two identical ones.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.12).

## Encore 0.9.11 (beta), test build 32: notifications you can see

### Fixed
- **Notifications showing on the wrong screen.** They now go to the screen your game is on (with
  "The screen you're using" picked in Settings → Notifications).
- **Notifications that never appeared.** The notification window was sometimes paused by Windows
  for a few seconds after showing, so the card never drew. It now always draws straight away.
- A notification arriving just as the last one faded could be hidden at once.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.11).

## Encore 0.9.10 (beta), test build 31: top graphics priority

### What's new
- **Settings → Advanced → Top graphics priority.** For games that use all of your graphics card
  (Warframe, for one). It puts Encore's capture first on the graphics card so recordings and
  replays don't fall behind. Off by default, with a warning and a confirmation: on a PC with an
  unstable graphics driver it can black the screen for a moment or freeze the PC.
- **A warning when the recording falls behind.** If a game takes so much of the graphics card
  that Encore can't keep up, you're told once per game, with how to fix it.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.10).

## Encore 0.9.9 (beta), test build 30: admin after updates, Replay that fell behind

### Fixed
- **Encore lost administrator rights after every update.** With "Start Encore as administrator"
  on, an updated Encore now comes back as administrator. This update is the last one that
  arrives without it: start Encore again once afterwards, or use File → Restart as Administrator.
- **Replay failing with "Nothing has been recorded for that moment yet".** When the game stalls
  and the capture falls behind, saving a replay now saves the newest moments recorded instead of
  failing.
- Encore's log now notes when notifications appear and disappear, to track down the lag.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.9).

## Encore 0.9.8 (beta), test build 29: notifications

### What's new
- **Notifications over your game.** A small pop-up when you save a replay, start or save a
  recording, or Encore follows or locks a game, plus warnings. They never appear in your
  recordings or replays.
- **Two looks, chosen by where you put them.** The hologram card in the corners and at top and
  bottom centre, with a timer line on the side facing into the screen. The edge tab at the middle
  of the left or right edge, sliding in from the side.
- **Up to three at once**, stacked.
- **Settings → Notifications:** a monitor diagram to pick the spot, how long they stay (2 to 10
  seconds), which screen, which events, and a Show a test button.
- **Setup** has a Notifications page.
- They don't show while Encore's own window is in front, or with Do not disturb on. Games in
  exclusive fullscreen draw over them; borderless or windowed games show them.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.8).

## Encore 0.9.7 (beta), test build 28: setup tidy-up

### What's changed
- Setup is down to 6 pages; the "What to record" page is gone (the main screen explains itself
  now).
- The game detection page is up to date with Desktop Capture, and its Desktop Capture switch can
  only be turned off with game detection on.
- The Replay page now says **Shadow every play**.
- Setup shows your actual hotkeys everywhere (it said Ctrl+Alt+1, 2 and G whatever you'd set).
- The last page points to **Settings → Hotkeys**, with a button to go straight there.

### Install
Update from inside Encore (≡ → Help → Update to 0.9.7). ≡ → Help → Run Setup Again to see it.
