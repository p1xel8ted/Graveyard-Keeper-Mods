# Graveyard Keeper Mods

39 BepInEx 5 mods for [Graveyard Keeper](https://store.steampowered.com/app/599140/). Pick the ones you want from the [mod list](#mod-list). Each mod links to its download on Nexus Mods.

[Installation](#installation) · [Settings and updates](#settings-and-updates) · [Saves and removal](#saves-and-removal) · [Troubleshooting](#troubleshooting) · [Contributing](#contributing)

## Installation

**Using Max Buttons Redux or Queue Everything?** Install [Rest In Patches](https://www.nexusmods.com/graveyardkeeper/mods/125) as well. Neither mod will load without it.

### Vortex on Windows

1. Install the [Graveyard Keeper Vortex extension](https://www.nexusmods.com/site/mods/571) and use Vortex to manage the game. If you have both Steam and GOG copies, choose the one you play.
2. On the **Mods** tab, click **Install BepInEx 32-bit** for the current Steam or GOG release.
3. Use **Mod Manager Download** on each mod's Nexus page, then install, enable and deploy the mods in Vortex.

### Manual installation

Download the [Graveyard Keeper BepInEx 5 Pack](https://www.nexusmods.com/graveyardkeeper/mods/79). Choose the pack that matches the **game executable**, even if your operating system is 64-bit.

| Game build | Pack |
| --- | --- |
| Current Windows release on Steam or GOG, including Wine and Proton | Windows 32-bit |
| Older 64-bit Windows copy | Windows 64-bit |
| Native Linux | Linux 32-bit for `Graveyard Keeper.x86` or Linux 64-bit for `Graveyard Keeper.x86_64` |
| Native macOS | macOS Universal |

1. Extract the **BepInEx pack** into the main game folder. On Steam, that's usually `steamapps/common/Graveyard Keeper/`.
2. Extract each **mod ZIP** into the `BepInEx/` folder you just installed. Keep the folders inside the ZIP intact so the translations sit alongside the mod.
3. Check the result. For example, Save Now should be at `BepInEx/plugins/SaveNow/SaveNow.dll`.

For native Linux and macOS, the pack includes a `run_bepinex.sh` launcher. See the [pack page](https://www.nexusmods.com/graveyardkeeper/mods/79) for platform-specific instructions.

## Settings and updates

Press **F1** in-game to open Configuration Manager, included in the pack. You can also close the game and edit the `.cfg` files in `BepInEx/config/`. The keybindings below are the defaults.

The mods use the game's selected language and fall back to English for missing translations. The section and setting names in the `.cfg` files stay in English.

At startup, the mods check for updates. Click a notice on the main menu to open the mod's Nexus page. To opt out for a mod, turn off **Check for Updates** and restart the game. GitHub checks Nexus every 12 hours for changes to the [version list](versions.json). The game caches the list for four hours.

## Mod list

[Menus and display](#menus-and-display) · [Travel and storage](#travel-and-storage) · [Crafting and farming](#crafting-and-farming) · [Economy and progression](#economy-and-progression) · [Life in the graveyard](#life-in-the-graveyard)

### Menus and display

| Mod | What it does |
| --- | --- |
| [Save Now](https://www.nexusmods.com/graveyardkeeper/mods/41) | Press **K** to save. Schedule autosaves, save at the start of a day or on exit, restore your position and pin your last save. [Dungeon restrictions apply](#save-now). |
| [New Game At Bottom](https://www.nexusmods.com/graveyardkeeper/mods/43) | Moves **New Game** below your existing saves. |
| [No Intros](https://www.nexusmods.com/graveyardkeeper/mods/47) | Skips the publisher and developer logos at launch. |
| [Show Me Moar](https://www.nexusmods.com/graveyardkeeper/mods/81) | Adds ultrawide support, camera zoom, HUD scaling and positioning, plus a Windows fix for blurry graphics on high-DPI displays. |
| [Fog Be Gone](https://www.nexusmods.com/graveyardkeeper/mods/46) | Clears fog by default. You can also turn off wind and rain separately. |
| [Thoughtful Reminders](https://www.nexusmods.com/graveyardkeeper/mods/52) | Gives you a morning reminder about the day's visitors and events. Can also flag ripe crops and people waiting for confession. |
| [Dead Giveaway](https://www.nexusmods.com/graveyardkeeper/mods/159) | Shows work efficiency above your zombies, with optional white skull counts and job names. Press **B** to hide or show the labels. |
| [Rest In Patches](https://www.nexusmods.com/graveyardkeeper/mods/125) | Restores missing crafting arrows, smooths movement and lets you adjust footprint limits and fading. Required by Max Buttons Redux and Queue Everything. |
| [Misc. Bits and Bobs](https://www.nexusmods.com/graveyardkeeper/mods/55) | Adjust player and porter speed, skip the new-game intro, remove cinematic black bars or evict visitors from the church. |

### Travel and storage

| Mod | What it does |
| --- | --- |
| [Beam Me Up Gerry](https://www.nexusmods.com/graveyardkeeper/mods/61) | Use the teleport stone without a cooldown. Press **Z** to open the menu. Unlock destinations as you explore and meet people, or enable custom locations to save your own. |
| [Where's Ma' Storage](https://www.nexusmods.com/graveyardkeeper/mods/62) | Craft from shared storage and expand inventories and stacks. Wells, the zombie mill and remote quarry storage are excluded by default. [Read before removing](#wheres-ma-storage). |
| [Auto-Loot Heavies](https://www.nexusmods.com/graveyardkeeper/mods/51) | Drop a heavy load you're carrying to send it to the nearest suitable stockpile with room. This costs energy by default. |
| [Moar Pallets](https://www.nexusmods.com/graveyardkeeper/mods/157) | Build extra pallets at the wooden and cellar build desks. Crates go to the nearest pallet with room when you load a save or put them down. |
| [Gerry's Junk Trunk](https://www.nexusmods.com/graveyardkeeper/mods/64) | Sell items at the end of the day without visiting a vendor. Wood Processing unlocks the trunk, Engineer expands it and Best Friend improves your cut. Deposits are one-way. |
| [Get Outta Ma Way](https://www.nexusmods.com/graveyardkeeper/mods/88) | Walk through most NPCs and dropped heavy items. You can extend this to other dropped items. |

### Crafting and farming

| Mod | What it does |
| --- | --- |
| [Max Buttons Redux](https://www.nexusmods.com/graveyardkeeper/mods/59) | Set the minimum or maximum crafting quantity in one click and select the maximum trade amount at vendors. Requires [Rest In Patches](https://www.nexusmods.com/graveyardkeeper/mods/125). |
| [Queue Everything](https://www.nexusmods.com/graveyardkeeper/mods/57) | Queue crafts and leave workbenches running. By default, the mod halves fuel requirements and reduces research points for crafts it automates. You can turn off either change. Requires [Rest In Patches](https://www.nexusmods.com/graveyardkeeper/mods/125). |
| [FasterCraft Reloaded](https://www.nexusmods.com/graveyardkeeper/mods/65) | Speed up workbenches, construction and demolition, with separate controls for gardens, compost and zombie stations. Repairs keep their normal speed. |
| [Apple Trees Enhanced](https://www.nexusmods.com/graveyardkeeper/mods/54) | Garden apple trees and berry bushes drop their harvests automatically. You can include beehives and wild berry bushes too. |
| [Where's Ma' Veggies](https://www.nexusmods.com/graveyardkeeper/mods/76) | Harvest nearby ripe plots of the same crop together. By default, you need the Farmer perk and the range is one tile. |
| [The Seed Equalizer](https://www.nexusmods.com/graveyardkeeper/mods/58) | Get more seeds back from gardens and vineyards, or set each type to return just what you planted. |
| [I Neeeed Sticks](https://www.nexusmods.com/graveyardkeeper/mods/56) | Turn one log into 12 sticks at the circular saw. |
| [Moar Wells](https://www.nexusmods.com/graveyardkeeper/mods/158) | Build stone wells and upgrade the nearest eligible well with a pump. You can waive the Engineer requirement for pumps. |
| [Alchemy Research Redux](https://www.nexusmods.com/graveyardkeeper/mods/90) | Preview known alchemy results and refill a workbench with the ingredients from your last mix there. |
| [Decomp Delight](https://www.nexusmods.com/graveyardkeeper/mods/86) | Hover over a studied ingredient to see which alchemy element it yields, such as Chaos, Life or Death. |

### Economy and progression

| Mod | What it does |
| --- | --- |
| [Economy Reloaded](https://www.nexusmods.com/graveyardkeeper/mods/67) | Adjust buying and selling prices separately, turn off stock-based pricing or speed up vendor restocking. Dynamic prices are on by default. |
| [Give Me Moar](https://www.nexusmods.com/graveyardkeeper/mods/70) | Set multipliers for resource drops, crafted items, tech points, faith and donations. |
| [Where's Ma' Points](https://www.nexusmods.com/graveyardkeeper/mods/71) | Adds red, green and blue tech points directly to your totals. Also collects orbs left on the ground when you load a save. |
| [Pray The Day Away](https://www.nexusmods.com/graveyardkeeper/mods/72) | Hold sermons on any day, speed them up and control whether prayers can be lost or downgraded. |
| [Exhaust-less](https://www.nexusmods.com/graveyardkeeper/mods/42) | Halves energy, sanity and gratitude costs by default. Also extends tool life and speeds up sleep and meditation. |
| [Regeneration Reloaded](https://www.nexusmods.com/graveyardkeeper/mods/66) | Recover health and energy over time. Choose how much you recover and how often. |

### Life in the graveyard

| Mod | What it does |
| --- | --- |
| [Longer Days](https://www.nexusmods.com/graveyardkeeper/mods/53) | Make each day last 1.5×, 2×, 2.5× or 3× the usual 7½ minutes. Defaults to 1.5×. |
| [Bring Out Yer Dead](https://www.nexusmods.com/graveyardkeeper/mods/73) | Adjust the donkey's speed. After the strike, choose up to four delivery times on delivery days and get a warning when carrots run low. |
| [Add Straight To Table](https://www.nexusmods.com/graveyardkeeper/mods/49) | Skips the confirmation when you select a body part to remove at the autopsy table. |
| [Grave Changes Redux](https://www.nexusmods.com/graveyardkeeper/mods/89) | Sets eligible grave items to 30 base quality after you talk to the bishop and collect your tools. You can also boost decorations and toggle the white skull limit. |
| [Keepers Candles](https://www.nexusmods.com/graveyardkeeper/mods/87) | Keeps candles and incense lit indefinitely. Put them out to pick them up again. Enabling normal burn-down disables refunds. |
| [I Build Where I Want](https://www.nexusmods.com/graveyardkeeper/mods/60) | Press **Q** to build outside the usual zones. The refugee camp is excluded, and building collision stays on by default. |
| [Trees No More](https://www.nexusmods.com/graveyardkeeper/mods/50) | Stops felled trees from growing back while the mod is installed. Removes stumps automatically by default. |
| [No Time For Fishing](https://www.nexusmods.com/graveyardkeeper/mods/44) | Skip the wait and fishing mini-game, or choose **Auto Hook Only** to reel in the fish yourself. |

## Saves and removal

**Back up your save folder before changing inventory sizes or removing mods.** Close the game and copy the whole folder somewhere safe. On Windows, paste `%USERPROFILE%\AppData\LocalLow\Lazy Bear Games\Graveyard Keeper` into File Explorer. The Vortex extension also has an **Open Save Games Folder** button.

### Where's Ma' Storage

Vanilla chests can return to their original size when you load a save without the mod. Items beyond the available slots can become inaccessible.

1. With the mod still installed, move excess items out of expanded chests and reduce your personal inventory to 20 slots or fewer. Do this for each save you play before changing the setting.
2. Press **F1**, open **Where's Ma' Storage!** and turn off **Modify Inventory Size**.
3. If you get an overflow warning, choose **No** to make more room and try again. Choosing **Yes** drops the excess items at your feet or beside each affected chest.
4. Collect any drops and save. Check your other saves with the smaller inventories before quitting the game and removing the mod.

**Stacking.** Avoid combining mods that change the same inventory or stack sizes. Items added to a stack take on its durability. With **Chisel Stacking** or **Pen Paper Ink Stacking** enabled, a craft that normally uses durability consumes a whole chisel or Pen and Ink, even if you only have one.

### Save Now

Manual saves, new-day saves and saving on exit are skipped in dungeons. Leave the dungeon before using **Save and Exit**. If you use the backup option, copy the `BepInEx/plugins/SaveNow/SaveBackup/` folder somewhere safe before removing the mod.

### Gerry's Junk Trunk

A completed Junk Trunk works as an ordinary trunk after you remove the mod. Gerry stops collecting and paying for items.

## Troubleshooting

- **F1 does nothing.** Check that you installed the pack for your game build and that Configuration Manager is in `BepInEx/plugins/`. If you're using Vortex, check that your mods are enabled and deployed.
- **One mod is missing.** Check for an extra `plugins/` folder inside `BepInEx/plugins/`. For Max Buttons Redux and Queue Everything, check that Rest In Patches is installed and enabled.
- **The game crashes or a mod fails to load.** Open `BepInEx/LogOutput.log` after the failed launch. Search for the mod name and the first error. If startup got far enough, the **Graveyard Keeper Mod Summary** section lists the game version, platform and loaded plugins.

[Open a GitHub issue](https://github.com/p1xel8ted/Graveyard-Keeper-Mods/issues/new) or leave a comment on the mod's Nexus page. Include the mod and game versions, your platform and storefront, what you did and what happened. Attach the log if available, after removing any personal information.

For a chat, join [Graveyard Keeper Modding on Discord](https://discord.gg/Dy5ApMYYY8).

## Contributing

[Pull requests](https://github.com/p1xel8ted/Graveyard-Keeper-Mods/pulls) are welcome, including fixes and translations. Describe what you changed and how you tested it.

### Translations

Copy the mod's English file in `src/<ModName>/lang/` and change the language code in the filename. For example, [DeadGiveaway.en.json](src/DeadGiveaway/lang/DeadGiveaway.en.json) becomes [DeadGiveaway.bg.json](src/DeadGiveaway/lang/DeadGiveaway.bg.json) for Bulgarian.

Translate the values and keep the keys, placeholders like `{0}` and formatting intact. To test your file, put it beside the English file in `BepInEx/plugins/<ModName>/lang/` and restart the game with the matching language selected.

## Licence and credits

Thanks to [AcTePuKc](https://github.com/AcTePuKc) for [translating 39 mods and GYK Configuration Manager into Bulgarian](https://github.com/p1xel8ted/Graveyard-Keeper-Mods/pull/1).

Mods based on earlier work credit the original authors on their Nexus pages. The source is licensed under the [GNU General Public License v3.0](LICENSE).

If you enjoy the mods, you can endorse them on Nexus or [support my work on Ko-fi](https://ko-fi.com/p1xel8ted).
