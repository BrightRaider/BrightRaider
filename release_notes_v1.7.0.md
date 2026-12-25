# BrightRaider V1.7

Your controller, your voice chat and your numbers. Settings, profiles, keys and your license carry over, no re-activation needed.

<!-- STABLE: 1.6 was never a stable release, so most players come from 1.5 and see both at once. -->
Coming from V1.5? You also get everything from [V1.6](https://github.com/BrightRaider/BrightRaider/releases/tag/v1.6.0): Rewind for clips, Playtime, Helldivers 2 as a preview, night colours, and resolution, refresh rate and a borderless window per game.

## What's new

| | |
|---|---|
| 🎮 **Controller buttons as keys**, for every tool | ⚡ Free |
| 🎧 **ChatMix** sets the game against your voice chat on two keys | 🔓 Pro |
| 🗣 **Game quieter while someone talks**, by itself | 🔓 Pro |
| 📊 **Performance display**: frames per second, graphics card load and temperature | 🔓 Pro |
| 🖥 **The monitor's own brightness and contrast per game** | 🔓 Pro |
| 👁 **Encounters**, a new module: who was that player? | 🔓 Pro + All Modules |
| **Arc Raiders module updated** | 🔓 Pro + All Modules |

## Controller buttons as keys (free)

Click any key field and press a button on your controller. A, B, X, Y, the D-pad, the triggers and the pressed sticks work alone or with Select, LB, RB or Start held. This goes for the modules too.

Your game sees the button as well, so pick one it doesn't use, or a combination like Select + D-pad up.

## Sound (Pro)

- **ChatMix**: two keys, ten steps each way. More chat turns the game down, more game turns the voices down. Nothing gets louder than you set it. The mouse wheel works as a key too.
- **Game quieter while someone talks**: a teammate speaks, the game fades down to the level you choose and is back right after the sentence. Your own voice doesn't count.

Both are on the *Audio* page and end with the game.

## Performance display (Pro)

Frames per second, how busy your graphics card is and its temperature, small in a corner of the game. One key shows or hides it, and every game remembers. It's off until you want it. Like any overlay it can cost G-SYNC while it shows.

## The monitor's own brightness per game (Pro)

Under *Games & FPS → The monitor's own settings*. This moves the real backlight and contrast, as the buttons on your monitor would. It's set when the game starts and back to yours when it ends. If you turn it yourself in between, your value stays. Your monitor has to support DDC/CI, most do.

## Encounters (Pro + All Modules)

You die and something feels off. Press your key on the player's Steam profile or on their name, and you see whether you've met them before, whether they're banned and what their public profile says. *Looks legit* is an answer too.

- A watchlist of everyone you met, with your note, a screenshot and the Rewind clip if Rewind was recording.
- You're told when someone from your list gets banned.
- Everything stays on your PC. Nothing is posted unless you click it.

[How it works](https://github.com/BrightRaider/BrightRaider/blob/main/docs/modules/encounters/README.md)

## Arc Raiders module (Pro + All Modules)

- **Autoscrapper**: scrolling back up it no longer passes an item it still has to take. Names you give to unrecognised items are saved before their pictures go. Scrap and Sell keys keep Ctrl, Alt and Shift.
- **Map Scanner**: an event's symbol alone no longer decides which map you're on, and a second press during a scan is ignored.

## Safer and steadier

- **Updates can go back**: if a new version crashes right after the update, the version you had comes back by itself.
- **After a crash** BrightRaider puts your screen and sound back and starts again.
- **Several screens**: vibrance and hue go back on each screen to what that screen had.
- **Sound**: a game or voice app turned down by BrightRaider gets its own level back, also after a crash.
- **Shutdown, standby, screens plugged in or out**: colours and sound follow.
- **Rewind** uses only as much memory as its page says, also with a long buffer and high quality, and saving a long clip no longer needs that memory a second time.
- **Playtime** starts without its small display in the game; switch it on if you want it. It counts a controller as playing. Clips saved by Rewind get their star in the day's view.

## Fixed

- Crosshair: the outlines no longer cut into the colour.
- Autorun lets go of every key it holds, whatever you change meanwhile.
- Output devices with a semicolon in their name are found again.
- Auto-Brightness stays inside a range you set and only blends in the gaps between them.
- Setup: a game you take off the list is gone.
- Autoscrapper: a stack whose count can't be read isn't touched, and the mouse button is let go whatever happens.
- Playtime: daily limits count right with several programs, and long names are shown in full.
- The rest is in the [changelog](https://github.com/BrightRaider/BrightRaider/blob/main/docs/CHANGELOG_PUBLIC.txt).

## Pro and modules

<!-- RC ONLY. At the stable release, replace the next line with: From V1.7: -->
The shop doesn't change with this test version. *Pro + All Modules* stays at €7.99 until V1.7 is released. After that:

- **Pro**, every Pro tool of the app: €5.99 once (unchanged)
- **Pro + All Modules**, the app and every module, future ones included: €8.99 once
- **Upgrade: All Modules** for Pro owners: €2.99 once

When the package started in V1.5 it held one module, Arc Raiders. Since then Rewind, Helldivers 2 and Encounters have joined it, and that is what the extra euro is for. Pro alone stays the same.

If you already have Pro + All Modules, or Pro from before V1.5, every module is yours. You don't need to do anything.

Prices only go up in big steps and never down. The next step comes with V2.0.

<!-- STABLE ONLY (ADR 0030, 0060): the one line about the hidden secret goes here. -->

---

Download `BrightRaider.exe` and start it, or update from the tray menu. It isn't code-signed, so SmartScreen may warn you: choose *More info → Run anyway*.

All releases are also on GitLab: [brightraider.gitlab.io/BrightRaider](https://brightraider.gitlab.io/BrightRaider/)

<!-- TODO at the release: SHA-256 of BrightRaider.exe and of every module file, VirusTotal and Microsoft results. -->
