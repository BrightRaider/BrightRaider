# BrightRaider V1.6

Three new modules, resolution and refresh rate per game, and night colours that leave your games alone. Settings, profiles, keys and your license carry over, no re-activation needed.

## What's new

| | |
|---|---|
| 🎬 **Rewind** saves the last minutes of your game as a clip | 🔓 Pro + All Modules |
| ⏱ **Playtime** shows how long you play, per game and per day, and stays on your PC | ⚡ Free |
| 🪖 **Helldivers 2** (preview) puts stratagems on your own keys | 🔓 Pro + All Modules |
| 🌙 **Night colours** make the desktop warmer in the evening, games keep their own colours | ⚡ Free |
| **Resolution and refresh rate per game** | ⚡ Free |
| **Borderless window per game** | ⚡ Free |
| **PC check** now looks at Above 4G Decoding and Resizable BAR | ⚡ Free |
| **New modules** show up in the app by themselves and keep themselves up to date | ⚡ Free |
| **Arc Raiders module updated**: Ceasefire and Snowblind from game update 2.9.0 on the map | 🔓 Pro + All Modules |

## Modules

When a new module comes out, BrightRaider shows it to you once, the next time no game is in front: what it does, which tools it has and whether it's free. Turn on what you want and it's ready a few seconds later, without a restart. You can change this any time under *Modules*. A new module no longer needs a new BrightRaider.

Modules also update themselves now. A new version is downloaded in the background and used from the next start, never while you play, and you get a short note afterwards. If you'd rather decide yourself, turn off *App & License → Advanced → Modules update by themselves* and the tray offers each update like before. BrightRaider itself still only updates when you click.

### Rewind (Pro + All Modules)

Alt+F2 saves the last minutes as a clip. The buffer can be anything from 30 seconds to 15 minutes and is recorded by your graphics card while you play. *Best settings for this PC* picks format, frame rate and quality for your hardware.

- Only the game is recorded, with its own sound only. No Discord pings, no Windows sounds. Microphone and voice chat can go on separate tracks if you want them.
- Alt+F3 marks a moment. A recap puts all marked moments of the evening into one video.
- In the clip list you can keep, rename and trim clips without losing quality, or copy a smaller version for Discord. The newest clip is already on the clipboard, so Ctrl+V in Discord just works.
- Per game you can skip recording or keep a longer buffer.

Clips are saved to *Videos\Rewind* and stay on your PC. Old clips are removed by size and age, starred ones are kept.

### Playtime (free)

Counts how long you play, per game and per day, with an overview of your week.

- Only games are counted, no window titles, and nothing leaves your PC. Anything beyond that you have to turn on yourself.
- Counting stops when you're away from the PC. Launchers and lobbies don't count.
- A small timer in a corner of the game shows today's time. You can turn it off.
- Optional: a break reminder after long sessions and daily limits, separate for weekdays and weekends. Both are off until you turn them on.

### Helldivers 2 (preview, Pro + All Modules)

Put stratagems on F keys or mouse buttons. One press opens the list, enters the code and closes it again. Reinforce, resupply, strikes and support weapons are all there. It's a preview and off by default. I'm still tuning it with players, so feedback helps a lot.

## In your games

- **Resolution and refresh rate per game** in *Games & FPS*. They are set once when the game first comes to the front, so Alt-Tab doesn't black out the screen, and your desktop mode is back when the game closes. Whether a lower resolution is stretched or gets black bars is up to your graphics driver. Windows doesn't save the change, so after a crash or restart everything is as before.
- **Borderless window per game**: set the game to windowed and turn on *Borderless window*. BrightRaider removes the frame and fills the screen, so Alt-Tab is instant and overlays like the crosshair stay on top. Only the window changes, nothing in the game.
- **PC check** now also shows Above 4G Decoding. If your graphics card supports Resizable BAR (GeForce RTX 30 or newer, Radeon RX 6000 or newer, Intel Arc) and it's off, BrightRaider tells you once and puts a red dot on the PC check until it's on. Some games run faster with it. Both are switched on in the BIOS.

## Night colours (free)

Under *Colour profiles → Night colours*. In the evening the desktop gets warmer, but games keep their own colours, so nothing turns orange in the middle of a raid. Back on the desktop, the warm colours return right away.

- Follows sunset and sunrise for a city near you (or your coordinates). It's calculated on your PC, nothing goes online. Fixed times work too.
- The change fades in and out over half an hour, from 6500 K down to the warmth you pick.
- A pause key switches to neutral for an hour, for photo editing or a film. It's also in the tray.
- If Windows Night light or another tool changes your colours as well, BrightRaider tells you. Two programs doing this at once is what made colours "jump back".

Night colours replace the warm-colour program you may be using now:

- Windows Night light
- f.lux
- Iris
- CareUEyes
- SunsetScreen
- LightBulb
- Gammy

Not available on HDR screens, because Windows doesn't give them a colour curve.

## Guides

Step by step, every setting, and what to do if something doesn't work:

- [Rewind](https://github.com/BrightRaider/BrightRaider/blob/main/docs/modules/rewind/Rewind_Guide.md)
- [Playtime](https://github.com/BrightRaider/BrightRaider/blob/main/docs/modules/playtime/Playtime_Guide.md)
- [Helldivers 2](https://github.com/BrightRaider/BrightRaider/blob/main/docs/modules/helldivers-2/Helldivers2_Guide.md)
- [Night colours](https://github.com/BrightRaider/BrightRaider/blob/main/docs/NightColours_Guide.md)
- [Resolution, refresh rate and borderless window per game](https://github.com/BrightRaider/BrightRaider/blob/main/docs/PerGameDisplay_Guide.md)

## Fixed

- The *Modules* page in the setup now fits four modules and more, one card each. Pointing at a tool shows what it does.

## Pro and modules

<!-- RC ONLY. At the stable release, replace the next line with: From V1.6: -->
The shop doesn't change with this test version. *Pro + All Modules* stays at €7.99 until V1.6 is released. After that:

- **Pro**, every Pro tool of the app: €5.99 once (unchanged)
- **Pro + All Modules**, the app and every module, future ones included: €8.99 once
- **Upgrade: All Modules** for Pro owners: €2.99 once

The package goes up by one euro because Rewind and Helldivers 2 are part of it now. Pro alone stays the same.

If you already have Pro + All Modules, or Pro from before V1.5, then Rewind, Helldivers 2 and every later module are yours. You don't need to do anything.

Prices only go up in big steps and never down. The next step comes with V2.0.

## Fair play

BrightRaider only touches your screen, your sound and your keys. In Helldivers 2 you play against the bugs, and a stratagem key enters exactly what you would press yourself. The borderless window only changes the window, nothing inside the game.

---

Download `BrightRaider.exe` and start it, or update from the tray menu. It isn't code-signed, so SmartScreen may warn you: choose *More info → Run anyway*.

All releases are also on GitLab: [brightraider.gitlab.io/BrightRaider](https://brightraider.gitlab.io/BrightRaider/)

<!-- TODO at the release: SHA-256 of BrightRaider.exe and of every module file, VirusTotal and Microsoft results. The RC block is in the v1.6.0 pre-release on GitHub. -->
