# BrightRaider V1.5 — Your PC, ready to play.

V1.4 made BrightRaider light again. **V1.5 looks at the rest of your PC**: it finds your games, checks the Windows settings that change how they play and sound, and keeps Windows out of your way while you play.

✅ **Everything carries over** — settings, profiles, keys and your license. No re-activation.

## 🆕 What's new

| | |
|---|---|
| 🔎 **Find my games** — Steam, Epic, GOG, Battle.net, Ubisoft and Riot, in every game list (#87, thanks @sabala) | ⚡ Free |
| 🩺 **PC check** — Windows settings that matter for games, one click to set, one to put back | ⚡ Free |
| 🌙 **No standby mid-game** — the screen saver and sleep wait while a game is in front | ⚡ Free |
| ⌨ **No language switch mid-game** — Alt+Shift stays yours while you play | ⚡ Free |
| 👀 **Who took your game away?** — a window that jumps over your game is named | ⚡ Free |
| 🔇 **Started muted?** — a short note when your game comes up without sound | ⚡ Free |
| 📺 **Hz check** — told when your screen runs below the refresh rate it can do | 🔓 Pro |
| 🎮 **Arc Raiders module updated** — ready for Arc's update 2.6.0, Cold Snap on the map, the items of the latest patch | 🔓 Pro + All Modules |

## 🔎 Find my games

Adding a game used to mean starting it first. Now BrightRaider can look for the games you have installed — in Steam, Epic, GOG, Battle.net, Ubisoft and Riot — and every place that picks a game shows them at the top: *Games & FPS*, the setup, every list. It only asks once, and only looks after you say yes: it reads the game libraries on your PC, **nothing is sent anywhere**. New games are found again at every start. Running programs are still listed below, and *Pick .exe from disk…* is still there.

## 🩺 PC check

*App & License → PC check* shows the Windows settings that change how your games play or sound — each with how it stands now and what it does:

- **Calls turn the game down** — Windows turns your game down during a Discord or Teams call (by 80 % unless you changed it). One click sets it to *Do nothing*.
- **Enhance pointer precision** — fast movements go further than slow ones. Games with raw input ignore it; menus and many other games don't.
- **Game Bar background recording** — keeps your video encoder busy all the time.
- **Xbox button opens Game Bar** — a controller press pops an overlay over your game.
- **Game Mode** — holds back updates and background work while you play.
- **Resizable BAR** and the **graphics card slot** — whether the processor reaches all of the graphics memory at once, and whether the card uses every PCIe lane it can (x8 instead of x16 often means the wrong slot). Set in the BIOS or by the slot, so only shown.
- **GPU scheduling**, **Windows Update active hours** and **Do not disturb while playing** — shown with Windows' own page to change them.

*Set it* changes one setting; *Put it back* restores exactly what was there, as long as nobody changed it since. Nothing is sold as a speed-up here — only settings with a real, known effect.

## 🎮 In your games

- **No standby mid-game** — a long cutscene or a controller-only game no longer lets the screen saver or sleep kick in.
- **No language switch mid-game** — with *Block the language switch in games* (*All keys*), Alt+Shift and Ctrl+Shift no longer switch your keyboard layout while a game is in front. Back to normal the moment you leave it.
- **Who took your game away?** — when another window jumps in front of your game without you pressing anything (a launcher, an updater, a chat), a short note names it.
- **Started muted?** — Windows remembers when you muted a game last time. If it comes back silent and no mute icon shows it, a short note tells you how to bring the sound back. Free too.
- **Hz check** (Pro) — once per game start: if your screen runs below the refresh rate it offers (a driver update or a new cable can reset it), you're told. Nothing is changed.
- **Snipping tool** — taking a screenshot with Win+Shift+S no longer dims your other screen.
- **Screen unplugged** — if the screen chosen for your profiles is gone (unplugged, or Windows renumbered your screens after a driver update), your profiles now go to all screens instead of silently doing nothing.

## 🎮 Modules

- **Switched on from the start** — the setup now offers the Arc Raiders module switched on; switch it off if you don't play it.
- **Arc Raiders module updated** — knows the five trinkets of the latest patch (Dead Flowers, Fancy Plate, Mask Fragment, Railway Lantern, Rock Salt) and recognises more tiles of a real stash.
- **Ready for Arc's update 2.6.0** — the Autoscrapper scrolls through your stash again (#104, thanks @mtterry). On V1.4 this module update comes on its own already: the tray offers *Install Arc Raiders …*.
- **Cold Snap** — the Map Scanner recognises the new map condition and shows its name.

## 🔧 Fixed

- **Keys work with *Switch automatically* off** — QuickSelect, QuickSave, the Map Scanner and Autoscrapper keys, the Footstep Booster and per-game Autorun all follow the game again (#95, thanks @Josh987X).
- **The Autoscrapper is more careful with your items** — every tile is read once more right before it is touched, items you marked with the eye stay, a stack whose count can't be read stays, and a page with things to scrap and to sell is done one after the other. Esc or leaving the game stops the reading too, and rules you change in the review count from the next press. It also works with the game on your second screen.
- **Off is off** — with BrightRaider switched off, an Alt-Tab no longer brings colours or the FPS limit back, and the cursor lock and the key guards end with it.
- **Footstep Booster** — finds a game whose sound starts late or moves to another device, and a crash no longer leaves the game quieter.
- **Keys** — Autorun on F stays on F, a key held through an Alt-Tab no longer eats the next press, a quick second press no longer counts as a long one, and the same key with different modifiers works for two things.
- **Setup and settings** — the setup shows your own keys and clicking through it changes nothing, *Reset* on a module page keeps the module on with its own defaults, *Reset all* covers every profile and game, and text fields take spaces again.
- **Auto-Brightness** — the ranges are set up on the screen your game is on and spread over the profiles you use, and ranges that touch now give the right profile.
- **Colours and the driver** — colours go back on the right screen after you pick another one, *Undo* of the G-SYNC / FreeSync setup says so when the driver didn't answer, and a screen plugged in while BrightRaider runs gets its colours back. AMD: profiles land after a switch.
- **Map Scanner** — the timers no longer run late during a long raid, the cursor is back where it was after a scan, and Blue Gate's Warehouse no longer shows a few seconds off when a hatch icon sits on its timer.
- **HDR and dimming** — HDR you switch by hand stays as you set it until the game ends, and screens you dim get your profile back afterwards.
- **Settings** — *Apply* no longer undoes what you changed from the tray, and finishing the Auto-Brightness setup keeps your other edits waiting for OK or Cancel.
- **Mouse buttons** — Mouse 4 or 5 bound in BrightRaider no longer sends your browser back.
- **Switching games** — going straight from one game to another lets go of the first one properly.
- **Tidier settings** — *App & License* and *Audio* fit without scrolling: the PC check folds open with one click, and the voice chat apps for *Mute teammates* are under *Audio → Advanced*.
- **No language choice for now** — the settings offered German without having it; BrightRaider is in English until the German texts are done.
- **Starting it twice** — with an older version still running you're told how to exit it; the same version opens its settings.

## 💶 Pro and modules

<!-- RC ONLY (user 28.10.: prices in the RC only "from the stable"). At the stable release, replace the next line with: From V1.5 there are two ways to get Pro: -->
**This test version doesn't change the shop yet:** until V1.5 is released, Pro costs €5.49 and includes every module for good. With the release there will be two ways to get Pro:

| | |
|---|---|
| **Pro** — every Pro tool of the app | **€5.99** once |
| **Pro + All Modules** — the app and every module, the ones that come later included | **€7.99** once |
| **Upgrade: All Modules** — for Pro owners | **€2.99** once |

**Already have Pro?** You keep everything, every module included — Arc Raiders now and every module after it. Nothing to do.

Prices only go up with big steps, and never down: the next one comes with Helldivers 2 in V1.6. If you buy now, you get everything that comes later at today's price.

<!-- STABLE ONLY (ADR 0030). At the stable release, put this line here, uncommented:
🥚 **One more thing:** V1.5 hides a secret in the settings. The first three to find it get Pro + All Modules.
-->

---

**Download `BrightRaider.exe` and double-click it** — or, with V1.4, take it from the tray: *Update*. Unsigned single EXE — if SmartScreen flags it, choose **More info → Run anyway** (known false positive).

**Also on GitLab:** every release is on [brightraider.gitlab.io/BrightRaider](https://brightraider.gitlab.io/BrightRaider/) too. From V1.5, updates, modules and the links in the app go there by themselves when GitHub can't be reached.

<!-- TODO at the RC: SHA-256 of BrightRaider.exe and arc_raiders.dll, VirusTotal and Microsoft results, as in V1.4. -->
