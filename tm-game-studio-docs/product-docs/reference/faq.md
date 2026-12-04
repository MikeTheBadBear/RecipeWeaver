---
description: >-
  Clear answers about quest order, progress, rewards, trees, and server
  settings.
---

# Frequently asked questions

## Do I have to complete 15,000 quests?

No. You complete **30 quests per level across 75 levels** — **2,250 quests in total**.

The 15,000 figure is the number of different quest versions included with the plugin. They provide variety when players receive their quests. You do not have to complete every version.

## How do I open my quest book?

Run **`/mq`** or **`/mq quests`** in game. The book opens on your screen. You do not need to craft a book, find an NPC, or visit a special location.

## Can I choose any quest?

You must complete each level's quests **in order**, from Quest 1 to Quest 30. You can have **one active quest at a time**.

For example, finish Quest 1 before accepting Quest 2. If a quest is locked, finish the earlier quest named in its message.

## How do I accept the next quest?

Open its page and click **Accept**, or enter `/mq accept <quest-number>`.

For example, `/mq accept 1` accepts Quest 1. The number is the quest's number in your current level, from 1 to 30.

## Is my progress saved when I leave or the server restarts?

Yes. Your quests, completed work, and reward amounts are saved.

An unfinished active quest can be reset after the server's inactivity limit — **7 days without progress by default**. Abandoning a quest also resets its unfinished work. Restarting does not give you a new reward amount.

If the server stopped during a reward payment, an administrator may need to check whether that reward was delivered.

## Why am I being offered a different job?

Another player may already be doing the version of the quest you were assigned. The plugin offers you another version for the same quest number.

Check the new requirements and reward, then click **Confirm**. You have **120 seconds**. If the offer expires, use `/mq accept <quest-number>` again.

When all the usual versions are in use, the plugin can create an extra job. You review and confirm that job in the same way.

## Will abandoning a quest give me a better reward?

No. **`/mq abandon` resets unfinished work, but keeps the saved reward amount.**

It also makes the reserved job version available to another player. A quest whose reward needs an administrator's review cannot be abandoned.

## Why are the blocks I break not counting?

Start by running **`/mq active`**. Check that you accepted the quest, are in Survival, are using the right tool, and are breaking the exact block it asks for.

Use a pickaxe for mining, a shovel for digging, and an axe for tree work. Placed blocks, planted trees, generator output, and piston-moved blocks do not provide repeatable quest progress.

A break blocked by the server's protection rules does not count. See [work rules](../gameplay/work-rules.md) for examples and a step-by-step checklist.

## Why did my whole tree not count?

You need to start with an untouched tree of the requested species and **cut every recorded log yourself**, using an axe. This includes logs in branches and higher in the tree.

A planted, partly cut, incomplete, or oversized tree can be rejected. A tree must also have roots, matching leaves, at least four connected logs, and fit within the server's checking limits.

Read [how whole-tree quests work](../gameplay/work-rules.md#how-whole-tree-quests-work) before trying another tree.

## Do I have to break the leaves too?

No. For a whole-tree quest, you must finish the tree's **recorded logs**. The plugin uses leaves to help recognize a complete tree, but breaking every leaf is not part of the required work.

## Can another player help me cut a whole tree?

A whole-tree quest requires **one player to break all of its recorded logs**. Sharing that log breaking with another player prevents the tree from counting as your completed whole tree.

## I already have the items. Why is my quest unfinished?

**Doing the work and bringing the items are separate requirements.**

If a quest asks you to mine 12 stone blocks and bring 8 cobblestone, owning the cobblestone only satisfies the delivery. You still need to mine the 12 stone blocks while that quest is active.

Items you already own can be used for a delivery. Keep the full amount in your normal inventory storage when turning in. Matching custom items can also be consumed, so put valuable items of the same material somewhere safe first.

## My quest says “Ready to turn in.” What do I do?

Bring any requested items and run **`/mq turnin`**, or click **Turn in** in the book.

“Ready” means the required mining, digging, or tree cutting is finished. You may still need the delivery items. Item rewards need room in your inventory, and money rewards need the server's economy to be available.

## Do I get paid as soon as I finish the work?

Use **`/mq turnin`** to submit the quest after finishing its work and collecting any delivery.

Completing all 30 quests in a level also earns a separate level bonus. That bonus is handled separately from the last quest's own reward.

## Does the server need Vault?

**Money rewards and level bonuses need Vault plus an economy plugin.** Vault by itself does not provide player balances.

The Mining Quest can load without them. Money turn-ins then wait, and level bonuses can remain pending. Item and command quest rewards do not need a Vault money deposit.

## I finished the level. Why have I not received the bonus?

The bonus can be earned before its payment succeeds. If the economy is unavailable, it stays pending. Joining or opening the quest book can attempt a pending bonus when the economy is working.

If a payment was attempted but its result could not be confirmed, an administrator must check it before another attempt is allowed. See [rewards and economy](../gameplay/rewards.md).

## What does “Admin review” or “Admin reconciliation” mean?

The plugin could not confirm whether a reward was delivered. Ask an administrator to inspect the quest and check the actual money, items, or command effect.

The administrator must establish what happened before allowing another payment. Repeated turn-ins, abandoning, or restarting will not resolve it. The administrator procedure is on [payment recovery](../administration/payment-recovery.md).

## Do quest edits or price changes update everyone's current quests?

Existing saved quests keep their requirements, progress, and reward amounts. A player's full set of 30 current-level quests may already be saved, including ones they have not accepted yet.

New quests created after the change, including future levels, use the updated settings.

## Can a server owner edit every quest?

Yes. **`quests.yml`** can change selected details for any of the 15,000 existing quest IDs. The 75 level JSON files are also editable.

You can change wording, work, deliveries, and rewards while keeping each quest's identity and category intact. Start with the copyable examples on [editing quests](../administration/custom-quests.md).

## Can a server owner set an exact money reward?

Yes. Set the minimum and maximum to the same amount, within the quest's difficulty limits.

For an exact price on one MONEY quest version, use its ID under `reward.quest-overrides` in `config.yml`. The change applies to newly created quests; saved rewards stay the same. See [configuration](configuration.md).

## Can I use blocks that are not on the supported list?

Quest work accepts only the blocks on the [supported materials list](materials.md). Adding a new block name to YAML or JSON does not extend that list.

Delivery items and item rewards have their own rules and can use other valid items.

## Do players need a special permission to use the plugin?

The plugin does not require a separate permission for its ordinary player commands.

**`miningquest.admin`** gives access to all administrator commands and defaults to server operators. See [permissions](permissions.md).

## Why does an administrator see level 76?

Level **76 means the campaign is finished** after level 75.

Administrators can also set a player's level manually. If a player reached 76 unexpectedly, inspect their saved state and correction history.

## Does setlevel completely reset a player?

No. It changes the current level and can reset safe unfinished active work, but it does not erase all saved quests or past completions. It also does not undo money, items, or command rewards already delivered.

Use it only for a reviewed correction. See [administrator commands](../administration/admin-commands.md).

## Can I delete the database or safety file to fix a problem?

Do not use that as a shortcut. The database stores both player progress and the history used to reject placed or altered blocks.

A leftover safety file can mean that the world and saved block history need checking. Follow [backups and recovery](../administration/backups-upgrades.md) before changing either.

## Can I switch back to an older plugin JAR?

An older JAR may not understand the current database. Version 2.13 uses database schema 5, so replacing the JAR alone does not make a downgrade safe.

Keep matched world and plugin-data backups and follow [backups and upgrades](../administration/backups-upgrades.md).

## Can I translate every message through language.yml?

Only the keys listed on [language customization](../administration/language.md) are configurable there. Quest titles and dialogue belong in quest definitions.

Some book labels and command messages are fixed in version 2.13.
