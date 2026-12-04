---
description: Read your personal book and follow the 75-level campaign.
icon: compass
---

# Quest book and progression

## Reading the book

During the campaign, the book has **31 pages**: one overview and one page for each of the current level's 30 slots. The overview shows your level, completed slots, a 30-segment completion bar, and the next available quest. Green segments mark completed slots; red segments mark the rest.

Each job page shows its slot, title, difficulty, category, current state, request, work progress, reward, and stable variant ID. A separate delivery line appears when needed. The next available job has an Accept control; a work-ready active job can show Turn in.

The book is opened by the command. You do not need to obtain or carry a special quest-book item.

| State shown                                   | Meaning                                                   |
| --------------------------------------------- | --------------------------------------------------------- |
| Available                                     | This is the next unfinished slot and can be accepted      |
| Locked: Quest … / Locked: finish Quest …      | Finish the earlier slot first                             |
| Active                                        | Accepted, with work remaining                             |
| Ready to turn in / Ready for delivery/turn-in | Work is complete; a delivery may still be needed          |
| Reward processing                             | A payout attempt is in progress                           |
| Admin review / Admin reconciliation           | The reward outcome is uncertain; contact an administrator |
| Completed                                     | This slot is finished                                     |

A Turn in button does not bypass inventory, economy, order, or payment checks. Reopen the book or run `/mq active` to refresh the displayed details after making progress.

## Campaign order

Each level contains slots **1–10 mining**, **11–20 shovel**, and **21–30 tree**. Slots must be completed in order. Only one can be active. Trying to accept Quest 8 while Quest 3 is next fails.

Completing all 30 slots advances the player and earns that level's separate money bonus. After level 75, the saved level becomes **76**, the finished-campaign state. The book then shows a completion page for all 75 levels and 2,250 slots.

Older out-of-order active work can be paused during startup until earlier slots are finished. That correction preserves recorded work rather than letting the player skip the sequence.

## Personal jobs and shared reservations

The plugin creates and saves a player's personal set of 30 assignments for a level, often when the book is first opened. Each assignment has its own instance UUID and saved definition. A variant ID such as `L01-S01-V01` identifies authored content; an instance UUID identifies a particular player's saved job.

Only one active player reserves a given authored variant at a time. If it is busy, the plugin offers a replacement for review. If all authored variants for that slot are reserved, it can offer a generated **overflow job**. Overflow jobs are additional generated work and are not counted in the 15,000 authored variants.

Changed offers need confirmation, and availability can change while the player reviews one. Follow the latest response and request a new offer if necessary. The offer carries its own saved reward quote.

## Abandonment and inactivity

Abandoning clears unfinished progress and releases the reservation. The assignment and saved quote remain. Restarting the server does not reroll a reward.

An unfinished active job with no recorded progress for the configured inactivity period can also be reset and released. The default is **7 days**. This is based on progress, not just logging in, and runs periodically rather than exactly at the expiry second. Payment-locked jobs are protected from ordinary expiry.

See [configuration](../reference/configuration.md), [rewards](../gameplay/rewards.md), and [payment recovery](../administration/payment-recovery.md).
