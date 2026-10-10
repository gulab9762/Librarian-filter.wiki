# Welcome to the Librarian-filter wiki!

## Mod not working ?

Villager reroll wont work due to common issues

1. Mod not installed properly on server/single player, check in mods folder if mod jar is present - e.g, easyLibrarianTrade-fabric-1.21.10-1.0.3.jar

2. Mod is purely server side, you need to have it installed on the server mods folder where its hosted (Check with server admin)

3. Conflicting mod is there which changes villager trading mechanics (Villager trading rebalance, retraining, recycle trade etc). Temporary disable those do reroll and enable again if required

4. Text on sign is incorrect, correct syntaxts{enchantmentName}   -> gives book name starting with and its max available level  e.g - mending (gives mending 1). eff (Efficiency 5){enchantmentName} {level} {maxPrice}

5. You have to **Right click lectern** to trigger reroll  after sign text is placed on lectern

6. Some enchantments wont be available from villager as they are not in loot table ->  Soul Speed, Swift Sneak, and Wind Burst

7. Mod is fabric only, forge mod will be available in future

## Below books cannot be traded from villagers

Soul Speed-  Trade with piglins

Swift Sneak- Explore ancient cities

Wind Burst- Explore trial chambers

## What to type on signboard (By default level will max available, add number after space for lower level enchantments )

Aqua Affinity = aqua_affinity

Bane of Arthropods = bane_of_arthropods

Blast Protection = blast_protection

Breach = breach

Channeling = channeling

Curse of Binding = curse_of_binding

Curse of Vanishing = curse_of_vanishing

Density = density

Depth Strider = depth_strider

Efficiency = efficiency

Feather Falling = feather_falling

Fire Aspect = fire_aspect

Fire Protection = fire_protection

Flame = flame

Fortune = fortune

Frost Walker = frost_walker

Impaling = impaling

Infinity = infinity

Knockback = knockback

Looting = looting

Loyalty = loyalty

Luck of the Sea = luck_of_the_sea

Lure = lure

Mending = mending

Multishot = multishot

Piercing = piercing

Power = power

Projectile Protection = projectile_protection

Protection = protection

Punch = punch

Quick Charge = quick_charge

Respiration = respiration

Riptide = riptide

Sharpness = sharpness

Silk Touch = silk_touch

Smite = smite

Sweeping Edge = sweeping

Thorns = thorns

Unbreaking = unbreaking


# Commands

---

### Core Commands

| Command | One-Liner Description | Requirements |
| :--- | :--- | :--- |
| `/reroll config` | Opens the graphical configuration screen to manage mod settings. | OP / Singleplayer Owner |
| `/reroll config toggle <option>` | Toggles a specific configuration setting on or off without opening the GUI. | OP / Singleplayer Owner |
| `/reroll find <query>` | Scans all loaded villagers within 128 blocks for an enchantment matching `<query>` and highlights them with the Glowing effect for 30 seconds. | None |
| `/reroll setup` | Spawns a pre-built glass reroll testing booth with a villager, lectern, and filter sign in front of the player. | Creative Mode |
| `/reroll ai <prompt>` | Local AI based debugging | OP / Singleplayer Owner |
---

### Config Toggle Subcommands (`/reroll config toggle <option>`)

| Subcommand | One-Liner Description |
| :--- | :--- |
| `/reroll config toggle enableReroll` | Toggles whether the automatic trade rerolling functionality is globally enabled. |
| `/reroll config toggle enableEachLevelReroll` | Toggles whether villagers that already have XP / levels can still be rerolled. |
| `/reroll config toggle disableTradeRebalance` | Toggles whether Minecraft 1.20.2+ experimental Trade Rebalance biome restrictions are disabled. |
| `/reroll config toggle enableSignSuggestions` | Toggles the real-time visual autocomplete suggestions overlay when typing enchantment names on signs. |
| `/reroll config toggle allowTreasureEnchantments` | Toggles whether treasure-tier enchantments (e.g., Mending, Soul Speed, Swift Sneak) are allowed to be rerolled. |

---


# How to start Local AI (local LLM):
1. Download Ollama from https://ollama.com
2. Open terminal/PowerShell and run:
   ```bash
   ollama run qwen2.5-coder:7b
   ```
   *(Or for lower-spec PCs: `ollama run qwen2.5-coder:1.5b` or `ollama run llama3.2`)*
3. If Ollama is not running, the mod will remind you in game chat with instructions and a link!
4. To change the model or URL, edit `config/librarian-filter.json` (`"ollamaModel"` and `"ollamaUrl"`).