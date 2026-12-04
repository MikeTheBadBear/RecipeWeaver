---
description: All 35 supported objective materials, taken from version 2.13.
icon: bookmark
---

# Supported materials

These are the exact objective-material sets in version **2.13**. Use the uppercase names in JSON or YAML. Matching is by block material; related ores, stripped logs, wood blocks, and other variants are not automatically included.

## Mining

Required tool: **Pickaxe**. 14 supported materials.

| Material      | Name         |
| ------------- | ------------ |
| STONE         | Stone        |
| COBBLESTONE   | Cobblestone  |
| DEEPSLATE     | Deepslate    |
| COAL\_ORE     | Coal Ore     |
| COPPER\_ORE   | Copper Ore   |
| IRON\_ORE     | Iron Ore     |
| GOLD\_ORE     | Gold Ore     |
| REDSTONE\_ORE | Redstone Ore |
| LAPIS\_ORE    | Lapis Ore    |
| DIAMOND\_ORE  | Diamond Ore  |
| TUFF          | Tuff         |
| GRANITE       | Granite      |
| DIORITE       | Diorite      |
| ANDESITE      | Andesite     |

## Shovel

Required tool: **Shovel**. 12 supported materials.

| Material     | Name        |
| ------------ | ----------- |
| DIRT         | Dirt        |
| COARSE\_DIRT | Coarse Dirt |
| ROOTED\_DIRT | Rooted Dirt |
| SAND         | Sand        |
| RED\_SAND    | Red Sand    |
| GRAVEL       | Gravel      |
| CLAY         | Clay        |
| MUD          | Mud         |
| SOUL\_SAND   | Soul Sand   |
| SOUL\_SOIL   | Soul Soil   |
| SNOW\_BLOCK  | Snow Block  |
| PODZOL       | Podzol      |

## Tree logs

Required tool: **Axe**. 9 supported materials.

| Material       | Name         |
| -------------- | ------------ |
| OAK\_LOG       | Oak Log      |
| SPRUCE\_LOG    | Spruce Log   |
| BIRCH\_LOG     | Birch Log    |
| JUNGLE\_LOG    | Jungle Log   |
| ACACIA\_LOG    | Acacia Log   |
| DARK\_OAK\_LOG | Dark Oak Log |
| MANGROVE\_LOG  | Mangrove Log |
| CHERRY\_LOG    | Cherry Log   |
| PALE\_OAK\_LOG | Pale Oak Log |

## Objective and delivery materials

The lists above restrict **objective blocks**. Delivery and ITEM rewards can use valid non-air item materials even when they are absent from these lists. That does not make the corresponding block a supported objective.

For example, an objective may break STONE and request a COBBLESTONE delivery; an ITEM reward can give IRON\_INGOT. DIAMOND\_ORE does not include DEEPSLATE\_DIAMOND\_ORE.

WHOLE\_TREE uses one of the listed logs to identify the species. Its count means completed trees; BREAK counts qualifying log breaks. There are nine supported tree species: oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, and pale oak.

Material membership is only one condition. Survival mode, correct tools, successful breaks, provenance, and whole-tree structure still apply. See [work rules](../gameplay/work-rules.md) and [quest customization](../administration/custom-quests.md).
