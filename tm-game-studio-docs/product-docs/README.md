---
description: The Mining Quest 2.13 user and administrator guide by TM Game Studio.
icon: hand-wave
---

# The Mining Quest

**User and administrator guide for version 2.13 — TM Game Studio**

The Mining Quest gives players a campaign of mining, digging, and tree-cutting quests. Players open a quest book, accept the next job, complete its work, bring any requested delivery, and turn it in for a reward. No NPC, premade location, or command setup is needed to begin.

There are **75 levels**, each with **30 quests**: 10 mining, 10 digging, and 10 tree-cutting quests. Finish them in order to complete the campaign — **2,250 quests in total**.

The plugin includes **15,000 different quest versions** to provide variety. Players receive a selection of those jobs; they do not have to complete every version.

You can have **one active quest at a time**. Your quests, progress, and reward amounts are saved between sessions. Money rewards and level bonuses need Vault and an economy provider. Item and console-command rewards are also supported.

## Find your starting point

| You want to…                              | Read                                                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Install the plugin                        | [Installation](getting-started/installation.md)                                                              |
| Complete your first job                   | [Player quick start](getting-started/quick-start.md)                                                         |
| Understand the book and locked jobs       | [Quest book and progression](getting-started/quest-book.md)                                                  |
| Find out why blocks or trees do not count | [Work rules](gameplay/work-rules.md)                                                                         |
| Look up a command                         | [Player commands](gameplay/player-commands.md) or [Administrator commands](administration/admin-commands.md) |
| Change settings or prices                 | [Configuration](reference/configuration.md)                                                                  |
| Write custom jobs                         | [Editing quests](administration/custom-quests.md)                                                            |
| Configure rewards                         | [Rewards and economy](gameplay/rewards.md)                                                                   |
| Resolve a locked reward                   | [Payment recovery](administration/payment-recovery.md)                                                       |
| Protect progress during maintenance       | [Backups and upgrades](administration/backups-upgrades.md)                                                   |
| Diagnose a problem                        | [Troubleshooting](reference/troubleshooting.md) or [FAQ](reference/faq.md)                                   |

The main command is `/mq`; `/miningquest` is its alias. Server files live in `plugins/TheMiningQuest/`.

Administrators should read [payment recovery](administration/payment-recovery.md) and [backups](administration/backups-upgrades.md) before correcting saved state. This guide documents 2.13 behavior; it does not promise compatibility with every server fork, client modification, economy provider, or world-edit integration.
