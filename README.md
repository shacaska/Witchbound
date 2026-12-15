# Witchbound Tracker

A pencil-free, eraser-free version of the **Witchbound** player sheets. Open it on your phone at the table, tap bubbles instead of shading them, and your progress saves on its own.

> Unofficial fan tool for personal play, not affiliated with the game's publisher. The map and character art in `img/` are photos of my own copy of the game.

## What's in it

| Tab | Paper sheet | Contents |
|---|---|---|
| **Witch** | Character sheet (left side) | Hearts, Magic and Luck bubbles · Poisoned and Jinxed conditions (they lock the max bubbles automatically) · Coins counter · Familiar name, Energy and ability slot |
| **Kit** | Character sheet (right side) | Basic Actions 1 and 2 · 3 Tools with a Damaged toggle · 4 Spells · 6 Prompts · 2 Gifts with quantity bubbles |
| **Brew** | Sheet 2 | 7 Potions and 14 Ingredients with quantity bubbles |
| **Quests** | Quest sheets + Sheet 2 | Main Quests (12) and Side Quests (24) with entry number, notes and completed tick · Keywords (50), sorted A–Z and searchable as you type · Discoveries A–P · Achievements A–R |
| **Island** | Coven Cove map | 8 Broomway records (scene, location, details) · a free notes area |

### Rules where you need them

Every section has a collapsible **Rules** box with the glossary rules that apply to it, such as Action Numbers under Basic Actions, brewing under Potions and quest rules under Quests. The 📖 button in the header opens a searchable reference for the general rules: entries, choices, POIs, NPCs, Encounters, Advantage, dice rolling, multiple players and tips. The rules are paraphrased from the rulebook.

### Built-in reminders

- Hearts drop to 0 → it tells you to read **entry 4000**.
- Every 3rd Achievement → it tells you to **READ ENTRY 4003**.
- The same item named in two spaces of one section gets flagged, as the inventory rules don't allow it.
- **Spend 1 Luck · re-roll** button takes a Luck point off for you.
- Completing a Main Quest offers to restore Hearts, Magic and Energy. There's also a manual restore button on the Witch tab.
- You can't spend Coins you don't have.
- The Island tab has a **Bookmark** field for the scene you stopped in.

### Saving

Progress saves automatically after every change. The dot on **💾** in the header is green when everything's saved and amber while saving. Tap 💾 to save on demand.

- **Several windows are safe:** if the tracker is open in more than one place, such as a Chrome tab and the home-screen app, they stay in sync. A window only writes when you've changed something in it, and never overwrites newer progress saved by another window.
- **Backups:** a snapshot is kept every 10 minutes of play and every time you tap 💾. To roll back, go to **⚙ → Restore an earlier save** (the last 25 are kept).
- **Export / Import** in ⚙ moves a campaign to another device. **Start a new game** wipes the sheets, but backs them up first.

## Turn on GitHub Pages

1. In this repo, go to **Settings → Pages**.
2. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, **folder: / (root)**, then **Save**.
3. After a minute or two the tracker is live at `https://shacaska.github.io/witchbound/`.
4. Open that link in Chrome → **⋮ menu → Add to Home screen / Install app**. It opens full-screen like an app and works with no signal.

## Files

- `index.html`: the whole app (HTML, CSS and JS in one file, no build step, no dependencies)
- `manifest.webmanifest` + `icon-*.png`: let you install it to the home screen
- `img/`: map of Coven Cove, plus every Reni and familiar sticker portrait (tap a portrait in the app to change it)
- `sw.js`: offline support (network-first, so updates you push show up next time you're online)
