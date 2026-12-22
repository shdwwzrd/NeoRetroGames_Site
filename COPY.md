# Game copy

Write the card/page text here, then double-click `tools\apply-copy.bat` to copy it into `games.json`.

Rules (so the script can read this file):
- Each game starts with `## <game-id>`. The id must match `games.json` exactly. Don't rename these lines.
- Under it, write `### blurb` and/or `### description`.
- **blurb**: 1-2 sentences, shown on the card and at the top of the game page. Plain text on one line (or several lines; they're joined).
- **description**: longer text for the game page. Separate paragraphs with a blank line.
- Leave a section empty to leave that game's existing text alone. Text you write replaces what's in `games.json`.
- Formatting in a **description** (the blurb is plain text):
  - A blank line starts a new paragraph. Lines with no blank line between them are joined into one paragraph.
  - `## Heading` on its own line makes a subheading.
  - Lines starting with `- ` make a bullet list (keep the bullets together, no blank lines between them).
  - `**bold**` makes bold text.
  - A leading `> ` on lines is ignored, so text pasted from a quoted block still works.
- Quotes and accents are fine.
- `<!-- comments like this -->` are ignored.

---

## tiles-gbc
<!-- Tiles (GBC) -->
### blurb

### description


## rayne-the-rogue-2-gba
<!-- Rayne the Rogue 2 (GBA) -->
### blurb

### description


## rayne-the-rogue-2-gbc
<!-- Rayne the Rogue 2 (GBC) -->
### blurb

### description


## rayne-the-rogue-2-gb
<!-- Rayne the Rogue 2 (GB) -->
### blurb
A maze-chase action roguelike for the original Game Boy. Die, spend your coins in the shop, and try again until you reach the magic lamp.
### description
After barely escaping the dragon's lairs, Rayne travelled the world in search of the next big adventure. Then came a rumour of a magic lamp hidden deep in a castle, guarded by vicious creatures that hunt down any interloper. Help Rayne find a way through the castle and avoid the beasts to reach the lamp.

Rayne the Rogue 2 is a fast, Pac-Man-style maze chase wrapped in a roguelike. You start each run with very little. Collect the treasure on every level, dodge the four castle wolves, and push as deep as you can. When you fall, you go back to the shop and spend the coins you collected on new skills, so your next run goes further. The goal is level 20, where the magic lamp is waiting.

## Features
- **Four castle wolves**, each with its own way of hunting you: one chases, one ambushes, one flanks, one keeps its distance. They scatter, chase and flee in waves, and get faster as the levels climb.
- **Potions**: fire (scares and burns the wolves), invisibility, speed and illusion (a decoy that pulls the wolves away).
- **Rings** you find and equip, with a few charges each: invisibility, illusion, speed and fire.
- **Traps** from level 5 on: cold traps slow you, freeze traps stop you in place, bomb traps hurt. Sense and disarm them with the right skill.
- **The shop**: spend coins on Magic Shield, Luck, Resistance and Sense and Disarm.
- **Treasure** on every level, with pearls, rubies and amethysts when your luck is high.
- **Relics**: the harp, the candelabra, the diamond, the dragon egg and the four magic rings. Each one can only be found once, so hunt them all down.
- **Three save files** kept in the cartridge's battery-backed RAM. Your coins, upgrades and relics carry over between runs.

## Now on Game Boy

This is the full story mode on the original Game Boy (DMG): the same castle, shop and 20 levels, drawn in the four shades of the Game Boy screen. It is a 128 KB ROM with battery-backed saves.

- **Original Game Boy**: play it on a flash cart (EverDrive, EMS, GB Flash...). It was tested on a real DMG from the first level to the lamp.
- **Emulators**: mGBA, SameBoy, BGB, Emulicious and other Game Boy emulators.
- It should also run on Game Boy Pocket, Color and Advance (not tested yet).
- Story mode only: there is no separate arcade mode in this version.

## Controls
- **D-pad**: move (Rayne keeps going in the last direction)
- **A**: left ring / confirm
- **B**: right ring / back
- **START**: pause
- **SELECT**: delete a save file on the file list


## rayne-the-rogue-2-arcade-gb
<!-- Rayne the Rogue 2: Arcade Version (GB) -->
### blurb
The fast, no-frills arcade run of Rayne the Rogue 2 on the original Game Boy. Grab the treasure, dodge the castle wolves and race to the magic lamp.
### description
Rayne the Rogue 2: Arcade Version is a quick Pac-Man-style maze chase for the original Game Boy. There is no shop and no saved character: every run starts fresh, so it is pure skill. Collect the treasure on every level, dodge the four castle wolves and push as deep into the castle as you can. The goal is level 20, where the magic lamp is waiting.

## Features
- **Four castle wolves**, each hunting you in its own way. They scatter, chase and flee in waves, and get faster as the levels climb.
- **Potions** you can grab along the way: fire (scares the wolves) and invisibility, plus an illusion decoy that pulls the wolves away.
- **Rings on two buttons**: A uses the fire ring and B uses the invisibility ring.
- **Two castle mazes** and **20 levels**, ending at the magic lamp.
- **A rank on the win screen**, based on how much life you have left when you reach the lamp.
- **Sound on or off** from the pause menu, remembered by the cartridge.

## Now on Game Boy

This is the arcade version drawn for the original Game Boy (DMG), in the four shades of its screen. It is a 64 KB ROM with battery-backed memory for the sound setting. Want the full roguelike with the shop, upgrades, rings and relics, and saved characters? Look for the story mode version.

- **Original Game Boy**: play it on a flash cart (EverDrive, EMS, GB Flash...). It was tested on a real DMG from the first level to the lamp.
- **Emulators**: mGBA, SameBoy, BGB, Emulicious and other Game Boy emulators.
- It should also run on Game Boy Pocket, Color and Advance (not tested yet).

## Controls
- **D-pad**: move (Rayne keeps going in the last direction)
- **A**: fire ring / confirm
- **B**: invisibility ring
- **START**: pause (in the pause menu, UP is sound on, DOWN is sound off, hold B for 3 seconds to go back to the title)


## rayne-the-rogue-2-gg
<!-- Rayne the Rogue 2 (Game Gear) -->
### blurb

### description


## rayne-the-rogue-2-playdate
<!-- Rayne the Rogue 2 (Playdate) -->
### blurb

### description


## omega-horizon-gba
<!-- Omega Horizon (GBA) -->
### blurb

### description


## omega-horizon-playdate
<!-- Omega Horizon (Playdate) -->
### blurb

### description


## cr8zy-playdate
<!-- CR8ZY (Playdate) -->
### blurb

### description


## spades-playdate
<!-- Spades (Playdate) -->
### blurb

### description


## leanna-the-lion-gb
<!-- Leanna the Lion (GB) -->
### blurb
Leanna may be a lion, but she knows what she wants: fresh meat from her favorite restaurant. The zoo had to close!
### description
> Run through the restaurant, eat everything that walks past and don't get eaten, trampled, caged or tranquilized.
> Short, fast arcade rounds for when you have a few minutes. Beat your best score and put your initials on the board.
>
> ## Now on Game Boy
>
> The Game Boy (DMG) version is a full 4-lane port with a title screen, a story intro, a saved top 8 with 3-letter
> initials like an old arcade cabinet, and sound on/off. It is a 32 KB ROM.
>
> - **Original Game Boy**: play it on a flash cart (EverDrive, EMS, GB Flash...). It was tested on a real DMG.
> - **Emulators**: mGBA, SameBoy, BGB, Emulicious and other Game Boy emulators.
> - It should also run on Game Boy Color and Advance in compatibility mode (not tested yet).



## rayne-the-rogue-2-arduboy
<!-- Rayne the Rogue 2 (Arduboy) -->
### blurb
A maze-chase action roguelike for the Arduboy. Die, spend your coins in the shop, and try again until you reach the magic lamp.
### description
After barely escaping the dragon's lairs, Rayne travelled the world in search of the next big adventure. Then came a rumour of a magic lamp hidden deep in a castle, guarded by vicious creatures that hunt down any interloper. Help Rayne find a way through the castle and avoid the beasts to reach the lamp.

Rayne the Rogue 2 is a fast, Pac-Man-style maze chase wrapped in a roguelike. You start each run with very little. Collect the treasure on every level, dodge the four castle guards, and push as deep as you can. When you fall, you go back to the shop and spend the coins you collected on new skills, so your next run goes further. The goal is level 20, where the magic lamp is waiting.

## Features
- **Four castle guards**, each with its own way of hunting you. They scatter, chase and flee in waves, and get faster as the levels climb.
- **Potions**: fire (scares and burns the guards), invisibility, speed and illusion (a decoy that pulls the guards away).
- **Rings** you find and equip, with a few charges each: invisibility, illusion, speed and fire.
- **Traps** from level 5 on: cold traps slow you, freeze traps stop you in place, bomb traps hurt. Sense and disarm them with the right skill.
- **The shop**: spend coins on Magic Shield, Luck, Resistance and Sense and Disarm.
- **Relics**: each one can only be found once, so hunt them all down.
- **One saved game** kept on your Arduboy. Your coins, upgrades and relics carry over between runs.

## The demo
The free demo is the first 5 levels with one life, no shop and no saves. Share it with your friends: you are welcome to pass the demo on, unmodified.

## Playing it
- **Arduboy and Arduboy FX**: open the `.arduboy` file with Arduboy Toolbox (or any Arduboy game loader) and upload it.
- **Emulators**: Arduboy emulators such as ProjectABE can load the `.arduboy` file too.

## Controls
- **D-pad**: move (Rayne keeps going in the last direction)
- **B**: use the left ring
- **A**: use the right ring / confirm
- **A + B together**: pause
- **A + B on the title screen**: delete the saved game (it asks first)


## cr8zy-arduboy
<!-- CR8ZY (Arduboy) -->
### blurb
Crazy 8s for the Arduboy. Match the top card, play your 8s wild, and be first out. Play a friend, or take on Easy, Medium and Hard computer players.
### description
CR8ZY is the classic card game Crazy 8s for the Arduboy. Match the top card of the discard pile by suit or number, play an 8 to change the suit, and be the first to get rid of every card. The cards left in the other hands score points for the winner: first to 100 (2 players) or 200 (4 players) wins the game.

## Features
- **2 or 4 players.** Every seat is a human (pass and play on one Arduboy) or a computer.
- **Three computer players**: Easy, Medium and Hard. The Hard player counts the cards.
- **Options**: a draw limit (3 draws a turn) and special cards (2 makes the next player draw 2, jack skips, ace reverses play).
- **Big, clear cards** with a sliding hand and a hint above the cursor for special cards.
- **Saved games**: the game is kept on your Arduboy every turn, so you can CONTINUE where you left off.
- **Sound on or off**, remembered by your Arduboy.

## The demo
The free demo is a quick 2 player game against a Medium computer player, first to 50, with no options and no saves. Share it with your friends: you are welcome to pass the demo on, unmodified and free of charge.

## Playing it
- **Arduboy and Arduboy FX**: open the `.arduboy` file with Arduboy Toolbox (or any Arduboy game loader) and upload it.
- **Emulators**: Arduboy emulators such as ProjectABE can load the `.arduboy` file too.

## Controls
- **LEFT / RIGHT**: move the cursor over the discard pile, the draw pile and your cards
- **A**: play the card, or draw
- **B**: pause menu
