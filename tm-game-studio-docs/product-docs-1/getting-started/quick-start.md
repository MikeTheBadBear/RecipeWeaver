---
description: Accept your first job, complete the work, and turn it in.
icon: bolt
---

# Player quick start

1. Run `/mq` or `/mq quests` to open your personal book.
2. Read the overview and turn to **Quest 1**. Later quests unlock in order.
3. Click **Accept**, or run `/mq accept 1`.
4. Work in **Survival** with the matching tool: pickaxe for mining, shovel for digging, axe for trees.
5. Break the exact material requested. For a whole-tree job, finish every recorded log of each qualifying tree.
6. Use `/mq active` to check the work, delivery, reward, and status.
7. Put the complete requested delivery in your normal inventory storage. Some jobs need no delivery.
8. Run `/mq turnin`, or use the book's Turn in control.
9. After completion, accept the next quest.

The quantities and reward in **your own quest** are the ones that apply. Other players may receive a different version of the job.

## If you see a changed job offer

Another player may already be doing your assigned version of the quest. The plugin can show an alternative job with a **Confirm** control. Review its work, delivery, and reward before confirming.

The supplied confirmation token expires after **120 seconds**. Click Confirm or use the exact `/mq confirm <token>` command provided by that offer. If it expires, run `/mq accept <quest-number>` again to request another offer. Tokens cannot be invented or reused indefinitely.

## What counts

Work must be successful, uncancelled Survival block breaks with the correct tool, material, and active objective. Player-placed blocks, planted trees, and tracked generated or moved blocks do not provide a repeatable source of credit. Items alone do not replace the required work.

For example, a job asking for 12 stone breaks and a delivery of 8 cobblestone requires both. Holding 8 cobblestone does not finish the stone-breaking work.

## Useful commands

```
/mq active
/mq progress
/mq turnin
/mq help
```

`/mq abandon` resets unfinished work and releases the active reservation. The reward amount stays the same. Jobs awaiting payment reconciliation cannot be abandoned.

See [work rules](../gameplay/work-rules.md) if progress stays unchanged, or [player commands](../gameplay/player-commands.md) for every command and failure case.
