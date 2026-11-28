# Rogue Sidekick

**An unofficial companion app for Mini Rogue.**

Rogue Sidekick replaces the character card while you play the original Mini Rogue solo 9 cards dungeon game (not expansion). It tracks your hero's HP, Armor, Food, Gold, XP and rank, your spells and where you are in the dungeon, and it runs combat against monsters and bosses with dice, cinematic battle scenes and a storybook cut-paper look.

**Try the demo:** [dbkungfu.github.io/rogue-sidekick](https://dbkungfu.github.io/rogue-sidekick/)

> The demo is for trying the app out. For your own games, please host your own copy (see [Play on your phone](#play-on-your-phone)) or run it locally, so you control your version and your saved runs. The demo may change or be reset at any time.

![Preview](docs/preview.png)

![Night mode](docs/preview-dark.png)

**A monster fight, start to finish:**

<img src="docs/fight.gif" alt="Animated monster fight: tap Fight monster, roll the dice, deal damage, victory" width="260">

> **You still need the Mini Rogue cards.** This app replaces the character card; play the dungeon cards as usual.

> Rogue Sidekick is fan-made and is not affiliated with or endorsed by the designers or publishers of Mini Rogue. The app follows the original 9-card print-and-play rules; all art in the app is original.

## How to play

1. **Pick a hero:** tap New run (bottom of the screen), pick a hero, then choose In-app or My dice. You start on the Map. You can flip between the two any time with the **In-app / My dice** switch at the top of the Dungeon map.
2. **Play your room card:** use Room roll or Gain a spell on the Map. Update Gold, Food and HP on Stats.
3. **Fight monsters:** Map → Fight monster opens the battle screen (up to 2 monsters per area). In a boss area, play your room cards first, then tap **Boss**. Cast spells in battle.
4. **Roll and hit:** one roll per attack. With My dice, a banner reminds you to roll your real dice (and to roll a bonus die after a 6); tap the faces you got, then Deal damage.
5. **Move on:** Map → Next area (uses 1 Food). Beating a boss moves you on automatically.
6. **Oops?** Tap Undo.

## Features

- **Hero picker:** Knight (Casual), Adventurer (Normal), Rogue (Hard) or Doomed (Impossible), each with its own starting stats.
- **Combat:** monster and boss fights. You roll one attack die per rank; a 1 misses, a 6 offers an optional bonus die, and any die can be rerolled for 2 HP or 1 XP.
- **Dice modes:** **My dice** lets you roll your physical dice and tap in the results, with a parchment banner reminding you to roll; **In-app** rolls 3D dice for you. You choose at the start of every run and can switch any time with the push switch on the Map.
- **Spells:** Fire, Ice, Poison and Heal. You can hold up to 2 (duplicates allowed), and cast or drop them.
- **Ranks:** XP resets after each rank-up (6, 12 and 18 XP). Losing XP at 0 drops a rank, and extra XP at Rank IV heals HP.
- **Dungeon:** a Map page with all 14 areas over 5 named levels (Black Sewers to the Sunken Keep of Og) and a named boss at the end of each level. Beating a boss earns XP and Gold, then a Treasure roll: on a 5 or 6 you roll again for an item. Monsters and bosses use their card names, from Undead Soldier to Og's Remains. **Next area** uses 1 Food (or costs 2 HP if you're starving), and a **Pit** drops you to the area directly below on the next level. Like the board game, you can't leave a fight, and you must beat each boss to move on.
- **Extras:** a built-in how-to guide (with the app version), a run log, undo, 3D dice rolls, scroll-style page changes, a day/night theme toggle (it follows your phone's setting until you choose), and cinematic sound effects you can switch off with the speaker button (top right).

## Run it locally

1. Download or clone this repository.
2. Open the folder and double-click `index.html`.
3. It opens in your web browser and is ready to play. Your progress is saved in that browser.

## Play on your phone

Phones work best when the app is opened from a web address rather than as a file. Host it online with one of the options below, open the link in Chrome on your phone, then tap **⋮ → Install app** (or **Add to Home screen**). It then gets its own icon, opens full-screen and works offline.

> These are just two free options that work well; this project is not affiliated with GitHub or Netlify.

### GitHub Pages

1. Create a new repository on GitHub and upload all the files in this folder (including the hidden `.github` folder).
2. In the repository, open **Settings → Pages**.
3. Under **Source**, choose **GitHub Actions**. The included workflow publishes the site for you.
4. After a minute or two, your link appears at the top of that page, usually `https://<your-username>.github.io/<repo-name>/`.

### Netlify

1. Sign in to Netlify and go to **Add new site → Deploy manually** (Netlify Drop).
2. Drag this whole folder onto the upload area.
3. Netlify gives you a link straight away; you can rename it in **Site settings**.

## Project structure

```
index.html              the app (HTML, CSS and JavaScript in one file)
manifest.webmanifest    makes the app installable
sw.js                   service worker for offline play
icons/                  app icons
docs/preview.png        screenshot used in this README (day theme)
docs/preview-dark.png   screenshot used in this README (night theme)
docs/fight.gif          animated monster fight used in this README
LICENSE.md              license terms (free for non-commercial use)
```

## License

Rogue Sidekick is **free for non-commercial use**. You may use, share and modify it for personal, hobby, educational and other non-commercial purposes, but you may not sell it or use it commercially. It is licensed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0); see [LICENSE.md](LICENSE.md) for details.
