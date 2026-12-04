---
description: Edit stable quest IDs with validated YAML and JSON examples.
---

# Editing quests with YAML and JSON

The catalog has **75 editable JSON files**, each containing an array of 200 definitions. Optional YAML overrides apply **after** that JSON base. Prefer partial YAML edits when you want to change selected fields without maintaining an entire definition.

Back up your files. Edit copies and validate them before applying changes to a live server. Existing assignments retain saved snapshots after a normal reload; new assignments use the edited catalog.

## Stable identity

`L01-S01-V01` means level 1, quest 1, version 1. Find IDs in the book or `plugins/TheMiningQuest/quests/level-NN.json`.

Keep IDs, levels, quest numbers, versions, and categories consistent. Quests 1–10 are MINING, 11–20 SHOVEL, and 21–30 TREE. Quests 1–20 have seven variants each; quests 21–30 have six. Do not remove definitions, add arbitrary IDs, change categories, or reduce the 200 definitions in a level.

## YAML format

Edit `plugins/TheMiningQuest/quests.yml`. Its only top-level key is `quests:`. Replace the initial `quests: {}` with a mapping of IDs. Include only fields you want to override.

| Field                                                              | Accepted values and constraints                                                               |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `title`, `description`, `acceptanceDialogue`, `completionDialogue` | Nonblank text, at most 400 characters each; keep it short enough for the book                 |
| `difficulty`                                                       | `EASY`, `MEDIUM`, `HARD`, `VERY_HARD`                                                         |
| `objective.type`                                                   | `BREAK` or `WHOLE_TREE`; whole trees require TREE category                                    |
| `objective.material`                                               | A material from the definition's [supported category](../reference/materials.md)              |
| `objective.count`                                                  | Positive whole number: breaks for BREAK, completed trees for WHOLE\_TREE                      |
| `delivery.material`                                                | Valid non-air item material                                                                   |
| `delivery.count`                                                   | Positive whole number                                                                         |
| `delivery: none`                                                   | Remove the optional delivery entirely                                                         |
| `reward.type`                                                      | `MONEY`, `ITEM`, `COMMAND`                                                                    |
| `reward.min`, `reward.max`                                         | MONEY: inclusive whole dollars within the chosen difficulty cap. ITEM: equal positive amounts |
| `reward.item`                                                      | Valid non-air item material, required for ITEM                                                |
| `reward.command`                                                   | Nonblank single-line console command, required for COMMAND                                    |

If a definition previously had no delivery, set both delivery material and count when adding one. For a new ITEM reward, set type, item, min, and max explicitly. For COMMAND, set type and command explicitly. The supported command substitution is **`{player}`**.

These examples use real base-catalog IDs and fit their existing categories. Each YAML block is a separate replacement example for `quests.yml`. To use several together, combine their IDs under one `quests:` key. Do not paste repeated root keys.

## MONEY example

This changes a mining variant to 12 stone breaks and an 8-cobblestone delivery:

```yaml
quests:
  L01-S01-V01:
    title: "Stone for the Workshop"
    description: "Mine 12 stone blocks. Bring 8 cobblestone."
    acceptanceDialogue: "The workshop wall needs a little patching."
    completionDialogue: "That will keep the weather out. Thank you."
    difficulty: EASY
    objective:
      type: BREAK
      material: STONE
      count: 12
    delivery:
      material: COBBLESTONE
      count: 8
    reward:
      type: MONEY
      min: 50
      max: 60
```

Those are authored amounts. Tier mapping or a matching `config.yml` money override can change the quote for a newly created assignment. With default Easy mapping and no per-variant price override, this authored example rolls $50–$60. Existing assignments keep their saved quote.

## ITEM example

This shovel job has no delivery and pays four iron ingots:

```yaml
quests:
  L01-S11-V01:
    title: "Clear the Foundation"
    description: "Dig 12 dirt blocks to clear the foundation."
    objective:
      type: BREAK
      material: DIRT
      count: 12
    delivery: none
    reward:
      type: ITEM
      item: IRON_INGOT
      min: 4
      max: 4
```

ITEM amounts are fixed; min and max must match. The player needs reward capacity before turn-in. Remove any `reward.quest-overrides` entry for an ID you change away from MONEY.

## COMMAND example

This mining variant runs one vanilla give command as console:

```yaml
quests:
  L01-S02-V01:
    title: "Workshop Supply Run"
    description: "Mine 10 stone blocks for the workshop."
    objective:
      type: BREAK
      material: STONE
      count: 10
    delivery: none
    reward:
      type: COMMAND
      command: "minecraft:give {player} minecraft:bread 2"
```

Write the command without a leading slash. Only `{player}` is replaced by the player's username. A general PlaceholderAPI expansion is not provided.

Validation checks that the command is a nonblank single line; it cannot establish that another plugin's command works or grants the intended result. Test it on a separate server. A command can produce effects before reporting failure, so ambiguous results need [reconciliation](payment-recovery.md).

## WHOLE\_TREE example

This tree variant requires three complete qualifying oak trees and no delivery:

```yaml
quests:
  L01-S21-V01:
    title: "Oak for the Carpenter"
    description: "Cut every log from 3 complete oak trees."
    objective:
      type: WHOLE_TREE
      material: OAK_LOG
      count: 3
    delivery: none
    reward:
      type: MONEY
      min: 60
      max: 75
```

The count is **trees**, not logs. Root, leaves, provenance, one-player completion, and scan bounds still apply. See [whole-tree rules](../gameplay/work-rules.md#how-whole-tree-quests-work).

## Editing JSON directly

Edit the existing entry inside its existing level array. A complete single definition has this shape:

```json
{
  "id": "L01-S01-V01",
  "level": 1,
  "slot": 1,
  "variant": 1,
  "category": "MINING",
  "difficulty": "EASY",
  "title": "Stone for the Workshop",
  "description": "Mine 12 stone blocks. Bring 8 cobblestone.",
  "acceptanceDialogue": "The workshop wall needs a little patching.",
  "completionDialogue": "That will keep the weather out. Thank you.",
  "objective": {"type": "BREAK", "material": "STONE", "count": 12},
  "delivery": {"material": "COBBLESTONE", "count": 8},
  "reward": {"type": "MONEY", "min": 50, "max": 60}
}
```

This is **one object**, not a complete replacement for `level-01.json`. That file must remain a JSON array with all 200 correct definitions. Use `"delivery": null` to remove delivery in JSON; `delivery: none` is the YAML syntax.

JSON uses quoted keys and string values, commas between fields, and no comments or trailing commas. A YAML override for the same ID takes precedence over a direct JSON edit.

## Validate and apply

1. Review identity, category, supported materials, positive counts, reward caps, and command spelling.
2. Save the file and run `/mq admin reload`.
3. Check the command response and server log.
4. If rejected, fix the stated error and retry. The previous valid catalog remains active.
5. Verify newly created assignments in an isolated test setup. Do not erase a player's assignments to force an edit onto saved work.

Unknown fields or IDs, duplicate YAML keys, invalid values, bad JSON, missing variants, or broken catalog structure reject the whole reload. A successful reload validates 15,000 variants; it does not establish visual book layout for unusually long custom text or the real effects of reward commands.

Custom definitions can intentionally duplicate workloads; uniqueness of the shipped catalog does not prevent an administrator from creating duplicate custom work. Keep all four difficulty tiers represented in each level.

See [configuration](../reference/configuration.md), [supported materials](../reference/materials.md), and [backups](backups-upgrades.md).
