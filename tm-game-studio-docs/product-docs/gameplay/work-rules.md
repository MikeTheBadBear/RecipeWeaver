---
description: Understand qualifying block work, provenance, and whole trees.
icon: book
---

# Work rules and whole trees

## Basic work requirements

A break counts only when all relevant conditions match:

* You have the correct active quest.
* You are in **Survival**.
* You hold a pickaxe for a mining job, shovel for a shovel job, or axe for a tree job.
* The block material matches the objective.
* The break succeeds, is not cancelled, and is confirmed after the event.
* The block and tree pass the saved tracking checks.

Tool material is not itself a quest tier requirement, but normal Minecraft harvesting rules still determine drops. Use a tool suitable for the block if a later delivery depends on those drops.

Protection plugins can cancel breaks. Creative work, wrong tools, different block variants, explosions, and merely collecting drops do not substitute for the player's required matching breaks. For example, `DIAMOND_ORE` does not include `DEEPSLATE_DIAMOND_ORE`.

## Blocks protected against farming

The plugin records provenance: whether blocks were placed, grown, generated, transformed, or moved in tracked events. Player-placed blocks, planted/grown trees, generator output, tracked transformations, and piston-moved blocks are excluded from reusable quest credit.

Do not clear the tracking database to make these blocks count. It also holds player state, and removing provenance can undermine the work rules.

World editors and other plugins that change blocks without the relevant Bukkit events need separate integration consideration. A Mining Quest reload cannot reconstruct a complete history of changes it never received. Test those workflows on a separate server before relying on their interaction.

## BREAK objectives

`BREAK` counts qualifying individual breaks of the configured material. For example, a tree job with `BREAK` and `OAK_LOG` measures logs, not completed trees. Logs still need to pass provenance and other tracking checks.

The objective and delivery can request different materials. Breaking stone and delivering cobblestone are separate requirements.

## WHOLE\_TREE objectives

`WHOLE_TREE` counts **completed trees**. The material specifies the species by its log, such as `OAK_LOG`; a count of 3 means three qualifying whole trees.

A qualifying scan needs:

* A supported log species and connected logs within the configured bounds.
* At least **four logs**.
* A root on recognized ground.
* Nearby leaves of the matching species with the nonpersistent leaf property.
* Loaded, known chunks for the scan.
* A tree that passes planted, placed, and previous-damage checks.

Recognized ground includes grass block, dirt, coarse dirt, podzol, rooted dirt, mud, moss block, and mangrove roots. Matching leaves alone do not establish that a player-built or planted tree is eligible.

**One player must break every recorded log.** Credit arrives after the final recorded log is successfully broken. Splitting the work between players does not give each player a whole tree.

Avoid starting with a tree another player has already cut. Previously damaged, incomplete, planted, oversized, out-of-range, or unknown-chunk trees can be rejected. Nearby connected logs of the same species can enlarge a scan and make a structure exceed its bounds.

The default scan limits are 256 logs and 24 blocks along each axis from the starting log. The scan rejects incomplete structures rather than counting a truncated part as a whole tree. See [configuration](../reference/configuration.md) before changing the bounds.

## When progress does not move

Run `/mq active` and compare its exact objective with the block, tool, and game mode. Try a fresh qualifying block or untouched supported tree. For whole trees, finish all recorded logs yourself and check progress after the final break.

If correct work still fails, ask an administrator to inspect server errors, protection-plugin cancellation, tracking state, and database health. Raising scan limits or editing progress is not a diagnosis.

See the exact [supported material catalog](../reference/materials.md) and [troubleshooting](../reference/troubleshooting.md).
