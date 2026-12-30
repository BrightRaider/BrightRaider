Your controller, your voice chat and your numbers. Settings, profiles, keys and your license carry over, no re-activation needed.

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

It works with Xbox controllers and every other one that Windows shows as an Xbox controller. For a PlayStation controller, Steam Input or DS4Windows does that.

## Sound (Pro)

- **ChatMix**: two keys, ten steps each way. More chat turns the game down, more game turns the voices down. Nothing gets louder than you set it. The mouse wheel works as a key too.
- **Game quieter while someone talks**: a teammate speaks, the game fades down to the level you choose and is back right after the sentence. Your own voice doesn't count.

Both are on the *Audio* page and end with the game.

<img src="https://raw.githubusercontent.com/BrightRaider/BrightRaider/main/assets/screenshots/v1.7/settings-audio.png" alt="Audio page with ChatMix and Game quieter while someone talks" width="760">

## Performance display (Pro)

Frames per second, how busy your graphics card is and its temperature, small in a corner of the game. One key shows or hides it, and every game remembers. It's off until you want it. Like any overlay it can cost G-SYNC while it shows.

<img src="https://raw.githubusercontent.com/BrightRaider/BrightRaider/main/assets/screenshots/v1.7/settings-performance.png" alt="Performance page with the performance display" width="760">

## The monitor's own brightness per game (Pro)

Under *Games & FPS → The monitor's own settings*. This moves the real backlight and contrast, as the buttons on your monitor would. It's set when the game starts and back to yours when it ends. If you turn it yourself in between, your value stays. Your monitor has to support DDC/CI, most do.

## Encounters (Pro + All Modules)

You die and something feels off. Press your key on the player's Steam profile or on their name, and you see whether you've met them before, whether they're banned and what their public profile says. *Looks legit* is an answer too.

- A watchlist of everyone you met, with your note, a screenshot and the Rewind clip if Rewind was recording.
- You're told when someone from your list gets banned.
- Everything stays on your PC. Nothing is posted unless you click it.

<img src="https://raw.githubusercontent.com/BrightRaider/BrightRaider/main/assets/screenshots/v1.7/settings-encounters.png" alt="Encounters page" width="760">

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

From V1.7:

- **Pro**, every Pro tool of the app: €5.99 once (unchanged)
- **Pro + All Modules**, the app and every module, future ones included: €8.99 once
- **Upgrade: All Modules** for Pro owners: €2.99 once

When the package started in V1.5 it held one module, Arc Raiders. Since then Rewind, Helldivers 2 and Encounters have joined it, and that is what the extra euro is for. Pro alone stays the same.

If you already have Pro + All Modules, or Pro from before V1.5, every module is yours. You don't need to do anything.

Prices only go up in big steps and never down. The next step comes with V2.0.

🥚 **One more thing:** V1.7 hides a secret in the settings. The first three to find it get Pro + All Modules.

---

Download `BrightRaider.exe` and start it, or update from the tray menu. It isn't code-signed, so SmartScreen may warn you: choose *More info → Run anyway*.

All releases are also on GitLab: [brightraider.gitlab.io/BrightRaider](https://brightraider.gitlab.io/BrightRaider/)

**🛡️ Checked by Microsoft.** I submitted `BrightRaider.exe` and every module file of this build to Microsoft for analysis, and all of them came back clean. Their verdict on `BrightRaider.exe`: *"the submitted files do not meet our criteria for malware or potentially unwanted applications."* If Defender still flags it, update it once: **Windows Security → Virus & threat protection → Protection updates → Check for updates**.

**VirusTotal** (25 and 26 December 2026): Microsoft doesn't flag any of the files. A few heuristic scanners flag some:

- `BrightRaider.exe`: [3 of 70 engines](https://www.virustotal.com/gui/file/dcbe8d880b072b63164576eeaea79bb25a2914d9430e58b144e362bf38072318) (Webroot, APEX and Trellix ENS)
- `arc_raiders.dll`: [3 of 69 engines](https://www.virustotal.com/gui/file/0d6bd7de38c354c4c789b42b8961b11ebb0bfb64a9e56cce5166d03728258772) (Bkav, CrowdStrike and Cynet)
- `encounters.dll`: [1 of 69 engines](https://www.virustotal.com/gui/file/3e8969ddfc59238e2467c5c51088b327126410586a3c6a44ad7faf2c15cbf8d9) (Bkav)
- `rewind.dll`: [0 of 70 engines](https://www.virustotal.com/gui/file/867b5ed6f79df692dac6730ba59cad3601e86cbad5152aab6f929178cbf703b2)
- `br-replay-worker.exe`: [1 of 69 engines](https://www.virustotal.com/gui/file/6797b42bd3e72c98f0d9e39b87c325800f2fd93990f2b1ed5b1d22da51eaff5d) (CrowdStrike), Rewind's recorder
- `playtime.dll`: [1 of 70 engines](https://www.virustotal.com/gui/file/3576091df662c45a7c668f0d3da720c0c27e685d26d9d70566664fd0f4d742f3) (Bkav)
- `helldivers_2.dll`: [1 of 65 engines](https://www.virustotal.com/gui/file/429b27e9b9e835b1ea2646ee874ff7d096ef07ab8208726c61c3d7a8aac1f4d4) (Cynet)

SHA-256 `BrightRaider.exe`: `DCBE8D880B072B63164576EEAEA79BB25A2914D9430E58B144E362BF38072318`
SHA-256 `arc_raiders.dll`: `0D6BD7DE38C354C4C789B42B8961B11EBB0BFB64A9E56CCE5166D03728258772`
SHA-256 `encounters.dll`: `3E8969DDFC59238E2467C5C51088B327126410586A3C6A44AD7FAF2C15CBF8D9`
SHA-256 `rewind.dll`: `867B5ED6F79DF692DAC6730BA59CAD3601E86CBAD5152AAB6F929178CBF703B2`
SHA-256 `br-replay-worker.exe`: `6797B42BD3E72C98F0D9E39B87C325800F2FD93990F2B1ED5B1D22DA51EAFF5D`
SHA-256 `playtime.dll`: `3576091DF662C45A7C668F0D3DA720C0C27E685D26D9D70566664FD0F4D742F3`
SHA-256 `helldivers_2.dll`: `429B27E9B9E835B1EA2646EE874FF7D096EF07AB8208726C61C3D7A8AAC1F4D4`
