---
description: Every player command, its arguments, and common failure cases.
icon: sitemap
---

# Player commands

Use these **in game**. Ordinary player commands have no explicit plugin permission requirement. Every example also works with `/miningquest` in place of `/mq`.

| Command               | Purpose and arguments                                                      | Example                                       | When it cannot proceed                                                                                                   |
| --------------------- | -------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `/mq`                 | Open your current quest book                                               | `/mq`                                         | Console is not a player; storage errors can prevent loading                                                              |
| `/mq quests`          | Open the same book explicitly                                              | `/mq quests`                                  | Same as above                                                                                                            |
| `/mq accept <1-30>`   | Accept the next unfinished quest in your current level                     | `/mq accept 1`                                | Invalid quest number, earlier unfinished job, another active job, completed quest, finished campaign, or storage failure |
| `/mq confirm <token>` | Accept the changed job offered for review                                  | Copy the exact command from the current offer | Missing, wrong, expired, or lost token; order and reservation checks still apply                                         |
| `/mq active`          | Show the active request, instance UUID, work, delivery, reward, and status | `/mq active`                                  | With no active job, it tells you to choose one                                                                           |
| `/mq progress`        | Show level completion, bar, next quest, and any active work                | `/mq progress`                                | Shows the final message once the campaign is finished                                                                    |
| `/mq turnin`          | Complete a work-ready active job and attempt its reward                    | `/mq turnin`                                  | No active job, incomplete work/delivery, missing economy, insufficient item-reward space, processing or uncertain payout |
| `/mq abandon`         | Clear unfinished work and release the active reservation                   | `/mq abandon`                                 | No active job or a reward awaiting reconciliation                                                                        |
| `/mq help`            | List player commands                                                       | `/mq help`                                    | Console must use admin help instead                                                                                      |

Angle brackets mark required arguments; do not type them literally. Quest numbers are whole numbers from **1 through 30**, not variant numbers, levels, or page numbers.

Confirmation tokens are supplied by the plugin, last **120 seconds**, and are tied to the offered job. If one expires, request a new offer with `/mq accept <quest-number>`. There is no permanent example token.

## Typical sequence

```
/mq quests
/mq accept 1
/mq active
/mq progress
/mq turnin
```

Complete the shown work and carry any delivery before the turn-in command. After it succeeds, accept Quest 2.

## Completion suggestions

Tab completion filters commands and arguments by what you typed. Accept suggests quest numbers 1–30, but a suggestion does not mean a later quest is unlocked. Confirm suggests the current unexpired token when available.

An unknown player subcommand displays help. Commands do not silently grant work, delivery items, or payments.

See [quest book](../getting-started/quest-book.md), [work rules](work-rules.md), and [payment recovery](../administration/payment-recovery.md).
