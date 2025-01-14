
## Update 0.3.2

### Changed

- Rolling Pins 
  - Crafting Category changed to "equipment"
  - Advancement no longer uses stick, ingot/gem instead
- Bottle Textures Updated: Condensed Milk, Fish Sauce

**1.21.1 Only**
- Milk Powder can now be crafted from Milk Bucket and Farmer's Delight Milk Bottle

### Fixed

**1.20.1 Fabric Only**
- [Deprecated] Farmer's Delight [Fabric] Compatibility fixed

**1.20.1 Forge Only**
- Iron, Gold, Diamond, and Netherite Rolling Pins can now be crafted

***

## Update 0.3.1

- Lumpia Platter
  - Corrected name to Lumpia Leaf Feast
  - Fixed Loot Table

### Translation Changes

**Changed**

"block.ubesdelight.lumpia_feast": "Lumpia Platter",   
➡️   
"block.ubesdelight.lumpia_feast": "Lumpia Leaf Feast",

## Update 0.3.0

### **1.21.1 & 1.20.1**

### Added

- Leaf Feast
  - Has 3 main shapes End, Middle, and Tip. When placed beside each other and facing the same 
    direction these blocks will connect
  - Can contain 3-6 servings depending on the shape
    - Middle = 6
    - End/Tip = 3
  - Universal Variant
    - Created when adding any item with a food component to a leaf feast
    - Can display items that have a food component
  - Special Variants
    - Created by right-clicking a leaf feast with a valid item
      - Valid Items: Lumpia, Ensaymada, Ube Ensaymada, Pandesal, Ube Pandesla, Hopia Munggo, Hopia Ube, Sinangag, Cooked Rice, Fried Rice
      - Can also be crafted: Base size has 6 servings, some have a half size that has 3 servings
        - Ensaymada Leaf Feast Example
          - 1x Leaf Feast, 6x Ensaymada (Shaped Crafting) -> 1x Ensaymada Leaf Feast
          - 3x Leaves, 6x Ensaymada (Shaped Crafting) -> 1x Ensaymada Leaf Feast
          - 1x Leaf Feast, 3x Ensaymada (Shapeless Crafting) -> 1x Half Ensaymada Leaf Feast
          - 3x Leaves, 3x Ensaymada (Shaped Crafting) -> 1x Half Ensaymada Leaf Feast
      - Leaf Feasts stack to 8, Half Leaf Feasts stack to 16
    - Can be created and refilled by dispenser's
    - Special variants can be crafted and placed with 3 or 6 servings
- 5 New Advancements to help explain the Leaf Feast
- New Rolling Pin Tiers
  - Iron, Gold, Diamond, Netherite
  - Slightly reduce attack speed
  - 1 New Advancement
  - Better Combat compatibility
- Ube Milk Tea Block
  - Ube Milk Tea item can now be placed similar to the Halo Halo item and upgraded block
- New Crafting recipe
  - 1x Ube (Crafting Table)-> 1x Purple Dye (Thank you AlterNate for the suggestion!)

### Changed

- Rolling Pin knockback amount slightly reduced
  - Updated tooltip to properly show attributes
- Ube Milk Tea texture updated
- Baking Mat Upgrade
  - Items in the off-hand can now be added
- Halo Halo Block Upgrade
  - Can now place up to 4 drinks in 1 block
- Bowl of Halo Halo & Ube Milk Tea Upgrade
  - Can now be refilled with a dispenser
- Fish Sauce is now always edible (Thank you Starlet for the suggestion!)

### Fixed

- Garlic and Ginger crates can no longer be crafted from chopped versions (Fixed bug #31, Thank you Nemo157!)
- Added Ube Eansaymada to Ube Master Advancement

**1.21.1**
- KubeJS no longer produces errors for Ube, Garlic, Ginger, and Lemongrass Crate recipes (bug #32, Thank you DarkBladeNemo!)

### Translation Changes
New translations for new Advancements, Items, and Blocks (see language files for full list, [1.21.1](https://github.com/ChefMooon/ubes-delight/tree/1.21.1-multi-dev/common/src/main/resources/assets/ubesdelight/lang))

**Changed**

"item.ubesdelight.milk_tea_ube": "Ube Milk Tea",   
➡️   
"block.ubesdelight.glass_cup_milk_tea_ube": "Ube Milk Tea",

***

"ubesdelight.tooltip.halo_halo": "Right Click with a Knife to rotate. Break with Knife to pickup.",   
➡️   
"ubesdelight.tooltip.glass_cup": "Shift-right-click to place. Right-click with a tool to rotate.",

***

## Update 0.2.3

### **1.21.1 & 1.20.1**

### Updated
- Lemongrass growth updated
  - It now grows properly
  - Bonemeal is more effective
  - Crop harvesting mod interaction improved

***

## Update 0.2.2

### **1.21.1**

### Fixed
- Fixed crash when opening in-game config
- Lemongrass Stalk and Leaves pick block corrected, should work better with crop harvesting mods like RightClickHarvest

**Fabric Only**
- Fixed crash on startup due to Porting Lib

### **1.20.1**

### Fixed
- Lemongrass Stalk and Leaves pick block corrected, should work better with crop harvesting mods like RightClickHarvest

***

## Update 1.21.1-0.2.1

### Changed
- Updated MidnightLib version 1.6.2 -> 1.6.4
- Translations
  - Minor zh_cn update (Thank you QiuShui, Dovisutu, and SLimeSB!)
  - Adding non translated missing entries to es_mx, ru_ru, zh_tw

### Fixed
- Potted Wild Ube, Garlic, and Ginger now drop items when broken

**NeoForge Only**
- Potted Wild Ube, Garlic, and Ginger now render properly

## Update 1.20.1-0.2.1

### Changed
- Translations
  - Minor zh_cn update (Thank you QiuShui, Dovisutu, and SLimeSB!)

### Fixed
- Potted Wild Ube, Garlic, and Ginger now drop items when broken

**NeoForge Only**
- Potted Wild Ube, Garlic, and Ginger now render properly

***

## Update 1.21.1-0.2.0

### Changed
- recipes using c:foods/raw_fish now use c:foods/safe_raw_fish

### Fixed
- Fixed Kalan Recipe (thank you bunpril and AfterNate!)
- Fixed pack_format in udpresencefootsteps and udsupporteatinganimation resource packs
  - Eating Animation and Presence Footsteps support is **Fabric Only**
  - The Resource pack will appear for NeoForge users, but it will not change any sounds (I will continue to test and update if this changes)

**NeoForge Only**
- Fixed baking mat 9th slot not clearing after craft

***

## Update 1.21.1-0.2.0-beta-2

### Added
- missing tag translations
  - needs a bit more testing, let me know if I am missing any!
- cookies added to c:foods/cookie tag

### Fixed
- Fixed unable to launch on Minecraft 1.21.1 (Thank you VaporeonScripts!) [fabric only]
- Fixed leafy greens tag and Lumpia recipe

***

## Update 1.21.1-0.2.0-beta-1

Initial Minecraft 1.21 Release!

Crops can be used to breed animals (Minecraft 1.21+ only)
  - Chicken and Parrot Food
    - Lemongrass Seeds
  - Pig Food
    - Ube, Garlic, Ginger, Lemongrass
  - Rabbit Food
    - Ginger Lemongrass

***

## Update 1.20.1-0.2.0

A version for Minecraft 1.21-1.21.1 supporting Farmer's Delight NeoForge and Fabric has also been released!

### Added
- Added Polvorone variants to composting registry
  - polvorone, povorone_pinipig, polvorone_ube, polvorone_cc

### Updated
- Halo Halo block can now be picked up with tools enchanted with silk touch

### Fixed
- Halo Halo tooltip
- Wandering Trader trade xp and maxTrades corrected
- Lemongrass and Lemongrass Seed trades corrected
- Wild Lemongrass can be Bonemealed

***

## Update V0.2.0-beta-3

### Added
- Partial es_mx translation (Thank you TheLegendofSaram!)
- Partial zh_tw translation (Thank you Ylite-cola!)
- Complete ru_ru translation (Thank you mpustovoi!) (not documented in V0.2.0-beta-1)

### Updated
- Complete zh_cn translation (Thank you Qiu_Shui!)

### Fixed

**Fabric/Forge**

- Fixed Composters Can Compost Nothing [Issue #23](https://github.com/ChefMooon/ubes-delight/issues/23)
- Fixed players unable to connect to server
    - Fixed “p_130086” is null on connect

**Forge Only**

- Fixed a server startup crash
    - Fixed “Failed to register automatic subscribers.”

***

## Update V0.2.0-beta-2

### Fixed
- Fixed crop drop bug [Issue #22](https://github.com/ChefMooon/ubes-delight/issues/22): Ube, Garlic, Ginger, and Lemongrass crops now drop items when broken at all growth stages

***

## Update V0.2.0-beta-1

The Great Splitting or Multi-Loader update

Now Compatible with Farmers Delight Forge 1.20.1. This version also features a file restructure to match more closely to the Original Farmer’s Delight and is rewritten using Parchment mappings to allow for better multi-platform compatibility.

### Added
- Recipe Viewer Integrations
    - JEI and EMI now supported
- WTHIT/WAILA Integration
    - Punch Bowl Servings

### Changed

- Comparator Output Normalized
    - Ube Cake (x2)
    - Leche Flan (x2)
    - Drinkable Feast (x2)
    - Lumpia Feast (x2)
- Lemongrass bone meal min growth increased from 0 to 1
- Leche Flan/Ube Cake cut slice sound source changed from player to block
- World Generation Improvements
    - Wild Ube, Garlic, Ginger, Lemongrass biome spawning can now be configured
        - Fabric
            - Uses c:jungle should improve compatibility with World Gen mods
            - Biomes can now be added to a Whitelist/Blacklist
            - data/ubesdelight/tags/worldgen/biome/has_wild_ube_whitelist.json
            - data/ubesdelight/tags/worldgen/biome/has_wild_ube_blacklist.json
        - Forge
            - Uses minecraft:jungle, minecraft:bamboo_jungle, minecraft:sparse_jungle
            - Biomes can be added to allowed_boimes/denied_biomes
            - data/ubesdelight/forge/biome_modifier/wild_ube.json
     - Poppy replaced with Tall Grass
- Baking Mat
    - Hopper and Comparator Compatibility
    - Chance Output Updated
        - New Behavior
            - The whole chance output stack will drop after 1 roll
            - 2(25%) = 2(25%)
        - Previous Behavior
            - Each item in the chance output stack had a roll for a chance to drop
            - 2(25%) = 1x25%, 1x25%
    - Recipe matching updated
    - Burn time increase to 250 same as 9 pieces of bamboo
- Kalan Particles Improved
- Lumpia Collision Shape Improved
- Feast/Punch Bowl loot table changed from code to .json
- Brown Sugar XP from cooking pot now matches smelting/smoking/campfire cooking XP
- README.md updated to be Fabric/Forge
- Presence Footsteps Support now uses Built-in Resource Pack (must be enabled)
- Config Changes
    - Config now uses MidnightLib Jar-in-Jar
    - Config will carry over and remove unused options in file
    - New config will OVERWRITE old config file when you change something for the first time with ModMenu
    - Removed: ube, garlic, ginger, lemongrass chance
        - can be configured with datapack (see resources/data/ubesdelight/worldgen/placed_feature/patch_wild_ube.json)
    - Removed: enableGarlicCompat, enableGingerCompat
        - Recipes now use common tags always
    - Detailed Config File change below
    
    **new config**   
    {   
    "enableUDCropCrates": true,   
    "farmersBuyUDCrops": true,   
    "wanderingTraderSellsUDItems": true,   
    "generateUDChestLoot": true,   
    "generateWildUbe": true,   
    "generateWildGarlic": true,   
    "generateWildGinger": true,   
    "generateWildLemongrass": true,   
    "isFoodEffectTooltip": true   
    }
    
    **old config**   
    {   
    "enableUDCropCrates": true,   
    "farmersBuyUDCrops": true,   
    "wanderingTraderSellsUDItems": true,   
    "isFoodEffectTooltip": true,   
    "generateUDChestLoot": true,   
    "generateWildUbe": true,   
    "chanceWildUbe": 50,   
    "generateWildGarlic": true,   
    "chanceWildGarlic": 80,   
    "generateWildGinger": true,   
    "chanceWildGinger": 80,   
    "generateWildLemongrass": true,   
    "chanceWildLemongrass": 80,   
    "enableGarlicCompat": false,   
    "enableGingerCompat": false   
    }  
- Lemongrass now compatible with Fabric Seasons 
- Language file changes
    - Config Modmenu → MidnightConfig (a few changes)
    - Changed
        - itemGroup.ubesdelight.group -> itemGroup.ubesdelight
        - ubesdelight.container.halo_halo_feast -> ubesdelight.container.punch_bowl
        - ubesdelight.modmenu.category.wildgarlicgen -> ubesdelight.midnightconfig.generateWildGarlic
        - ubesdelight.modmenu.category.wildgingergen -> ubesdelight.midnightconfig.generateWildGinger
        - ubesdelight.modmenu.category.wildlemongrassgen -> ubesdelight.midnightconfig.generateWildLemongrass
        - ubesdelight.modmenu.category.wildubegen -> ubesdelight.midnightconfig.generateWildUbe
        - ubesdelight.modmenu.option.enableudcropcrates -> ubesdelight.midnightconfig.enableUDCropCrates
        - ubesdelight.modmenu.option.farmersbuyudcrops -> ubesdelight.midnightconfig.farmersBuyUDCrops
        - ubesdelight.modmenu.option.foodEffectTooltip -> ubesdelight.midnightconfig.isFoodEffectTooltip
        - ubesdelight.modmenu.option.generateUDChestLoot -> ubesdelight.midnightconfig.generateUDChestLoot
        - ubesdelight.modmenu.option.wanderingtradersellsuditems -> ubesdelight.midnightconfig.wanderingTraderSellsUDItems
        - ubesdelight.modmenu.title.worldgeneration -> ubesdelight.midnightconfig.worldGenerationSettings
        - ubesdelight.modmenu.title.clientsettings -> ubesdelight.midnightconfig.category.client

    - Added 
        - block.ubesdelight.garlic_crop: Garlic Crop
        - block.ubesdelight.ginger_crop: Ginger Crop
        - block.ubesdelight.ube_crop: Ube Crop
        - config.waila.plugin_ubesdelight: Ube's Delight
        - config.waila.plugin_ubesdelight.punchbowl_servings: Punch Bowl Servings
        - emi.category.ubesdelight.baking_mat: Baking Mat
        - itemGroup.ubesdelight: Ube's Delight
        - ubesdelight.midnightconfig.category.common: Common Settings
        - ubesdelight.midnightconfig.title: Ube's Delight Settings
        - ubesdelight.rei.info.garlic: Garlic can be commonly found as a wild plant in jungles.
        - ubesdelight.rei.info.ginger: Ginger can be commonly found as a wild plant in jungles.
        - ubesdelight.rei.info.lemongrass: Lemongrass can be commonly found as a wild plant in jungles.
        - ubesdelight.rei.info.ube: Ube can be commonly found as a wild plant in jungles.
        - ubesdelight.tooltip.waila.punchbowl_servings: Servings

    - Removed
        - ubesdelight.modmenu.option.enableGarlicCompat: 
        - ubesdelight.modmenu.option.enableGingerCompat: 
        - ubesdelight.modmenu.option.wildgen: 
        - ubesdelight.modmenu.title: 
        - ubesdelight.modmenu.title.gamesettings: 
        - ubesdelight.modmenu.title.integration: 
        - ubesdelight.modmenu.tooltip.enableGarlicCompat: 
        - ubesdelight.modmenu.tooltip.enableGingerCompat: 
        - ubesdelight.modmenu.tooltip.enableudcropcrates: 
        - ubesdelight.modmenu.tooltip.farmersbuyudcrops: 
        - ubesdelight.modmenu.tooltip.foodEffectTooltip: 
        - ubesdelight.modmenu.tooltip.generateUDChestLoot: 
        - ubesdelight.modmenu.tooltip.wanderingtradersellsuditems: 
        - ubesdelight.modmenu.tooltip.wildgarlicgen: 
        - ubesdelight.modmenu.tooltip.wildgingergen: 
        - ubesdelight.modmenu.tooltip.wildlemongrassgen: 
        - ubesdelight.modmenu.tooltip.wildubegen: 

### Removed

- Cutting recipe advancements removed (should not exist)
- Baking Mat recipe advancements removed (not needed)
- Garlic and Ginger Chopping Compatibility Recipes Removed
    - Also removed custom condition and config settings
- Direct ModMenu integration removed
    - MidnightLib has built-in support

**Forge Only**

- Snowy Spirit Compatibility
    - can chop ginger into Chopped Ginger

***

## Update V0.1.5.4

- Fixed
    - Crash with REI Version 12.1.712+
    - fixed garlic/ginger crate crafting recipe and advancement(always craftable)
    - Mechado can no longer be crafted with netherwart
    - Condensed Milk and Ube’s Delight vegetables now usable in FD and other mod recipes([Deprecated] Farmer’s Delight only)
    - Version number now serVer compliant
    - zh_cn Fixed some translations

***

## Update V0.1.5.3

Added

- Now Compatible with [Farmer’s Delight Refabricated](https://modrinth.com/mod/farmers-delight-refabricated)(Only Minecraft 1.20.1)
   - Farmers Delight Refabricated V2.0.10 and above
- zh_cn Translations added (Qui_Shui)
- Halo Halo Item Tooltip added
- minecraft:fishes tag now usable for:
    - Bangsilog
    - Kinilaw
- EMI integration prep

Fixed

- Halo Halo no longer consumes glass bottle
    - [Issue #15](https://github.com/ChefMooon/ubes-delight/issues/15)
- Incorrect Criterion
    - Chicken Inasal
    - Sinangag
- Corrected Advancement ud_master item count
- Fixed some eating animation textures

***

## Update V0.1.5b
Minor Update   
Fixes:
- Fixed some food not finishing in cooking pot
  - Lumpia, Tocino, Chicken Inasal, Leche Flan

***

## Update V0.1.5a
Minor Update   
Fixes:
- Removed empty tooltip from Baking Mat

***

## Update V0.1.5

- Advancements
- New Items
    - Rolling Pin
    - Bread: Pandesal, Ube Pandesal, Ensaymada, Ube Ensaymada, Hopia Munggo, Hopia Ube
- New Block
    - Single Halo Halo
        - Shift while holding to place
        - Right click with a Knife to rotate
    - Baking Mat
        - 27 recipes
        - REI Support
- Updated Blocks
    - Punch Bowl: Halo Halo, Ube Milk Tea
        - Updated Models, textures, and subtitles
        - Can now add drinks back
- Recipes now work with the Vanilla Recipe Book
    - Also compatible with Recipe Book Delight for the cooking pot
- Polvorone recipe change
    - Now uses the baking mat instead of the furnace to finish, replicate the forming of each cookie instead of baked
- Integrations
    - Origins
        - meat
        - ignore_diet
    - Presence Footsteps
        - Kalan
        - Baking Mat
        - Ube Cake
        - Leche Flan
        - Halo Halo Bowl
        - Ube Milk Tea Bowl
        - Lumpia Platter
        - Ube Crop
        - Garlic Crop
        - Ginger Crop
        - Lemongrass Crop
        - Wild Ube
        - Wild Garlic
        - Wild Ginger
        - Wild Lemongrass
- Wild Flower Update
    - Ube, Garlic, Ginger can be placed in flower pots
    - Lemongrass updated
- Updated Textures
    - Lemongrass Crop
    - Ube
    - Ginger
    - Garlic
    - Lemongrass
    - Ginger Crate
    - Garlic Crate
    - Lemongrass Crate
    - Poisonous Ube
    - Ube Milk Tea
    - Lumpia Wrapper
    - Ube, Ginger Cookie (moved 1 pixel up to match other cookies)
    - Polvorone
    - Pinipig Polvorone
    - Ube Polvorone
    - Cookies and Cream Polvorone
    - Icon
    - Banner
    - Lumpia Feast

***


## Update V0.1.4

- Crop redesign; Ube, Ginger, Garlic, Lemongrass
- Eating Animations complete for remaining dishes
    - Sinangag
    - Kinilaw
    - Chicken Inasal Plate
    - Tosilog
    - Bangsilog
    - Sisig
    - Bulalo
    - Arroz Caldo
    - Mechado
    - Halo Halo
    - Ube Milk Tea
    - Condensed Milk
    - Fish Sauce
    - Chopped Garlic
    - Chopped Ginger
- Fabric Seasons compatibility
    - Ube, Garlic, Ginger
- More Create Integration
    - Potato Canon Projectiles
        - Ube, Poisonous Ube, Garlic, Ginger, Lemongrass
        - Leche Flan, Leche Flan Slice, Ube Cake, Ube Cake Slice
    - Milling Recipes
        - Wild crops
    - Mixing Recipes
        - Chopped Garlic and Ginger
- Mod Menu labels added to translation file
- Ube Cake and Leche Flan Feast added to
- Composting Registry Update;
    - Ube Cake
    - Ube Cake Slice
    - Leche Flan
    - Leche Flan Slice
- Condensed Milk Bottle and Milk Bottle can be used for milk powder
- EAT_CAKE_SLICE stat increase on consume from feast
    - Ube Cake
    - Leche Flan
- Comparator output for Feast blocks tested and confirmed

### Bugs

- 1.20.1 Chopped Garlic spelling fixed
- #5, #6 1.19.2 broken Garlic and recipes fixed


***


## Update V0.1.3-p1 Minor Patch

The main purpose of this patch is to address the kalan recipe bug and features a few new items, recipe tweaks, and integrations that were developed this past week.

- Leche Flan Enhancement
    - Tweaked item texture
    - Added Feast block
- New Items
    - Poisonous Ube
    - Chopped Ginger
- c:tea_ingredients/sweet/weak
    - Sugar, Brown Sugar
    - Recipes Changed:
        - Chicken Inasal
        - Tocino
        - Ube Milk Tea
        - Condensed Milk
        - Leche Flan
        - Polvoron_all
        - Ube Cake
- Recipes using c:crops/garlic and c:crops/ginger have been swapped to c:/vegetables/garlic and c:/vegetables/garlic. Chopped variants have been removed from c:crops, only in c:vegetables. (this is subject to change)
- Cooking Times, smelting, smoking, and campfire recipe tweaks
    - Polvorone
        - smoker: 50
        - smelting: 100
        - campfire: 300
    - Milk Powder
        - smoker: 100
        - smelting: 200
        - campfire: 600
        - cooking_pot: 200
    - Brown Sugar
        - smoker: 100
        - smelting: 200
        - campfire: 600
        - cooking_pot: 200
- Ube Cake hitbox resizes with texture
- Some Eating Animation Support
    - ensure the new built-in resource pack “udsupporteatinganimation” is enabled
    - This is for testing with more animations to come!
    - Textures Complete
        - Ube
        - Lemongrass
        - Ginger
        - Garlic
        - Lumpia
        - Tocino
        - Chicken Inasal
        - Ube Cookie
        - Ginger Cookie
        - Polvorone
        - Polvorone Pinipig
        - Polvorone Ube
        - Polvorone CC
        - Ube Cake Slice
        - Leche Flan
- Extra fish sauce recipe (Suggestion from Sunconure11, thank you!)
- Mod Compatibility: added recipes to make crops from other mods “choppable”
    - Note: configuration file may need to be deleted for new configuration to appear, but can be changed using “Mod Menu”
    - 2 new configuration options to enable/disable extra chopping recipes
    - Garlic
        - Bewitchment
        - Assorted Discoveries
    - Ginger
        - SnowySpirit

### Bugs
- Kalan recipe fix
- Double comfort Fixed on:
    - Bulalo, Arroz Caldo, Mechado


***


## Ube’s Delight V0.1.3

- New Heat Source Block
    - Kalan
        - Traditional clay stove, perfect for a dirty kitchen!
        - Create integration: can be used as a fan heater (untested)
- New Feasts!
    - Lumpia Feast
    - Ube Milk Tea Feast
    - Halo Halo Feast (Texture Update)
- Mod Integrations
    - Botany Pots
    - supplementaries /cookies
    - Create
        - upright_on_belt
            - drinks
- Wild Crop Generation
    - Restricted spawning to jungle biomes
    - Added placeholder poppy for future feature 👀
- Lemongrass added to c:salad_ingredients
- Add Halo Halo Feast onUse popup
- Food Values/Effect Changes
    - Sinangag
    - Kinilaw
- Fabric API Update
    - 0.85.0 → 0.86.1

**Bugs**

- enableUDCropCrates config now works
- Fixed Lemongrass crop showing as Garlic crop
- 'ubesdelight:blockstates/ube_cake.json' missing model for variant: 'ubesdelight:ube_cake#bites=7’
- Fixed Generated recipes “group” (1.20 version only)

## V0.1.2-1.20—1.20.1

- New Halo Halo Feast Block (Texture and Model may change)
    - Needs glass bottle, can be broken with a knife
    - Recipe: feast, feast sliced on cutting board
- New Cake Block
    - Ube Cake - Compatible with Farmers Delight Knives
    - Recipes: cake, sliced cake on cutting board
- Lumpia Recipe Update
    - Removed wheat and egg
    - New ingredient; Lumpia Wrapper - wheat/rice, egg, water bucket = 64
- Villager and Wandering Traders can now trade for Ube’s Delight crops (can be disabled in configuration).
- Mod Menu Settings Integration
    - Ube’s Delight 3x3 Crates Enabled (bug: no effect)
    - Farmer Villagers Buy Ube’s Delight Crops
    - Wandering Trader Sells Ube’s Delight Crops
    - Food Effect Tooltip
    - Generate Ube’s Delight Chest Loot
    - Wild Ube Generation
    - Wild Garlic Generation
    - Wild Ginger Generation
    - Wild Lemongrass Generation
- Dehydration Mod Integration 
    - Minecraft 1.20.1 dehydration-1.3.4+1.20.1
    - Minecraft 1.20 dehydration-1.3.4+1.20
    - Minecraft 1.19.2 dehydration-1.3.4
    - Hydrating Drinks
        - Ube Milk Tea
        - Halo Halo
        - Condensed Milk Bottle
        - Fish Sauce Bottle
    - Hydrating Stew
        - Bulalo
        - Arroz Caldo
        - Mechado
- Recipe Changes - crop ingredients now use tag “c:crops/” to utilize common tag for extra mod compatibility.
    - Ube Cookie
    - Ginger Cookie
    - Kinilaw
    - Arroz Caldo
    - Bangsilog
    - Bulalo
    - Chicken Inasal
    - Halo Halo
    - Ube Milk Tea
    - Sinangag
    - Sisig
    - Tocino
    - Tosilog


## 0.1.1 Bug fixes and updated mechanics
- Fixed crash when eating; Lumpia, Tocino, Chicken Inasal
- Food Item Changes
    - Tweaked hunger and saturation values
    - Added Comfort and Nourishment effect to some foods
    - Added tooltips to show effects
    - Ube can be used to breed pigs
- Balance Crop Drops
- Wild Crop Generation Changes
    - Wild Ube and Lemongrass
        - Biomes: Jungle, Sparse Jungle, Bamboo Jungle
    - Wild Garlic and Ginger
        - Biomes: Plains, Sunflower Plains
- Wild Crop cutting recipes added
    - Chop sheared wild crops for crops and dye specified.

## 0.1.0 Initial Release
- Basic features to be documented