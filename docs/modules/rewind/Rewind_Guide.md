# BrightRaider — Rewind Guide

**Rewind** keeps the last minutes of your game ready. When something happens that you want to keep, press **Alt+F2** and those minutes are a clip. You never have to start a recording first.

Rewind is a module of BrightRaider and part of **Pro + All Modules**. The module's overview is on [its page](README.md).

<img src="../../../assets/screenshots/v1.6/settings-rewind.png" alt="Rewind's page in the settings" width="780">

---

## How It Works

1. A game comes to the front. Rewind starts recording into a buffer that holds the last minutes (2 by default).
2. Your graphics card's video encoder does the work. That is a separate part of the chip, so your game keeps its frame rate.
3. The buffer only ever holds the last minutes. Older seconds drop out, nothing is written to disk yet.
4. You press **Alt+F2**. Rewind records 5 more seconds (the best part often comes a moment later) and then writes the clip to `Videos\Rewind`.
5. A short tick confirms the key, a chime tells you the clip is saved. Nothing is drawn over your game.
6. Back on the desktop, the buffer waits. Nothing is recorded outside your games.

The clip is a normal MP4. The newest one is on the clipboard right away, so **Ctrl+V** in Discord posts it.

---

## Requirements

- **Pro + All Modules**, the **Upgrade: All Modules**, or a Pro key bought before V1.5
- BrightRaider V1.6 or later
- A graphics card with a video encoder (NVIDIA, AMD or Intel). Without one, Rewind falls back to Windows' software encoder, which costs CPU time.

---

## Setup — Step by Step

1. Switch Rewind on in the setup, or right-click the tray icon → **Settings… → Modules → Rewind** and switch it on at the top right.
2. Leave **Best settings for this PC** on. The first time no game is in front, Rewind measures your graphics card and monitor once and picks format, frame rate and quality. The status line under the switch shows what it picked and why. After a new graphics card or monitor it measures again.
3. Pick how much to keep under **Keep the last**: 30 seconds up to 15 minutes. The line at the bottom of the card shows how much memory that takes.
4. Choose the sound under **Sound**. The game is on by default. Your microphone, Discord and TeamSpeak can be added.
5. Start a game and play for a moment. The page now says *Recording the last …*.
6. Press **Alt+F2**. You hear a tick, then a chime when the clip is saved.
7. Click **Clips…** on Rewind's page to watch it.

---

## The Keys

| Key | Default | What it does |
|---|---|---|
| Save clip | **Alt+F2** | Saves what the buffer holds |
| Marker | **Alt+F3** | Marks this moment (for the recap, and the count in the file name) |
| Save a short clip | none | Saves only the last 15, 30 or 60 seconds (under *More*) |
| Screenshot | none | The game window in full resolution as PNG (under *More*) |

You can change every key on Rewind's page or under **All keys**. A key can also be a mouse side button.

---

## The Clip List

**Clips…** on Rewind's page opens the list of your clips, newest first, each with a picture, its name, length and size.

- **Name**: click it to rename the clip. Enter keeps the new name, Esc the old one.
- **Keep? / ★ Kept**: a kept clip is never deleted by the clean-up.
- **Cut**: enter a start and an end second, then click **Cut**. The new file is made without re-encoding, so nothing is lost, and every sound track stays.
- **Play**: opens the clip in your video player.
- **Discord**: makes a copy small enough for your upload limit (10 MB by default) from the last 30 seconds and puts it on the clipboard.
- **Copy**: puts the clip itself on the clipboard.
- **Delete**: asks *Sure?* first.
- **Session recap**: one video of every moment you marked in the last 12 hours, a few seconds before and after each.

---

## All Settings Explained

### On the page

| Setting | Default | What it does |
|---|---|---|
| Keep recording after the key | 5 seconds | No, 3, 5 or 10 seconds after the press |
| Keep the last | 2 minutes | 30 seconds, 1, 2, 5, 10 or 15 minutes |
| Best settings for this PC | on | Format, frame rate and quality from the measurement |
| Resolution | As the game | With the measurement off: 1440p, 1080p or 720p instead |
| Format | from the measurement | AV1 (sharpest), HEVC, or H.264 (plays everywhere) |
| Frame rate | from the measurement | 30 to 240 FPS |
| Quality by | Constant quality | Constant quality gives every frame what it needs; a bitrate keeps the size steady |
| Sound | the game | The game, your microphone, Discord, TeamSpeak |

### Under *More*

| Setting | Default | What it does |
|---|---|---|
| Copy each new clip | on | Ctrl+V pastes the newest clip into a chat |
| Sounds | on | A tick when a key is taken, a chime when the clip is saved |
| Notes on the desktop | on | Short notes on the desktop; in a game the sounds tell you instead |
| Only while a game is in front | on | On the desktop nothing is recorded and the buffer waits |
| Record Spotify too | off | Spotify on a track of its own |
| Volumes | 100 % | Game, microphone and voice chat, up to 300 % |
| Per game | none | A game that is not recorded at all, or gets its own buffer length |
| Record | The game window | Or the whole monitor |
| Mouse pointer in the picture | on | Where the game shows it: menus, map, inventory |
| Discord copy | 10 MB, last 30 seconds | Upload limit 10, 50 or 500 MB; length 15, 30 or 60 seconds |
| Clips folder | `Videos\Rewind` | Any folder |
| Sub-folders | Game \ Date | Game, Date, or none |
| Buffer in | RAM when there is enough | RAM, or temp files on disk |
| Marker count in the file name | on | "[2 markers]" at the end of the name |
| Delete old clips | on, 50 GB, 30 days | Oldest first; kept clips always stay |

---

## Tips & Troubleshooting

**Q: I pressed the key and nothing happened.**
A: Rewind records only while a game is in front, so right after BrightRaider starts there is nothing to save yet (the key then says *Rewind starts recording with your first game*). Check that the module is on and that your key isn't taken by something else (**All keys** shows double bindings).

**Q: The clip has no sound from my friends.**
A: Discord and TeamSpeak are off by default. Switch them on under **Sound**. Each one goes on its own track: VLC plays them under *Audio > Audio track*, a video editor shows them as separate tracks. Players such as Discord or a browser play the first track, which is your game.

**Q: Windows' own player or the Discord copy can't open my clip.**
A: AV1 and HEVC clips play in Discord, Chrome, Firefox and VLC. Windows' own player and the *Discord* button need Windows' free *AV1 Video Extension* or *HEVC Video Extensions* from the Microsoft Store. Or set **Format** to H.264.

**Q: My game stutters while Rewind runs.**
A: That is rare, because the encoder is a separate part of the graphics card. Lower **Frame rate**, or set **Encoder preset** under *More → Recording* to *Fastest*. A shorter buffer saves memory.

**Q: Rewind uses a lot of memory.**
A: The buffer sits in RAM when there is enough. **Keep the last** and the quality decide how much; the page shows it. Set **Buffer in** to *Temp files on disk* to keep it out of RAM.

**Q: Can Rewind record the desktop too?**
A: Switch off **Only while a game is in front** under *More*. By default it stays off the desktop on purpose, so nothing private ends up in a clip.

**Q: Are my clips uploaded anywhere?**
A: No. Everything stays on your PC. Only you decide to post a clip.

---

## What It Doesn't Do

- No HDR: clips are in standard range, as Windows hands out the screen.
- No permanent recording, only the buffer.
- Nothing over your game: a pop-up in the game would switch G-SYNC off.

---

*BrightRaider — See in the Dark.*
*https://github.com/BrightRaider/BrightRaider*
