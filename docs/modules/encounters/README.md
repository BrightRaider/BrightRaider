# BrightRaider — Encounters

**After a suspicious death: cheater, or simply better? One key tells you.**
An optional module of [BrightRaider](../../../README.md), new in V1.7, part of *Pro + All Modules*.

> 🇬🇧 **English** below · 🇩🇪 **[Deutsch weiter unten](#deutsch)**

<img src="../../../assets/screenshots/v1.7/settings-encounters.png" alt="Encounters' page in the settings" width="780">

---

## English

### What it is

You die, and something feels off. Press your key, and seconds later you know
whether you met this player before, whether they are banned, and what their public
Steam profile says — *High risk* and *Looks legit* are both answers. Then you play
on instead of thinking about it for three rounds.

### How to use it

1. Switch it on in the setup or under *Settings → Modules → Encounters*, and give
   **Scan** a key (none by default). **Watchlist** can have a second one.
2. **On a Steam profile:** open the player's profile in the Steam overlay and press
   Scan. Encounters finds the address line wherever the window stands. After the
   first scan, opening a profile in the overlay is enough — it answers by itself
   (you can switch that off).
3. **On a name:** when the name is on the screen (death screen, scoreboard), press
   Scan. The first time in a game Encounters asks which line is the name; from then
   on it reads only that spot.
4. **Press it twice quickly** to change what you think of them: suspicion, aimbot,
   wallhack, script, movement, toxic, fair.

Scan the death screen first and the Steam profile within five minutes, and both
become one entry: next time the death screen alone is enough.

### The answer

A short note in the colour of the verdict, with the reasons:

```text
🔴 High risk · 85% — Ann
VAC ban · last ban 8 days ago · new account (12 days)
Seen 4× · last: Aimbot (Nov 12)
```

Bans, a very new account, few hours or friends raise the number; a higher Steam
level, many hours, an old account and your own *Fair* lower it. The review window
shows every reason with ▲ or ▼. It is a hint from public facts, not proof.

### Your own Steam key (optional)

Without a key Encounters reads the public profile page. With your own free Steam
Web API key it sees more (hours, account age, friends) and checks your whole
watchlist in one go. *Get a free key* opens Steam's page, *Test key* checks it.

### Watchlist and ban watch

- Everyone you met, with verdict, note, screenshot and — with
  [Rewind](../rewind/README.md) recording — the clip, which is kept for good.
- The **ban watch** looks your watchlist up every 45 minutes and tells you when
  someone you logged got banned.
- **Share code:** copy your entries for a friend, paste theirs. Your own marks are
  never overwritten.
- **Report** copies a factual text for the game's official report form.
- **Discord only on a click**, and only if you entered a webhook. Nothing is posted
  by itself.

### Private

Your watchlist, notes and pictures stay on your PC, in
`%APPDATA%\BrightRaider\encounters\`; a copy is made every day and the last seven
are kept. Online it only asks Steam about the profiles you look at and the ones in
your watchlist.

### Fair play

Encounters reads what is on your screen and what Steam shows everyone. It sends
nothing to the game and changes nothing in it. More: [Safety](../../Safety.md).

### If something doesn't work

- **"No player found on screen"** — make the overlay window larger, or copy the
  profile link and scan again.
- **Windows has no text recognition for your language** — add it in Windows'
  settings: *Time & language → Language*. A copied profile link works without it.
- **The wrong line is read as the name** — delete the game under *Watchlist →
  Reading spots*; the next scan asks again.

---

<a name="deutsch"></a>

## Deutsch

Ein optionales Modul, neu in V1.7, Teil von *Pro + All Modules*.

### Was es ist

Du stirbst, und etwas fühlt sich falsch an. Drück deine Taste, und Sekunden später
weißt du, ob du diesen Spieler schon getroffen hast, ob er gebannt ist und was sein
öffentliches Steam-Profil sagt — *High risk* und *Looks legit* sind beides
Antworten. Dann spielst du weiter, statt drei Runden darüber nachzudenken.

### So benutzt du es

1. Einschalten im Einrichtungsassistenten oder unter *Settings → Modules →
   Encounters* und **Scan** eine Taste geben (vorab keine). **Watchlist** kann eine
   zweite haben.
2. **Auf einem Steam-Profil:** das Profil des Spielers im Steam-Overlay öffnen und
   Scan drücken. Encounters findet die Adresszeile, egal wo das Fenster steht. Nach
   dem ersten Scan reicht es, ein Profil im Overlay zu öffnen — es antwortet von
   selbst (abschaltbar).
3. **Auf einem Namen:** Steht der Name auf dem Bildschirm (Todesbildschirm,
   Scoreboard), drück Scan. Beim ersten Mal in einem Spiel fragt Encounters, welche
   Zeile der Name ist; ab dann liest es nur diese Stelle.
4. **Zweimal schnell drücken** ändert, was du von ihm hältst: Verdacht, Aimbot,
   Wallhack, Script, Movement, Toxic, Fair.

Scannst du erst den Todesbildschirm und innerhalb von fünf Minuten das
Steam-Profil, wird daraus ein Eintrag: Beim nächsten Mal reicht der
Todesbildschirm.

### Die Antwort

Ein kurzer Hinweis in der Farbe des Urteils, mit den Gründen (Beispiel
[oben](#the-answer)). Banns, ein ganz neues Konto, wenige Stunden oder Freunde
heben die Zahl; ein höheres Steam-Level, viele Stunden, ein altes Konto und dein
eigenes *Fair* senken sie. Das Review-Fenster zeigt jeden Grund mit ▲ oder ▼. Es
ist ein Hinweis aus öffentlichen Angaben, kein Beweis.

### Dein eigener Steam-Key (optional)

Ohne Key liest Encounters die öffentliche Profilseite. Mit einem eigenen,
kostenlosen Steam-Web-API-Key sieht es mehr (Stunden, Kontoalter, Freunde) und
prüft deine ganze Watchlist auf einmal. *Get a free key* öffnet die Seite von
Steam, *Test key* prüft ihn.

### Watchlist und Bannwächter

- Alle, die du getroffen hast, mit Urteil, Notiz, Screenshot und — wenn
  [Rewind](../rewind/README.md#deutsch) aufnimmt — dem Clip, der dauerhaft bleibt.
- Der **Bannwächter** schlägt deine Watchlist alle 45 Minuten nach und sagt dir
  Bescheid, wenn jemand daraus gebannt wurde.
- **Share code:** kopiert deine Einträge für einen Freund, seine fügst du ein.
  Deine eigenen Markierungen werden nie überschrieben.
- **Report** kopiert einen sachlichen Text für das offizielle Meldeformular des
  Spiels.
- **Discord nur auf Klick** und nur mit eingetragenem Webhook. Von selbst wird
  nichts gepostet.

### Privat

Watchlist, Notizen und Bilder bleiben auf deinem PC, in
`%APPDATA%\BrightRaider\encounters\`; jeden Tag entsteht eine Kopie, die letzten
sieben bleiben. Online fragt es nur Steam, nach den Profilen, die du ansiehst, und
denen in deiner Watchlist.

### Fair Play

Encounters liest, was auf deinem Bildschirm steht und was Steam jedem zeigt. Es
sendet nichts ans Spiel und ändert nichts darin. Mehr:
[Sicherheit](../../Safety.md#deutsch).

### Wenn etwas nicht geht

- **„No player found on screen“** — mach das Overlay-Fenster größer, oder kopiere
  den Profil-Link und scanne noch einmal.
- **Windows hat keine Texterkennung für deine Sprache** — in den
  Windows-Einstellungen nachladen: *Zeit und Sprache → Sprache*. Ein kopierter
  Profil-Link geht auch ohne.
- **Die falsche Zeile wird als Name gelesen** — lösche das Spiel unter *Watchlist →
  Reading spots*; der nächste Scan fragt neu.
