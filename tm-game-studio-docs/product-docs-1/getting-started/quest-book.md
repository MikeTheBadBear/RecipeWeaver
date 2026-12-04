---
description: Open the book, accept quests in order, and understand your progress.
icon: compass
---

# Quest book and progression

Open your quest book with **`/mq`** or **`/mq quests`**. It shows your current level, the quests you need to finish, and the reward for each one.

You can reopen the book whenever you need it. You do not need to craft, find, or carry a book item.

## What the book shows

Each level has **30 quests**. The book has a summary page followed by one page for each quest.

On the summary page, you can see:

* **Your level** — for example, Level 1 of 75.
* **Your completed quests** — 8/30 means you have finished eight quests in this level.
* **The progress bar** — each green mark is a completed quest; red marks are quests you still need to finish.
* **Your next quest** — the next numbered quest you can accept.

Turn to a quest's page to see what to do, how much work remains, whether you must bring any items, and what you will receive.

The quest ID near the bottom, such as `L01-S01-V01`, helps an administrator identify that particular version of the quest if you report a problem.

## Accepting and finishing a quest

You must finish the quests **in order**, starting with Quest 1. You can work on **one accepted quest at a time**.

1. Open the page for your next quest.
2. Click **Accept**, or enter its command. For Quest 1, use `/mq accept 1`.
3. Complete the mining, digging, or tree cutting described on that page.
4. If the quest asks you to bring items, carry the full amount in your inventory.
5. Click **Turn in** or run `/mq turnin`.
6. Once the quest is completed, accept the next one.

For example, suppose your quest asks you to **mine 12 stone blocks and bring 8 cobblestone**. You need to break the 12 stone blocks while the quest is active, then have at least 8 cobblestone in your inventory when you turn it in. Owning the cobblestone alone does not finish the mining.

After Quest 1 is completed, `/mq accept 2` starts the next quest. You cannot skip to Quest 8 while an earlier quest is unfinished.

Use **`/mq active`** at any time to check your current work, required items, and reward. Reopen the book to see its updated pages.

## What the quest messages mean

* **Available:** this is the next quest you can accept.
* **Locked: Quest …:** finish the named earlier quest first.
* **Active:** you accepted this quest and still have work to do.
* **Ready to turn in:** the mining, digging, or tree cutting is finished. Bring any requested items, then turn the quest in.
* **Reward processing:** the plugin is handling your reward. Wait for its result.
* **Admin review / Admin reconciliation:** the plugin could not confirm whether a reward was delivered. Ask an administrator to check it.
* **Completed:** the quest is finished. Move on to the next one.

The Turn in button can appear when the work is finished even if you have not collected the requested delivery yet. If turn-in is refused, check `/mq active` and read the message in chat. Money rewards need the server's economy to be available; item rewards need room in your inventory.

## Moving to the next level

Every level follows the same order:

* **Quests 1–10:** mining.
* **Quests 11–20:** digging with a shovel.
* **Quests 21–30:** tree cutting.

Finish all 30 quests to advance to the next level and earn that level's separate money bonus. A bonus can remain pending if the server's economy is unavailable.

There are **75 levels**, so finishing the full campaign means completing **2,250 quests**. After level 75, the book shows that you have completed the campaign. Administrators see level **76** in saved data to represent this finished state.

See [rewards and level bonuses](../gameplay/rewards.md) for payment details.

## Why you might be offered a different job

Each numbered quest has several possible versions. Another player may already be working on the version you were assigned. If that happens, the plugin can offer you a different job for the same quest number.

Read the new job's requirements and reward, then click **Confirm** if you want to accept it. You can also use the exact `/mq confirm <token>` command supplied with the offer.

You have **120 seconds** to confirm. If the offer expires, run `/mq accept <quest number>` again to request another. For example, use `/mq accept 1` if you are trying to start Quest 1.

If all the usual versions are in use, the plugin can generate an extra job. This is called an overflow job; you review and confirm it in the same way.

## Abandoning a quest or leaving it unfinished

Run **`/mq abandon`** to stop an unfinished active quest. Its work progress is reset, and its reserved version becomes available to another player. The saved reward amount stays the same.

By default, an unfinished active quest can also be reset after **7 days without progress**. Logging in alone does not count as progress. The server owner can change this time limit.

A quest waiting for an administrator to check its reward cannot be abandoned or cleared through normal inactivity expiry.

If older saved work was accepted out of order, it may be paused until you finish the earlier quests. The recorded work is kept.

Continue with [work rules and whole trees](../gameplay/work-rules.md), or look up the full [player command list](../gameplay/player-commands.md).
