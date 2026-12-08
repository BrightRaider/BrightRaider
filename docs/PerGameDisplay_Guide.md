# BrightRaider — Resolution, Refresh Rate and Borderless Window per Game

Every game can have **its own resolution and refresh rate**, and a game that runs in a window can be shown **borderless**, filling the screen. BrightRaider sets it when the game comes up and puts your desktop back when it ends.

All of this is free.

<img src="../assets/screenshots/v1.6/settings-games-fps.png" alt="Games & FPS with a game's resolution, refresh rate and borderless window" width="780">

---

## How It Works

1. You pick a resolution and a refresh rate for a game on *Games & FPS*.
2. The game comes to the front for the first time. BrightRaider switches your screen to that mode, once. Alt-Tab doesn't switch it back and forth, so the screen doesn't go black each time.
3. The game ends. Your desktop's own mode comes back.
4. BrightRaider keeps a note of every change. If BrightRaider exits or the PC crashes in between, the next start puts your desktop mode back. Windows itself never stores the game's mode.

The borderless window works on the game's window only:

1. The game runs in *windowed* mode (set in the game).
2. It comes to the front. BrightRaider takes the frame and title bar away and stretches the window over the whole screen.
3. To the game it is still a window, so Alt-Tab is instant and overlays such as BrightRaider's crosshair stay on top.

---

## Requirements

- BrightRaider V1.6 or later
- The game added on *Games & FPS* (*+ Add game*, or *Find my games*)
- **Switch automatically** on (on by default), so BrightRaider knows when the game is in front
- For the borderless window: the game set to *windowed* in its own settings

---

## Setup — Step by Step

1. Right-click the tray icon → **Settings… → Games & FPS**.
2. Pick your game in the list on the left.
3. Under **Resolution** and **Refresh rate**, choose the game's mode. The lists show only what your screen offers.
4. For a windowed game, switch **Borderless window** on.
5. Click **OK** and start the game.

To undo it, set **Resolution** and **Refresh rate** back to *Same as the desktop*, or switch **Borderless window** off.

---

## All Settings Explained

| Setting | Default | What it does |
|---|---|---|
| Resolution | Same as the desktop | The game's own resolution, set when it first comes to the front |
| Refresh rate | Same as the desktop | The game's own refresh rate |
| Borderless window | off | Takes the frame off a windowed game and fills the screen |

---

## Tips & Troubleshooting

**Q: The game looks stretched, or has black bars.**
A: That is your graphics driver's choice when the resolution is lower than the screen's. Set *scaling* in the NVIDIA Control Panel, AMD Software or Intel's control panel: full screen (stretched), aspect ratio (bars) or no scaling.

**Q: The resolution changed, but the game still renders at its old size.**
A: Some games in borderless mode, League of Legends for example, keep the size set in the game. Set the resolution inside the game as well.

**Q: My mode wasn't set.**
A: If the screen doesn't accept a mode, BrightRaider doesn't force it and tells you instead. Pick another one from the list.

**Q: The borderless window doesn't fill the screen.**
A: Check that the game runs in *windowed* mode. Exclusive fullscreen is the game's own mode, and BrightRaider leaves it alone. Small windows such as a launcher or a login are left alone on purpose.

**Q: After the mode change the game window reaches onto my second screen.**
A: BrightRaider fits a borderless game's window to the new size after the change. If a game moves its window back, switch **Borderless window** on for it.

**Q: Does Rewind still record after the mode change?**
A: Yes. Rewind keeps recording across the change; the clip stays one playable video.

**Q: Does this touch the game?**
A: No. Only your screen's mode and the game's window change. Nothing inside the game is read or changed.

---

*BrightRaider — See in the Dark.*
*https://github.com/BrightRaider/BrightRaider*
