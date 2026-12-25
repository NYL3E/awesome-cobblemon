# Awesome Cobblemon [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools, add-ons, data and guides for [Cobblemon](https://cobblemon.com/), the open-source Pokémon mod for Minecraft.

Every add-on below was opened and compared with the code of Cobblemon 1.8.4 on December 23, 2026: it accepts this version, and the parts of the mod it calls still exist. We read the code, we did not play each of them. Add-ons that break have their own section, with what to do. 76 add-ons made the list out of the 170 most downloaded ones.

This list is kept by the team of [PokéNyle](https://pokerayou.academy/en/), a French Cobblemon server. We are not affiliated with the Cobblemon team, Nintendo or Mojang. Our own pages carry a ★ so that you know.

## Contents

- [Start here](#start-here)
- [Web tools](#web-tools)
- [Guides](#guides)
- [Add-ons](#add-ons)
- [Known problems with 1.8.4](#known-problems-with-184)
- [Modpacks](#modpacks)
- [Data](#data)
- [Make your own add-on](#make-your-own-add-on)
- [Related projects](#related-projects)

## Start here

- [Cobblemon](https://modrinth.com/mod/cobblemon) - The mod itself, for Minecraft 1.21.1, on Fabric and NeoForge.
- [Source code](https://gitlab.com/cable-mc/cobblemon) - Under the Mozilla Public License 2.0, with the public bug tracker.
- [Discord](https://discord.gg/cobblemon) - The server of the Cobblemon team.
- [r/cobblemon](https://www.reddit.com/r/cobblemon/) - Questions, builds and screenshots.

## Web tools

Tools marked with ★ are made by the team that maintains this list.

### Find a Pokémon

- [Cobbledex](https://www.cobbledex.info/) - Pokédex with spawns, drops, habitats and evolution data, in several languages.
- [CobblemonSpawns](https://cobblemonspawns.com/) - Spawn database with a seed map and a biome finder. It publishes its data sources.
- [Where to find](https://pokerayou.academy/en/cobblemon-spawn-locations/) ★ - How spawning works, and where each species appears, read from the 1,591 spawn files.
- [Habitats](https://pokerayou.academy/en/cobblemon-habitats/) ★ - The 51 habitats in 3D pictures, with the Pokémon each one attracts.
- [Cobblemon tracker](https://pokerayou.academy/en/cobblemon-tracker/) ★ - Check off the 905 species, or read your game file: it says what to evolve next and which biome to visit, and compares two lists by link.

### Build a team

- [Pocketcraft tools](https://pocketcraft.net/tools) - Team builder, spawn tool, spawn tracker and item drops lookup.
- [PokeTools for Cobblemon](https://www.poketools.com/cobblemon) - Spawn finder, team builder, biome browser and commands.
- [Cobblemon Tools](https://cobblemon.tools/) - Pokédex, movesets and team builder.
- [Pokémon Showdown calculator](https://calc.pokemonshowdown.com/) - The reference damage calculator. Cobblemon battles run on Showdown.

### Repair and create

- [Mod checker](https://pokerayou.academy/en/cobblemon-mod-checker/) ★ - Drop your mods folder: it reads each mod in your browser and says which one breaks Cobblemon 1.8.4.
- [167 add-ons by use](https://pokerayou.academy/en/cobblemon-addons/) ★ - Version, loader and what each one needs, with the result on 1.8.4.
- [Crash log reader](https://pokerayou.academy/en/cobblemon-crash-log-reader/) ★ - Drop a crash report: it names the mod at fault and the known bug, when there is one.
- [Pack Doctor](https://cobble-hub.com/modpack-scanner.html) - Reads the export of a modpack, finds missing dependencies and duplicate mods.
- [Settings checker](https://pokerayou.academy/en/cobblemon-config/) ★ - What the 118 settings of `main.json` do, when a change counts, and a checker that says whether the game will read your file.
- [mclo.gs](https://mclo.gs/) - Share a log file with a short link when you ask for help.
- [Catch rate calculator](https://pokerayou.academy/en/cobblemon-catch-rate/) ★ - The capture formula of 1.8.4, the rate of every species, and which wild Pokémon sleep.
- [Command generator](https://pokerayou.academy/en/cobblemon-command-generator/) ★ - Writes `/spawnpokemon` and `/givepokemon` lines with every property of 1.8.4.
- [Datapack generator](https://pokerayou.academy/en/cobblemon-datapack-generator/) ★ - Custom spawns, starters and drops without writing JSON, and a checker for your files.

## Guides

- [Cobblemon Wiki](https://wiki.cobblemon.com/) - Written with the community, the first place to look.
- [Guides with one search](https://pokerayou.academy/en/) ★ - Type a Pokémon, a move, an item or a recipe: it opens the page that answers.
- [Installation guide](https://pokerayou.academy/en/cobblemon-install-guide/) ★ - Fabric or NeoForge, launcher by launcher, and the exact error messages with their fix.
- [Server setup and memory](https://pokerayou.academy/en/cobblemon-server-setup/) ★ - How to make a Cobblemon server, with the memory it really used, measured with 0, 1, 5 and 10 players.
- [Beginner guide](https://pokerayou.academy/en/cobblemon-beginner-guide/) ★ - What to do first, in order.
- [Pokédex](https://pokerayou.academy/en/cobblemon-pokedex/) ★ - The recipe, scanning, why it does not register, search, commands, and the mods that work with 1.8.4.
- [Missing Pokémon](https://pokerayou.academy/en/cobblemon-missing-pokemon/) ★ - The 120 that Cobblemon 1.8.4 does not have, the add-ons that bring them, and where they spawn.
- [Legendary Pokémon](https://pokerayou.academy/en/cobblemon-legendaries/) ★ - The 94 of them: which add-on brings each one, and how it appears.
- [Legendary Monuments, step by step](https://pokerayou.academy/en/cobblemon-legendary-monuments/) ★ - The 62 Pokémon of that mod: items, recipes, temples and levels. Read from the files of version 8.2.
- [Raid Dens](https://pokerayou.academy/en/cobblemon-raid-dens/) ★ - How to find a den, what each of the seven tiers gives, the 942 bosses, the commands, and how to switch legendary raids on. Tried in the game.
- [Fishing](https://pokerayou.academy/en/cobblemon-fishing/) ★ - What bites where, with which bait and which Lure level, for 160 Pokémon.
- [Poké Snack recipes](https://pokerayou.academy/en/cobblemon-poke-snack/) ★ - Type a Pokémon: the biome and the three seasonings that attract it, for 871 species.
- [Berries](https://pokerayou.academy/en/cobblemon-berries/) ★ - Where the 30 wild ones grow, how to get the 40 others by mutation, and growing times checked in game.
- [Crafting recipes](https://pokerayou.academy/en/cobblemon-crafting-recipes/) ★ - All 789 recipes, with a search field.
- [Poké Balls](https://pokerayou.academy/en/cobblemon-poke-balls/) ★ - The 46 recipes, the three that changed in 1.7, and how to get the GS Ball.
- [Breeding](https://pokerayou.academy/en/cobblemon-breeding/) ★ - Eggs with Cobbreeding: who can breed with whom, and an IV calculator.
- [Evolutions](https://pokerayou.academy/en/cobblemon-evolution-guide/) ★ - What each of the 692 evolutions needs, one by one.
- [Friendship](https://pokerayou.academy/en/cobblemon-friendship/) ★ - What raises it, why it gets stuck, and a calculator for all 905 Pokémon. Tried in the game.
- [Held items](https://pokerayou.academy/en/cobblemon-held-items/) ★ - What each of the 126 does, measured in the battle engine of 1.8.4, how to get it, and which ones you lose for good.
- [Leveling and XP calculator](https://pokerayou.academy/en/cobblemon-leveling/) ★ - What to beat at each level, how Exp. Share and Exp. Candies work, and how many wins are left for any Pokémon. Tried in the game.
- [Mega Evolution](https://pokerayou.academy/en/cobblemon-mega-evolution/) ★ - Which add-ons to install, and where each Mega Stone comes from.
- [Trading](https://pokerayou.academy/en/cobblemon-trading/) ★ - Trade with a friend, and evolve without one.
- [Regional forms](https://pokerayou.academy/en/cobblemon-regional-forms/) ★ - The 64 forms, and the seven that are still missing.

## Add-ons

Fabric and NeoForge tell you which loader the latest version supports. A datapack works with both.

### Battles and trainers

- [Radical Cobblemon Trainers](https://modrinth.com/mod/rctmod) - More than 1,500 trainers from Pokémon ROM hacks who appear in the world, with a level cap that follows your wins. Fabric, NeoForge, [source](https://gitlab.com/srcmc/rct/mod).
- [More Radical Trainers: SV](https://modrinth.com/mod/more-radical-trainers) - Extra trainers with generation 9 teams, for Radical Cobblemon Trainers. Fabric, NeoForge.
- [Rad Gyms](https://modrinth.com/mod/rad-gyms) - Gyms with random teams, one per type, that you enter from ruins in the world. Fabric, NeoForge, [source](https://github.com/gitoido-mc/rad-gyms).
- [Cobblemon Trainer Battle](https://modrinth.com/mod/cobblemon-trainer-battle) - Trainer battles with NPC trainers, and a progression based on items. Fabric, [source](https://github.com/KiwiFlavoredApollo/cobblemon-trainer-battle).
- [Cobblemon Trainer Battle Commands](https://modrinth.com/mod/tbcs) - Commands that manage trainers and start battles, made to be called from NPCs and other mods. Fabric, NeoForge, [source](https://gitlab.com/srcmc/tbcs).
- [Run & Bun: Advanced Trainer AI](https://modrinth.com/mod/cobblemon-recobbled-advanced-trainer-ai) - A stronger trainer AI that follows the Run & Bun documentation, for Radical Cobblemon Trainers. Fabric, NeoForge, [source](https://github.com/Surilexa/Cobblemon-RunAndBunAPI).
- [Cobblemon Raid Dens](https://modrinth.com/mod/cobblemonraiddens) - Raid dens with multiplayer battles against a boosted Pokémon. Fabric, NeoForge, [source](https://github.com/necro50n3/cobblemon-raiddens).
- [Cobblemon Raid Dens Icons](https://modrinth.com/mod/cobblemon-raid-dens-icons) - Shows raid dens on Xaero, JourneyMap and FTB Chunks maps. Fabric, NeoForge, [source](https://github.com/ludwici/CobblemonRaidDenIcons).
- [Cobblemon Trials Edition](https://modrinth.com/mod/cobblemon-trials-edition) - Turns mob spawners and trial spawners into Pokémon trials. Fabric, NeoForge, [source](https://github.com/Lemenok/Cobblemon-Trials-Edition).
- [Cobblemon Battle Extras](https://modrinth.com/mod/cobblemon-battle-extras) - A richer battle screen: turn counters for weather and terrain, better tooltips, keyboard and controller support. Fabric, NeoForge.
- [CobbleStats](https://modrinth.com/mod/cobblemon-cobblestats) - Stat changes, weather and terrain shown during a battle, like on Showdown. Fabric, NeoForge, [source](https://github.com/Flo12344/cobblemon-cobblestats).
- [Cobblemon Move Inspector](https://modrinth.com/mod/cobblemon-move-inspector) - Details of a move during a battle, on the client only. Fabric, NeoForge, [source](https://github.com/starlottemusic/CobblemonMoveInspector).
- [Cobblemon Catch Rate Display](https://modrinth.com/mod/catch-rate-display) - Live catch rate of every Ball during a battle, on the client only. Fabric, NeoForge, [source](https://github.com/Akkiruk/catchrate-display).

### New Pokémon and forms

- [Cobblemon: Mega Showdown](https://modrinth.com/mod/cobblemon-mega-showdown) - Mega Evolution, Z-Moves, Terastallization, Dynamax, Ultra Burst and fusions. Fabric, NeoForge, [source](https://github.com/yajatkaul/Mega_Showdown).
- [Navas ZA Megas](https://modrinth.com/mod/navas-zamega) - The Mega Evolutions of Pokémon Legends: Z-A, on top of Mega Showdown. Fabric, NeoForge.
- [Cobblemon: AllTheMons](https://modrinth.com/mod/allthemons) - A merge of many community packs of missing Pokémon, with the permission of their authors. Fabric, NeoForge, [source](https://github.com/Lvnatic-T/AllTheMons).
- [Cobblemon: AllTheMons x Mega Showdown](https://modrinth.com/mod/allthemons-x-mega-showdown-legacy) - The version of AllTheMons that runs with Mega Showdown. Pick one of the two, never both. Fabric, NeoForge, [source](https://gitlab.com/lvnatic/allthemons-x-mega-showdown).
- [Complete Cobblemon Collection](https://modrinth.com/mod/complete-cobblemon-collection-myths-and-legends-compat) - Models for the 120 Pokémon that Cobblemon 1.8.4 does not have. Its legendaries only spawn in the “w Legendary Spawns” edition. Clashes with Mega Showdown. Fabric, NeoForge, [source](https://github.com/Complete-Cobblemon-Collection-Team).
- [Myths and Legends](https://modrinth.com/mod/cobblemon-myths-and-legends-sidemod) - Key items to carry so that a legendary can appear in the right biome. Fabric, NeoForge.
- [Cobblemon Café](https://modrinth.com/mod/cobble-caf-forms) - Outfits from Pokémon Café ReMix. Fabric, NeoForge.
- [Cobblemon Alatia's Fakemon Pack](https://modrinth.com/mod/cobblemon-alatias-fakemon-pack) - Fan-made Pokémon from the Alatia region. Fabric, NeoForge.
- [Laser's Fakemon Pack](https://modrinth.com/mod/lasers-fakemon-pack) - Fan-made regional variants, convergent forms and new species. Fabric, NeoForge.
- [LivelierPokemon](https://modrinth.com/mod/livelierpokemon) - Pokémon act on the world around them: local weather, buffs, abilities outside of battle. Fabric, NeoForge, [source](https://github.com/necro50n3/livelierpokemon).

### Catching, breeding and shiny hunting

- [Cobbreeding](https://modrinth.com/mod/cobbreeding) - Pokémon breeding and eggs, which Cobblemon does not have on its own. Fabric, NeoForge, [source](https://gitlab.com/ludichat/Cobbreeding).
- [Cobblemon Unchained](https://modrinth.com/mod/cobblemon-unchained) - Catch and knockout streaks that raise the odds of shinies, perfect IVs and hidden abilities nearby. Fabric, NeoForge.
- [Cobblemon Counter](https://modrinth.com/mod/cobblemon-counter) - Counts your catches, knockouts and streaks. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-counter).
- [Cobblemon Spawn Notification](https://modrinth.com/mod/cobblemon-spawn-notification) - Chat and sound alerts, for example when a shiny appears. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-spawn-notification).
- [Catch Indicator](https://modrinth.com/mod/catch-indicator) - Shows on the nameplate whether you have already seen or caught a species, on the client only. Fabric, NeoForge.
- [Cobblemon Rustling Spots](https://modrinth.com/mod/cobblemon-rustling-spots) - Rustling grass and other spots that hide a Pokémon or an item. Fabric, NeoForge, [source](https://github.com/LevelsFR/RustlingSpots-MultiLoader-1.21.1).
- [CobbleSafari](https://modrinth.com/mod/cobblesafari) - A Safari, the Sinnoh Underground and the Distortion World. Fabric, NeoForge, [source](https://github.com/maxigregrze/CobbleSafari).
- [Cobblemon Pokérus](https://modrinth.com/mod/cobblemon-pokerus) - Adds Pokérus. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-pokerus).
- [Only Bottle Caps](https://modrinth.com/mod/only-bottle-caps) - Adds Bottle Caps, and nothing else. Fabric, NeoForge.
- [Cobblemon Utility+ (IVs, EVs, & More)](https://modrinth.com/mod/cobblemon-utility-plus) - Items that change IVs, EVs, gender or shininess. Fabric, NeoForge.
- [Cobblemon Fixed Starter IVs](https://modrinth.com/mod/cobblemon-fixedstarterivs) - Sets the IVs of starter Pokémon. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-fixed-starter-ivs).

### Progression and economy

- [Cobblemon Capture XP](https://modrinth.com/mod/cobblemon-capture-xp) - Your team earns experience when you catch a Pokémon. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-capture-xp).
- [PlayerXP](https://modrinth.com/mod/cobblemon-playerxp) - You earn Minecraft experience from battles. Fabric, NeoForge, [source](https://github.com/chudders1231/PlayerXP).
- [Cobblemon Quests Reloaded](https://modrinth.com/mod/cobblemon-quest-reloaded) - Cobblemon tasks for FTB Quests: catch, defeat, evolve. The maintained fork of Cobblemon Quests. Fabric, NeoForge, [source](https://github.com/Floye-hub/Cobblemon-Quests-Reloaded).
- [Cobblemon Expeditions](https://modrinth.com/mod/cobblemon_expeditions) - Send your Pokémon on timed expeditions. Fabric, NeoForge.
- [Cobblemon: Parting Gifts](https://modrinth.com/mod/cobblemon-release-rewards) - Rewards for releasing a Pokémon. Fabric, NeoForge, [source](https://github.com/anabsolutesloth/cobblemonreleaserewards).
- [CobbleDollars](https://modrinth.com/mod/cobbledollars) - Money and merchants. Fabric, NeoForge.
- [Cobbleloots](https://modrinth.com/mod/cobbleloots) - Loot Balls hidden in the world, like in the main games. Fabric, NeoForge, [source](https://github.com/ResistorCat/cobbleloots).
- [Cobblemon Pasture Loot](https://modrinth.com/mod/cobblemon-pasture-loot) - Pokémon in a Pasture Block gather their drops for you. Fabric, NeoForge, [source](https://github.com/dremixam/CobblemonPastureLoot).
- [Cobbleworkers](https://modrinth.com/mod/cobbleworkers) - Pokémon in a Pasture Block do jobs such as harvesting. Fabric, NeoForge, [source](https://github.com/Accieo/cobbleworkers).
- [TMCraft](https://modrinth.com/mod/tmcraft) - Craftable TMs with their own recipes. Fabric, [source](https://github.com/KiwiFlavoredApollo/tm-craft).
- [CobbleCuisine](https://modrinth.com/mod/cobblecuisine) - Meals and snacks that give boosts. Fabric, [source](https://github.com/Fyre520/CobbleCuisine-Java).
- [Cobblemon: Paleontology](https://modrinth.com/mod/cobblemon-paleontology) - A villager profession that makes fossils easier to get. Fabric, NeoForge, [source](https://github.com/ThievishJoke/Cobblemon-Paleontologist).

### World and structures

- [Cobblemon Additions](https://modrinth.com/mod/cobblemon-additions) - Replaces vanilla villages with Pokémon towns. Fabric.
- [Cobblemon Trainer Structures](https://modrinth.com/mod/cobblemon-trainer-structures) - Buildings with trainers inside, stadiums included. Fabric, NeoForge.
- [Cobblemon: Extra Structures](https://modrinth.com/mod/cobblemonextrastructures) - More structures, some of which hold a legendary. Fabric, NeoForge, [source](https://github.com/roipasteque/CobblemonExtraStructures).
- [PokéCenter PCs](https://modrinth.com/datapack/pokecenter-pc-cobblemon) - A PC in every village Poké Center. Datapack.
- [CobbleFurnies](https://modrinth.com/mod/cobblefurnies) - Furniture for every room. Fabric, NeoForge, [source](https://github.com/LunazStudios/CobbleFurnies).
- [Pokeblocks](https://modrinth.com/mod/pokeblocks) - Pokémon dolls and decorative blocks. Fabric, [source](https://github.com/Shawn11564/Pokeblocks).

### Quality of life

- [MoreCobblemonTweaks](https://modrinth.com/mod/more-cobblemon-tweaks) - Clearer item and egg tooltips and other small comforts, on the client only. Fabric, NeoForge, [source](https://github.com/JustAHuman-xD/MoreCobblemonTweaks).
- [Cobblemon PokéNav](https://modrinth.com/mod/cobblemon-pokenav) - A PokéNav that lists what can spawn around you, and a radar to track it down. Fabric, NeoForge, [source](https://github.com/MeAlam1/cobblenav).
- [Cobblemon Smartphone](https://modrinth.com/mod/cobblemon-smartphone) - A phone that heals your team, opens your PC and holds a set of small apps. Fabric, NeoForge, [source](https://github.com/RapidMesck/cobblemon_smartphone_main).
- [Cobblemon Box Link](https://modrinth.com/mod/cobblemon-box-link) - Opens your PC from anywhere with a Box Link. Fabric, NeoForge, [source](https://github.com/anabsolutesloth/cobblemonboxlink-multiloader).
- [Berry Pouch](https://modrinth.com/mod/berry-pouch) - A pouch for berries and other small items. Fabric, NeoForge, [source](https://github.com/Flandre923/CobblemonBerryPouch).
- [Cobblemon: SafePastures](https://modrinth.com/mod/cobblemon-safepastures) - Keeps the Pokémon of a pasture safe from harm. Fabric, NeoForge, [source](https://github.com/chudders1231/SafePastures).
- [Cobblemon Fight or Flight Reborn](https://modrinth.com/mod/cobblemon-fight-or-flight-reborn) - Wild Pokémon run away or fight back when you hit them, and yours defend you from monsters. Fabric, NeoForge, [source](https://github.com/LyquidQrystal/fightorflight).
- [Cobblemon Repel](https://modrinth.com/mod/cobblemon-repel) - Blocks that prevent Pokémon from spawning in a radius. Fabric, [source](https://github.com/deuli/CobblemonRepel).
- [Cobblemon Party Extras](https://modrinth.com/mod/cobblemon-party-extras) - More tooltips in the party and summary screens, with learnable moves. Fabric, NeoForge.
- [Cobblemon Integrations](https://modrinth.com/mod/cobblemon-integrations) - Bridges with JEI, Jade, Waystones and other popular mods. Fabric, NeoForge, [source](https://gitlab.com/Arcaryx/Cobblemon-Integrations).
- [CobbleThemes](https://modrinth.com/mod/cobblethemes) - Over 100 battle themes, chosen by the species you face. Fabric.

### In-game reference

- [Cobblemon Info for REI / JEI / EMI](https://modrinth.com/mod/cobbledex-rei-emi-jei) - Spawns, drops and evolutions inside REI, JEI or EMI. Fabric, NeoForge, [source](https://github.com/Akkiruk/cobblemon-spawning-rei).
- [LumyREI](https://modrinth.com/mod/lumyrei) - Campfire Pot and Brewing Stand recipes in REI. Fabric, [source](https://github.com/LUMYVERSE/LumyREI).
- [Cobblemon Wiki Gui](https://modrinth.com/mod/cobblemon-wiki-gui) - Useful facts about a species with the `/pwiki` command. Fabric, NeoForge, [source](https://gitlab.com/luismaia-git/cobblemon-wiki-gui).
- [Cobbledex (mod)](https://modrinth.com/mod/cobblemon-pokedex) - A quick panel about any Pokémon, from the project also called Cobbledex. Fabric, NeoForge, [source](https://github.com/Rafacasari/cobbledex).
- [Cobblemon Knowlogy](https://modrinth.com/mod/cobblemon-knowlogy) - The Cobblemon wiki inside a book, in the game. Fabric, NeoForge, [source](https://gitlab.com/VinnyStalck/knowlogy).

### For servers and pack makers

- [Cobblemon Drop Loot Tables](https://modrinth.com/mod/cobblemon-droploottables) - Pokémon drops controlled by vanilla loot tables. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-drop-loot-tables).
- [WantedItems](https://modrinth.com/mod/wanteditems) - Special items for server admins. Fabric, [source](https://github.com/KiwiFlavoredApollo/wanted-items).
- [CobblemonExtras](https://modrinth.com/mod/cobblemonextras) - Server commands such as `/poketrade`, `/pokeshout` and `/pokesee`. Fabric, NeoForge, [source](https://github.com/Xwaffle1/CobblemonExtras).
- [Cobblemon No Fullness](https://modrinth.com/mod/cobblemon-no-fullness) - Turns off the fullness mechanic. Fabric.

### Libraries

- [Radical Cobblemon Trainers API](https://modrinth.com/mod/rctapi) - Trainer management and battles, the base of Radical Cobblemon Trainers. Fabric, NeoForge, [source](https://gitlab.com/srcmc/rct/api).
- [Cobblemon Tim Core](https://modrinth.com/mod/cobblemon-tim-core) - Shared code of the Timinc add-ons. Fabric, NeoForge, [source](https://github.com/timinc-cobble/cobblemon-tim-core).
- [OS Cobblemon Library](https://modrinth.com/mod/os-cobblemon-library) - A shared base for add-ons on Fabric and NeoForge. Fabric, NeoForge, [source](https://github.com/LevelsFR/OS-Cobblemon-Library).
- [Wild Battle API](https://modrinth.com/mod/wild-battle-api) - An AI interface for wild battles. Fabric, NeoForge.

## Known problems with 1.8.4

The latest version of these mods does not work with Cobblemon 1.8.4, or can crash the game.

- [Cobblemon: Legendary Monuments](https://modrinth.com/mod/legendary-monuments) 8.2 - The world, or the server, crashes at the end of a battle won against a trainer: [the Rad Gyms team confirmed](https://github.com/gitoido-mc/rad-gyms/issues/150) that version 8.2 causes it. Get the fix on the Discord of the mod. Otherwise remove it after a backup: its blocks go with it.
- [Cobblemon UI Tweaks](https://modrinth.com/mod/cobblemon-ui-tweaks) 1.0.7 - It crashes when you open the stats of a Pokémon: it hooks onto a field that Cobblemon renamed. Its last version was made for Cobblemon 1.6. Remove it. For the same comfort: More Cobblemon Tweaks.
- [Cobblemon RIze Tweaks](https://modrinth.com/mod/cobblemonrizetweaks) 1.2.3 - It crashes in battle when the details of a move are shown: it relies on a part of Cobblemon that 1.8 changed. Remove it. For the same comfort: More Cobblemon Tweaks.
- [Cobblemon: Ride On!](https://modrinth.com/mod/cobblemon-ride-on) 0.3.3 - It refuses to start from Cobblemon 1.7 on. Remove it: mounts are part of Cobblemon since 1.7.
- [CobblemonRider](https://modrinth.com/mod/cobblemonrider1.5) 1.3.7 - It crashes when you open the wheel of a Pokémon it makes rideable. Remove it: mounts are part of Cobblemon.
- [Cobblemon Better Pokedex Scanner](https://modrinth.com/mod/cobblemon-better-pokedex-scanner) 1.0.0 - It refuses to start: it asks for a version from before 1.8. Remove it until it gets an update.
- [Cobblemon Quests](https://modrinth.com/mod/cobblemon-quests) 1.2.0 - It can crash as soon as your Pokédex changes, for example on your first catch: it looks for a state that 1.8 removed. Replace it with Cobblemon Quests Reloaded, its version for Cobblemon 1.8.
- [Cobblemon: NoValidation](https://modrinth.com/mod/cobblemon-novalidation) 1.1 - It crashes as soon as a Pokémon is loaded. Remove it: its author writes that it is no longer needed since 1.7.2.
- [Cobblemon Spawn Alerts](https://modrinth.com/mod/cobblemon-spawn-alerts) 1.13.2 - In single player, with its default settings, it crashes when the first Pokémon spawns. Replace it with Cobblemon Spawn Notification.
- [CobbleBoss](https://modrinth.com/mod/cobbleboss) 6.0 - It can crash during a boss battle: it reads a held item that 1.8 changed. Remove it until it gets an update.
- [Cobblemon - Show Held Items](https://modrinth.com/mod/show-held-items) 0.2.3 - It refuses to start: it only accepts Cobblemon 1.6.1. Remove it: Cobblemon shows held items by itself since 1.7.
- [Cobble Contests](https://modrinth.com/mod/cobble-contests) 1.1.0b1 - It crashes when you open the Contest Booth. Remove it until it gets an update.
- [Cobblemon Unimplemented Items](https://modrinth.com/mod/cobblemon-unimplemented-items) 1.6 - It refuses to start after Cobblemon 1.7. Remove it: 11 of its 23 items are now in Cobblemon. For bottle caps: Only Bottle Caps.
- [Wiki Cobblemon](https://modrinth.com/mod/cobblewiki) 1.4.0b - Its home screen can crash: it draws a Pokémon with a function that 1.8 changed. Remove it until it gets an update: its last version is from November 2025.

After an update of Cobblemon, update its add-ons at the same time: one made for 1.7 is the first suspect. To test your own folder, use the mod checker listed in [Repair and create](#repair-and-create).

## Modpacks

- [Cobblemon Official Modpack for Fabric](https://modrinth.com/modpack/cobblemon-fabric) - The pack of the Cobblemon team, for Fabric: the mod and what makes it comfortable.
- [Cobblemon Official Modpack for NeoForge](https://modrinth.com/modpack/cobblemon-neoforge) - The same pack for NeoForge.
- [COBBLEVERSE](https://modrinth.com/modpack/cobbleverse) - A full adventure with gyms, badges, legendaries and Mega Evolution. Fabric only.
- [All the Mons](https://github.com/AllTheMods/All-the-Mons) - All the Mods 10 with Cobblemon, a very large pack.
- [60 modpacks compared](https://pokerayou.academy/en/cobblemon-modpacks/) ★ - What each one adds, its Cobblemon version, size and memory, with filters.
- [COBBLEVERSE guide](https://pokerayou.academy/en/cobblemon-cobbleverse/) ★ - The 32 gyms with their biome, map item and team, the level cap, and each legendary step by step. Read from the files of version 1.8.1.

## Data

- [Cobblemon source, data folder](https://gitlab.com/cable-mc/cobblemon/-/tree/main/common/src/main/resources/data/cobblemon) - The original files: species, spawns, recipes, loot.
- [cobblemon-data](https://github.com/NYL3E/cobblemon-data) ★ - Version 1.8.4 as clean JSON and CSV: species, evolutions, spawns, habitats, structures, moves, TMs, recipes, drops, rides. Served by jsDelivr.
- [Cobblemon 1.8.4 on Kaggle](https://www.kaggle.com/datasets/pokenyle/cobblemon-data) ★ - The same tables, ready for a notebook.
- [Cobblemon spreadsheet](https://pokerayou.academy/en/cobblemon-spreadsheet/) ★ - One Excel file with every spawn, recipe and drop.
- [Cobblemon statistics](https://pokerayou.academy/en/cobblemon-statistics/) ★ - Downloads, players online, most used add-ons and versions, counted in December 2026.
- [Cobblemon MCP server](https://github.com/NYL3E/cobblemon-mcp) ★ - Lets an AI assistant (Claude, Codex, Gemini CLI, Cursor) answer from the data of 1.8.4, on your own computer.

## Make your own add-on

- [Creating a custom Pokémon](https://wiki.cobblemon.com/index.php/Tutorials/Creating_A_Custom_Pokemon) - The full walkthrough, from the template to the game.
- [Creating a model](https://wiki.cobblemon.com/index.php/Tutorials/Creating_A_Model) - Bones, textures and animations in Blockbench.
- [Creating custom spawns](https://wiki.cobblemon.com/index.php/Tutorials/Creating_Custom_Spawns) - The format of spawn files.
- [Animated textures](https://wiki.cobblemon.com/index.php/Tutorials/Animated_Textures) - Textures that move.
- [Emissive textures](https://wiki.cobblemon.com/index.php/Tutorials/Emissive_Textures) - Parts of a model that glow in the dark.
- [Riding setup](https://wiki.cobblemon.com/index.php/Tutorials/Riding_Setup) - Make a Pokémon rideable.
- [Regional forms](https://wiki.cobblemon.com/index.php/Tutorials/Regional_Forms) - Add a form to an existing species.
- [Blockbench](https://www.blockbench.net/) - The free model editor that everyone uses. Pick the Bedrock Entity format.
- [TempusScripts](https://github.com/TempusMMORPG/TempusScripts) - A datapack full of NPC and MoLang examples.
- [Crowdin](https://crowdin.com/project/cobblemon) - Translate the mod into your language.

## Related projects

- [Cobblemon Transporter](https://github.com/ArchieDxncan/Cobblemon-Transporter) - Converts Pokémon between Cobblemon and the main games.
- [PokeBrawl](https://github.com/xjoje6/PokeBrawl) - Real-time 3D battles in Godot, with the models of Cobblemon.
- [Cobblemon for Bedrock](https://github.com/kirbycope/cobblemon-bedrock) - A fan port to Minecraft Bedrock Edition, still in progress.
- [French translation pack](https://pokerayou.academy/guides/cobblemon-en-francais/#pack) ★ - A resource pack with the 572 French texts that Cobblemon 1.8.4 lacks, and those of 19 add-ons. Page in French.
- [Modded MC localization](https://github.com/RushanM/Modded-MC-L10n-Resource-Pack) - Russian texts for many mods, Cobblemon add-ons included.

## Contributing

Something is missing, outdated or wrong? Open an issue or a pull request. Read the [contribution guidelines](contributing.md) first: one link per line, a short factual sentence, and no server advertising.
