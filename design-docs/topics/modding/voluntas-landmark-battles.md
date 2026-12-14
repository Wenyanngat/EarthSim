# Voluntas: Landmark Battles

[Game design index](../../GAME_DESIGN.md) · [Feature catalog](../../catalog.json)

Voluntas Devina 1.4.0 is a two-nation duel mod for Earth Simulator. Play against a bot or invite a friend through Steam. In a solo duel, you can take command of regiments in tactical battles for cities, capitals and military bases.

## Install

1. Use Earth Simulator **2.2.4**. The manifest sets 2.2.4 as the minimum, and the duel map preview requires that exact game version.
2. Extract the 1.4.0 package (`voluntas-landmark-battles-formation-stage6.zip`) into the game's `mods` folder. Keep `mod.json` and the accompanying files together in one folder directly under `mods`.
3. Enable **Voluntas — Landmark Battles** in Workshop and restart the game. For a Steam duel, both players need the same game and mod versions.

## Start a duel

Open the Voluntas duel lobby from the main menu. Choose Continents, Islands or Pangaea and a square map of 25, 40, 60, 80 or 100 cells per side. The panorama previews the generated map. If there is no room for two capitals, choose **New seed** and try again.

- **Against a Bot.** Choose Easy, Medium, Hard or Apollyon. Set your avatar and nation colour, mark your seat **Ready**, then select **Start Game**.
- **Steam.** Launch the game through Steam, choose Steam in the lobby and use **Invite a friend**. Both players set up their seats and select **Ready**. The host can start once the guest has loaded the map preview.

## Play on the world map

Each player represents a deity tied to one nation. Mana accrues as years pass and pays for deeds. Use the HUD to inspect your nation, choose a deed, switch map layers or enter Walk through your avatar. The Apostle Council gives you a choice of candidates when it presents an offer. The last surviving nation wins. If both nations fall in the same simulation tick, the duel ends in a draw.

## Fight a landmark battle

In a solo duel, eligible land combat at a city, capital or military base opens an offer if your nation is attacking or defending. The offer pauses the world and shows the troop count and regiment composition of each side.

- **Accept** opens the tactical battlefield.
- **Quick battle** resumes map combat and lets the simulation resolve the attack.
- **Decline** is available to the attacker and orders the attacking regiments to regroup.

Left-click a regiment marker or drag a selection box to select regiments. Left-click terrain to move the selection. Hold the right mouse button to rotate the camera, use WASD to pan and scroll to change altitude. **Advance** and **Hold** issue orders. **Line**, **Column** and **Spread** change formation. With no selection, the order buttons apply to all friendly regiments.

The game returns to the world map when the battle ends. A completed battle reports casualties by regiment, and a victorious attacker captures the contested tile. **Abort** exits the scene before applying a result. Steam duels use map combat.

## Source files

The following paths are relative to the root of the released mod package.

- `mod.json` declares the version, code patches and script load order.
- `lobby-screen.js`, `lobby-state.js` and `panorama.js` handle setup and the preview. `network-duel.js` hands the staged world to the Steam room.
- `landmark-global.js` prepares offers and applies outcomes. `landmark-scene.js`, `landmark-combat.js`, `landmark-navigation.js` and `landmark-formation.js` handle the tactical scene.
