# BrightRaider

**See enemies in the dark. No alt-tab, no game files modified.**

BrightRaider is a small Windows tray tool that switches brightness, contrast and digital vibrance with a single key — per game, applied the moment your game comes to the front. It works with **any** PC game, and does more than colours: FPS limit, G-SYNC / FreeSync setup, sound, crosshair, autorun. More tools come as **modules** you switch on only if you want them — Arc Raiders (Map Scanner, Autoscrapper, QuickSelect, QuickSave), Helldivers 2 (preview), Rewind for clips, Playtime and Encounters.

One EXE under 7 MB, nothing to install, ready the moment you start it. Works with any keyboard — numpad, no numpad, or fully custom keys.

![Windows](https://img.shields.io/badge/Windows-10%2F11-blue) ![NVIDIA](https://img.shields.io/badge/NVIDIA-supported-green) ![AMD](https://img.shields.io/badge/AMD-supported-red)
[![Downloads](https://img.shields.io/github/downloads/BrightRaider/BrightRaider/total?label=Downloads&color=brightgreen)](https://github.com/BrightRaider/BrightRaider/releases)

**[⬇ Download](https://gitlab.com/BrightRaider/BrightRaider/-/releases/permalink/latest)** · **[🌐 Website](https://brightraider.gitlab.io/BrightRaider/)** · **[⭐ Get Pro + All Modules — €8.99 once](https://brightraider.lemonsqueezy.com/checkout/buy/bf871daf-c96e-44ae-92b1-59ca7c1556d3)** · 🇩🇪 [Deutsch](#deutsch)

## 🆕 What's new

**V1.7 — your sound, your controller, your numbers:** controller buttons work as keys, ChatMix sets the game against your voice chat, the game gets quieter while someone talks, a small display shows frames per second and your graphics card, and your monitor's real brightness can follow the game. Encounters, a new module, answers the question after a suspicious death. [Release notes](https://gitlab.com/BrightRaider/BrightRaider/-/releases/v1.7.0) · [Changelog](docs/CHANGELOG_PUBLIC.txt)

**V1.6 — every game:** Rewind keeps the last minutes of your game for a clip on one key, Playtime shows how long you play, Helldivers 2 comes as a preview, Night colours warm up your desktop in the evening, and every game can have its own resolution, refresh rate and borderless window. New modules now find you, and modules keep themselves up to date. [Release notes](https://gitlab.com/BrightRaider/BrightRaider/-/releases/v1.6.0)

**V1.5:** finds your installed games, a PC check for the Windows settings that matter in games, no standby and no language switch mid-game, and you see which window took your game away. [Release notes](https://gitlab.com/BrightRaider/BrightRaider/-/releases/v1.5.0)

## Before / After

![Normal vs Bright](assets/screenshots/comparison2.png)

## Screenshots

**Games & FPS — the Free killer feature.** Colours, FPS limit, resolution, refresh rate and a borderless window per game, switched by themselves on Alt-Tab; the G-SYNC / FreeSync setup under *Advanced*. 📖 [Guide](docs/PerGameDisplay_Guide.md)

<img src="assets/screenshots/v1.6/settings-games-fps.png" alt="Games & FPS page" width="780">

<details>
<summary><b>📸 See the settings window</b> (click to expand — more screenshots)</summary>

<br>

**Map Scanner — in the game.** Hold M on the map: every evac timer, colour-coded, plus the map condition and an evac alarm.

<img src="assets/screenshots/v1.0/mapscanner-overlay.png" alt="Map Scanner overlay in the game" width="476">

**App & License with the PC check.** Language, theme, notifications, your licence — and the PC check: the Windows settings that quietly hurt your games, each set (and put back) with one click.

<img src="assets/screenshots/v1.6/settings-app-license.png" alt="App & License page with the PC check" width="780">

**Find my games.** *+ Add game* lists the games installed on this PC, not only the running ones.

<img src="assets/screenshots/v1.5/settings-find-my-games.png" alt="Game picker with the installed games" width="780">

**Colour profiles and Night colours.** 9 profiles, each with Gamma / Contrast / Vibrance / Shadow Boost and its key right next to it, dimming for your other screens, and Night colours for a warm desktop in the evening. 📖 [Night colours guide](docs/NightColours_Guide.md)

<img src="assets/screenshots/v1.6/settings-colour-profiles.png" alt="Colour profiles page" width="780">

**Auto-Brightness (Pro).** Reads how bright the scene is and blends between your profiles.

<img src="assets/screenshots/v1.6/settings-auto-brightness.png" alt="Auto-Brightness page" width="780">

**Audio (Pro).** Mute only the game, mute teammates, ChatMix, the game quieter while someone talks, Footstep Booster, an output switcher further down — every key on the page.

<img src="assets/screenshots/v1.7/settings-audio.png" alt="Audio page" width="780">

**Crosshair (Pro).** Click-through overlay, 6 styles, colour, outline, live preview — remembered per game.

<img src="assets/screenshots/v1.6/settings-crosshair.png" alt="Crosshair page" width="780">

**Movement (Pro).** Autorun on one key, with sprint — in any game.

<img src="assets/screenshots/v1.6/settings-movement.png" alt="Movement page" width="780">

**Performance (Pro).** Frames per second, graphics card load and temperature in a corner of the game, and high priority for your game while it runs.

<img src="assets/screenshots/v1.7/settings-performance.png" alt="Performance page" width="780">

**Modules in the setup.** Every module with what it does; switch on what you want and it downloads by itself.

<img src="assets/screenshots/v1.6/setup-modules.png" alt="The setup's module cards: Arc Raiders, Helldivers 2, Playtime, Rewind" width="780">

**Rewind (Pro + All Modules).** The last minutes of your game as a clip on Alt+F2, recorded by your graphics card, only your game's sound. 📖 [Guide](docs/modules/rewind/Rewind_Guide.md)

<img src="assets/screenshots/v1.6/settings-rewind.png" alt="Rewind page" width="780">

**Encounters (Pro + All Modules).** One key on a Steam profile or a name: whether you met the player before, whether they are banned and what their public profile says. 📖 [How it works](docs/modules/encounters/README.md)

<img src="assets/screenshots/v1.7/settings-encounters.png" alt="Encounters page" width="780">

**Playtime (free).** How long you play, per game and per day, with limits and a break reminder if you want them. Private on your PC. 📖 [Guide](docs/modules/playtime/Playtime_Guide.md)

<img src="assets/screenshots/v1.6/settings-playtime.png" alt="Playtime page" width="780">

**Helldivers 2 (preview, Pro + All Modules).** Stratagems on keys of your own: one press calls it. 📖 [Guide](docs/modules/helldivers-2/Helldivers2_Guide.md)

<img src="assets/screenshots/v1.6/settings-helldivers-2.png" alt="Helldivers 2 page" width="780">

**Arc Raiders module.** All four tools on one page with their keys and one switch — the module downloads and updates by itself. Part of *Pro + All Modules*.

<img src="assets/screenshots/v1.6/settings-arc-raiders.png" alt="Arc Raiders module page" width="780">

**A guide beside every page.** What happens, how to set it up, what to try when something is off — here for the Map Scanner.

<img src="assets/screenshots/v1.5/settings-mapscanner-guide.png" alt="Map Scanner page with its guide" width="780">

**Autoscrapper.** Your rules decide what is scrapped or sold; a test run touches nothing.

<img src="assets/screenshots/v1.6/settings-autoscrapper.png" alt="Autoscrapper page" width="780">

**QuickSelect.** Your game keys once in *Setup*, then one row per item; *All columns* shows the rest.

<img src="assets/screenshots/v1.6/settings-quickselect.png" alt="QuickSelect page" width="780">

**QuickSave.** One key moves an item into your safe pocket and back.

<img src="assets/screenshots/v1.6/settings-quicksave.png" alt="QuickSave page" width="780">

**All keys.** Every key in one place, with conflicts — each one is also on its feature's page.

<img src="assets/screenshots/v1.6/settings-all-keys.png" alt="All keys page" width="780">

</details>

## Videos

**Seen on YouTube** — BrightRaider in the settings guides of [JagsFPS](https://www.youtube.com/@JagsFPS):
[Arc Raiders — Best PC Settings](https://www.youtube.com/watch?v=XX_tYYqnB7w) · [Arc Raiders — Best *NEW* PC Settings](https://www.youtube.com/watch?v=bUHTWiMde_A) · [COD MW4 & DMZ — Best PC Settings](https://www.youtube.com/watch?v=r0BuBpUfnPU) (with a BrightRaider tutorial and comparison)

<details>
<summary><b>▶ My own demos</b></summary>

<br>

**My own demos.** Screen recorders can't capture the brightness — BrightRaider changes the display output, nothing inside the game — so these were filmed with a phone pointed at the monitor.

| Free — switching profiles on a key | Pro — Auto-Brightness in action |
|---|---|
| [![BrightRaider Free - Profile Switching](https://img.youtube.com/vi/ZjRZKfPi7Ok/0.jpg)](https://youtu.be/ZjRZKfPi7Ok?t=6) | [![BrightRaider Pro - Auto-Brightness](https://img.youtube.com/vi/q4DPRjHs24g/0.jpg)](https://youtu.be/q4DPRjHs24g?t=4) |

</details>

## Why BrightRaider?

NVIDIA's game filters are blocked in many games with anti-cheat. The monitor menu is slow and clunky. Alt-tabbing to change settings gets you killed.

BrightRaider's display and colour features work like your NVIDIA or AMD control panel and your monitor settings — through Windows and the graphics driver, nothing inside the game. The optional tools that press keys for you are a different kind; see [Anti-cheat](#anti-cheat-safety).

> **VibranceGUI is no longer needed.** BrightRaider switches vibrance and the FPS limit per game as you alt-tab — everything VibranceGUI does, in one place.

## Features

### Free — for every game

- **Brightness on a key** — Normal / Bright / Brighter, instant, even in fullscreen.
- **Every game its own** — Gamma / Contrast / Vibrance / Hue and FPS limit per game, on while the game is in front; colours go back on Alt-Tab, the FPS limit when the game closes.
- **G-SYNC / FreeSync setup** — V-SYNC, low latency and the right FPS limit in the driver, the [Blur Busters](https://blurbusters.com/gsync/gsync101-input-lag-tests-and-settings/14/) way, with an exact undo. FPS limit on NVIDIA and AMD.
- **HDR per game** and on a key · **dim your other screens** while the game is in front.
- **No Windows key in games** (no Start menu, no Sticky Keys pop-up) · **the mouse stays on the game's screen** · **your microphone on one key**.
- **Keys your way** — every key rebindable, with Ctrl / Alt / Shift, mouse buttons, the wheel and controller buttons; a key bound twice is found and shown.
- **A setup that walks you through**, a **guide beside every settings page**, Ctrl+F finds any setting.
- **Find my games** in Steam, Epic, GOG, Battle.net, Ubisoft and Riot, and a **PC check** for the Windows settings that matter in games — each set and put back with one click.
- **Updates in one click** from the tray, signed and checked.
- **Night colours** — warmer colours on the desktop in the evening, by the sun or by the clock; your game keeps its own colours. 📖 [Guide](docs/NightColours_Guide.md)
- **Resolution, refresh rate and borderless window per game** — set when the game comes up, back when it ends. 📖 [Guide](docs/PerGameDisplay_Guide.md)
- **Your calibration stays safe** — your own colour calibration is saved at the first start and put back on exit, even after a crash.
- NVIDIA, AMD and Intel · multi-monitor · break reminder · start with Windows.

### Pro — €5.99 once, for every game

One key unlocks everything below, in every game. **[Pro + All Modules](https://brightraider.lemonsqueezy.com/checkout/buy/bf871daf-c96e-44ae-92b1-59ca7c1556d3) (€8.99)** adds every module too — Arc Raiders, Rewind, Encounters, Helldivers 2 and every one after it. Already Pro? **[Upgrade to all modules](https://brightraider.lemonsqueezy.com/checkout/buy/badff43f-c1cd-49d7-ae15-291c1c36cf2e)** for €2.99. Pro bought before V1.5 keeps every module.

- **Auto-Brightness** — reads how bright the scene is and blends between your profiles; set up in two clicks. 📖 [Guide](docs/AutoBrightness_Guide.md)
- **Profile editor + profiles 4–9.**
- **Footstep Booster** — turn the game up for footsteps without gunshots blowing your ears. 📖 [Guide](docs/FootstepBooster_Guide.md)
- **Mute only the game** — tap to mute, hold to turn it down; optionally muted on Alt-Tab. Discord and music keep playing.
- **Mute teammates** — one key silences your voice chat apps (Discord, TeamSpeak, …) while you play.
- **ChatMix** — the game against your voice chat on two keys, or the game quieter by itself while someone talks.
- **Speakers ↔ headset** on one key, optionally when the game starts.
- **Performance display** — frames per second, graphics card load and temperature in a corner, on or off per game.
- **Your monitor's real brightness and contrast per game** — set when it starts, back when it ends.
- **Crosshair** — click-through overlay, 6 styles, colour, outline and size, on or off per game.
- **Autorun** — CapsLock runs for you; sprint, hold or toggle and tap mode per game.
- **Process Optimizer** — high priority and physical cores only for the game in front.

### Modules — more tools, only if you want them

Switch a module on in the setup or under *Modules*: it downloads by itself, updates on its own, and loads only with BrightRaider's signature. A new module shows itself to you once — what it does, whether it's free. If you don't want it, you never get it.

**[Rewind](docs/modules/rewind/README.md)** (in Pro + All Modules) — the last minutes of your game as a clip on Alt+F2, recorded by your graphics card, only your game's sound; a clip list to keep, cut and copy for Discord. 📖 [Guide](docs/modules/rewind/Rewind_Guide.md)

**[Playtime](docs/modules/playtime/README.md)** (free) — how long you play, per game and per day; private on your PC, break reminders and limits if you want them. 📖 [Guide](docs/modules/playtime/Playtime_Guide.md)

**[Helldivers 2](docs/modules/helldivers-2/README.md)** (preview, in Pro + All Modules) — stratagems on a key of your own: one press calls it. 📖 [Guide](docs/modules/helldivers-2/Helldivers2_Guide.md)

**[Encounters](docs/modules/encounters/README.md)** (in Pro + All Modules) — after a suspicious death: one key says whether you met the player before, whether they are banned and what their public Steam profile says.

**[Arc Raiders](docs/modules/arc-raiders/README.md)** (9 MB, in Pro + All Modules)
- **Map Scanner** — hold M on the map: evac timers, map conditions and hatch states as a colour-coded overlay, plus an evac alarm; name the exits yourself. 📖 [Guide](docs/modules/arc-raiders/MapScanner_Guide.md)
- **Autoscrapper** — press F5 with the stash open: it reads the whole stash and scraps or sells by your rules — by default only after you confirm the list. 📖 [Guide](docs/modules/arc-raiders/Autoscrapper_Guide.md)
- **QuickSelect** — one key uses an item from your quick-use wheel. 📖 [Guide](docs/modules/arc-raiders/QuickSelect_Guide.md)
- **QuickSave** — one key moves an item into your safe pocket and back. 📖 [Guide](docs/modules/arc-raiders/QuickSave_Guide.md)

## Keys and profiles (default)

<details>
<summary><b>Show the default keys and profiles</b></summary>

The setup asks for your keyboard — full-size, no numpad, or French — and sets the keys to match. Every key can be changed on its feature's page or under *All keys*. Works with NumLock on or off. Full-size defaults:

| Key | Action | |
|---|---|---|
| Numpad 1 / 2 / 3 | Profile Normal / Bright / Brighter | Free |
| Numpad 4–9 | Profiles 4–9 | Pro |
| Numpad . | All BrightRaider keys on / off | Free |
| Numpad 0 | Mute the game (hold: turn it down) | Pro |
| Numpad Enter | Next audio output | Pro |
| Numpad + | Crosshair on / off | Pro |
| CapsLock | Autorun | Pro |
| Numpad \* · M on the map | Map Scanner overlay · scan the map | Arc Raiders |
| F5 · Numpad − · Numpad / | Autoscrapper · QuickSelect on / off · QuickSave on / off | Arc Raiders |
| Alt+F2 · Alt+F3 | Save a clip · mark a moment | Rewind |

| Profile | Gamma | Contrast | Vibrance |
|---|---|---|---|
| 1 Normal | 1.0 | 100 % | 50 % |
| 2 Bright | 1.5 | 110 % | 60 % |
| 3 Brighter | 2.0 | 110 % | 70 % |
| 4–9 | your own (Pro) | | |

On Free, profiles 1–3 switch as they are; for your own colours per game, use *Games & FPS*.

</details>

## Get started

1. **[Download](https://gitlab.com/BrightRaider/BrightRaider/-/releases/permalink/latest)** `BrightRaider.exe` and start it — no installation. Also on [GitHub](https://github.com/BrightRaider/BrightRaider/releases/latest).
2. The setup walks you through: keyboard, brightness, your games, FPS, sound, crosshair, notifications, modules.
3. Press a profile key — the brightness switches at once, even in fullscreen.
4. **Pro:** buy a key — **[Pro + All Modules (€8.99)](https://brightraider.lemonsqueezy.com/checkout/buy/bf871daf-c96e-44ae-92b1-59ca7c1556d3)** or **[Pro (€5.99)](https://brightraider.lemonsqueezy.com/checkout/buy/dbe250fc-e9da-41fc-9bef-d9a66665931d)** — then *Settings → App & License → Activate Pro license…* and paste it. No subscription; internet once for activation, offline after that.

**Coming from an older version?** Exit it in the tray first (right-click → **Exit**), then start the new `BrightRaider.exe` — settings, profiles, keys and your Pro key carry over. Keys from V9.x still work; enter them once. One key is for one PC: moving to a new one, deactivate it on the old one first (*App & License → Deactivate on this PC*). Key not arrived, or activation limit reached? See the [known-issues post](https://github.com/BrightRaider/BrightRaider/issues/74).

**First start:** Windows asks once for admin rights. BrightRaider sets one registry value that lets Windows apply the full brightness range — the same one display calibration tools use, harmless, removable any time:

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ICM → GdiIcmGammaRange = 256
```

It takes full effect after one Windows restart; until then BrightRaider applies the strongest part Windows accepts.

**"Windows protected your PC"?** SmartScreen shows that for programs without a paid code-signing certificate. Click **More info → Run anyway**. Updates from inside BrightRaider carry its own signature and are checked before they are installed.

> ⚠️ **Antivirus warning?** A known false positive — BrightRaider is an unsigned single EXE with a keyboard hook for its keys (the same as Logitech G Hub, Razer Synapse or Discord push-to-talk). Every release is checked by Microsoft and on VirusTotal — the results: **[Safety](docs/Safety.md#antivirus)**.

## How it works

<details>
<summary><b>How BrightRaider changes your display</b></summary>

BrightRaider changes your display output through standard Windows and driver interfaces:

- **Windows GDI** — gamma and contrast, on every GPU
- **NVIDIA NvAPI** — digital vibrance, hue and FPS limits
- **AMD ADL / ADLX** — saturation, hue and FPS limits

Nothing in the game is changed and nothing is loaded into the game. It's the same as changing your monitor brightness — just faster, with presets, per game.

**Auto-Brightness** (Pro) looks at five small zones of your screen — the centre and four corners — and moves smoothly between your profiles: darker scene, more boost. Set up in two steps: show it a dark spot and a bright one.

<a name="anti-cheat-safety"></a>

</details>

## Anti-cheat

BrightRaider does **not** change game files or memory, does not inject anything into the game and reads no game data. Its keys work through Windows' standard keyboard and mouse hooks, like any hotkey tool.

<details>
<summary><b>What each feature does, and the risk</b></summary>

<br>

| Feature | What it does | Risk (my estimate) |
|---|---|---|
| Brightness, colours, FPS limit, HDR | Windows and the graphics driver, like their control panels | none known |
| Auto-Brightness | Reads a picture of your screen | none known |
| Crosshair | A click-through window on top | low — check league rules |
| Autorun | Holds W / Shift for you; tap mode presses on a fixed rhythm | low · tap mode medium |
| Module tools that press keys (QuickSelect, QuickSave, Autoscrapper, the Map Scanner's zoom-out, Helldivers 2 stratagems) | Keys, clicks and cursor moves in the game | low to highest — see [Safety](docs/Safety.md#modules) |

</details>

Every tool that sends input is optional and has its own switch. In games with behavioural anti-cheat, use those at your own risk; no anti-cheat vendor has confirmed or ruled out anything. **In Counter-Strike, leave the crosshair off**, and check the rules of any league you play in. Everything in detail: **[Anti-cheat safety](docs/Safety.md)**.

## Docs and requirements

- 📘 **[Manual](docs/Manual.md)** — every feature, English and Deutsch
- 🧩 **[Arc Raiders module](docs/modules/arc-raiders/README.md)** — its tools, keys, guides and anti-cheat notes
- 🎬 **[Rewind](docs/modules/rewind/README.md)** ([Guide](docs/modules/rewind/Rewind_Guide.md)) · ⏱ **[Playtime](docs/modules/playtime/README.md)** ([Guide](docs/modules/playtime/Playtime_Guide.md)) · 🪖 **[Helldivers 2](docs/modules/helldivers-2/README.md)** ([Guide](docs/modules/helldivers-2/Helldivers2_Guide.md)) · 👁 **[Encounters](docs/modules/encounters/README.md)**
- 🔆 [Auto-Brightness Guide](docs/AutoBrightness_Guide.md) · 🔊 [Footstep Booster Guide](docs/FootstepBooster_Guide.md) · 🌙 [Night Colours Guide](docs/NightColours_Guide.md) · 🖥 [Resolution and borderless window per game](docs/PerGameDisplay_Guide.md)
- 🛡️ [Anti-cheat and antivirus](docs/Safety.md) · 📜 [Changelog](docs/CHANGELOG_PUBLIC.txt)

**System requirements:**
- Windows 10 / 11, 64-bit — one EXE, nothing to install, no runtime.
- NVIDIA or AMD for everything (vibrance, hue, FPS limit); Intel and integrated graphics get gamma and contrast.

## FAQ

<details>
<summary><b>Does it work with other games?</b></summary>

Yes — BrightRaider changes your display, not the game.

</details>

<details>
<summary><b>Will I get banned?</b></summary>

Brightness, colours, FPS limit and the overlays work next to the game, not in it. The module tools that press keys for you are a different kind, and each one says so on its page. Details: [Anti-cheat](#anti-cheat-safety).

</details>

<details>
<summary><b>Do I need Pro?</b></summary>

No. Free covers what most players need: profiles on a key, colours and FPS limit per game, the G-SYNC / FreeSync setup. Pro adds sound, crosshair, Auto-Brightness, the performance display and Autorun; *Pro + All Modules* adds every module.

</details>

<details>
<summary><b>I used VibranceGUI. Do I still need it?</b></summary>

No. Set vibrance per game under *Games & FPS*; BrightRaider switches it by itself.

</details>

<details>
<summary><b>The crosshair or the Map Scanner doesn't show.</b></summary>

Set the game to **borderless** — Windows draws nothing over a game in exclusive fullscreen.

</details>

<details>
<summary><b>I play with a controller.</b></summary>

The display side needs no key at all: profiles, colours, FPS limit and HDR switch by themselves when the game comes to the front. Every key field takes a controller button too: click it and press the button, alone or with Select, LB, RB or Start held. It reads Xbox controllers and every other one Windows shows as one; for a PlayStation controller, Steam Input or DS4Windows does that. Your game sees the button as well, so pick one it doesn't use. No button to spare? **Steam Input**, **DS4Windows** or **reWASD** can send a keyboard key instead. More in the [Manual](docs/Manual.md#playing-with-a-controller).

</details>

## Uninstall

<details>
<summary><b>Show the steps</b></summary>

1. Used the G-SYNC / FreeSync setup? *Undo* it first (*Games & FPS → Advanced*). Then *Settings → App & License* → turn off **Start with Windows** and right-click the tray icon → **Exit**.
2. Delete `BrightRaider.exe`.
3. Delete the folders `%APPDATA%\BrightRaider` and `%LOCALAPPDATA%\BrightRaider` (modules live there).
4. Optional: remove `GdiIcmGammaRange` from `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ICM`.

</details>

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/BrightRaider/BrightRaider/issues/new/choose) — or *Settings → App & License → Report a problem…*, which puts your version, system and log together for you. Read the [known issues](https://github.com/BrightRaider/BrightRaider/issues/74) first.

> This is a solo hobby project maintained in my free time. I read everything, but response times vary — there is no support contract.

---

<a name="deutsch"></a>

<details>
<summary><strong>🇩🇪 Deutsche Version</strong></summary>

## BrightRaider

**Feinde im Dunkeln sehen. Kein Alt-Tab, keine Spieldateien verändert.**

BrightRaider ist ein kleines Windows-Tray-Tool, das Helligkeit, Kontrast und Digital Vibrance auf eine Taste legt — pro Spiel, angewendet, sobald dein Spiel vorne ist. Es funktioniert mit **jedem** PC-Spiel und kann mehr als Farben: FPS-Limit, G-SYNC / FreeSync, Sound, Fadenkreuz, Autorun. Weitere Werkzeuge kommen als **Module**, die du nur einschaltest, wenn du sie willst — Arc Raiders (Map Scanner, Autoscrapper, QuickSelect, QuickSave), Helldivers 2 (Vorschau), Rewind für Clips, Playtime und Encounters.

Eine EXE unter 7 MB, nichts zu installieren, sofort nach dem Start bereit. Für jede Tastatur — mit Numpad, ohne Numpad oder ganz selbst belegt.

**[⬇ Download](https://gitlab.com/BrightRaider/BrightRaider/-/releases/permalink/latest)** · **[🌐 Website](https://brightraider.gitlab.io/BrightRaider/)** · **[⭐ Pro + alle Module — 8,99 € einmalig](https://brightraider.lemonsqueezy.com/checkout/buy/bf871daf-c96e-44ae-92b1-59ca7c1556d3)**

### 🆕 Neu

**V1.7 — dein Ton, dein Controller, deine Zahlen:** Controller-Tasten gehen als Tasten, ChatMix stellt das Spiel gegen deinen Voice-Chat, das Spiel wird leiser, wenn jemand spricht, eine kleine Anzeige zeigt Bilder pro Sekunde und deine Grafikkarte, und die echte Helligkeit deines Monitors kann dem Spiel folgen. Encounters, ein neues Modul, beantwortet die Frage nach einem verdächtigen Tod. [Release Notes](https://gitlab.com/BrightRaider/BrightRaider/-/releases/v1.7.0) · [Changelog](docs/CHANGELOG_PUBLIC.txt)

**V1.6 — jedes Spiel:** Rewind hält die letzten Minuten deines Spiels für einen Clip auf einer Taste bereit, Playtime zeigt, wie lange du spielst, Helldivers 2 kommt als Vorschau, Night colours machen den Desktop abends wärmer, und jedes Spiel kann seine eigene Auflösung, Bildwiederholrate und ein randloses Fenster haben. Neue Module finden dich jetzt, und Module halten sich selbst aktuell. [Release Notes](https://gitlab.com/BrightRaider/BrightRaider/-/releases/v1.6.0)

**V1.5:** findet deine installierten Spiele, ein PC-Check für die Windows-Einstellungen, die im Spiel zählen, kein Standby und kein Sprachwechsel mitten im Spiel, und du siehst, welches Fenster dir das Spiel weggenommen hat. [Release Notes](https://gitlab.com/BrightRaider/BrightRaider/-/releases/v1.5.0)

### Warum BrightRaider?

NVIDIAs Spielfilter sind in vielen Spielen mit Anti-Cheat gesperrt. Das Monitor-Menü ist langsam und umständlich. Wer zum Einstellen Alt-Tab drückt, stirbt.

Die Anzeige- und Farbfunktionen arbeiten wie die Systemsteuerung von NVIDIA oder AMD und dein Monitor-Menü — über Windows und den Grafiktreiber, nichts im Spiel. Die optionalen Werkzeuge, die Tasten für dich drücken, sind eine andere Sache; siehe [Anti-Cheat](#anti-cheat-de).

> **VibranceGUI brauchst du nicht mehr.** BrightRaider schaltet Vibrance und FPS-Limit pro Spiel beim Alt-Tab um — alles, was VibranceGUI kann, an einem Ort.

### Funktionen

**Free — für jedes Spiel**
- **Helligkeit auf Taste** — Normal / Hell / Heller, sofort, auch im Vollbild.
- **Jedes Spiel sein eigenes** — Gamma / Kontrast / Vibrance / Farbton und FPS-Limit pro Spiel, aktiv, solange das Spiel vorne ist.
- **G-SYNC / FreeSync** nach Blur Busters, mit genauem Rückgängig · **HDR pro Spiel** · **andere Bildschirme abdunkeln**.
- **Windows-Taste im Spiel gesperrt** · **Maus bleibt auf dem Spielbildschirm** · **Mikrofon auf einer Taste**.
- **Deine Spiele finden** (Steam, Epic, GOG, Battle.net, Ubisoft, Riot) und ein **PC-Check** für die Windows-Einstellungen, die im Spiel zählen.
- Jede Taste frei belegbar, auch mit dem Controller, doppelt belegte Tasten werden gefunden · Assistent, Anleitung neben jeder Seite, Suche mit Strg+F · **Updates mit einem Klick** · deine Farbkalibrierung bleibt sicher.
- **Night colours** — abends wärmere Farben auf dem Desktop, nach der Sonne oder nach Uhrzeit; dein Spiel behält seine eigenen Farben. 📖 [Guide](docs/NightColours_Guide.md)
- **Auflösung, Bildwiederholrate und randloses Fenster pro Spiel** — gesetzt, wenn das Spiel startet, zurück, wenn es endet. 📖 [Guide](docs/PerGameDisplay_Guide.md)

**Pro — 5,99 € einmalig, für jedes Spiel** · **[Pro + alle Module](https://brightraider.lemonsqueezy.com/checkout/buy/bf871daf-c96e-44ae-92b1-59ca7c1556d3) (8,99 €)** bringt dazu jedes Modul — Arc Raiders, Rewind, Encounters, Helldivers 2 und alle späteren · schon Pro? **[Upgrade](https://brightraider.lemonsqueezy.com/checkout/buy/badff43f-c1cd-49d7-ae15-291c1c36cf2e)** für 2,99 € · Pro, gekauft vor V1.5, behält alle Module.
- **Auto-Helligkeit**, **Profil-Editor und Profile 4–9**.
- **Footstep Booster**, **nur das Spiel stumm** (tippen: stumm, halten: leiser), **Mitspieler stumm**, **Lautsprecher ↔ Headset** auf einer Taste.
- **ChatMix** und **leiser, wenn jemand spricht**, **Leistungsanzeige** (Bilder pro Sekunde, Grafikkarte), **echte Monitor-Helligkeit pro Spiel**.
- **Fadenkreuz** pro Spiel, **Autorun**, **Prozess-Optimierer**.

**Module** — einschalten im Assistenten oder unter *Modules*; sie laden sich selbst und aktualisieren sich selbst.
- **[Arc Raiders](docs/modules/arc-raiders/README.md)** — Map Scanner (M auf der Karte gedrückt halten: alle Evac-Timer farbig, Kartenzustand, Evac-Alarm), Autoscrapper, QuickSelect, QuickSave.
- **[Rewind](docs/modules/rewind/README.md#deutsch)** — die letzten Minuten deines Spiels als Clip auf Alt+F2, nur der Ton des Spiels; Clip-Liste zum Behalten, Schneiden und Kopieren für Discord. 📖 [Guide](docs/modules/rewind/Rewind_Guide.md)
- **[Playtime](docs/modules/playtime/README.md#deutsch)** (kostenlos) — wie lange du spielst, pro Spiel und Tag, privat auf deinem PC. 📖 [Guide](docs/modules/playtime/Playtime_Guide.md)
- **[Helldivers 2](docs/modules/helldivers-2/README.md#deutsch)** (Vorschau) — Stratageme auf einer eigenen Taste. 📖 [Guide](docs/modules/helldivers-2/Helldivers2_Guide.md)
- **[Encounters](docs/modules/encounters/README.md#deutsch)** (in Pro + alle Module) — nach einem verdächtigen Tod: Eine Taste sagt, ob du den Spieler schon getroffen hast, ob er gebannt ist und was sein öffentliches Steam-Profil sagt.

### Tasten und Profile (Standard)

Der Assistent fragt nach deiner Tastatur — mit Numpad, ohne Numpad oder französisch — und legt die Tasten passend an. Jede Taste lässt sich ändern. Standard mit Numpad:

| Taste | Aktion | |
|---|---|---|
| Numpad 1 / 2 / 3 | Profil Normal / Hell / Heller | Free |
| Numpad 4–9 | Profile 4–9 | Pro |
| Numpad . | Alle BrightRaider-Tasten an / aus | Free |
| Numpad 0 | Spiel stumm (halten: leiser) | Pro |
| Numpad Enter | Nächstes Audiogerät | Pro |
| Numpad + | Fadenkreuz an / aus | Pro |
| Feststelltaste | Autorun | Pro |
| Alt+F2 · Alt+F3 | Clip speichern · Moment markieren | Rewind |

Die Tasten des Arc-Moduls stehen [beim Modul](docs/modules/arc-raiders/README.md).

### Loslegen

1. **[Herunterladen](https://gitlab.com/BrightRaider/BrightRaider/-/releases/permalink/latest)**, `BrightRaider.exe` starten — keine Installation. Auch auf [GitHub](https://github.com/BrightRaider/BrightRaider/releases/latest).
2. Der Assistent führt durch alles: Tastatur, Helligkeit, deine Spiele, FPS, Sound, Fadenkreuz, Meldungen, Module.
3. **Pro:** Schlüssel kaufen — **[Pro + alle Module (8,99 €)](https://brightraider.lemonsqueezy.com/checkout/buy/bf871daf-c96e-44ae-92b1-59ca7c1556d3)** oder **[Pro (5,99 €)](https://brightraider.lemonsqueezy.com/checkout/buy/dbe250fc-e9da-41fc-9bef-d9a66665931d)** — dann *Settings → App & License → Activate Pro license…*. Kein Abo; Internet einmal zur Aktivierung.

Von einer älteren Version? Erst die alte im Tray beenden (Rechtsklick → **Exit**), dann die neue `BrightRaider.exe` starten — Einstellungen, Profile, Tasten und Pro-Schlüssel werden übernommen. Ein Schlüssel ist für einen PC: Wechselst du den Rechner, gib ihn auf dem alten zuerst frei (*App & License → Deactivate on this PC*). Beim ersten Start fragt Windows einmal nach Adminrechten, für den vollen Helligkeitsbereich; ganz wirkt er nach einem Windows-Neustart. „Der Computer wurde durch Windows geschützt“? Das zeigt SmartScreen bei Programmen ohne gekauftes Zertifikat: **Weitere Informationen → Trotzdem ausführen**. Virenscanner-Warnung? Ein bekannter Fehlalarm — geprüft von Microsoft und VirusTotal: **[Sicherheit](docs/Safety.md#deutsch)**.

<a name="anti-cheat-de"></a>

### Anti-Cheat

BrightRaider verändert **keine** Spieldateien und keinen Spielspeicher, injiziert nichts ins Spiel und liest keine Spieldaten. Helligkeit, Farben, FPS-Limit und HDR laufen über Windows und den Grafiktreiber — kein bekanntes Risiko. Das Fadenkreuz ist ein durchklickbares Fenster obendrauf (niedrig; in Counter-Strike aus lassen, Liga-Regeln prüfen). Werkzeuge, die Tasten drücken (Autorun, QuickSelect, QuickSave, Autoscrapper, das Rauszoomen des Map Scanners, die Stratagem-Tasten), sind optional und haben jedes seinen Schalter — bei Verhaltens-Anti-Cheat auf eigenes Risiko. Alles im Detail: **[Anti-Cheat-Sicherheit](docs/Safety.md#deutsch)**.

### FAQ

**Funktioniert es mit anderen Spielen?** Ja — BrightRaider ändert die Anzeige, nicht das Spiel.

**Brauche ich Pro?** Nein. Free deckt ab, was die meisten brauchen: Profile auf Taste, Farben und FPS-Limit pro Spiel, G-SYNC / FreeSync. Pro bringt Sound, Fadenkreuz, Auto-Helligkeit, Leistungsanzeige und Autorun; *Pro + alle Module* dazu jedes Modul.

**Fadenkreuz oder Map Scanner sind nicht zu sehen.** Stell das Spiel auf **randloses Fenster** — über exklusivem Vollbild zeichnet Windows nichts.

**Ich spiele mit Controller.** Die Anzeige braucht keine Taste: Profile, Farben, FPS-Limit und HDR schalten von selbst um. Jedes Tastenfeld nimmt auch eine Controller-Taste, allein oder mit gehaltenem Select, LB, RB oder Start; dein Spiel sieht sie ebenfalls, nimm also eine freie. Gelesen werden Xbox-Controller und alle, die Windows als solche zeigt; bei einem PlayStation-Controller sorgen Steam Input oder DS4Windows dafür. Keine übrig? **Steam Input**, **DS4Windows** oder **reWASD** können stattdessen eine Tastaturtaste senden.

📘 [Handbuch](docs/Manual.md#deutsch) · 🛡️ [Sicherheit](docs/Safety.md#deutsch) · 🐞 [Fehler melden](https://github.com/BrightRaider/BrightRaider/issues/new/choose) · [Bekannte Probleme](https://github.com/BrightRaider/BrightRaider/issues/74)

</details>

---

Made for gamers — born in the Arc Raiders community.
