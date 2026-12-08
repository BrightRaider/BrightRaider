# BrightRaider — Night Colours Guide

**Night colours** make your desktop warmer in the evening, which is easier on the eyes. Your games keep their own colours: nothing turns orange in the middle of a raid. Back on the desktop, the warmth returns at once.

Night colours are free.

<img src="../assets/screenshots/v1.6/settings-colour-profiles.png" alt="Colour profiles with Night colours on the right" width="780">

---

## How It Works

1. Every second BrightRaider works out how warm the screen should be right now: neutral during the day, your warm setting at night, and a soft change over half an hour in between.
2. On the desktop it writes that warmth into your screen's colour curve, the same place your colour profiles use.
3. A game comes to the front: the game's own colours take over (its profile, or neutral).
4. You Alt-Tab back: the desktop is warm again right away, in one step, without a flash of white.

The times come from the sun where you live, or from times you set. Sunrise and sunset are worked out on your PC; nothing goes online.

---

## Requirements

- BrightRaider V1.6 or later
- A screen in standard range (SDR). On HDR screens Windows gives programs no colour curve, so Night colours can't work there.
- **Switch automatically** on (*Games & FPS*, on by default), so BrightRaider can tell your games from the desktop

---

## Setup — Step by Step

1. Right-click the tray icon → **Settings… → Colour profiles** and scroll to **Night colours**. Switch it on.
2. Leave **By the sun** on and pick a city near you under **City**. A city in your region is enough. Not in the list? Pick **Own coordinates** and enter latitude and longitude (for example 52.52 and 13.40).
3. Set **How warm (K)**. 6500 K is neutral, lower is warmer. 3400 K is a good start.
4. The line under the settings tells you what happens now, for example *Neutral now - warm from 16:12 to 08:03.*

Prefer fixed times? Switch **By the sun** off and set **Warm from** and **until** (21:00 to 07:00 by default).

---

## Pause for an Hour

Editing photos or watching a film? Pause Night colours for an hour:

- with the **Pause for an hour** key (none by default; set it on the page or under **All keys**), or
- in the tray menu: **Night colours: pause an hour**.

Press the key again, or click **Night colours: on again**, to bring the warmth back before the hour is over.

---

## All Settings Explained

| Setting | Default | What it does |
|---|---|---|
| Night colours | off | Switches the feature on |
| How warm (K) | 3400 K | 6500 K is neutral; down to 1900 K for very warm |
| By the sun | on | Warm from sunset to sunrise where you live |
| City | none | A city near you, for the sun times |
| Latitude / Longitude | none | With *Own coordinates*: your place, for example 52.52 / 13.40 |
| Warm from / until | 21:00 / 07:00 | With *By the sun* off: your own times |
| Pause for an hour | none | A key that pauses Night colours for an hour |

---

## Tips & Troubleshooting

**Q: My games turn warm too.**
A: **Switch automatically** on *Games & FPS* is off, so BrightRaider doesn't tell the desktop from a game. The line on the page says so. Switch it on, and add your game on *Games & FPS* if BrightRaider doesn't recognise it.

**Q: The colours jump back or flicker.**
A: Another program is changing your colours at the same time. BrightRaider names it on the page. Switch it off and let Night colours do the job. Night colours replace these programs:

- Windows Night light
- f.lux
- Iris
- CareUEyes
- SunsetScreen
- LightBulb
- Gammy

**Q: A very warm setting doesn't get warmer.**
A: Windows limits how strong a colour curve may be. **Full brightness range → Unlock** on the same page lets it accept stronger curves. Windows asks for permission once; restart Windows afterwards.

**Q: It says there is no night today.**
A: Far in the north the sun doesn't set in summer. Switch **By the sun** off and set your own times.

**Q: Does it work on my second screen?**
A: Yes, on every SDR screen. An HDR screen stays as it is.

**Q: Is my location sent anywhere?**
A: No. The sun times are calculated on your PC from the city or coordinates you enter.

---

*BrightRaider — See in the Dark.*
*https://github.com/BrightRaider/BrightRaider*
