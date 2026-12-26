# Burglin' Gnomes mods

**18+ only. These mods contain adult content (drugs, alcohol, crude humour, violence) and are meant for adults.**

**Made with AI:** the code, models, pictures and voices of these mods were made with the help of AI tools.

**Fantasy Game:** ALL CHARACTERS AND EVENTS IN THIS GAME—EVEN THOSE BASED ON REAL PEOPLE—ARE ENTIRELY FICTIONAL. ALL CELEBRITY VOICES ARE IMPERSONATED...POORLY. DUE TO ITS CONTENT THIS GAME SHOULD NOT BE PLAYED OR VIEWED BY ANYONE.

Mods for *Burglin' Gnomes* (MelonLoader 0.7.3).

## Install

1. Install [MelonLoader](https://github.com/LavaGang/MelonLoader) 0.7.3 into the game folder (the folder with `Gnomium.exe`).
   On Linux/Steam Deck (Proton) set the launch option `WINEDLLOVERRIDES="version=n,b" %command%`.
2. Put `plugins/GnomeUpdater-<version>.dll` into the game's `Plugins/` folder.
3. Start the game. GnomeUpdater asks you and installs or updates the mods in `Mods/`.

(optional)   You can also copy the DLLs from `mods/` into `Mods/` by hand.

**Multiplayer:** every player needs the same mods in the same versions (only Perf is local). When you join, the mods compare
themselves with the host's and warn you about differences.

The mods are partly depending on each other, so for the best gameplay experience it is recommended to use all of them together.

## Languages

These mods are completely designed to work in English, Spanish or German. Other languages are currently not supported.

## The mods

| Mod | What it adds |
|---|---|
| GnomeJoint | cannabis strains and super strains, pipes and other substances, the fairy's wishes, goals, dice, potions, Faerie Detector, a joint for the main menu's logo |
| Bar | more house upgrades (find a hammer first), a bar with drinks, a boombox, a big bong, the alchemist's table, a marble turret, friendly NPCs and a sublevel |
| Geld | money as loot, chest limits, Blackjack, the Coin Press, a slot machine, a recipe book, the Methrowave, the Science Table |
| Weaponry | guns, weapon potions, darts, gloves, a turret, a backpack |
| GnomeScience | jetpack, ZAP gun, crawling boots (built at Geld's Science Table once unlocked), the Acid Flask |
| MuricaGnomes | the arcane launcher and more |
| AlternateDudes | occasionally exchange the old man with other, more challenging targets. Only may happen in day 6+ |
| Velociraptor | a portal event with a laser raptor |
| DeeperForest | the hunter Waldemar, a trip to the dragon's cave, kobolds, mushrooms, the Throne of Bones |
| Yaoki | the samurai gnome's sublevel in the deep swamp, a punk as the house's human, the Kappa |
| FrogCave | a stone frog on the mountaintop that leads into a frog cave |
| DeepOcean | an anchor to walk on the sea floor, crabs on the island level, a lost spellbook that opens a trip to the Deep Ocean with a sunken temple and its treasure, and a shark (in development) |
| Support | Angelome, a gnome angel who flies into the lobby after a lost run and grants the team one wish: weapons, resources, joints, a fairy's surprise or the answer to a question. After the 5th goal of a day she comes down into the garden with a gift; for one gnomium she carries the next gnome who dies, is tied or lands in the oven, microwave, fireplace, aquarium or fridge back home (saved with the game) |
| Perf | a log watcher (local only) especially for betatesting |
| GnomeUpdater | installs and updates the mods from this repository (a plugin, goes into `Plugins/`) |

Gnome Joint, Weaponry and Geld each carry the save table that keeps item numbers right across saves - keep at least one of them on.

## Files

- `manifest.json` - the list GnomeUpdater reads (name, version, file, sha256, size).
- `mods/<Mod>-<version>.dll` - the mods.
- `plugins/GnomeUpdater-<version>.dll` - the updater.
- `audio/` - two reggae tracks for `Mods/Audio` (the boombox and the Legendary Blunt play them; GnomeUpdater puts them there): `remstunes-reggae.mp3` by remstunes (the Legendary Blunt's default song) and `fireman.mp3` by firemansuperhero.

This repository contains no files of the game itself.
