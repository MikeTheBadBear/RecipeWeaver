---
description: Answers to common player and administrator questions.
---

# Frequently asked questions

## Do I have to complete 15,000 quests?

No. A full personal campaign has **75 × 30 = 2,250 slots**. The 15,000 authored variants supply alternatives for those slots. Generated overflow jobs are additional alternatives.

## Do I need an NPC or a special location?

No. Use `/mq` to open your book and work on qualifying blocks and trees in the world. Other server plugins may restrict where you can break blocks.

## Can I choose any slot?

Only the next unfinished slot. Later jobs are locked. You can have one active quest.

## Do assignments survive a restart?

Yes, they are saved in SQLite. Abandonment and inactivity can reset unfinished work. Restarting does not reroll prices. Interrupted payouts can become UNCERTAIN for administrator investigation.

## Can I reroll a reward by abandoning?

No. The saved quote stays fixed. A changed job offer has its own saved quote, which the player reviews before confirming.

## Why was I offered a different job?

Your assigned authored variant may already be active for another player. Review the offered work, delivery, and reward, then confirm within 120 seconds. If all authored variants for that slot are reserved, the plugin can generate an overflow offer.

## Do placed blocks, generators, or planted trees count?

Tracked placed, grown, generated/transformed, and piston-moved blocks are protected against farming. World editors that bypass normal events need separate integration consideration.

## Why did my tree not count?

Whole-tree work needs a complete supported tree with roots, matching nonpersistent leaves, at least four logs, safe provenance, and a complete bounded scan. One player must finish all recorded logs. See [work rules](../gameplay/work-rules.md).

## Can items from storage satisfy delivery?

Yes, when they match the requested material and full quantity. They do not replace the required work. Delivery checks normal inventory storage by material, so matching custom items can also be consumed.

## Does completing work pay automatically?

No. Use Turn in or `/mq turnin` after completing work and carrying the full delivery. Completing the final slot can also earn a separate money bonus.

## Is Vault required to load the plugin?

No. MONEY rewards and level bonuses require Vault plus an economy provider. ITEM and COMMAND quest rewards do not need a Vault deposit.

## Why does a level-complete message not prove I received the bonus?

The bonus is earned and stored separately. Missing economy can leave it NEW and pending. An uncertain attempted payment requires reconciliation. Inspect the ledger and bonus state.

## Can players fix an uncertain reward themselves?

No. An administrator must verify what happened and use [reconciliation](../administration/payment-recovery.md). Repeated turn-ins or restarts cannot safely resolve ambiguity.

## Do reloads update everyone's existing jobs?

No. Existing assignments retain their saved definitions, work, and quotes. A player's unaccepted current-level slots may already exist in storage. New assignments and future levels use the updated catalog.

## Can I change every quest in one YAML file?

Yes. `quests.yml` accepts partial overrides for any of the 15,000 existing stable IDs. It does not create arbitrary additional IDs or change category/identity. See [editing quests](../administration/custom-quests.md).

## Can I make a fixed money reward?

Yes. Set equal endpoints in the appropriate config range or per-variant money override, within the difficulty cap. Tier mapping still matters for authored definition edits; a per-variant fixed override sets an exact new quote.

## Can I add netherite ore, deepslate ores, or other blocks?

Only the objective materials listed in the [supported catalog](materials.md) are accepted. JSON or YAML alone cannot extend the hardcoded objective-material sets.

## Is there a player-use permission?

No explicit plugin player-use node is declared. The sole admin node is `miningquest.admin`, defaulting to operators.

## Is level 76 a bug?

No. It is the finished state after level 75. Administrators can also explicitly set it, so inspect correction history if it was unexpected.

## Can I reset a player with setlevel?

`setlevel` is a correction, not a complete reset. It can reset safe active work and move the current level, while saved assignments and historical completions remain. It does not reverse external rewards. Back up and inspect before using it.

## Can I delete the safety marker or database to fix startup?

Do not do that as a shortcut. The database contains both progress and provenance, and an unresolved marker indicates consistency needs investigation. Follow [backups and recovery](../administration/backups-upgrades.md).

## Does keeping an old JAR make downgrade safe?

No. Version 2.13 uses schema 5. Binary rollback alone does not provide a safe database downgrade or matched world recovery.

## Can I translate all text through language.yml?

Only its supported message keys. Quest text belongs in quest definitions; many command and book labels are hardcoded. See [language customization](../administration/language.md).
