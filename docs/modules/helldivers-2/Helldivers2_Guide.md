# BrightRaider — Helldivers 2 Guide

The **Helldivers 2** module puts stratagems on keys of your own. One press opens the stratagem list, enters the arrow code and closes the list again, so a reinforce or an orbital strike is one key away even under fire.

The module is a **preview**, part of **Pro + All Modules**. The module's overview is on [its page](README.md).

<img src="../../../assets/screenshots/v1.6/settings-helldivers-2.png" alt="The Helldivers 2 page in the settings" width="780">

---

## How It Works

1. You give a stratagem a key, for example Reinforce on **F1**.
2. In the game you press **F1**. BrightRaider holds the stratagem list key (left Ctrl unless you changed it), enters the code on the arrow keys and lets go of the list key.
3. The stratagem is in your hand, ready to throw, just as if you had typed the code yourself.
4. A short note shows which stratagem was called and its code.

The keys only act while Helldivers 2 is in front. Everywhere else they stay ordinary keys.

---

## Requirements

- **Pro + All Modules**, the **Upgrade: All Modules**, or a Pro key bought before V1.5
- BrightRaider V1.6 or later
- Helldivers 2 on PC

---

## Setup — Step by Step

1. Switch the module on in the setup, or right-click the tray icon → **Settings… → Modules → Helldivers 2** and switch it on at the top right. As a preview it is off until you do.
2. The setup asks three things about your game's controls. Answer them as they are set in Helldivers 2:
   - **Stratagem list key in the game**: left Ctrl unless you changed it.
   - **Hold the list key**: on if you hold it while typing a code (the game's default), off if one press opens the list.
   - **Codes on the arrow keys**: on keeps the codes on the arrow keys, so you can keep moving with WASD. Off puts the codes on WASD.
3. On the module's page, under **Stratagem keys**, pick a stratagem and a key in each row and tick **On**.
4. Start a mission and press one of your keys.

---

## The Keys

- **Any key works**: F keys, letters, the mouse's side buttons.
- The **number pad** belongs to BrightRaider's colour profiles, so leave it out.
- Eight rows are there at first; add as many as you like.
- **Stratagem keys on/off** (none by default) switches all of them off and on again while you play, for example while you type in the chat.

---

## All Settings Explained

### Stratagem keys

| Column | What it does |
|---|---|
| On | The row is used |
| Key | The key that calls the stratagem |
| Stratagem | About 100 stratagems: mission, support weapons, backpacks, defensive, Eagle, orbital and vehicles |

### Controls and timing

| Setting | Default | What it does |
|---|---|---|
| Code keys | Arrow keys | Arrow keys or WASD, as in your game |
| Stratagem list | Hold | Hold or Toggle, as the game's own option |
| Stratagem list key | left Ctrl | The key that opens the stratagem list in the game |
| Show what was called | on | The stratagem's name and code for a moment on the screen |
| How keys reach the game | Through Windows' input | Helldivers 2 takes keys this way; *To the game's window* is the other way |
| Wait after opening the list | 50 ms | How long the list gets to open |
| Hold each key | 35 ms | How long each arrow is held |
| Pause between keys | 35 ms | The gap between two arrows |

---

## Tips & Troubleshooting

**Q: Nothing happens when I press my key.**
A: Check that the module is on, the row is ticked **On**, and Helldivers 2 is in front. If you set **Stratagem keys on/off**, you may have switched them off.

**Q: The list opens but the wrong stratagem comes out, or none.**
A: The game missed an arrow. Give each timing value 10 to 20 ms more, starting with **Wait after opening the list**. Also check that **Code keys** and **Stratagem list** match your game's settings.

**Q: My character stops walking while a code goes in.**
A: With the codes on WASD the game can't tell walking and typing apart. Set the codes to the arrow keys, in the game and in **Code keys**.

**Q: I rebound the stratagem list key in the game.**
A: Set the same key under **Stratagem list key**. It can be a single modifier such as Ctrl or Alt.

**Q: A key no longer does what it did in the game.**
A: While Helldivers 2 is in front, BrightRaider keeps a stratagem key for itself, so the game doesn't get it. Pick keys you don't need in the game, such as F1 to F12 or a mouse side button.

---

## A Preview

This is the module's first version. I'm fine-tuning it with players. If something doesn't work for you, tell me in an issue or a discussion on GitHub, with your settings from **Controls and timing**.

---

## Fair Play

Helldivers 2 is a game against the bugs, not against other players. A stratagem key enters exactly the code you would type yourself; nothing in the game is read or changed. Helldivers 2 uses Easy Anti-Cheat. More about how BrightRaider sends keys: [Safety](../../Safety.md).

---

*BrightRaider — See in the Dark.*
*https://github.com/BrightRaider/BrightRaider*
