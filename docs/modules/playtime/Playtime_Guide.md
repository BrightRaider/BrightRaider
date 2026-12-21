# BrightRaider — Playtime Guide

**Playtime** counts how long you play, per game and per day, and shows your week at a glance. It is free, and everything stays on your PC.

Playtime is a module of BrightRaider. The module's overview is on [its page](README.md).

<img src="../../../assets/screenshots/v1.6/settings-playtime.png" alt="Playtime's page in the settings" width="780">

---

## How It Works

1. Every second Playtime looks at the window in front.
2. If it is a game BrightRaider knows, that time counts for the game. Launchers and stores (Steam, Epic, …) don't count as playing.
3. After 3 minutes without mouse, keyboard or controller, the time counts as away, not as playing.
4. Each day is saved to `%APPDATA%\BrightRaider\playtime_data.json`. The last 60 days are kept.
5. If you set limits, Playtime compares today's time with them and gives you a note when one is near or reached.

Nothing is sent anywhere. Out of the box Playtime counts only games and stores no window titles.

---

## Requirements

- BrightRaider V1.6 or later
- Nothing else: Playtime is free for everyone

---

## Setup — Step by Step

1. Switch Playtime on in the setup, or right-click the tray icon → **Settings… → Modules → Playtime** and switch it on at the top right.
2. Play as usual. Playtime counts in the background.
3. Click **📊 Open Dashboard** on Playtime's page to see your time: **Today**, **7 Days** or **30 Days**, time per game and a 24-hour view of when you played.
4. Want a limit? Set it under **Daily Budgets & Gaming Limits**. 0 means no limit.

---

## In the Game

The **In-Game Mini-HUD** shows a small line in a corner of your game, for example *Today: 1h 20m*. With a gaming limit set it also shows the limit and how much of it you used. The colour tells you where you are:

| Colour | Meaning |
|---|---|
| Green | below 80 % of your limit |
| Amber | 80 % or more |
| Red | limit reached |

Switch it off under **In-Game Mini-HUD**, or move it under *Advanced → In-Game HUD Corner*.

The **Playtime toast key** (none by default) shows your current session and today's time as a short note, whenever you want to know.

---

## All Settings Explained

### Daily Budgets & Gaming Limits

| Setting | Default | What it does |
|---|---|---|
| Weekday Gaming Limit | 0 (off) | Hours per day for all games, Monday to Friday afternoon |
| Weekend Gaming Limit | 0 (off) | Hours per day from Friday 18:00 to Sunday; 0 uses the weekday limit |
| Total Screen Time | 0 (off) | Hours per day across all programs |
| Break Reminder | 0 (off) | A note after this many minutes of continuous use |
| Limit Warning Toasts | on | A note on screen when a limit is reached |
| In-Game Mini-HUD | on | The small time line in a corner of your game |

### Advanced Configuration & App Limits

| Setting | Default | What it does |
|---|---|---|
| Custom Application Limits | none | Up to 10 programs or games with their own minutes per day (5 to 720) |
| ⚡ Auto-populate Top Apps | | Fills the table with today's most used programs |
| One More Round (+30m) | none | A key that adds 30 minutes to today's gaming time and quiets the limit notes |
| In-Game HUD Corner | top left | Where the Mini-HUD sits |
| Web Browser Limit | 0 (off) | Hours per day in browsers (needs *Track all applications*) |
| Social & Chat Limit | 0 (off) | Hours per day in chat programs (needs *Track all applications*) |
| Track all applications | off | Counts other programs too, sorted into web, chat, media and more |
| Save window titles | off | Keeps window titles (tabs, documents, chats) for the *Window Titles* view and the exports |
| AFK detection timeout | 180 s | Seconds without mouse, keyboard or controller before the time counts as away |
| Alert Sound | on | A soft tone when a limit is reached |
| Pause tracking | off | Stops counting until you switch it off again, without switching the module off |
| Reset Today's Records | | Clears today's numbers |

---

## The Dashboard

**📊 Open Dashboard** opens a window with:

- **Today / 7 Days / 30 Days**: the time range.
- A chart of your time per game (or per program, with *Track all applications* on).
- A 24-hour timeline of when you played.
- **View: Applications / Window Titles**: the second view only has content if *Save window titles* is on.
- Your limits and how much of each you used today.

Exports go to your desktop:

| Button | File |
|---|---|
| Boss Report | An overview as a Markdown file, with session lengths and late-night play |
| Export AI | A JSON file to hand to an AI assistant if you want it to look at your week |
| Export CSV | A table for Excel, LibreOffice or Google Sheets |
| Export MD | A short report as a Markdown file |

Window titles only appear in an export if you saved them.

---

## Tips & Troubleshooting

**Q: A game isn't counted.**
A: Playtime counts the games BrightRaider knows. Add the game on **Games & FPS** (*+ Add game*, or *Find my games*) and it counts from then on.

**Q: Time counted while I was away.**
A: Lower **AFK detection timeout**. Note that watching a long cutscene without touching anything also counts as away.

**Q: I don't want Playtime to know anything but my games.**
A: That is the default. *Track all applications* and *Save window titles* stay off until you switch them on yourself.

**Q: I want to start fresh.**
A: **Reset Today's Records** clears today. To clear everything, close BrightRaider and delete `%APPDATA%\BrightRaider\playtime_data.json`.

**Q: Does Playtime slow my game down?**
A: No. It looks at the window in front once a second and writes a small file now and then.

---

*BrightRaider — See in the Dark.*
*https://github.com/BrightRaider/BrightRaider*
