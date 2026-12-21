# BrightRaider — Anti-cheat safety

What BrightRaider does to your PC and your games, feature by feature, and how
exposed each one is.

> 🇬🇧 **English** below · 🇩🇪 **[Deutsch weiter unten](#deutsch)**

---

<a name="english"></a>

## English

### How it works

BrightRaider adjusts your display output using standard Windows APIs:

- **GDI** (`SetDeviceGammaRamp`) — gamma & contrast, works on every GPU
- **NvAPI** — NVIDIA Digital Vibrance; per-game FPS limits via NvAPI DRS
- **ADL** — AMD Radeon saturation + hue control
- **ADLX** — AMD per-game FPS limits via ADLX FRTC

Nothing in the game is modified and nothing is loaded into the game process. It's the equivalent of changing your monitor brightness — just faster and with presets.

### What it does not do

BrightRaider does **NOT**:
- Modify game files or memory
- Inject DLLs into game processes or hook into the game process
- Read game data or game memory

Your hotkeys work through Windows' standard low-level keyboard/mouse hooks — system-wide, the same mechanism macro and hotkey tools use — not through anything inside the game.

**The display and colour features** use only:
- Windows GDI — same as your monitor settings
- NVIDIA NvAPI — same as NVIDIA Control Panel
- AMD ADL / ADLX — same as AMD Radeon Software

Anti-cheat systems do not flag display adjustments. **Some other features send input to the game**, and that is a different category — see below.

#### What each feature does, and the risk

| Feature | What it does | Default | Risk (my estimate) |
|---|---|---|---|
| Gamma, contrast, shadows | Windows gamma ramp | on | none known |
| Vibrance, hue, FPS limit | NVIDIA / AMD driver APIs | vibrance on | none known |
| Auto-Brightness | Screenshots of your desktop | off (Pro) | none known |
| Performance display | Asks Windows how many frames the game hands over, and the graphics driver for load and temperature | off (Pro) | none known |
| The monitor's own brightness | A command to the monitor, as its buttons would give it | off (Pro) | none known |
| Controller buttons as keys | Reads the controller through Windows; sends nothing to it or the game | only when bound | none known |
| Crosshair | Click-through window on top | off (Pro) | low — check league rules |
| Autorun (walk/sprint) | Posted key messages: holds W / Shift | Pro, toggled with CapsLock | low |
| Autorun **tap mode** | Presses and releases W on a fixed interval (e.g. 160 ms every 1.3 s) — a periodic macro | Pro, long-press CapsLock | medium |

"Risk" is my assessment of how input looks to behavioural anti-cheat (such as Anybrain, used by Arc Raiders). No anti-cheat vendor has confirmed or ruled out any of these.

#### Input Automation

**Autorun** holds your forward key (and sprint) with posted key messages. In **tap mode** it presses and releases forward on a fixed interval instead — that is a periodic macro with a regular timing pattern, not a single held key.

#### Modules

Each module's page says what it does. The short version:

| Module | What it does | Sends input to the game | Risk (my estimate) |
|---|---|---|---|
| [Arc Raiders](modules/arc-raiders/README.md#anti-cheat) | Reads the map, sorts the stash, picks and saves items | yes | low to the highest here — see below |
| [Helldivers 2](modules/helldivers-2/README.md) (preview) | Types a stratagem's arrow code when you press its key | yes — key presses through Windows' input; the other way, messages to the game's window, can be chosen | medium: one press enters a whole code |
| [Rewind](modules/rewind/README.md) | Records the screen through Windows, as screen recorders do; your graphics card encodes it | no | none known |
| [Playtime](modules/playtime/README.md) | Notes which program is in front and for how long; it stays on your PC | no | none known |
| [Encounters](modules/encounters/README.md) | Reads a player's name or Steam address off the screen when you ask, and looks the profile up on Steam's website; notes stay on your PC | no | none known |

**[Arc Raiders module](modules/arc-raiders/README.md#anti-cheat)** — Map Scanner (low), QuickSelect and QuickSave (medium), and the **Autoscrapper, the most exposed feature in BrightRaider**: it clicks, moves the cursor and scrolls in the game for you, with machine-regular timing. Optional and off by default — use it at your own risk.

All input features are **optional**. If you want zero exposure, leave them off and use everything else: display, colour, FPS, Auto-Brightness and the overlay send no input at all.

#### Crosshair Overlay

BrightRaider's crosshair is a transparent, click-through Windows window drawn on top of the game — the same mechanism used by Discord, GeForce Experience and TeamSpeak overlays. It is not injected into the game, does not read game memory and is not rendered by the game engine.

**In Arc Raiders, EAC does not block it (my own test):** overlay crosshairs that EAC does block stop Arc Raiders from launching at all, and BrightRaider's does not. That is an observation, not a statement from EAC.

**It does not carry over to other games or anti-cheats.** VAC is a separate system with its own tolerances, and players report bans connected to third-party crosshair overlays; leagues such as FACEIT and ESEA have their own rules. **In Counter-Strike, leave the crosshair off**, and check the rules of any game you play competitively.

#### Will I get banned?

The display, colour, FPS and overlay features use the same Windows display APIs as your monitor settings — nothing injected into or read from the game — so they're anti-cheat-safe. The optional input features (Autoscrapper, QuickSave, QuickSelect, Autorun, the Map Scanner's zoom-out and the Helldivers 2 stratagem keys) send input to the game, which is a different category; the Autoscrapper is the most exposed. In titles with behavioural anti-cheat (e.g. Arc Raiders' Anybrain) use them at your own risk.

<a name="antivirus"></a>

### Antivirus

Some AV tools flag BrightRaider due to its global keyboard hook (same mechanism as Logitech GHub, Razer Synapse, Discord Push-to-Talk). Your keystrokes are neither saved nor sent anywhere. **Verify it yourself:** [VirusTotal scan of the V1.4.0 build](https://www.virustotal.com/gui/file/dc889b63eee1f5df4594db04664c8af177d4dee52b1c86514878c1f794e8ae48) — 2 of 69 engines flag it (SecureAge and Webroot, both heuristics); Microsoft and all others show it clean. The V1.4.0 build was also submitted to **Microsoft** for analysis (26 Oct 2026); their verdict: *"our scanners show no positive detection, and we have no telemetry indicators for the file(s) submitted."* The Arc Raiders module (`arc_raiders.dll`) was submitted too, with the same verdict. 100–200 downloads daily, zero reports — [see stats](https://github-release-stats.ghostbyte.dev/BrightRaider/BrightRaider).

<details>
<summary>📄 <b>Microsoft's analysis of the V1.4.0 build</b> (click to expand)</summary>

<br>

<img src="assets/wdsi-v1.4.0.png" alt="Microsoft Security Intelligence submission result for BrightRaider V1.4.0: no positive detection, no telemetry indicators" width="840">

<sub>Submitted 26 October 2026 through the <a href="https://www.microsoft.com/en-us/wdsi/filesubmission">Microsoft Security Intelligence file submission portal</a>. Analyst verdict: no positive detection and no telemetry indicators. Submission ID and submitter address redacted. Every release before it (V1.0 to V1.3.0) was submitted the same way and came back clean.</sub>

</details>

### What goes over the internet

- **Updates** (on by default, can be switched off): asks GitHub or GitLab whether a
  new version is out. The question contains nothing about you.
- **Your license**, if you have one: the key and the name of your PC go to Lemon
  Squeezy, the shop, when you activate it; later BrightRaider asks there whether the
  key is still valid. Offline everything keeps working.
- **Encounters**, if you switch it on: looks up the Steam profiles you scan.
- **Report a problem**: opens a new issue in your browser with names and IDs taken
  out. You read it first and send it yourself.

---

<a name="deutsch"></a>

## Deutsch

### So funktioniert es

BrightRaider passt die Bildausgabe mit Standard-Windows-APIs an:

- **GDI** (`SetDeviceGammaRamp`) — Gamma und Kontrast, auf jeder Grafikkarte
- **NvAPI** — NVIDIA Digital Vibrance; FPS-Limit pro Spiel über NvAPI DRS
- **ADL** — Sättigung und Farbton bei AMD Radeon
- **ADLX** — FPS-Limit pro Spiel bei AMD über ADLX FRTC

Am Spiel wird nichts verändert, nichts in den Spielprozess geladen. Es ist wie
die Helligkeit am Monitor zu ändern — nur schneller und mit Profilen.

### Was es nicht tut

BrightRaider verändert **KEINE** Spieldateien und keinen Spielspeicher, injiziert nichts ins Spiel und hängt sich nicht in den Spielprozess. Deine Hotkeys laufen über die normalen systemweiten Tastatur-/Maus-Hooks von Windows, wie bei Makro- und Hotkey-Tools.

**Die Anzeige- und Farbfunktionen** nutzen nur Standard-Windows-APIs (GDI, NvAPI, ADL/ADLX) — wie das NVIDIA Control Panel oder AMD Radeon Software. **Einige andere Funktionen senden Eingaben ans Spiel**, das ist eine andere Kategorie:

| Funktion | Was sie tut | Standard | Risiko (meine Einschätzung) |
|---|---|---|---|
| Gamma, Kontrast, Schatten | Windows-Gamma-Rampe | an | keins bekannt |
| Vibrance, Farbton, FPS-Limit | NVIDIA-/AMD-Treiber-APIs | Vibrance an | keins bekannt |
| Auto-Helligkeit | Screenshots vom Desktop | aus (Pro) | keins bekannt |
| Leistungsanzeige | Fragt Windows, wie viele Bilder das Spiel abgibt, und den Grafiktreiber nach Last und Temperatur | aus (Pro) | keins bekannt |
| Helligkeit des Monitors selbst | Ein Befehl an den Monitor, wie ihn seine Knöpfe geben würden | aus (Pro) | keins bekannt |
| Controller-Tasten als Tasten | Liest den Controller über Windows; sendet nichts an ihn oder ans Spiel | nur wenn belegt | keins bekannt |
| Fadenkreuz | Durchklickbares Fenster obendrauf | aus (Pro) | niedrig — Liga-Regeln prüfen |
| Autorun (Gehen/Sprinten) | Gepostete Tastennachrichten: hält W / Shift | Pro, CapsLock | niedrig |
| Autorun **Tap-Modus** | Drückt und löst W in festem Takt (z. B. 160 ms alle 1,3 s) — ein periodisches Makro | Pro, CapsLock lang drücken | mittel |

„Risiko“ ist meine Einschätzung, wie die Eingaben für verhaltensbasiertes Anti-Cheat (z. B. Anybrain in Arc Raiders) aussehen. Kein Anti-Cheat-Hersteller hat eine dieser Funktionen bestätigt oder ausgeschlossen.

**Autorun** hält Vorwärts (und Sprint) per geposteter Tastennachricht. Im **Tap-Modus** drückt und löst es Vorwärts in festem Takt — ein periodisches Makro mit regelmäßigem Timing, kein einzelner gehaltener Tastendruck.

**Module** — die Seite jedes Moduls sagt, was es tut. Kurz gefasst:

| Modul | Was es tut | Sendet Eingaben ans Spiel | Risiko (meine Einschätzung) |
|---|---|---|---|
| [Arc Raiders](modules/arc-raiders/README.md#anti-cheat-de) | Liest die Karte, räumt das Lager auf, wählt und sichert Items | ja | niedrig bis zum höchsten hier — siehe unten |
| [Helldivers 2](modules/helldivers-2/README.md#deutsch) (Vorschau) | Tippt den Pfeilcode eines Stratagems, wenn du seine Taste drückst | ja — Tastendrücke über Windows' Eingabe; der andere Weg, Nachrichten ans Spielfenster, lässt sich wählen | mittel: ein Druck gibt den ganzen Code ein |
| [Rewind](modules/rewind/README.md#deutsch) | Nimmt den Bildschirm über Windows auf, wie andere Aufnahmeprogramme; deine Grafikkarte kodiert | nein | keins bekannt |
| [Playtime](modules/playtime/README.md#deutsch) | Merkt sich, welches Programm vorne ist und wie lange; bleibt auf deinem PC | nein | keins bekannt |
| [Encounters](modules/encounters/README.md#deutsch) | Liest auf Tastendruck einen Spielernamen oder eine Steam-Adresse vom Bildschirm und schlägt das Profil auf der Steam-Website nach; Notizen bleiben auf deinem PC | nein | keins bekannt |

**[Arc-Raiders-Modul](modules/arc-raiders/README.md#anti-cheat-de)** — Map Scanner (niedrig), QuickSelect und QuickSave (mittel) und der **Autoscrapper, die am stärksten exponierte Funktion von BrightRaider**: Er klickt, bewegt den Cursor und scrollt für dich, in maschinell gleichmäßigem Takt. Optional, standardmäßig aus, Nutzung auf eigenes Risiko.

Alle Eingabe-Funktionen sind **optional**. Wer kein Risiko will, lässt sie aus: Anzeige, Farbe, FPS, Auto-Helligkeit und Overlay senden keinerlei Eingaben.

**Crosshair-Overlay:** ein transparentes, durchklickbares Windows-Fenster, dieselbe Technik wie bei Discord- oder GeForce-Overlays — nicht injiziert, kein Speicherzugriff, nicht in der Engine gerendert. **In Arc Raiders blockiert EAC es nicht (eigener Test)**: Crosshair-Overlays, die EAC blockiert, verhindern den Start von Arc Raiders, BrightRaiders nicht — eine Beobachtung, keine Aussage von EAC. **Das lässt sich nicht auf andere Spiele übertragen** — VAC ist ein eigenes System, aus der Counter-Strike-Szene werden Sperren im Zusammenhang mit fremden Crosshair-Overlays berichtet, und Ligen wie FACEIT oder ESEA haben eigene Regeln. **In Counter-Strike den Crosshair auslassen** und bei kompetitiven Spielen die Regeln prüfen.

#### Werde ich gebannt?

Die Anzeige-, Farb-, FPS- und Overlay-Funktionen nutzen die gleichen Windows-Display-APIs wie deine Monitor-Einstellungen — nichts wird ins Spiel injiziert oder aus ihm gelesen — sie sind also anti-cheat-sicher. Die optionalen Eingabe-Funktionen (Autoscrapper, QuickSave, QuickSelect, Autorun, das Rauszoomen des Map Scanners und die Stratagem-Tasten von Helldivers 2) senden Eingaben ans Spiel, das ist eine andere Kategorie; am stärksten exponiert ist der Autoscrapper. In Titeln mit verhaltensbasiertem Anti-Cheat (z. B. Arc Raiders' Anybrain) auf eigenes Risiko.

### Virenscanner

Manche Virenscanner melden BrightRaider wegen des globalen Tastatur-Hooks (dieselbe Technik wie Logitech G HUB, Razer Synapse, Discord Push-to-Talk) — ein bekannter Fehlalarm. Deine Tastendrücke werden weder gespeichert noch verschickt. Die Prüfungen durch VirusTotal und Microsoft: [Antivirus](#antivirus).

### Was über das Internet geht

- **Updates** (ab Werk an, abschaltbar): fragt GitHub oder GitLab, ob es eine neue
  Version gibt. Die Frage enthält nichts über dich.
- **Deine Lizenz**, wenn du eine hast: Schlüssel und Name deines PCs gehen bei der
  Aktivierung an Lemon Squeezy, den Shop; später fragt BrightRaider dort, ob der
  Schlüssel noch gilt. Offline läuft alles weiter.
- **Encounters**, wenn du es einschaltest: schlägt die Steam-Profile nach, die du
  scannst.
- **Report a problem**: öffnet ein neues Issue im Browser, Namen und IDs sind
  herausgenommen. Du liest es zuerst und schickst es selbst ab.
