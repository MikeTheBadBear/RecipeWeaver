---
description: >-
  Learn which blocks count, which tool to use, and how to finish a whole-tree
  quest.
icon: book
---

# Work rules and whole trees

**Accept a quest before you start working.** Run `/mq active` to check the block or tree it asks for and how many you need.

Only work done for your current active quest can increase its progress.

## How to make a block count

For mining and digging quests:

1. Play in **Survival mode**.
2. Hold the right tool: a **pickaxe for mining** or a **shovel for digging**.
3. Break the exact block named in your quest.
4. Check your progress with `/mq active`.

For example, if your quest asks you to mine **stone**, break stone with a pickaxe. Breaking dirt, collecting cobblestone from a chest, or mining a different block will not increase that stone count.

The block also needs to be one that qualifies under the [placed-block rules below](work-rules.md#placed-blocks-and-player-made-farms).

A break cancelled by a protection plugin does not count. If you cannot actually break the block in that area, it cannot give quest progress. Explosions and blocks broken by someone else do not count as your work either.

Use a tool suitable for the block's normal Minecraft drops, especially when you need those drops for a delivery. The quest checks the tool type; it does not turn a wooden pickaxe into a tool that can harvest every ore.

## Use the exact block named in the quest

Similar-looking blocks can be different quest materials.

**Diamond ore and deepslate diamond ore are different blocks.** A quest asking for diamond ore does not count deepslate diamond ore. The same principle applies to other materials.

The [supported materials page](../reference/materials.md) lists every block this version accepts for quest work. Delivery items and reward items follow separate rules, so an item appearing in a delivery does not make its block a supported mining target.

## Placed blocks and player-made farms

You cannot earn repeatable quest progress by placing a block and breaking it again.

The plugin keeps track of changes that would let players repeat the same work. This includes player-placed blocks, planted trees, blocks produced by generators, tracked block transformations, and blocks moved by pistons.

Use untouched qualifying blocks and trees in the world. Replacing a rejected block, moving it with a piston, or growing another tree in the same farm does not make it eligible.

For server owners: world-editing tools and other plugins may change blocks without sending the events The Mining Quest needs to track them. Test those tools together on a separate server. Reloading the plugin cannot recover a block history it never received, and deleting tracking data is not a safe fix.

## Counting logs and counting whole trees

Read the wording of your tree quest carefully. There are two different kinds of tree work:

* **A log-count quest** counts individual matching log blocks you break with an axe.
* **A whole-tree quest** counts a tree only after you have cut every log recorded for that tree.

For example, **20 oak logs** means 20 qualifying oak-log breaks. **3 whole oak trees** means finishing three qualifying oak trees, regardless of how many logs each one contains.

Both kinds still follow the placed-block and planted-tree rules.

## How whole-tree quests work

Start with an **untouched tree of the requested species**, and use an **axe**.

1. Accept the quest before cutting the tree.
2. Cut the tree's logs yourself, including logs in branches or higher in the canopy.
3. Finish every log the plugin recorded when you started.
4. Check `/mq active` after the final log. A qualifying completed tree adds **one** to the tree count.

**One player must do all the recorded log breaking.** If another player helps cut those logs, the tree does not become a completed whole tree for either player's quest.

You do not need to break every leaf. Leaves help the plugin recognize a tree; the work you must finish is its recorded logs.

### What makes a tree eligible?

The plugin needs to recognize a complete tree. It must have:

* A supported species matching your quest.
* At least **four connected logs**.
* A root resting on suitable ground.
* Nearby leaves of the same species.
* No disqualifying placed, planted, or previous-damage history.
* A complete tree that fits inside the server's scan limits.

A tree that someone has already partly cut is a poor choice. So is a planted tree, a stack of logs, or a structure built to look like a tree. Leaves alone do not make those eligible.

The supported species are **oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, and pale oak**.

### Why a large tree might not count

The plugin checks the tree when you start cutting it. If it cannot safely check the complete tree, it rejects that tree rather than counting only part of it.

The default limits are **256 logs** and **24 blocks in each direction along the X, Y, and Z axes from your first log**. Connected logs from nearby trees can make the checked structure larger. A tree can also be rejected if part of the area needed for the check is in an unloaded chunk.

For server owners: the leaves must have Minecraft's nonpersistent leaf property. Suitable root ground includes grass block, dirt, coarse dirt, podzol, rooted dirt, mud, moss block, and mangrove roots. The settings and allowed ranges are in [configuration](../reference/configuration.md).

## Finishing work and bringing items are separate steps

Some quests ask you to do work **and** bring items.

For example:

> Mine 12 stone blocks. Bring 8 cobblestone.

You must complete the 12 stone breaks while the quest is active. You must also have the 8 cobblestone in your inventory when you run `/mq turnin`.

Items you already own can satisfy the delivery. They do not replace the required mining. Some quests have no item delivery; for those, finish the work and turn the quest in.

## If your progress is not increasing

Check these before starting another attempt:

1. **Is the quest active?** Run `/mq active`.
2. **Are you in Survival?**
3. **Are you holding the correct tool?**
4. **Is it the exact block or tree species requested?**
5. **Was it placed, planted, generated, or moved?**
6. **For a whole-tree quest, did you finish every recorded log yourself?**
7. **Did the server allow the block break?**

Try a fresh qualifying block or an untouched supported tree after those checks. If progress still stays unchanged, give an administrator the quest ID and explain what you broke, which tool you used, and what happened.

Administrators can continue with [troubleshooting](../reference/troubleshooting.md). The full list of supported blocks is on [supported materials](../reference/materials.md).
