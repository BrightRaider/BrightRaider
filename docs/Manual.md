# BrightRaider — Manual

**Switch Gamma, Contrast, Vibrance & Hue with one keypress.**
Plus Auto-Brightness, Alt-Tab Auto-Switch, per-game Auto-HDR, dimming of your
other screens, Footstep Booster — and the Arc Raiders module (Map Scanner,
QuickSelect, QuickSave, Autoscrapper) with
[its own manual](modules/arc-raiders/README.md).

> 🇬🇧 **English** below · 🇩🇪 **[Deutsch weiter unten](#deutsch)**

---

## English

### What is BrightRaider?

BrightRaider is a lightweight Windows tray tool that instantly switches between
display profiles using hotkeys. Each profile changes **gamma, contrast, and
digital vibrance/saturation** — perfect for gaming, or quickly boosting
visibility in dark scenes.

It auto-detects your GPU (NVIDIA or AMD) and uses the correct driver API
automatically. On systems without a supported GPU, gamma and contrast still work
via the Windows API.

The app runs silently in your system tray and uses almost no resources. **One
EXE, no installation.** A short setup walks you through everything on first
launch.

> **New in V1.6 — every game.** Rewind keeps the last minutes of your game for
> a clip on one key, Playtime shows how long you play, Helldivers 2 comes as a
> preview, Night colours warm up your desktop in the evening, and every game can
> have its own resolution, refresh rate and borderless window. Modules are
> switched on under *Settings → Modules*; new ones find you in the setup.
> Everything about the Arc Raiders tools:
> **[Arc Raiders module](modules/arc-raiders/README.md)**.

### Free features

- 3 switchable display profiles via Numpad 1/2/3 (or Arrow keys)
- Adjusts Gamma, Contrast, and Digital Vibrance/Saturation
- Supports NVIDIA (NvAPI) and AMD (ADL SDK); auto-detects your GPU
- Also works on Intel / other GPUs (Gamma + Contrast only)
- Per-monitor control (choose one or all monitors)
- Alt-Tab Auto-Switch — per-game profile + FPS limit, applied automatically
- Per-game Auto-HDR — turn Windows HDR on/off automatically per game
- Dim other displays — darkens your other screens while the game is in front
- **G-SYNC / FreeSync setup** the Blur Busters way — V-SYNC, low latency and the
  right FPS limit in the driver, with an exact Undo
- **Setup assistant** and a **Guide** beside every settings page
- **Updates in one click** from the tray, signed and checked
- **Controller buttons as keys** — in every key field, the modules' too (new in V1.7)
- **Windows key blocked in games** and **the mouse kept on the game's screen**,
  both optional
- **Microphone key** — mutes your microphone in every app
- **Find my games** — the games installed in Steam, Epic, GOG, Battle.net,
  Ubisoft and Riot in every game list, after you say yes (new in V1.5)
- **PC check** — Windows settings that matter for games, one click to set,
  one to put back (new in V1.5)
- **In the game:** no standby or screen saver, no language switch on
  Alt+Shift (optional), the window that took your game's focus named, a note
  when the game comes up muted (new in V1.5)
- **Night colours** — warmer colours on the desktop in the evening, your
  game's own colours in the game (new in V1.6)
- **Resolution, refresh rate and borderless window per game** (new in V1.6)
- **New modules find you, and modules keep themselves up to date** (new in V1.6)
- **The Playtime module** — how long you play, private on your PC (new in V1.6)
- Works with Shift held down (no conflicts)
- Notifications can be turned on/off and shown on **the screen you choose**
  (*App & License → Notifications*), **color-coded**: green = good news (update
  available), yellow = warning, red = something needs you. The QuickSelect /
  QuickSave confirmations have their own switch on the Arc Raiders page, so those
  macros can run silently while other notifications stay on
- Color-conflict warning — a heads-up when another tool (f.lux, Night Light, …)
  is fighting over your display colors
- English interface (German follows in a later version)
- Auto-Start with Windows · all settings saved automatically
- Resets everything to normal on exit
- Break Reminder — orange toast after a configurable interval; never interrupts gameplay

### Pro features (€5.99 once — with every module €8.99)

Every Pro page can be opened and set up without Pro — the tool runs in your
games once Pro is active.

- **Autorun** — press CapsLock to hold W automatically. Sprint Mode starts
  sprinting directly; Tap Mode (hold CapsLock 600 ms) pulses W at intervals.
  Fully configurable timing, and per game its own sprint key, hold or toggle and
  tap timing. Lives on its own **Movement** page.
- **Audio Ducking** — hold the mute key 600 ms to drop game audio to a set
  percentage. Short press still mutes/unmutes.
- **Footstep Booster / Loudness Limiter** — cap the game's audio session so you
  can crank volume for footsteps without going deaf on gunshots (see
  `FootstepBooster_Guide.md`).
- **Mute Teammates** — one key mutes your voice chat apps (Discord, TeamSpeak …),
  with mute icons on screen.
- **Crosshair Overlay** — click-through crosshair, 6 styles, custom colour, size
  (1–50 px), optional outline; remembered per game.
- **ChatMix** and **Game quieter while someone talks** — the game against your
  voice chat, on two keys or by itself (new in V1.7).
- **Performance display** — frames per second, graphics card load and
  temperature in a corner of the game (new in V1.7).
- **The monitor's own brightness and contrast per game** (new in V1.7).
- **Audio Output Switcher** — cycle the default output device with a hotkey;
  optional auto-switch when a game starts/closes.
- **Up to 9 profiles** (Numpad 1–9) with a full custom editor (Gamma, Contrast,
  Vibrance, Hue — on NVIDIA the Hue slider runs 0–359° like the Control Panel).
- **Auto-Brightness** — screen analysis detects dark scenes and switches to a
  brighter profile.
- **Game Mute**, **Background Mute**, **Process Optimizer**, and an **offline
  license** (no internet needed after activation).
- **Hz check** — told once per game start when your screen runs below the
  refresh rate it offers (new in V1.5).

**Modules** come with **Pro + All Modules** (€8.99 once), or as **Upgrade: All
Modules** (€2.99) for Pro owners — every module, the ones that come later
included. **Pro bought before V1.5 keeps everything, every module included.**

- **The Arc Raiders module** — Map Scanner, Evac Alarm, Autoscrapper,
  QuickSelect and QuickSave: [its own manual](modules/arc-raiders/README.md).
- **Rewind** — the last minutes of your game as a clip on one key
  ([its manual](modules/rewind/README.md), new in V1.6).
- **Helldivers 2** (preview) — stratagems on a key of your own
  ([its manual](modules/helldivers-2/README.md), new in V1.6).

### Default profiles

| Key    | Name     | Gamma | Contrast | Vibrance |
|--------|----------|-------|----------|----------|
| Num 1  | Normal   | 1.0   | 100 %    | 50 %     |
| Num 2  | Bright   | 1.5   | 110 %    | 60 %     |
| Num 3  | Brighter | 2.0   | 110 %    | 70 %     |
| Num 4–9 | Custom  | —     | —        | Pro users edit all values |

### System requirements

- Windows 10 or 11 (x64)
- Nothing to install — one EXE under 7 MB; the Arc Raiders module downloads
  when you switch it on
- NVIDIA (GeForce, RTX, Quadro) or AMD (Radeon, RX) GPU
- Also works on Intel / other GPUs (Gamma + Contrast only)

### First launch — important

On first launch, BrightRaider makes one small, safe registry change so Windows
allows gamma adjustments:

1. Double-click `BrightRaider.exe`
2. Windows shows a UAC prompt — click **Yes**
3. This creates a single registry entry:
   ```
   HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ICM
   Name:  GdiIcmGammaRange
   Value: 256
   ```
   Windows blocks apps from adjusting display gamma by default; this entry simply
   tells Windows *"allow gamma adjustments."* It changes no display settings
   itself, affects no system stability or security, is used by many calibration
   tools, and can be removed at any time.
4. **Restart your PC** (only needed once)
5. Start `BrightRaider.exe` again — done!

The UAC prompt appears only once. After that, the app runs without admin rights.

### Setup and the settings window

**The setup** opens at the first start — and **once after updating to 1.4**
from an older version. Every page already shows what you have: **Next** keeps it,
only what you change is changed. Pages that are new since your version are
marked *New in 1.4*; the last page shows what changed and what
stayed. Every page fits on the screen, nothing to scroll. Closing the window
keeps everything as it is. It never opens on top of a running game. Run it again any time:
*App & License → Run the setup…* (that is also where you pick another keyboard
layout).

**The settings window** (tray → *Settings…*):

- A **sidebar**: *App & License*, then **Display** (Colour profiles, Games &
  FPS, Auto-Brightness), **Tools** (Audio, Crosshair, Movement, Performance) and
  **Modules** (Arc Raiders with Map Scanner, Autoscrapper, QuickSelect,
  QuickSave). ☰ folds it down to icons; the arrow next to a module folds its
  pages away.
- **Every key sits on the page of its feature** — the profile key next to the
  profile, the mute key under Audio. **All keys** (bottom of the sidebar) lists
  them in one place and shows conflicts.
- **A key bound twice** — BrightRaider checks its own keys and every module's
  at start and whenever you change one. A key used twice is shown once as a
  message and stays in the tray (*A key is bound twice*) until you change it;
  All keys names the pair at the top. Keys of two different games don't
  count — each only works in its own game. Give a key that is already in use
  (in the settings or the setup), and it moves there: the other one has none
  now and you are told (*Cancel* in the settings, or closing the setup without
  *Finish*, undoes it). Keys that only say how your game is bound (map key,
  sprint) stay.
- **Guide** on every page opens a short guide beside it: what happens, how to
  set it up, what to try when something is off.
- Rarely used options are folded under **Advanced: …**; what makes a feature
  work stays in view.
- **Pro pages** can be set up without Pro; a quiet line on top says the tool
  runs in your games once Pro is active.
- **Search** (Ctrl+F, top of the sidebar) jumps to any setting. **Size**
  (*App & License*, also Ctrl + / −) makes everything 70–150 % as large; on a
  wide window the cards sit side by side.
- **Report a problem…** (*App & License*) puts your version, system and the end
  of the log together and opens a new issue for you to check and send
 .

**Modules**: the Arc Raiders tools are a module. Switch it on in
the setup or on *Modules → Arc Raiders*, and BrightRaider downloads it (9 MB)
into `%LOCALAPPDATA%\BrightRaider\modules` and loads it — only with
BrightRaider's signature. From then on the module keeps itself up to date (see
[More modules](#more-modules--new-in-v16)); BrightRaider itself updates only when
you click. Your Pro key keeps everything it unlocks, Arc Raiders included.

### Modifier bindings (Ctrl / Alt / Shift)

Every rebindable field accepts modifier + key combinations:

1. Click the field (it shows *"Press a key…"*)
2. Hold Ctrl, Alt, and/or Shift
3. Press the trigger key — e.g. `Shift+5`, `Ctrl+Numpad 5`, `Alt+F2`
4. Esc cancels without changing anything

- **Bindable:** A–Z, 0–9, F1–F24, Numpad keys, OEM punctuation, arrow + nav keys,
  Mouse MB3/MB4/MB5, Wheel up/down.
- **Not bindable alone** (modifier-only): Shift, Ctrl, Alt, Win, Esc, Tab, Enter.
- **OS-reserved combos** (you can bind them, but Windows eats them first):
  Win+L/D/E/R/S/I/Tab, Alt+F4, Alt+Tab, Ctrl+Alt+Del, Ctrl+Shift+Esc —
  BrightRaider shows a warning toast.
- **Sprint conflict:** binding anything with `Shift+` while Sprint is Shift will
  fire on every sprint. Pick `Ctrl+`/`Alt+`, or rebind Sprint (Movement page).

### Playing with a controller?

**Every key field takes a controller button too** (new in V1.7): click the
field, press the button. A, B, X, Y, the D-pad, both triggers and both sticks
pressed in work, alone or with **Select, LB, RB or Start** held — those four are
to a controller what Shift, Ctrl and Alt are to a keyboard. It works for every
tool, the modules' included.

**Your game sees the button as well.** BrightRaider only reads the controller; it
cannot keep a button from the game as it does with a keyboard key. So pick one
your game does not use, or a combination such as Select + D-pad up. It reads
Xbox controllers and every other one Windows shows as one (for a PlayStation
controller, Steam Input or DS4Windows does that).

- **The display features need no hotkeys at all.** Per-game profiles with
  Alt-Tab Auto-Switch apply themselves when the game comes to the foreground —
  vibrance, gamma, contrast, hue and the FPS limit. This is the largest part of
  BrightRaider and it is completely controller-agnostic.
- **No button to spare? Use a remapper.** Steam Input, DS4Windows or reWASD keep
  the button from the game on their side and send a keyboard key instead, which
  BrightRaider takes like any other.

### Default hotkeys (Numpad preset)

| Key              | Action                                    |
|------------------|-------------------------------------------|
| Numpad 1–3       | Profile 1–3 (Free)                        |
| Numpad 4–9       | Profile 4–9 (Pro)                         |
| Numpad 0 (short) | Mute / unmute game audio (Pro)            |
| Numpad 0 (hold)  | Audio Ducking on/off (Pro)                |
| Numpad +         | Toggle crosshair overlay (Pro)            |
| CapsLock         | Toggle Autorun (Pro)                       |
| Numpad Del       | Global ON/OFF (see below)                 |
| Pause            | Cycle audio output device (Pro)           |
| (unbound)        | Mute / unmute teammates — voice chat (Pro)|
| (unbound)        | Mute / unmute your microphone (Free)      |
| (unbound)        | Dim other displays off / on (Free)        |

On Free, the keys of Pro features are not used by BrightRaider: they go straight
to whatever window is in front, in every program. The Arc Raiders module's keys
(timer overlay, map scan, QuickSelect, QuickSave, Autoscrapper) are on
[its page](modules/arc-raiders/README.md#keys-defaults).

Works with or without Shift, NumLock on or off. **TKL/Laptop preset** puts
profiles 1–3 on the arrow keys ← ↓ →, mute on ↑, the crosshair on Insert, Global
ON/OFF on PageDown and the audio-device cycle on PageUp. **AZERTY preset** uses Z
as the forward key. Pick another layout any time: *App & License → Run the
setup…* → Keyboard.

### Pro activation

1. Purchase a license on the BrightRaider website
2. You receive an email with your license key
3. *App & License → Activate Pro license…* — or **I have a key** on any Pro
   page, or tray → **Enter License…**
4. Paste your key — Pro unlocks instantly and is saved locally; a short welcome
   shows what is now yours, each tool with a way straight to its page
5. **One key, one PC.** Your key is for your own PC. Moving to a new one? Use
   *App & License → Deactivate on this PC*, then activate on the new machine —
   no support ticket needed. Reinstalled Windows? Just enter your key again.
6. **Upgrade: All Modules** — activate your Pro key first, then the upgrade key
   the same way. Both stay on this PC; deactivating Pro frees the upgrade too.

**What goes over the internet for this:** activating sends your key and the name
of your PC to Lemon Squeezy, the shop that sells the licenses, so the key can be
tied to one PC. When you are online BrightRaider asks there again whether the key
is still valid — at its start, and every few days while it runs. Offline
everything keeps working.

### Autorun (Pro)

Press CapsLock briefly to start autorunning — BrightRaider holds W so your
character moves (or sprints) forward automatically. While autorunning:

| Key      | Effect                                                      |
|----------|-------------------------------------------------------------|
| CapsLock | Stop autorun                                                |
| Shift    | Toggle sprint                                               |
| W        | Stops injection — character keeps running until you release W |
| S        | Cancel autorun fully                                        |
| C        | Slide first (while moving), then stop                       |

Autorun ends by itself when another program comes to the front, because its keys
go to whatever is in front.

- **Sprint Mode** (*Movement → Sprint while running*) starts in sprint immediately.
- **Tap Mode** (hold CapsLock 600 ms) pulses W: pressed briefly (default
  **160 ms**), then released (default **1300 ms**). Built for the **Looting
  Mk. 3 (Survivor)** augment — during the pause your character is stationary
  and regenerates, the brief tap keeps you crawling forward. Configure under
  *Movement → Advanced: tap mode timing*.

  > **Retuned in V1.1.** A recent Arc Raiders patch nerfed the augment, and the
  > old 990 / 169 pair stopped making progress. 1300 / 160 gets you moving
  > *and* regenerating again. **Upgrading from V1.0?** Your saved values are
  > kept — set them by hand under *Movement → Advanced: tap mode timing* if you want the
  > new pair. The nerf still bites, so it's well worth taking **Crawl Before
  > You Walk** (yellow skill tree, top middle) — crawling gets far faster.
- **Per game** (*Movement → Advanced: one game works differently*): a game can
  get its own forward and sprint key, sprint as a held key or a toggle, start
  sprinting or walking, and its own tap timing. It is the same game list as on
  Games & FPS; a game with its own values opens this section by itself.
- **AZERTY:** set *Forward* to Z under *Movement → Your game's keys* (or pick
  AZERTY in the setup).

### Audio Ducking (Pro)

The mute key has two modes: a **short press** mutes/unmutes; a **hold** (default
600 ms) ducks game audio to a set percentage (default 20 %) so you can hear
Discord or music. It stays down until you hold the key again. Set the volume under *Audio → Turned down to (%)*
(0–100 %) and the hold time under *Audio → Advanced* (200–2000 ms).

### Footstep Booster / Loudness Limiter (Pro)

Caps the game's audio session at a threshold so you can crank in-game volume for
footsteps without gunshots deafening you. Per-process — Discord, music and
browser stay untouched.

- **Threshold (10–90 %)** — level above which the limiter kicks in (start ~35–45 %)
- **Attack (1–200 ms)** — how fast it reacts to a loud transient (start ~10–20 ms)
- **Release (50–2000 ms)** — how fast it returns to baseline (start ~250–400 ms)

Full tuning steps in `FootstepBooster_Guide.md`.

### Background Mute (Pro)

Auto-mutes the game's audio session when you Alt-Tab out, unmutes on return.
Per-process — your music + Discord keep playing. *Audio → Mute when you
Alt-Tab out*.

### Mute Teammates (Pro)

One key mutes or unmutes your voice chat while you play. Bind it on the
*Audio* page (*Mute teammates key*); the apps it silences are in the list under
*Audio → Advanced*. New installs start with Discord, TeamSpeak 3 and the new TeamSpeak,
Mumble, Teams and Zoom in it; **+ Add app** picks any running program,
**Remove** takes one out, and **Add the usual** puts the usual ones back. Apps that are not running are skipped. Unbound
by default. Only the listed apps are touched, every instance of them; this is
not the game's own voice chat.

The mute stays until you press the key again. It also ends by itself when the
game closes or when you switch BrightRaider off with the Global ON/OFF key, and
the tray menu has **Unmute teammates** for as long as they are muted. If
BrightRaider exits or crashes while they are muted they are unmuted again at the
next start — Windows would otherwise remember the mute. An app that is not
running yet at that point (Discord starting after BrightRaider at logon) is
unmuted as soon as it shows up.

### Microphone key (Free)

One key mutes your microphone in Windows itself: Discord, TeamSpeak, the game's
own voice chat — nobody hears you, in any app, until you press it again. A short
notice says *Microphone muted: ON* or *OFF*. Bind it in the setup (page *Sound*), on *Audio*
(*Mute my microphone*) or under *All keys*; unbound by default. It mutes the microphone
your voice apps use (Windows' default communications device). BrightRaider turns
the microphone back on when it exits, and after a crash at the latest at the
next start.

### Mute Indicator (Pro)

While the game is muted, a small speaker-with-a-cross icon
shows in the top-left corner of the game's screen, so you can see at a glance
why it is quiet. While *Mute teammates* has your voice chat silenced, a headset
struck through appears next to it, and a microphone struck through while your
microphone is muted; they can be up at once. It never takes clicks or focus and hides when you leave the
game. It shows while the game runs borderless (windowed fullscreen), which is
BrightRaider's idea of "a game is in front"; in a normal window it stays hidden.
In *exclusive* fullscreen Windows does not draw other windows over the game, so
the icon cannot show there — switch the game to borderless. On by default;
switch it off under *Audio → Mute icons on screen*.
The icon follows the game's real state: it also shows when the game was muted
elsewhere, for example in the Windows mixer, or because Windows kept the mute
from last time. BrightRaider never lifts such a mute by itself; the key reads
the real state each time, so one press brings the sound back.
With the icon switched off — and in Free, which has no icon — a game that comes
up muted from last time gets a short note instead, once, saying how to bring
the sound back (new in V1.5).

### Audio Output Switcher (Pro)

Switch your default Windows output device on the fly (*Audio → Switch output
device*). Tick the devices you want in the rotation, then press the cycle
hotkey to step through them (a toast shows the device). Optional **Switch by
itself while a game runs** restores the previous device when the game closes.
Voice chat (Discord …) stays on its device unless you switch on *Audio →
Advanced → Voice chat follows the device switch* — leave that off with
TeamSpeak.

### ChatMix and quieter while someone talks (Pro) — new in V1.7

*Audio → ChatMix.* Two keys set the game against your voice chat, ten steps each
way: *more chat* turns the game down, *more game* turns the voices down. Nothing
gets louder than you set it yourself. The mouse wheel works as a key too, for
example with Alt held. It ends with the game.

*Audio → Game quieter while someone talks* does it by itself: when a teammate
speaks in your voice chat app, the game fades to the level you choose and comes
back after the sentence. Your own voice does not count. Which apps are your voice
chat is in the list under *Audio → Advanced* — the same as for *Mute teammates*.

Both belong to the game and end with it; after a crash the levels are put back.

### Arc Raiders module (Pro + All Modules)

Map Scanner, Evac Alarm, QuickSelect, QuickSave and the Autoscrapper are the
Arc Raiders module. Their manual, keys, anti-cheat notes and guides are on the
module's own page: **[Arc Raiders module](modules/arc-raiders/README.md)**.

### More modules — new in V1.6

- **Rewind** (Pro + All Modules) — the last 30 seconds to 15 minutes of your
  game as a clip on **Alt+F2**, markers on **Alt+F3**, a clip list to keep,
  cut and copy for Discord: **[Rewind](modules/rewind/README.md)**.
- **Playtime** (Free) — how long you play, per game and per day, private on
  your PC: **[Playtime](modules/playtime/README.md)**.
- **Helldivers 2** (preview, Pro + All Modules) — stratagems on a key of your
  own: **[Helldivers 2](modules/helldivers-2/README.md)**.
- **Encounters** (new in V1.7, Pro + All Modules) — after a suspicious death, one
  key says whether you met the player before, whether they are banned and what
  their Steam profile says: **[Encounters](modules/encounters/README.md)**.

**New modules find you.** When a new module comes out, BrightRaider shows it
once — what it is, what each tool does, whether it's free — the next time no
game is in front. Switch on what you want; it's there in a few seconds, no
restart, and you can change it any time under *Modules*.

**Modules update by themselves.** A module follows its game's patches, so
BrightRaider fetches its new version by itself and uses it from its next
start (right after BrightRaider starts: at once), then tells you. Never while
you play. Switched off under *App & License → Advanced → Modules update by
themselves*, the tray offers each module update instead.

### Crosshair Overlay (Pro)

A transparent, click-through crosshair drawn on screen (the same overlay
mechanism as Discord / GeForce Experience). Set the game to *borderless*
(windowed fullscreen): over a game in exclusive fullscreen Windows draws nothing.
Toggle with Numpad + (or
Insert). 6 styles, custom colour and size (1–50 px), optional outline, and *Aim
pixel* for games that aim one pixel up and left. *Settings → Crosshair*.

**Per game**: any overlay on top of a game can cost it G-SYNC, so
the crosshair is remembered per game — switched on in one game, it stays off in
the others until you switch it on there too.

### Auto-Brightness (Pro)

Analyses 5 screen zones (centre-weighted, 4 corners) by median brightness and
smoothly switches profiles — dark screen = more boost. Switch it on on the
*Auto-Brightness* page (or in the tray). *Set up the ranges → Start…*
calibrates in two steps (darkest, then brightest spot); the calibration window
sits below all zones so it doesn't skew results. Zone weights (0–10 each) under
*Advanced: screen zones and debug view*. Full walkthrough in
`AutoBrightness_Guide.md`.

### Dim Other Displays (Free)

*Colour profiles → Screens → Dim other screens.* While a game is in front, every
display except the one the game is on is darkened by the slider's amount, so a
bright second screen stops pulling your eye; Alt-Tab brings them straight back.
*Tip:* set it so you can still read the other screen but it is clearly calmer —
you get more focus and contrast on the game without losing the chat or a guide.
Watching a film on the other screen? Bind the *Dimming on/off key* right below: one
press brings the other screens back to normal, the next dims them again. The
switch is for the current session only; the slider and the next start are not
affected.
It applies like the other colour settings: only while the game is in front, and
only after Apply / OK. *Test on screen* flashes the dimming together with the
profile, so you can judge it without a game (pick one display above for that).
0 = off. With only one display connected there is nothing to dim, and the
slider is greyed out. It dims the display's own calibrated curve, down to a tenth at the slider's end — it does
not lower the backlight. Going that dark needs the extended gamma range (the
one-time Windows permission, *Full brightness range → Unlock* on the same page); without it
Windows refuses very dark curves and the slider stops at about 60 %.

If BrightRaider is killed or crashes while the other displays are dimmed, a small
helper process (`BrightRaider.exe --watchdog`, started with the dimming and gone
when BrightRaider ends normally) puts them back to their original curve within a
second or two. It does the same for an FPS limit BrightRaider had set in the
NVIDIA driver. If even that did not run, the next start does it.

### Alt-Tab Auto-Switch (Free)

Per-game profile + FPS limit + crosshair, applied automatically when a configured
game comes to the foreground — no more manual switching or running VibranceGUI
alongside.

1. *Games & FPS* → **Switch automatically** on → **+ Add game**
2. Optional per game: *Own colours for this game* and its own FPS limit
   (*FPS limit for all games* applies to the rest)
3. Launch the game — the profile, crosshair and FPS limit apply automatically
4. Alt-Tab out — original ramps + vibrance + hue restored, crosshair hidden

**FPS limit per game:** NVIDIA via NvAPI DRS (no DirectX hook), AMD via ADLX FRTC
(`amdadlx64.dll`), Intel has no public API (UI shows a note). BrightRaider sets
the limit as soon as the game starts and puts back exactly what it changed when
the game closes (a limit on the shared base profile, when the game has no profile
of its own, already when you tab out); a cap you set yourself in the NVIDIA
Control Panel is not touched. The driver reads the limit when the game starts, so **after you add or
change a limit, close the game once and start it again.**

### G-SYNC / FreeSync setup (Free)

The variable-refresh setup the experts recommend ([Blur Busters — G-SYNC 101](https://blurbusters.com/gsync/gsync101-input-lag-tests-and-settings/14/)),
done in the driver for you — in the setup, or under *Games & FPS → Advanced:
G-SYNC / FreeSync setup*.

- **NVIDIA:** V-SYNC on in the driver, Low Latency Mode on, and an FPS limit
  just under your refresh rate (144 Hz → 138, 180 Hz → 171, 240 Hz → 224).
  G-SYNC itself is switched on in the NVIDIA Control Panel (*Set up G-SYNC*).
- **AMD:** FreeSync on, Wait for Vertical Refresh always on, Anti-Lag on, and the
  same limit.
- **Then turn V-SYNC off in your games** — the driver handles it now.
- **Competitive games** (Counter-Strike 2, Valorant, Fortnite, Apex Legends,
  Overwatch 2, Rainbow Six Siege, League of Legends) can be left out on NVIDIA:
  V-SYNC off and no limit, for the lowest delay. That needs the game in the
  driver's own list (most are); if not, add it in the NVIDIA Control Panel
  (*Manage 3D settings → Program Settings*) and set up again.
- **Undo** puts back exactly the values that were there before; a value you
  changed yourself in the meantime stays yours.
- BrightRaider's own FPS limit for all games is set to none while this is on,
  so the two never limit twice.

### Per-game Auto-HDR (Free) — new in V1.1

Turns Windows HDR **on** when a chosen game launches and **off** when it exits.
Opt-in per game (*Games & FPS → HDR while it runs*). Alt-Tabbing in and
out never flips HDR — it only switches on real game start/exit, so you never pay
the 1–2 s black flash mid-session. If HDR was already on (yours), BrightRaider
leaves it alone. Needs *Switch automatically* on.

### Color-conflict warning — new in V1.1

If another tool that controls your display colours is running (f.lux, Iris,
Windows Night Light, …), BrightRaider tells you at startup and on the Colour
profiles page. Those tools and BrightRaider fight over the same gamma pipeline — this is
the most common cause of *"my colours keep reverting."* Read-only: BrightRaider
never touches the other tool, it just warns you.

### Process Optimizer (Pro, opt-in)

For a detected foreground game, BrightRaider can raise Windows process priority
and pin it to physical cores (Hyperthreading off) for smoother frametimes.
*Performance → High priority for the game* and *Physical cores only*; both off by
default; reverts on Alt-Tab out / game exit.

### Only run hotkeys while a game is focused

Optional switch (*All keys → Keys only while a game is in front*, also in the
setup). When on, every hotkey passes
straight through on the desktop or in other apps, and reactivates automatically
when a fullscreen game is in the foreground. Default off — leave it off for
windowed-mode play. The one exception is the Global ON/OFF key when it sits on
the numpad (the default): it keeps working everywhere. If you move it to an
ordinary key, it follows this switch too.

### Windows key and mouse in games (Free)

Two switches on *All keys* and in the setup (page *Alt-Tab*; the mouse one only
with two or more screens), both off by default. They work
only while a game is in front; on the desktop and after Alt-Tab everything is as
usual.

- **Block the Windows key in games** — the Windows key does nothing in the
  game: no Start menu mid-fight. The Sticky Keys, Filter Keys and Toggle Keys
  shortcuts (Shift five times, holding Right Shift, holding NumLock) are off as
  well, so no pop-up throws you out of the game. Windows' own settings are not
  changed. With Global OFF the Windows key works again.
- **Keep the mouse on the game's screen** — with two or more monitors the cursor
  stays on the screen the game is on, so a fast flick can't slide onto the other
  screen and click the game away. Alt-Tab frees it at once. With one monitor
  there is nothing to do.
- **Block the language switch in games** (new in V1.5, on *All keys*, off by
  default) — Alt+Shift and Ctrl+Shift no longer switch the keyboard layout while
  a game is in front. When you leave the game they are back, exactly as they
  were (if you changed them yourself in between, yours stays).

### Find my games (Free) — new in V1.5

Thanks to @sabala for the idea (#87).

The first time you add a game — in *Games & FPS*, the setup or any list —
BrightRaider asks whether it may look for the games you have installed. Say yes
and it reads the game libraries of Steam, Epic, GOG, Battle.net, Ubisoft and
Riot **on your PC** — nothing is sent anywhere. Your games then show at the top
of every game list, above the programs running right now; *Search again* looks
once more, and every start finds newly installed games. *Not now* keeps it off.

### PC check (Free) — new in V1.5

*App & License → PC check* (click it to unfold) shows Windows settings that
change how your games play or sound, each with how it stands now:

- **Calls turn the game down** — Windows lowers other sound (by 80 % unless
  you changed it) while a Discord or Teams call runs. *Set it* chooses *Do nothing*.
- **Enhance pointer precision** — mouse acceleration: fast movements go further
  than slow ones. Games with raw input ignore it; menus and many other games
  don't.
- **Game Bar background recording** — Windows keeps recording the last minutes
  of your game, which keeps the video encoder busy.
- **Xbox button opens Game Bar** — a press of the controller's Xbox button opens
  an overlay over your game.
- **Game Mode** — Windows holds back updates and background work while you play.
- **Hardware-accelerated GPU scheduling** — needed for frame generation
  (DLSS 3). Changing it takes administrator rights and a restart, so the button
  opens Windows' page.
- **Above 4G Decoding** — a BIOS setting that lets the mainboard place the
  graphics memory above 4 GB; Resizable BAR needs it. Only shown.
- **Resizable BAR** — on, the processor reaches all of the graphics memory at
  once; some games run faster with it, the graphics driver picks which. It is
  switched on in the BIOS (Resizable BAR and Above 4G Decoding; AMD: Smart
  Access Memory), so it is only shown. If your card can use it (GeForce RTX 30
  or newer, Radeon RX 6000 or newer, Intel Arc) and it is off, BrightRaider
  says so once per version and marks the PC check with a red dot until it is
  on.
- **Graphics card slot** — how many PCIe lanes the card uses, and whether that
  is all it can (x8 instead of x16 often means the wrong slot, a riser cable or
  lanes shared with an SSD). The speed drops while the card idles — that is
  normal, so only the lanes count.
- **Windows Update active hours** — outside them Windows may restart for an
  update, also during your evening game. The button opens Windows' page.
- **Do not disturb while playing** — Windows can hold back notifications while
  a game runs full screen; no program can read or set it, so the button opens
  Windows' page.

*Set it* changes that one setting. *Put it back* restores exactly what was
there — only while it still stands as BrightRaider left it; if you or Windows
changed it since, that wins. Nothing here is sold as a speed-up: only settings
with a real, known effect.

### Standby, focus and refresh rate in games — new in V1.5

- **No standby mid-game** (Free) — while a game is in front, the screen saver
  and sleep wait, so a long cutscene or a controller-only game isn't cut off.
- **Who took your game away?** (Free) — when another window jumps in front of
  your game without you pressing a key or clicking (a launcher, an updater, a
  chat), a short note names it.
- **Hz check** (Pro) — once per game start: if the game's screen runs below the
  refresh rate it offers at its resolution, you're told. A driver update or a
  new cable can reset it. Nothing is changed — set it in *Windows Settings →
  Display → Advanced display*.

### Performance display (Pro) — new in V1.7

*Performance → Performance display.* Frames per second, how busy your graphics
card is and its temperature, small in a corner you choose. A key switches it in
the game you are in, and each game remembers. *Show it in new games* starts it by
itself where you have not used the key yet. The number comes from Windows, which
counts the frames a program hands over; nothing is loaded into the game. Like
every overlay it can cost G-SYNC while it shows.

### The monitor's own brightness per game (Pro) — new in V1.7

*Games & FPS*, pick the game → *The monitor's own settings*. The real backlight
and contrast, as the buttons of your monitor would set them — not a colour curve.
Set when the game starts, back to yours when it has ended (not at every Alt-Tab);
turn it yourself in between and your value stays. The monitor has to support it
(DDC/CI, in most monitors' menu and usually on); laptop screens do not have it.

### Night colours (Free) — new in V1.6

*Colour profiles → Night colours.* In the evening the desktop gets warmer —
easier on the eyes. In a game, its own colours stay; back on the desktop the
warmth is back at once.

- **By the sun** — from sunset to sunrise where you live. Pick a city near you,
  or *Own coordinates* and enter latitude and longitude. It's worked out on
  your PC; nothing goes online. Switched off: from and until a time of your own.
- **How warm** — 6500 K is neutral, lower is warmer; 3400 K is a good start.
  The warmth comes and goes over half an hour.
- **Pause for an hour** — a key of your own (none by default) and a line in
  the tray: an hour neutral for photo editing or a film, press again to bring
  it back.
- With *Switch automatically* (*Games & FPS*) off, BrightRaider doesn't tell
  the desktop from a game — then it stays warm in games too, and the page says so.
- **Another warm-colour tool or Windows' Night light** fights over the same
  colours — the page names it; switch it off and let Night colours do it.
- Not on HDR screens: Windows gives them no colour curve. If a very warm
  setting doesn't land, *Full brightness range → Unlock* on the same page helps.

Step by step and troubleshooting: [Night Colours Guide](NightColours_Guide.md).

### Resolution, refresh rate and borderless window per game (Free) — new in V1.6

*Games & FPS*, pick the game:

- **Resolution** and **Refresh rate** — the game's own, from what your screen
  offers. Set once when the game first comes to the front (so Alt-Tab doesn't
  blank the screen each time) and back to your desktop's when the game ends —
  also when BrightRaider exits or after a crash. Windows doesn't store it.
  Stretched or with bars is your graphics driver's setting. A mode the screen
  refuses is never set: you're told instead.
- **Borderless window** — set the game to *windowed* in its own settings and
  switch this on: BrightRaider takes the frame away and fills the screen.
  Alt-Tab is instant and overlays like the crosshair show on top. Only the
  window changes, nothing in the game. Small windows (a launcher, a login)
  are left alone.

Step by step and troubleshooting: [Resolution, refresh rate and borderless window guide](PerGameDisplay_Guide.md).

### Global ON/OFF (Numpad Del — Free)

The key and an on/off switch sit on *App & License → Hotkeys*. Two flavours,
picked under *App & License → Advanced → Hotkeys off also resets the display*:

- **On (default) = FULL OFF** — hides every overlay, restores your original
  gamma/vibrance/hue, pauses Auto-Brightness, stops the Footstep Booster. The
  display behaves as if BrightRaider weren't running. Press again to re-apply.
- **Off = HOTKEY PAUSE** — only the hotkeys pause; your colour profile,
  overlays and FPS limit stay. Same as V9.x on Page Down / Numpad Del.

### Startup modes (the tools download)

For everyday use, just run `BrightRaider.exe`. The optional tools download
(`BrightRaider_tools.zip`) has two launchers for the Arc Raiders module — a
Map Scanner diagnosis and an alternate input path for QuickSave: see
[the module's page](modules/arc-raiders/README.md#launchers).

BrightRaider self-elevates once on first launch to set the gamma registry key —
that is automatic and needs no launcher.

### Notes

- Numpad keys are captured while the tool runs; regular number keys are not affected.
- Vibrance (NVIDIA) / Saturation (AMD) changes show in the GPU control panel;
  Gamma/Contrast changes do not (different API — this is normal).
- *Games & FPS* says so if your GPU's driver cannot be reached (then gamma and
  contrast work, vibrance and FPS limits don't).
- If something looks wrong: just exit the app — everything resets automatically.

### Updates in one click (Free)

BrightRaider looks for a new version a few seconds after it starts and then once
a day (*App & License → Check for updates*, on by default). When one is out, a
green notice says so, the version line on *App & License* turns orange, and the
tray menu shows **Install update**. One click downloads it, checks BrightRaider's
signature — a download without it is never installed — and restarts into the new
version. Your settings and your license stay, and BrightRaider never updates itself
without your click. If it cannot be installed in place, the download page opens instead.
Should the new version crash right after the update, the version you had comes back
by itself (new in V1.7).

- **Test versions:** *App & License → Advanced → Also offer test versions*.
  Pre-releases come before the stable version: newest features, less tested.
- **Coming from V1.2.3:** download V1.4 once by hand; from then on updates come
  this way.
- **Modules** update by themselves from V1.6 (see *More modules* above); with
  that switched off, they come on their own line in the tray.

### Uninstall

1. Did you use the G-SYNC / FreeSync setup? Click its *Undo* first (*Games & FPS →
   Advanced*) — it is the one thing that is meant to stay in your graphics driver.
   Then turn off *App & License → Start with Windows* and exit BrightRaider
   (tray → Exit), which puts everything else back.
2. Delete `BrightRaider.exe`
3. Delete the folders `%LOCALAPPDATA%\BrightRaider` (downloaded modules) and
   `%APPDATA%\BrightRaider` (settings, license, log)
4. *Optional:* remove `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ICM →
   GdiIcmGammaRange` (the one-time gamma setting)
5. *Optional:* remove `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run →
   BrightRaider` if "Start with Windows" was still on

---

<a name="deutsch"></a>

## Deutsch

### Was ist BrightRaider?

BrightRaider ist ein schlankes Windows-Tray-Tool, mit dem du per Tastendruck
zwischen Display-Profilen wechselst. Jedes Profil ändert **Gamma, Kontrast und
Digital Vibrance/Sättigung** gleichzeitig — perfekt fürs Gaming oder um in
dunklen Szenen mehr zu erkennen.

Es erkennt deine GPU (NVIDIA oder AMD) automatisch und nutzt die richtige
Treiber-API. Ohne unterstützte GPU funktionieren Gamma und Kontrast trotzdem über
die Windows-API.

Die App läuft leise im System-Tray und verbraucht kaum Ressourcen. **Eine EXE,
keine Installation.** Ein kurzer Einrichtungsassistent führt beim ersten Start
durch alles.

> **Neu in V1.6 — jedes Spiel.** Rewind hält die letzten Minuten deines Spiels
> für einen Clip auf einer Taste bereit, Playtime zeigt, wie lange du spielst,
> Helldivers 2 kommt als Vorschau, Night colours machen den Desktop abends
> wärmer, und jedes Spiel kann seine eigene Auflösung, Bildwiederholrate und ein
> randloses Fenster haben. Module schaltest du unter *Einstellungen → Modules*
> ein; neue finden dich im Assistenten. Alles zu den Arc-Raiders-Werkzeugen:
> **[Arc-Raiders-Modul](modules/arc-raiders/README.md#deutsch)**.

### Kostenlose Funktionen

- 3 umschaltbare Display-Profile über Numpad 1/2/3 (oder Pfeiltasten)
- Ändert Gamma, Kontrast und Digitale Farbanpassung/Sättigung
- Unterstützt NVIDIA (NvAPI) und AMD (ADL SDK); automatische GPU-Erkennung
- Läuft auch auf Intel / anderen GPUs (nur Gamma + Kontrast)
- Einzelne Monitore oder alle gleichzeitig steuerbar
- Alt-Tab Auto-Switch — Profil + FPS-Limit automatisch pro Spiel
- Auto-HDR pro Spiel — Windows-HDR automatisch an/aus pro Spiel
- Andere Bildschirme abdunkeln — dunkelt deine anderen Bildschirme, solange das Spiel vorne ist
- **G-SYNC-/FreeSync-Einrichtung** nach Blur Busters — V-SYNC, niedrige Latenz
  und das passende FPS-Limit im Treiber, mit exaktem Rückgängig
- **Einrichtungsassistent** und ein **Guide** neben jeder Einstellungsseite
- **Updates mit einem Klick** aus dem Tray, signiert und geprüft
- **Controller-Tasten als Tasten** — in jedem Tastenfeld, auch in denen der Module (neu in V1.7)
- **Windows-Taste im Spiel gesperrt** und **die Maus bleibt auf dem
  Spielbildschirm**, beides optional
- **Mikrofon-Taste** — schaltet dein Mikrofon in jeder App stumm
- **Spiele finden** — die installierten Spiele aus Steam, Epic, GOG, Battle.net,
  Ubisoft und Riot in jeder Spielauswahl, nach deinem Ja (neu in V1.5)
- **PC-Check** — Windows-Einstellungen, die für Spiele zählen, ein Klick zum
  Setzen, einer zum Zurückstellen (neu in V1.5)
- **Im Spiel:** kein Standby und kein Bildschirmschoner, kein Sprachwechsel
  auf Alt+Shift (optional), das Fenster, das dem Spiel den Fokus nimmt, wird
  genannt, ein Hinweis, wenn das Spiel stumm startet (neu in V1.5)
- **Night colours** — abends wärmere Farben auf dem Desktop, im Spiel seine
  eigenen Farben (neu in V1.6)
- **Auflösung, Bildwiederholrate und randloses Fenster pro Spiel** (neu in V1.6)
- **Neue Module finden dich, und Module halten sich selbst aktuell** (neu in V1.6)
- **Das Playtime-Modul** — wie lange du spielst, privat auf deinem PC (neu in V1.6)
- Funktioniert auch mit gedrückter Shift-Taste
- Benachrichtigungen ein/ausschaltbar und auf **dem Bildschirm deiner Wahl**
  (*App & License → Notifications*), **farbkodiert**: grün = gute Nachricht
  (Update verfügbar), gelb = Warnung, rot = braucht dich. Die QuickSelect- /
  QuickSave-Bestätigungen haben einen eigenen Schalter auf der Arc-Raiders-Seite,
  damit diese Makros lautlos laufen, während andere Meldungen anbleiben
- Farbkonflikt-Warnung — Hinweis, wenn ein anderes Tool (f.lux, Night Light, …)
  um deine Display-Farben kämpft
- Englische Oberfläche (Deutsch folgt in einer späteren Version)
- Autostart mit Windows · alle Einstellungen automatisch gespeichert
- Setzt beim Beenden alles auf Normal zurück
- Pausen-Erinnerung — oranger Toast nach einstellbarem Intervall; stört nie das Spiel

### Pro-Funktionen (5,99 € einmalig — mit allen Modulen 8,99 €)

Jede Pro-Seite lässt sich auch ohne Pro öffnen und einrichten — im Spiel läuft
das Werkzeug, sobald Pro aktiv ist.

- **Autorun** — CapsLock kurz drücken, um W automatisch zu halten. Sprint-Modus
  startet direkt im Sprint; Tap-Modus (CapsLock 600 ms halten) tippt W in
  Intervallen. Timing voll einstellbar, und pro Spiel eigene Sprint-Taste,
  Halten oder Umschalten und eigenes Tap-Timing. Eigene Seite **Movement**.
- **Audio Ducking** — Stumm-Taste 600 ms halten, um Spiel-Audio auf einen
  Prozentsatz zu reduzieren. Kurzer Druck schaltet wie gewohnt stumm/laut.
- **Footstep Booster / Loudness Limiter** — begrenzt die Spiel-Audio-Session,
  damit du Schritte hörst, ohne dass Schüsse dir das Trommelfell zerlegen
  (siehe `FootstepBooster_Guide.md`).
- **Mitspieler stummschalten** — eine Taste schaltet deine Voice-Chat-Apps
  (Discord, TeamSpeak …) stumm, mit Stumm-Symbolen auf dem Bildschirm.
- **Crosshair-Overlay** — Click-through-Fadenkreuz, 6 Stile, freie Farbe, Größe
  (1–50 px), optionaler Umriss; pro Spiel gemerkt.
- **ChatMix** und **Leiser, wenn jemand spricht** — das Spiel gegen deinen
  Voice-Chat, auf zwei Tasten oder von selbst (neu in V1.7).
- **Leistungsanzeige** — Bilder pro Sekunde, Last und Temperatur der Grafikkarte
  in einer Ecke des Spiels (neu in V1.7).
- **Helligkeit und Kontrast des Monitors selbst pro Spiel** (neu in V1.7).
- **Audio-Ausgabe-Umschalter** — Standard-Ausgabegerät per Hotkey durchwechseln;
  optional automatisch beim Spielstart/-ende.
- **Bis zu 9 Profile** (Numpad 1–9) mit vollem Editor (Gamma, Kontrast, Vibrance,
  Hue — auf NVIDIA läuft der Hue-Regler 0–359° wie im Control Panel).
- **Auto-Helligkeit** — Bildschirmanalyse erkennt dunkle Szenen und wechselt das Profil.
- **Spiel stumm**, **Background Mute**, **Process Optimizer** und eine
  **Offline-Lizenz** (nach Aktivierung kein Internet nötig).
- **Hz-Check** — einmal pro Spielstart der Hinweis, wenn dein Bildschirm unter
  seiner möglichen Bildwiederholrate läuft (neu in V1.5).

**Module** gibt es mit **Pro + All Modules** (8,99 € einmalig) oder als
**Upgrade: All Modules** (2,99 €) für Pro-Besitzer — jedes Modul, auch die
späteren. **Pro, gekauft vor V1.5, behält alles, jedes Modul inklusive.**

- **Das Arc-Raiders-Modul** — Map Scanner, Evac-Alarm, Autoscrapper, QuickSelect
  und QuickSave: [sein eigenes Handbuch](modules/arc-raiders/README.md#deutsch).
- **Rewind** — die letzten Minuten deines Spiels als Clip auf einer Taste
  ([sein Handbuch](modules/rewind/README.md#deutsch), neu in V1.6).
- **Helldivers 2** (Vorschau) — Stratageme auf einer eigenen Taste
  ([sein Handbuch](modules/helldivers-2/README.md#deutsch), neu in V1.6).

### Profile (Standard)

| Taste  | Name    | Gamma | Kontrast | Vibrance |
|--------|---------|-------|----------|----------|
| Num 1  | Normal  | 1.0   | 100 %    | 50 %     |
| Num 2  | Hell    | 1.5   | 110 %    | 60 %     |
| Num 3  | Heller  | 2.0   | 110 %    | 70 %     |
| Num 4–9 | Eigen  | —     | —        | Pro-Nutzer ändern alle Werte |

### Systemvoraussetzungen

- Windows 10 oder 11 (x64)
- Nichts zu installieren — eine EXE unter 7 MB; das Arc-Raiders-Modul kommt,
  wenn du es einschaltest
- NVIDIA (GeForce, RTX, Quadro) oder AMD (Radeon, RX) GPU
- Läuft auch auf Intel / anderen GPUs (nur Gamma + Kontrast)

### Erster Start — wichtig

Beim ersten Start nimmt BrightRaider eine kleine, sichere Registry-Änderung vor,
damit Windows Gamma-Anpassungen erlaubt:

1. `BrightRaider.exe` doppelklicken
2. Windows zeigt eine UAC-Abfrage — **Ja** klicken
3. Es wird ein einziger Registry-Eintrag erstellt:
   ```
   HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ICM
   Name:  GdiIcmGammaRange
   Wert:  256
   ```
   Windows hindert Apps standardmäßig daran, die Display-Gamma zu ändern; dieser
   Eintrag sagt Windows einfach *„Erlaube Gamma-Anpassungen."* Er ändert keine
   Bildschirmeinstellungen selbst, ist kein Sicherheitsrisiko, wird von vielen
   Kalibrierungs-Tools genutzt und kann jederzeit entfernt werden.
4. **PC neu starten** (nur einmalig nötig)
5. `BrightRaider.exe` erneut starten — fertig!

Die UAC-Abfrage kommt nur **einmal**. Danach läuft die App ohne Admin-Rechte.

### Einrichtung und Einstellungsfenster

**Der Einrichtungsassistent** öffnet beim ersten Start — und **einmal nach dem
Update auf 1.4** von einer älteren Version. Jede Seite zeigt schon, was du hast:
**Next** behält es, nur was du änderst, wird geändert. Seiten, die seit deiner
Version neu sind, tragen *New in 1.4*; die letzte Seite zeigt,
was sich geändert hat und was blieb. Jede Seite passt auf den Bildschirm, nichts
zu scrollen. Schließen behält alles, wie es ist. Er öffnet nie über einem laufenden Spiel. Jederzeit wieder: *App & License →
Run the setup…* (dort wählst du auch ein anderes Tastaturlayout).

**Das Einstellungsfenster** (Tray → *Settings…*):

- Eine **Seitenleiste**: *App & License*, dann **Display** (Colour profiles,
  Games & FPS, Auto-Brightness), **Tools** (Audio, Crosshair, Movement,
  Performance) und **Modules** (Arc Raiders mit Map Scanner, Autoscrapper,
  QuickSelect, QuickSave). ☰ klappt sie auf Symbole zusammen; der Pfeil neben
  einem Modul klappt seine Seiten ein.
- **Jede Taste sitzt auf der Seite ihrer Funktion** — die Profiltaste beim
  Profil, die Stumm-Taste unter Audio. **All keys** (unten in der Seitenleiste)
  zeigt alle auf einen Blick, mit Konflikten.
- **Doppelt belegte Tasten** — BrightRaider prüft beim Start und nach jeder
  Änderung seine eigenen Tasten und die aller Module. Eine doppelte Taste meldet
  es einmal und zeigt sie im Tray (*A key is bound twice*), bis du sie änderst;
  All keys nennt das Paar ganz oben. Tasten zweier verschiedener Spiele zählen
  nicht — jede wirkt nur in ihrem Spiel. Vergibst du eine schon belegte Taste
  (in den Einstellungen oder im Assistenten), wandert sie dorthin: die andere hat
  dann keine, und du bekommst einen Hinweis (*Cancel* in den Einstellungen oder
  den Assistenten ohne *Finish* schließen macht es rückgängig).
  Tasten, die nur beschreiben, wie dein Spiel belegt ist (Kartentaste, Sprint),
  bleiben.
- **Guide** auf jeder Seite öffnet daneben eine kurze Anleitung: was passiert, wie
  man es einrichtet, was hilft, wenn etwas nicht stimmt.
- Selten Gebrauchtes ist unter **Advanced: …** eingeklappt; was eine Funktion
  zum Laufen bringt, bleibt sichtbar.
- **Pro-Seiten** lassen sich ohne Pro einrichten; eine ruhige Zeile oben sagt,
  dass das Werkzeug im Spiel läuft, sobald Pro aktiv ist.
- **Suche** (Strg+F, oben in der Seitenleiste) springt zu jeder Einstellung.
  **Größe** (*App & License*, auch Strg + / −) macht alles 70–150 % groß; im
  breiten Fenster stehen die Karten nebeneinander.
- **Report a problem…** (*App & License*) stellt Version, System und das Ende
  des Logs zusammen und öffnet ein neues Issue, das du prüfst und abschickst
 .

**Module**: Die Arc-Raiders-Werkzeuge sind ein Modul. Im
Einrichtungsassistenten oder unter *Modules → Arc Raiders* einschalten, und
BrightRaider lädt es herunter (9 MB) nach `%LOCALAPPDATA%\BrightRaider\modules`
und lädt es — nur mit BrightRaiders Signatur. Ab dann hält sich das Modul selbst
aktuell (siehe [Weitere Module](#weitere-module--neu-in-v16)); BrightRaider selbst
aktualisiert sich nur auf deinen Klick. Dein Pro-Schlüssel behält alles, was er
freischaltet, Arc Raiders eingeschlossen.

### Modifier-Belegungen (Strg / Alt / Shift)

Jedes belegbare Feld akzeptiert Modifier + Taste:

1. Auf das Feld klicken (zeigt *„Taste drücken…"*)
2. Strg, Alt und/oder Shift halten
3. Trigger-Taste drücken — z. B. `Shift+5`, `Strg+Numpad 5`, `Alt+F2`
4. Esc bricht ohne Änderung ab

- **Belegbar:** A–Z, 0–9, F1–F24, Numpad-Tasten, OEM-Zeichen, Pfeil-/Nav-Tasten,
  Maus MB3/MB4/MB5, Mausrad hoch/runter.
- **Nicht als Einzeltaste** (nur Modifier): Shift, Strg, Alt, Win, Esc, Tab, Enter.
- **OS-reservierte Kombis** (belegbar, aber Windows fängt sie ab): Win+L/D/E/R/S/I/Tab,
  Alt+F4, Alt+Tab, Strg+Alt+Entf, Strg+Shift+Esc — BrightRaider zeigt einen Warn-Toast.
- **Sprint-Konflikt:** `Shift+` als Modifier feuert bei jedem Sprint, wenn Sprint
  auf Shift liegt. `Strg+`/`Alt+` wählen oder Sprint umbelegen (Seite Movement).

### Du spielst mit Controller?

**Jedes Tastenfeld nimmt auch eine Controller-Taste** (neu in V1.7): Feld
anklicken, Taste drücken. A, B, X, Y, das Steuerkreuz, beide Trigger und beide
gedrückten Sticks gehen, allein oder mit gehaltenem **Select, LB, RB oder
Start** — diese vier sind am Controller, was Shift, Strg und Alt auf der Tastatur
sind. Das gilt für jedes Werkzeug, auch für die der Module.

**Dein Spiel sieht die Taste ebenfalls.** BrightRaider liest den Controller nur
und kann eine Taste nicht vom Spiel fernhalten wie eine Tastaturtaste. Nimm also
eine, die dein Spiel nicht nutzt, oder eine Kombination wie Select + Steuerkreuz
hoch. Gelesen werden Xbox-Controller und alle, die Windows als solche zeigt (bei
einem PlayStation-Controller sorgen Steam Input oder DS4Windows dafür).

- **Die Anzeigefunktionen brauchen überhaupt keine Hotkeys.** Spielprofile mit
  Alt-Tab-Auto-Switch greifen von selbst, sobald das Spiel in den Vordergrund
  kommt — Vibrance, Gamma, Kontrast, Hue und FPS-Limit. Das ist der größte Teil
  von BrightRaider und völlig unabhängig vom Eingabegerät.
- **Keine Taste übrig? Nimm einen Remapper.** Steam Input, DS4Windows oder
  reWASD halten die Taste selbst vom Spiel fern und senden stattdessen eine
  Tastaturtaste, die BrightRaider wie jede andere annimmt.

### Standard-Hotkeys (Numpad-Preset)

| Taste            | Aktion                                     |
|------------------|--------------------------------------------|
| Numpad 1–3       | Profil 1–3 (Kostenlos)                     |
| Numpad 4–9       | Profil 4–9 (Pro)                           |
| Numpad 0 (kurz)  | Spiel stumm/laut (Pro)                     |
| Numpad 0 (halten)| Audio Ducking an/aus (Pro)                 |
| Numpad +         | Fadenkreuz-Overlay an/aus (Pro)            |
| CapsLock         | Autorun an/aus (Pro)                       |
| Numpad Entf      | Globaler EIN/AUS (siehe unten)             |
| Pause            | Audio-Ausgabegerät wechseln (Pro)          |
| (nicht belegt)   | Mitspieler stumm/laut — Voice-Chat (Pro)   |
| (nicht belegt)   | Dein Mikrofon stumm/laut (Kostenlos)       |
| (nicht belegt)   | Andere Bildschirme abdunkeln aus/an (Kostenlos) |

Ohne Pro nutzt BrightRaider die Tasten der Pro-Funktionen nicht: Sie gehen
unverändert an das Fenster, das vorne ist, in jedem Programm. Die Tasten des
Arc-Raiders-Moduls (Timer-Overlay, Karten-Scan, QuickSelect, QuickSave,
Autoscrapper) stehen auf [seiner Seite](modules/arc-raiders/README.md#tasten-standard).

Funktioniert mit/ohne Shift, NumLock an oder aus. **TKL-/Laptop-Preset** legt
Profil 1–3 auf die Pfeiltasten ← ↓ →, Stumm auf ↑, das Fadenkreuz auf Einfg,
Global EIN/AUS auf Bild↓ und den Geräte-Wechsel auf Bild↑. **AZERTY-Preset**
nutzt Z als Vorwärts-Taste. Anderes Layout jederzeit: *App & License → Run the
setup…* → Keyboard.

### Pro-Aktivierung

1. Lizenz auf der BrightRaider-Website kaufen
2. Du erhältst eine E-Mail mit deinem Lizenzschlüssel
3. *App & License → Activate Pro license…* — oder **I have a key** auf jeder
   Pro-Seite, oder Tray → **Enter License…**
4. Schlüssel einfügen — Pro ist sofort freigeschaltet und lokal gespeichert; ein
   kurzes Willkommen zeigt, was jetzt dir gehört, jedes Werkzeug mit einem Weg
   direkt zu seiner Seite
5. **Ein Schlüssel, ein PC.** Dein Schlüssel ist für deinen eigenen PC. Neuer PC?
   Über *App & License → Deactivate on this PC* gibst du ihn frei und aktivierst
   dann am neuen Gerät — kein Support-Ticket nötig. Windows neu installiert? Gib
   deinen Schlüssel einfach wieder ein.
6. **Upgrade: All Modules** — erst den Pro-Schlüssel aktivieren, dann den
   Upgrade-Schlüssel genauso. Beide bleiben auf diesem PC; wer Pro deaktiviert,
   gibt das Upgrade mit frei.

**Was dafür über das Internet geht:** Die Aktivierung schickt deinen Schlüssel und
den Namen deines PCs an Lemon Squeezy, den Shop, der die Lizenzen verkauft, damit
der Schlüssel zu einem PC gehört. Bist du online, fragt BrightRaider dort wieder
nach, ob er noch gilt — beim Start und alle paar Tage, während es läuft. Offline
läuft alles weiter.

### Autorun (Pro)

CapsLock kurz drücken, um Autorun zu starten — BrightRaider hält W, dein
Charakter läuft (oder rennt) automatisch vorwärts. Während Autorun aktiv:

| Taste    | Wirkung                                                       |
|----------|--------------------------------------------------------------|
| CapsLock | Autorun stoppen                                              |
| Shift    | Sprint an/aus                                                |
| W        | Stoppt Injektion — Charakter läuft weiter, bis W losgelassen |
| S        | Autorun komplett abbrechen                                   |
| C        | Slide (während Bewegung), dann stoppen                       |

Autorun endet von selbst, sobald ein anderes Programm in den Vordergrund kommt,
denn seine Tasten gehen an das vorderste Fenster.

- **Sprint-Modus** (*Movement → Sprint while running*) startet sofort im Sprint.
- **Tap-Modus** (CapsLock 600 ms halten) tippt W: kurz gedrückt (Standard
  **160 ms**), dann losgelassen (Standard **1300 ms**). Gebaut fürs **Looting
  Mk. 3 (Survivor)** Augment — in der Pause steht dein Charakter still und
  regeneriert, der kurze Tipp hält dich am Kriechen. Konfiguration:
  *Movement → Advanced: tap mode timing*.

  > **Neu abgestimmt in V1.1.** Ein aktueller Arc-Raiders-Patch hat das Augment
  > generft, und mit den alten 990 / 169 kam man nicht mehr voran. Mit
  > 1300 / 160 bewegt man sich wieder *und* gewinnt Leben dazu. **Upgrade von
  > V1.0?** Deine gespeicherten Werte bleiben erhalten — für das neue Paar
  > trage sie unter *Movement → Advanced: tap mode timing* von Hand ein. Der Nerf ist
  > trotzdem hart: Nimm unbedingt **Crawl Before You Walk** (gelber Skill-Baum,
  > oben in der Mitte) — damit kriecht man deutlich schneller.
- **Pro Spiel** (*Movement → Advanced: one game works differently*): Ein Spiel
  kann eigene Vorwärts- und Sprint-Tasten bekommen, Sprint als gehaltene Taste
  oder als Umschalter, Start im Sprint oder im Gehen und ein eigenes Tap-Timing.
  Es ist dieselbe Spieleliste wie auf Games & FPS; hat ein Spiel eigene Werte,
  klappt der Abschnitt von selbst auf.
- **AZERTY:** *Forward* unter *Movement → Your game's keys* auf Z setzen (oder
  im Einrichtungsassistenten AZERTY wählen).

### Audio Ducking (Pro)

Die Stumm-Taste hat zwei Modi: **kurzer Druck** = stumm/laut; **Halten** (Standard
600 ms) = Spiel-Audio auf einen Prozentsatz reduzieren (Standard 20 %), damit du
Discord oder Musik hörst. Es bleibt leise, bis du die Taste erneut hältst. Lautstärke unter *Audio → Turned down to (%)*
(0–100 %), Haltezeit unter *Audio → Advanced* (200–2000 ms).

### Footstep Booster / Loudness Limiter (Pro)

Begrenzt die Spiel-Audio-Session bei einem Schwellwert, damit du die Lautstärke
für Schritte hochdrehen kannst, ohne dass Schüsse dich taub machen. Per-Prozess —
Discord, Musik und Browser bleiben unberührt.

- **Schwellwert (10–90 %)** — ab wann der Limiter eingreift (Start ~35–45 %)
- **Attack (1–200 ms)** — wie schnell er auf einen lauten Transienten reagiert (~10–20 ms)
- **Release (50–2000 ms)** — wie schnell er zurückfährt (~250–400 ms)

Detaillierte Schritte in `FootstepBooster_Guide.md`.

### Background Mute (Pro)

Schaltet die Spiel-Audio-Session beim Alt-Tab raus automatisch stumm, hebt es beim
Zurückwechseln auf. Per-Prozess — Musik + Discord laufen weiter. *Audio → Mute
when you Alt-Tab out*.

### Mitspieler stummschalten (Pro)

Eine Taste schaltet deinen Voice-Chat während des Spiels stumm und wieder laut.
Belegen auf der Seite *Audio* (*Mute teammates key*); welche Apps stumm
geschaltet werden, steht in der Liste unter *Audio → Advanced*. Neuinstallationen starten
mit Discord, TeamSpeak 3 und dem neuen TeamSpeak, Mumble, Teams und Zoom;
**+ Add app** wählt ein laufendes Programm, **Remove** nimmt eines heraus,
**Add the usual** stellt die üblichen wieder her. Apps, die nicht laufen, werden übersprungen. Standardmäßig nicht belegt.
Angefasst werden nur die gelisteten Apps (alle Instanzen davon) — nicht der
Voice-Chat im Spiel selbst.

Die Stummschaltung bleibt, bis du die Taste erneut drückst. Sie endet auch von
selbst, wenn das Spiel geschlossen wird oder du BrightRaider mit der Global
EIN/AUS-Taste ausschaltest, und das Tray-Menü hat **Unmute teammates**, solange
sie stumm sind. Endet BrightRaider oder stürzt ab, während sie stumm sind, werden
sie beim nächsten Start wieder laut — Windows würde sich die Stummschaltung sonst
merken. Eine App, die dann noch nicht läuft (Discord startet nach BrightRaider),
wird laut geschaltet, sobald sie auftaucht.

### Mikrofon-Taste (Kostenlos)

Eine Taste schaltet dein Mikrofon in Windows selbst stumm: Discord, TeamSpeak,
der Voice-Chat des Spiels — niemand hört dich, in keiner App, bis du wieder
drückst. Eine kurze Meldung sagt *Microphone muted: ON* oder *OFF*. Belegen in der
Einrichtung (Seite *Sound*), auf *Audio* (*Mute my microphone*) oder unter
*All keys*; standardmäßig nicht belegt.
Stumm geschaltet wird das Mikrofon deiner Voice-Apps (das
Standard-Kommunikationsgerät von Windows). Beim Beenden schaltet BrightRaider das
Mikrofon wieder an, nach einem Absturz spätestens beim nächsten Start.

### Stumm-Symbol (Pro)

Solange das Spiel stumm ist, zeigt ein kleines
durchgestrichenes Lautsprecher-Symbol oben links auf dem Spielbildschirm, warum es
still ist. Solange *Mute teammates* deinen Voice-Chat stumm hat, erscheint
daneben ein durchgestrichenes Headset, und ein durchgestrichenes Mikrofon,
solange dein Mikrofon stumm ist; sie können gleichzeitig zu sehen sein.
Das Symbol nimmt nie Klicks oder den Fokus und verschwindet, wenn du das Spiel
verlässt. Es erscheint, wenn das Spiel randlos (Vollbild im Fenster) läuft; im
*exklusiven* Vollbild zeichnet Windows keine anderen Fenster über das Spiel —
dafür das Spiel auf randlos stellen. Standardmäßig an; abschalten unter
*Audio → Mute icons on screen*. Das Symbol folgt dem echten Zustand: Es
erscheint auch, wenn das Spiel anderswo stumm geschaltet wurde, etwa im
Windows-Mixer oder weil Windows die Stummschaltung vom letzten Mal behalten hat.
BrightRaider hebt so eine Stummschaltung nie von selbst auf; die Taste liest
jedes Mal den echten Zustand, ein Druck macht das Spiel wieder laut.
Ist das Symbol aus — und in Free, das kein Symbol hat —, bekommt ein Spiel, das
vom letzten Mal stumm startet, stattdessen einmal einen kurzen Hinweis, wie der
Ton zurückkommt (neu in V1.5).

### Audio-Ausgabe-Umschalter (Pro)

Wechselt dein Standard-Ausgabegerät im Betrieb (*Audio → Switch output
device*). Gewünschte Geräte einschalten, dann per Hotkey durchwechseln (ein Toast
zeigt das Gerät). Optional stellt **Switch by itself while a game runs** beim
Spiel-Ende das vorherige Gerät wieder her. Der Voice-Chat (Discord …) bleibt auf
seinem Gerät, außer du schaltest *Audio → Advanced → Voice chat follows the
device switch* ein — mit TeamSpeak aus lassen.

### ChatMix und leiser, wenn jemand spricht (Pro) — neu in V1.7

*Audio → ChatMix.* Zwei Tasten stellen das Spiel gegen deinen Voice-Chat, zehn
Stufen in jede Richtung: *more chat* macht das Spiel leiser, *more game* die
Stimmen. Nichts wird lauter, als du es selbst eingestellt hast. Auch das Mausrad
geht als Taste, zum Beispiel mit gehaltenem Alt. Es endet mit dem Spiel.

*Audio → Game quieter while someone talks* macht das von selbst: Spricht ein
Mitspieler in deiner Voice-App, geht das Spiel weich auf den Wert, den du wählst,
und kommt nach dem Satz zurück. Deine eigene Stimme zählt nicht. Welche Apps dein
Voice-Chat sind, steht in der Liste unter *Audio → Advanced* — dieselbe wie bei
*Mute teammates*.

Beides gehört zum Spiel und endet mit ihm; nach einem Absturz werden die
Lautstärken zurückgestellt.

### Arc-Raiders-Modul (Pro + All Modules)

Map Scanner, Evac-Alarm, QuickSelect, QuickSave und der Autoscrapper sind das
Arc-Raiders-Modul. Handbuch, Tasten, Anti-Cheat-Hinweise und Anleitungen stehen
auf seiner eigenen Seite: **[Arc-Raiders-Modul](modules/arc-raiders/README.md#deutsch)**.

### Weitere Module — neu in V1.6

- **Rewind** (Pro + All Modules) — die letzten 30 Sekunden bis 15 Minuten
  deines Spiels als Clip auf **Alt+F2**, Markierungen auf **Alt+F3**, eine
  Clip-Liste zum Behalten, Schneiden und Kopieren für Discord:
  **[Rewind](modules/rewind/README.md#deutsch)**.
- **Playtime** (Kostenlos) — wie lange du spielst, pro Spiel und pro Tag,
  privat auf deinem PC: **[Playtime](modules/playtime/README.md#deutsch)**.
- **Helldivers 2** (Vorschau, Pro + All Modules) — Stratageme auf einer
  eigenen Taste: **[Helldivers 2](modules/helldivers-2/README.md#deutsch)**.
- **Encounters** (neu in V1.7, Pro + All Modules) — nach einem verdächtigen Tod
  sagt eine Taste, ob du den Spieler schon getroffen hast, ob er gebannt ist und
  was sein Steam-Profil sagt: **[Encounters](modules/encounters/README.md#deutsch)**.

**Neue Module finden dich.** Kommt ein neues Modul heraus, zeigt BrightRaider
es dir einmal — was es ist, was jedes Werkzeug tut, ob es kostenlos ist —,
sobald kein Spiel vorne ist. Schalte ein, was du willst; nach ein paar Sekunden
ist es da, ohne Neustart, und unter *Modules* kannst du es jederzeit ändern.

**Module aktualisieren sich selbst.** Ein Modul folgt den Patches seines
Spiels: BrightRaider holt die neue Version selbst und nutzt sie ab dem nächsten
Start (direkt nach dem Start von BrightRaider: sofort) und sagt dir dann
Bescheid. Nie, während du spielst. Ausgeschaltet unter *App & License →
Advanced → Modules update by themselves* bietet das Tray jedes Modul-Update an.

### Crosshair-Overlay (Pro)

Ein transparentes, click-through Fadenkreuz auf dem Bildschirm (gleicher
Mechanismus wie Discord / GeForce Experience). Stell das Spiel auf *randlos*
(Vollbild im Fenster): Über exklusivem Vollbild zeichnet Windows nichts.
Umschalten mit Numpad +
(oder Einfg). 6 Stile, freie Farbe und Größe (1–50 px), optionaler Umriss und
*Aim pixel* für Spiele, die einen Pixel links oben zielen. *Einstellungen →
Crosshair*.

**Pro Spiel**: Jedes Overlay über einem Spiel kann ihm G-SYNC
kosten, deshalb merkt sich BrightRaider das Fadenkreuz pro Spiel — in einem
Spiel eingeschaltet, bleibt es in den anderen aus, bis du es dort auch
einschaltest.

### Auto-Helligkeit (Pro)

Analysiert 5 Bildschirmzonen (Mitte gewichtet, 4 Ecken) per Median-Helligkeit und
wechselt sanft die Profile — dunkler Bildschirm = mehr Boost. Einschalten auf
der Seite *Auto-Brightness* (oder im Tray). *Set up the ranges → Start…*
kalibriert in zwei Schritten (dunkelste, dann hellste Stelle); das Fenster sitzt
unter allen Zonen, um das Ergebnis nicht zu verfälschen. Zonen-Gewichte (0–10)
unter *Advanced: screen zones and debug view*. Komplette
Anleitung in `AutoBrightness_Guide.md`.

### Andere Bildschirme abdunkeln (Kostenlos)

*Colour profiles → Screens → Dim other screens.* Solange ein Spiel vorne ist, wird
jeder Bildschirm außer dem, auf dem das Spiel läuft, um den eingestellten Wert
abgedunkelt — ein heller Zweitmonitor zieht den Blick nicht mehr ab; beim Alt-Tab
ist er sofort wieder normal. *Tipp:* so einstellen, dass du den anderen
Bildschirm noch lesen kannst, er aber deutlich ruhiger ist.
Film auf dem anderen Bildschirm? Die *Dimming on/off key* direkt darunter belegen:
Ein Druck holt die anderen Bildschirme zurück, der nächste dunkelt sie wieder ab
— nur für die laufende Sitzung. *Test on screen* zeigt die Wirkung ohne Spiel.
0 = aus. Mit nur einem Bildschirm gibt es nichts abzudunkeln, der Regler ist
dann ausgegraut. Ganz dunkel (bis ein Zehntel) geht nur mit dem erweiterten
Gamma-Bereich (die einmalige Windows-Freigabe, *Full brightness range → Unlock*
auf derselben Seite, danach Windows einmal neu starten); ohne ihn endet der Regler bei etwa
60 %.

Wird BrightRaider hart beendet oder stürzt ab, während andere Bildschirme
abgedunkelt sind, stellt ein kleiner Hilfsprozess (`BrightRaider.exe
--watchdog`, startet mit dem Abdunkeln und endet mit BrightRaider) sie innerhalb
von ein, zwei Sekunden zurück — ebenso ein FPS-Limit, das BrightRaider im
NVIDIA-Treiber gesetzt hatte. Deshalb kann BrightRaider im Task-Manager zweimal
erscheinen.

### Alt-Tab Auto-Switch (Kostenlos)

Pro Spiel automatisch Profil + FPS-Limit + Fadenkreuz, sobald das Spiel in den
Vordergrund kommt — Schluss mit manuellem Wechsel oder parallelem VibranceGUI.

1. *Games & FPS* → **Switch automatically** an → **+ Add game**
2. Optional pro Spiel: *Own colours for this game* und ein eigenes FPS-Limit
   (*FPS limit for all games* gilt für den Rest)
3. Spiel starten — Profil, Fadenkreuz und FPS-Limit greifen automatisch
4. Alt-Tab raus — Original-Ramps + Vibrance + Hue wiederhergestellt, Fadenkreuz weg

**FPS-Limit pro Spiel:** NVIDIA über NvAPI DRS (kein DirectX-Hook), AMD über ADLX
FRTC (`amdadlx64.dll`), Intel hat keine öffentliche API (UI zeigt Hinweis).
BrightRaider setzt das Limit, sobald das Spiel startet, und stellt beim
Spiel-Ende genau das zurück, was es geändert hat; ein Limit, das du selbst in der
NVIDIA-Systemsteuerung gesetzt hast, bleibt unberührt. Der Treiber liest das
Limit beim Spielstart — **nach dem Hinzufügen oder Ändern das Spiel einmal neu
starten.**

### G-SYNC-/FreeSync-Einrichtung (Kostenlos)

Die Variable-Refresh-Einrichtung, die die Experten empfehlen ([Blur Busters —
G-SYNC 101](https://blurbusters.com/gsync/gsync101-input-lag-tests-and-settings/14/)),
im Treiber für dich erledigt — im Einrichtungsassistenten oder unter *Games & FPS
→ Advanced: G-SYNC / FreeSync setup*.

- **NVIDIA:** V-SYNC im Treiber an, Low Latency Mode an und ein FPS-Limit knapp
  unter deiner Bildwiederholrate (144 Hz → 138, 180 Hz → 171, 240 Hz → 224).
  G-SYNC selbst schaltest du in der NVIDIA-Systemsteuerung ein (*G-SYNC
  einrichten*).
- **AMD:** FreeSync an, Wait for Vertical Refresh immer an, Anti-Lag an und
  dasselbe Limit.
- **Dann V-SYNC in deinen Spielen ausschalten** — das übernimmt jetzt der Treiber.
- **Kompetitive Spiele** (Counter-Strike 2, Valorant, Fortnite, Apex Legends,
  Overwatch 2, Rainbow Six Siege, League of Legends) lassen sich auf NVIDIA
  ausnehmen: V-SYNC aus und kein Limit, für die geringste Verzögerung. Dafür muss
  das Spiel in der Liste des Treibers stehen (die meisten tun es); sonst in der
  NVIDIA-Systemsteuerung anlegen (*3D-Einstellungen verwalten →
  Programmeinstellungen*) und neu einrichten.
- **Undo** stellt genau die Werte zurück, die vorher dastanden; einen Wert, den
  du inzwischen selbst geändert hast, lässt es in Ruhe.
- BrightRaiders eigenes FPS-Limit für alle Spiele steht solange auf keins, damit
  nicht doppelt begrenzt wird.

### Auto-HDR pro Spiel (Kostenlos) — neu in V1.1

Schaltet Windows-HDR **an**, wenn ein gewähltes Spiel startet, und **aus**, wenn
es endet. Opt-in pro Spiel (*Games & FPS → HDR while it runs*). Alt-Tab
rein/raus schaltet HDR nie um — nur echter Spielstart/-ende, damit du nie den
1–2 s Schwarz-Flash mitten in der Session zahlst. War HDR schon an (deins), lässt
BrightRaider es in Ruhe. Braucht *Switch automatically*.

### Farbkonflikt-Warnung — neu in V1.1

Läuft ein anderes Tool, das deine Display-Farben steuert (f.lux, Iris, Windows
Night Light, …), sagt BrightRaider es dir beim Start und auf der Seite Colour
profiles. Diese
Tools und BrightRaider kämpfen um dieselbe Gamma-Pipeline — die häufigste Ursache
für *„meine Farben springen immer zurück."* Nur-lesend: BrightRaider fasst das
andere Tool nie an, es warnt nur.

### Process Optimizer (Pro, opt-in)

Für ein erkanntes Vordergrund-Spiel kann BrightRaider die Windows-Prozess-
Priorität anheben und auf physische Kerne pinnen (Hyperthreading aus) —
glattere Frametimes. *Performance → High priority for the game* und *Physical
cores only*; beide aus per Default; setzt
beim Alt-Tab raus / Spiel-Ende zurück.

### Nur Hotkeys bei Spiel-Fokus

Optionaler Schalter (*All keys → Keys only while a game is in front*, auch im
Einrichtungsassistenten). Wenn an, gehen alle Hotkeys auf dem Desktop / in
anderen Apps durch und reaktivieren automatisch, sobald ein Vollbild-Spiel im
Vordergrund ist. Default aus — für Fenster-Modus ausgelassen. Einzige Ausnahme
ist die Global-EIN/AUS-Taste, solange sie auf dem Ziffernblock liegt (Standard):
sie wirkt überall. Liegt sie auf einer normalen Taste, folgt sie dem Schalter
auch.

### Windows-Taste und Maus im Spiel (Kostenlos)

Zwei Schalter auf *All keys* und in der Einrichtung (Seite *Alt-Tab*; der für die
Maus nur mit zwei oder mehr Bildschirmen), beide standardmäßig aus.
Sie wirken nur, solange ein Spiel vorne ist; auf dem Desktop und nach Alt-Tab ist
alles wie gewohnt.

- **Block the Windows key in games** — die Windows-Taste tut im Spiel nichts:
  kein Startmenü mitten im Gefecht. Die Kurzbefehle für Einrastfunktion,
  Anschlagverzögerung und Statusanzeige (fünfmal Shift, rechte Shift halten,
  NumLock halten) sind ebenfalls aus, kein Fenster wirft dich aus dem Spiel.
  Die Einstellungen von Windows selbst bleiben unverändert. Mit Global AUS geht
  die Windows-Taste wieder.
- **Keep the mouse on the game's screen** — mit zwei oder mehr Monitoren bleibt
  der Mauszeiger auf dem Bildschirm des Spiels, ein schneller Schwenk rutscht
  nicht auf den anderen Bildschirm und klickt das Spiel weg. Alt-Tab gibt ihn
  sofort frei. Mit einem Monitor gibt es nichts zu tun.
- **Block the language switch in games** (neu in V1.5, auf *All keys*,
  standardmäßig aus) — Alt+Shift und Strg+Shift wechseln im Spiel nicht mehr die
  Tastatursprache. Wenn du das Spiel verlässt, sind sie genau wie vorher zurück
  (hast du sie zwischendurch selbst geändert, bleibt deins).

### Spiele finden (Kostenlos) — neu in V1.5

Danke an @sabala für die Idee (#87).

Wenn du zum ersten Mal ein Spiel hinzufügst — in *Games & FPS*, in der
Einrichtung oder in einer Liste —, fragt BrightRaider, ob es nach deinen
installierten Spielen suchen darf. Sagst du ja, liest es die Spielebibliotheken
von Steam, Epic, GOG, Battle.net, Ubisoft und Riot **auf deinem PC** — es wird
nichts gesendet. Deine Spiele stehen dann oben in jeder Spielauswahl, über den
gerade laufenden Programmen; *Search again* sucht noch einmal, und bei jedem
Start werden neu installierte Spiele gefunden. *Not now* lässt es aus.

### PC-Check (Kostenlos) — neu in V1.5

*App & License → PC check* (zum Aufklappen anklicken) zeigt Windows-Einstellungen,
die verändern, wie deine Spiele laufen oder klingen, jede mit ihrem aktuellen Stand:

- **Calls turn the game down** — Windows senkt anderen Ton (ohne Änderung um
  80 %), solange ein Discord- oder Teams-Anruf läuft. *Set it* wählt *Nichts unternehmen*.
- **Enhance pointer precision** — Mausbeschleunigung: schnelle Bewegungen gehen
  weiter als langsame. Spiele mit Raw Input ignorieren sie, Menüs und viele
  andere Spiele nicht.
- **Game Bar background recording** — Windows nimmt laufend die letzten Minuten
  deines Spiels auf und hält damit den Video-Encoder beschäftigt.
- **Xbox button opens Game Bar** — die Xbox-Taste am Controller öffnet ein
  Overlay über deinem Spiel.
- **Game Mode** — Windows hält Updates und Hintergrundarbeit zurück, solange du
  spielst.
- **Hardware-accelerated GPU scheduling** — nötig für Frame Generation
  (DLSS 3). Zum Ändern braucht es Administratorrechte und einen Neustart, darum
  öffnet der Knopf die Seite von Windows.
- **Above 4G Decoding** — eine BIOS-Einstellung, mit der das Mainboard den
  Grafikspeicher oberhalb von 4 GB einblenden darf; Resizable BAR braucht sie.
  Wird nur gezeigt.
- **Resizable BAR** — an, erreicht der Prozessor den ganzen Grafikspeicher auf
  einmal; manche Spiele laufen damit schneller, welche, wählt der
  Grafiktreiber. Eingeschaltet wird es im BIOS (Resizable BAR und Above 4G
  Decoding; AMD: Smart Access Memory), darum wird es nur gezeigt. Kann deine
  Karte es (GeForce RTX 30 oder neuer, Radeon RX 6000 oder neuer, Intel Arc)
  und ist es aus, sagt BrightRaider das einmal pro Version und markiert den
  PC-Check mit einem roten Punkt, bis es an ist.
- **Graphics card slot** — wie viele PCIe-Lanes die Karte nutzt und ob das
  alle sind, die sie kann (x8 statt x16 heißt oft: falscher Steckplatz,
  Riser-Kabel oder Lanes mit einer SSD geteilt). Im Leerlauf sinkt das Tempo —
  das ist normal, darum zählen nur die Lanes.
- **Windows Update active hours** — außerhalb davon darf Windows für ein Update
  neu starten, auch während deines Abendspiels. Der Knopf öffnet die Seite von
  Windows.
- **Do not disturb while playing** — Windows kann Benachrichtigungen
  zurückhalten, solange ein Spiel im Vollbild läuft; kein Programm kann das lesen
  oder setzen, darum öffnet der Knopf die Seite von Windows.

*Set it* ändert genau diese eine Einstellung. *Put it back* stellt genau das
wieder her, was vorher da war — nur solange es noch so steht, wie BrightRaider
es hinterlassen hat; hast du oder Windows es inzwischen geändert, gilt das.
Nichts davon wird als Beschleunigung verkauft: nur Einstellungen mit echter,
bekannter Wirkung.

### Standby, Fokus und Bildwiederholrate im Spiel — neu in V1.5

- **Kein Standby mitten im Spiel** (Kostenlos) — solange ein Spiel vorne ist,
  warten Bildschirmschoner und Energiesparmodus; eine lange Zwischensequenz oder
  ein reines Controller-Spiel wird nicht unterbrochen.
- **Wer hat dir das Spiel weggenommen?** (Kostenlos) — springt ein anderes
  Fenster vor dein Spiel, ohne dass du eine Taste gedrückt oder geklickt hast
  (ein Launcher, ein Updater, ein Chat), nennt es ein kurzer Hinweis.
- **Hz-Check** (Pro) — einmal pro Spielstart: Läuft der Bildschirm des Spiels
  unter der Bildwiederholrate, die er bei seiner Auflösung kann, bekommst du
  Bescheid. Ein Treiber-Update oder ein neues Kabel kann sie zurücksetzen. Es
  wird nichts geändert — einstellen unter *Windows-Einstellungen → Anzeige →
  Erweiterte Anzeige*.

### Leistungsanzeige (Pro) — neu in V1.7

*Performance → Performance display.* Bilder pro Sekunde, Last und Temperatur
deiner Grafikkarte, klein in einer Ecke deiner Wahl. Eine Taste schaltet sie in
dem Spiel um, in dem du bist, und jedes Spiel merkt es sich. *Show it in new
games* zeigt sie von selbst, wo du die Taste noch nicht benutzt hast. Die Zahl
kommt von Windows, das die Bilder zählt, die ein Programm abgibt; ins Spiel wird
nichts geladen. Wie jedes Overlay kann sie G-SYNC kosten, solange sie zu sehen ist.

### Helligkeit des Monitors selbst pro Spiel (Pro) — neu in V1.7

*Games & FPS*, Spiel wählen → *The monitor's own settings*. Das echte
Hintergrundlicht und der Kontrast, wie die Knöpfe am Monitor sie einstellen
würden — keine Farbkurve. Gesetzt, wenn das Spiel startet, zurück auf deine
Werte, wenn es beendet ist (nicht bei jedem Alt-Tab); stellst du zwischendurch
selbst um, bleibt dein Wert. Der Monitor muss es können (DDC/CI, bei den meisten
im Menü und ab Werk an); Laptop-Bildschirme haben es nicht.

### Night colours (Kostenlos) — neu in V1.6

*Colour profiles → Night colours.* Abends wird der Desktop wärmer — angenehmer
für die Augen. Im Spiel bleiben seine eigenen Farben; zurück auf dem Desktop
ist die Wärme sofort wieder da.

- **Nach der Sonne** — von Sonnenuntergang bis Sonnenaufgang, wo du wohnst.
  Wähle eine Stadt in deiner Nähe oder *Own coordinates* und trage Breiten- und
  Längengrad ein. Gerechnet wird auf deinem PC, nichts geht ins Netz.
  Ausgeschaltet: von und bis zu Uhrzeiten deiner Wahl.
- **Wie warm** — 6500 K ist neutral, niedriger ist wärmer; 3400 K ist ein guter
  Anfang. Die Wärme kommt und geht über eine halbe Stunde.
- **Eine Stunde Pause** — eine eigene Taste (vorab keine) und eine Zeile im
  Tray: eine Stunde neutral für Bildbearbeitung oder einen Film, nochmal
  drücken holt sie zurück.
- Ist *Switch automatically* (*Games & FPS*) aus, unterscheidet BrightRaider
  Desktop und Spiel nicht — dann bleibt es auch im Spiel warm, und die Seite
  sagt das.
- **Ein anderes Programm für warme Farben oder das Nachtlicht von Windows**
  kämpft um dieselben Farben — die Seite nennt es; schalte es aus und lass
  Night colours das machen.
- Nicht auf HDR-Bildschirmen: Windows gibt ihnen keine Farbkurve. Kommt eine
  sehr warme Einstellung nicht an, hilft *Full brightness range → Unlock* auf
  derselben Seite.

Schritt für Schritt und Hilfe bei Problemen: [Night Colours Guide](NightColours_Guide.md) (Englisch).

### Auflösung, Bildwiederholrate und randloses Fenster pro Spiel (Kostenlos) — neu in V1.6

*Games & FPS*, Spiel wählen:

- **Resolution** und **Refresh rate** — die eigenen des Spiels, aus dem, was
  dein Bildschirm anbietet. Einmal gesetzt, wenn das Spiel zum ersten Mal nach
  vorne kommt (damit Alt-Tab nicht jedes Mal schwarz wird), und zurück auf die
  des Desktops, wenn das Spiel endet — auch beim Beenden von BrightRaider oder
  nach einem Absturz. Windows speichert davon nichts. Gestreckt oder mit
  Balken ist die Einstellung deines Grafiktreibers. Einen Modus, den der
  Bildschirm ablehnt, setzt BrightRaider nie, du bekommst stattdessen Bescheid.
- **Borderless window** — stell das Spiel in seinen eigenen Einstellungen auf
  *Fenster* und schalte das ein: BrightRaider nimmt den Rahmen weg und füllt den
  Bildschirm. Alt-Tab geht sofort, und Overlays wie das Fadenkreuz liegen
  darüber. Es ändert sich nur das Fenster, nichts im Spiel. Kleine Fenster
  (ein Launcher, ein Login) bleiben, wie sie sind.

Schritt für Schritt und Hilfe bei Problemen: [Guide zu Auflösung, Bildwiederholrate und randlosem Fenster](PerGameDisplay_Guide.md) (Englisch).

### Global EIN/AUS (Numpad Entf — Kostenlos)

Taste und Ein/Aus-Schalter sitzen auf *App & License → Hotkeys*. Zwei Modi,
einstellbar unter *App & License → Advanced → Hotkeys off also resets the
display*:

- **An (Default) = KOMPLETT AUS** — versteckt jedes Overlay, stellt deine
  Original-Gamma/-Vibrance/-Hue wieder her, pausiert Auto-Helligkeit, stoppt den
  Footstep Booster. Das Display verhält sich, als wäre BrightRaider nicht da.
  Nochmals drücken wendet das aktive Profil wieder an.
- **Aus = NUR HOTKEYS PAUSIEREN** — nur die Hotkeys pausieren; Farbprofil,
  Overlays und FPS-Limit bleiben. Wie V9.x auf Page Down / Numpad Entf.

### Start-Modi (das Tools-Paket)

Für den Alltag startest du einfach `BrightRaider.exe`. Das optionale
Tools-Paket (`BrightRaider_tools.zip`) hat zwei Starter für das
Arc-Raiders-Modul — eine Map-Scanner-Diagnose und einen anderen Eingabeweg
für QuickSave: siehe [die Seite des Moduls](modules/arc-raiders/README.md#starter).

BrightRaider eleviert sich beim ersten Start einmalig selbst für den
Gamma-Registry-Eintrag — das ist automatisch und braucht keinen Starter.

### Hinweise

- Numpad-Tasten sind belegt, solange das Tool läuft; die normalen Zahlentasten nicht.
- Vibrance (NVIDIA) / Sättigung (AMD) wird im GPU-Control-Panel angezeigt;
  Gamma/Kontrast nicht (andere API — das ist normal).
- *Games & FPS* sagt Bescheid, wenn der Grafiktreiber nicht erreichbar ist
  (dann gehen Gamma und Kontrast, Vibrance und FPS-Limit nicht).
- Falls etwas komisch aussieht: einfach die App beenden — alles wird automatisch
  zurückgesetzt.

### Updates mit einem Klick (Kostenlos)

BrightRaider sucht ein paar Sekunden nach dem Start und danach einmal am Tag nach
einer neuen Version (*App & License → Check for updates*, standardmäßig an). Ist
eine da, sagt es eine grüne Meldung, die Versionszeile auf *App & License* wird
orange, und das Tray-Menü zeigt **Install update**. Ein Klick lädt sie, prüft
BrightRaiders Signatur — ohne sie wird nie etwas installiert — und startet in die
neue Version. Deine Einstellungen und deine Lizenz bleiben, und ohne deinen Klick
installiert sich BrightRaider nicht. Geht das an Ort und Stelle nicht, öffnet sich
stattdessen die Download-Seite. Stürzt die neue Version direkt nach dem Update ab,
kommt die vorherige von selbst zurück (neu in V1.7).

- **Testversionen:** *App & License → Advanced → Also offer test versions*.
  Vorabversionen kommen vor der stabilen: neueste Funktionen, weniger getestet.
- **Von V1.2.3 kommend:** V1.4 einmal von Hand herunterladen; danach kommen
  Updates auf diesem Weg.
- **Module** aktualisieren sich ab V1.6 selbst (siehe *Weitere Module* oben);
  ist das ausgeschaltet, kommen sie mit eigener Zeile im Tray.

### Deinstallation

1. Hast du die G-SYNC-/FreeSync-Einrichtung benutzt? Dann zuerst dort auf *Undo*
   (*Games & FPS → Advanced*) — sie ist das Einzige, was im Grafiktreiber bleiben
   soll. Danach *App & License → Start with Windows* ausschalten und BrightRaider
   beenden (Tray → Exit); dabei geht alles andere zurück.
2. `BrightRaider.exe` löschen
3. Die Ordner `%LOCALAPPDATA%\BrightRaider` (geladene Module) und
   `%APPDATA%\BrightRaider` (Einstellungen, Lizenz, Log) löschen
4. *Optional:* `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ICM →
   GdiIcmGammaRange` entfernen (die einmalige Gamma-Einstellung)
5. *Optional:* `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run → BrightRaider`
   entfernen, falls „Start with Windows" noch an war

---

## Files / Dateien

| Path | Purpose |
|------|---------|
| `BrightRaider.exe` | Single EXE / Einzelne EXE |
| `%APPDATA%\BrightRaider\BrightRaider2.cfg` | Settings (V1.4, auto) / Einstellungen; `BrightRaider.cfg` = V1.3 and older, kept |
| `%LOCALAPPDATA%\BrightRaider\modules\` | Downloaded modules (Arc Raiders) / Geladene Module |
| `%APPDATA%\BrightRaider\BrightRaider.lic` | License / Lizenzdatei |
| `%APPDATA%\BrightRaider\debug.log` | Diagnostic log / Diagnose-Log |
| `%APPDATA%\BrightRaider\encounters\` | Encounters: your watchlist and evidence / deine Watchlist und Belege |
| `%APPDATA%\BrightRaider\playtime_data.json` | Playtime: your time per day, last 60 days / deine Zeit pro Tag, letzte 60 Tage |
| `Videos\Rewind\` | Rewind clips (changeable) / Rewind-Clips (änderbar) |

**Guides (`docs/`):** [Auto-Brightness](AutoBrightness_Guide.md) · [Footstep Booster](FootstepBooster_Guide.md) · [Night colours](NightColours_Guide.md) · [Resolution, refresh rate and borderless window](PerGameDisplay_Guide.md).
**Modules (`docs/modules/`):** [Arc Raiders](modules/arc-raiders/README.md) · [Rewind](modules/rewind/README.md) ([Guide](modules/rewind/Rewind_Guide.md)) · [Playtime](modules/playtime/README.md) ([Guide](modules/playtime/Playtime_Guide.md)) · [Helldivers 2](modules/helldivers-2/README.md) ([Guide](modules/helldivers-2/Helldivers2_Guide.md)) · [Encounters](modules/encounters/README.md).
