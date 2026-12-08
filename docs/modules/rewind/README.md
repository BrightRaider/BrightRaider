# BrightRaider — Rewind

**The last minutes of your game as a clip, on one key.**
An optional module of [BrightRaider](../../../README.md), part of Pro + All Modules.

> 🇬🇧 **English** below · 🇩🇪 **[Deutsch weiter unten](#deutsch)**

<img src="../../../assets/screenshots/v1.6/settings-rewind.png" alt="Rewind's page in the settings" width="780">

---

## English

Step by step, every setting and what to do if something doesn't work:
**[Rewind Guide](Rewind_Guide.md)**.

### What it is

Rewind keeps the last minutes of your game ready. Something great happened?
Press **Alt+F2** and it's a clip — no need to have started a recording.

- **Always the last minutes** — 30 seconds up to 15 minutes (2 minutes by
  default), plus 5 seconds after the press (adjustable, or off).
- **Recorded by your graphics card** — the encoder on your GPU does the work,
  not the parts your game needs. *Best settings for this PC* measures your
  hardware once (about 15 seconds, never in a game) and picks format, frame
  rate and quality; the page shows what it picked and why.
- **Only in games** — nothing is recorded on the desktop.
- **Only your game's sound** — no Discord pings, no Windows sounds. Your
  microphone, Discord or TeamSpeak can be added, each on a track of its own
  (your player or video editor switches them on).
- **The mouse pointer** shows where the game shows it — in menus, on the map,
  in the inventory.

### Switching it on

In the setup, or on its own page: *Settings → Modules → Rewind*. It comes with
**Pro + All Modules** or the **Upgrade: All Modules**, and every Pro key bought
before V1.5 unlocks it.

### Keys (defaults)

| Key | What it does |
|---|---|
| **Alt+F2** | Save the last minutes as a clip |
| **Alt+F3** | Mark this moment |
| (none) | Save only the last 15, 30 or 60 seconds |
| (none) | Screenshot of the game in full resolution |

No pop-up in the game: a key press ticks, a saved clip or screenshot chimes.

### The clip list

*Clips…* on Rewind's page: a picture of each clip, its name (click to rename),
length and size, and

- **Keep** — a starred clip is never cleared away.
- **Cut** — without losing quality, every sound track stays.
- **Copy for Discord** — the last 15, 30 or 60 seconds made small enough for
  Discord's upload limit, then on the clipboard.
- **Recap** — all moments you marked in the last 12 hours in one video.

The newest clip is on the clipboard by itself: **Ctrl+V** in Discord.

### Per game

Under *More*: don't record a game at all, or keep a longer buffer for one.

### Where clips go

`Videos\Rewind\<game>\<date>\`. Old clips are cleared by size (50 GB) and age
(30 days) — starred ones always stay. Everything stays on your PC.

### What it doesn't do

- No HDR: clips are in standard range, as Windows puts out the screen.
- No recording all the time — only the buffer.
- *Copy for Discord* and the *Recap* of AV1 or HEVC clips need Windows' free
  *AV1 Video Extension* / *HEVC Video Extensions* from the Microsoft Store.
  Recording, cutting and playing them in Discord, Chrome, Firefox or VLC don't.

---

<a name="deutsch"></a>

## Deutsch

Schritt für Schritt, jede Einstellung und was hilft, wenn etwas nicht geht:
**[Rewind Guide](Rewind_Guide.md)** (Englisch).

### Was es ist

Rewind hält die letzten Minuten deines Spiels bereit. Ist gerade etwas
Großartiges passiert? **Alt+F2** drücken, und es ist ein Clip — ohne vorher eine
Aufnahme gestartet zu haben.

- **Immer die letzten Minuten** — 30 Sekunden bis 15 Minuten (vorab 2 Minuten),
  dazu 5 Sekunden nach dem Tastendruck (einstellbar oder aus).
- **Von der Grafikkarte aufgenommen** — der Encoder deiner GPU macht die Arbeit,
  nicht die Teile, die dein Spiel braucht. *Best settings for this PC* misst
  deine Hardware einmal (etwa 15 Sekunden, nie im Spiel) und wählt Format,
  Bildrate und Qualität; die Seite zeigt, was und warum.
- **Nur im Spiel** — auf dem Desktop wird nichts aufgenommen.
- **Nur der Ton deines Spiels** — keine Discord-Pings, keine Windows-Töne.
  Mikrofon, Discord oder TeamSpeak lassen sich dazunehmen, jedes auf einer
  eigenen Spur (dein Player oder Schnittprogramm schaltet sie zu).
- **Der Mauszeiger** erscheint, wo das Spiel ihn zeigt — in Menüs, auf der
  Karte, im Inventar.

### Einschalten

Im Einrichtungsassistenten oder auf seiner eigenen Seite: *Settings → Modules →
Rewind*. Es gehört zu **Pro + All Modules** oder dem **Upgrade: All Modules**,
und jeder Pro-Schlüssel, gekauft vor V1.5, schaltet es frei.

### Tasten (Standard)

| Taste | Was sie tut |
|---|---|
| **Alt+F2** | Die letzten Minuten als Clip speichern |
| **Alt+F3** | Diesen Moment markieren |
| (keine) | Nur die letzten 15, 30 oder 60 Sekunden speichern |
| (keine) | Screenshot des Spiels in voller Auflösung |

Keine Einblendung im Spiel: Ein Tastendruck tickt, ein gespeicherter Clip oder
Screenshot klingt.

### Die Clip-Liste

*Clips…* auf der Rewind-Seite: ein Bild jedes Clips, sein Name (anklicken zum
Umbenennen), Länge und Größe, und

- **Behalten** — ein Clip mit Stern wird nie aufgeräumt.
- **Schneiden** — ohne Qualitätsverlust, alle Tonspuren bleiben.
- **Für Discord kopieren** — die letzten 15, 30 oder 60 Sekunden, klein genug
  für Discords Upload-Grenze, danach in der Zwischenablage.
- **Recap** — alle Momente, die du in den letzten 12 Stunden markiert hast, in
  einem Video.

Der neueste Clip liegt von selbst in der Zwischenablage: **Strg+V** in Discord.

### Pro Spiel

Unter *More*: ein Spiel gar nicht aufnehmen oder für eines einen längeren
Puffer behalten.

### Wo die Clips landen

`Videos\Rewind\<Spiel>\<Datum>\`. Alte Clips werden nach Größe (50 GB) und Alter
(30 Tage) aufgeräumt — Clips mit Stern bleiben immer. Alles bleibt auf deinem PC.

### Was es nicht kann

- Kein HDR: Clips sind im Standardbereich, so wie Windows den Bildschirm ausgibt.
- Keine Daueraufnahme — nur der Puffer.
- *Für Discord kopieren* und der *Recap* aus AV1- oder HEVC-Clips brauchen
  Windows' kostenlose *AV1 Video Extension* / *HEVC Video Extensions* aus dem
  Microsoft Store. Aufnehmen, Schneiden und Abspielen in Discord, Chrome,
  Firefox oder VLC brauchen sie nicht.
