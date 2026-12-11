# Eternal Fantasy Tower

**A dungeon-tower autobattler where your heroes learn on their own.**

A party of up to three heroes climbs a tower of procedurally generated floors and fights by itself. Every hero has their own learning brain (reinforcement learning): they learn to explore and to fight from what they live through, and what a hero knows dies with them.

You are their mentor. You recruit them, pick the team, prepare them and help them with potions and elixirs, but you never give tactical orders: how to fight and where to go is up to them.

![The base](screenshots/01-base.png)

- **Heroes that learn.** They learn at the end of every floor, and when they come back you can see what changed in the way each of them plays.
- **Turn-based battles** against groups of monsters: over 50 enemies in six classes (tanks, brutes, agile fighters, mages, healers…), each with its own quirk.
- **A boss every five floors.** On the other floors an elite group guards the exit. Whether the team goes in to face the boss is your call.
- **100 heroes** from 1★ to 4★, with tank, damage and healer roles, from card packs bought with in-game coins. **Never real money.**
- **Weapons and armor** with perks, and a base with an inn, a hero hall, a summoning altar, a library and a memorial for the fallen.
- **Hard on purpose.** If one hero falls, they come back hurt. If all three fall, they die, with everything they knew and everything they carried.
- **Auto mode:** the team keeps climbing by itself, following your mentor rules, until it needs to rest.

| | |
| --- | --- |
| ![Battle against a gargoyle](screenshots/02-combat.png) | ![The boss floor](screenshots/03-boss.png) |
| ![What they learned](screenshots/04-what-they-learned.png) | ![Battle against a minotaur](screenshots/05-combat-minotaur.png) |

## Download

**[Download the latest build](https://github.com/Sh1dow/EternalFantasyTower/releases/latest)** (Windows 64-bit, about 470 MB).

1. Unzip the whole `.zip` into a folder of your own, for example the Desktop. Don't run it from inside the zip, or the game can't save.
2. Double-click `EternalFantasyTower.exe`. The game isn't code-signed yet, so Windows may say it doesn't know the program: click **More info** and then **Run anyway**.

It plays with the mouse, and every button also shows its key. Alt + Enter switches between fullscreen and window, Esc opens the menu, and if it stutters, Esc → **Graphics** (or the G key) switches to light graphics. The game saves by itself.

**Language:** the game is in Spanish for now. An English version is in the works.

**What it records:** the game keeps a play log (buttons pressed, time spent, where heroes die, your graphics card and whether it stutters) in the `Registro` folder inside the game folder. It doesn't record your name or anything else about your computer, and it doesn't send anything over the internet. To uninstall, delete the folder; only the display settings stay in `%LOCALAPPDATA%\EternalFantasyTower`.

This is an early test build made by a solo indie developer, so expect rough edges. Feedback is very welcome.

This repository only hosts the builds and screenshots; the game's source code is private.
