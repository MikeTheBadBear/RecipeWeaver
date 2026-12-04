---
description: Install the plugin, economy dependencies, and verify first startup.
icon: rocket-launch
---

# Installation and first startup

## Requirements

Use a Bukkit-compatible Java server such as Paper, Spigot, or Purpur. The plugin targets the **Spigot 1.21.10 API**. Match your Java runtime to the server version you actually run; compiling or booting the plugin on another version does not establish full gameplay compatibility.

For the documented 1.21.10+ setup, use Java 21. Obtain the **2.13** release JAR from the [MiningQuest repository](https://github.com/MikeTheBadBear/MiningQuest). SQLite and Gson are bundled; you do not need a separate database server.

For money rewards and level bonuses, install both:

1. Vault.
2. An economy plugin that registers a compatible Vault economy service, such as an appropriate EssentialsX setup.

Vault alone does not provide player balances. The Mining Quest can load without an economy service, but money turn-ins wait and level bonuses remain pending. See [Rewards and economy](../gameplay/rewards.md).

## Install

1. Stop the server normally.
2. For an existing installation, [back up the worlds and plugin data together](../administration/backups-upgrades.md).
3. Put `the-mining-quest-2.13.jar` in the server's `plugins/` directory. Keep one enabled Mining Quest JAR there; archive older releases outside that directory.
4. Start the server and inspect its log for plugin startup or catalog-validation errors.
5. Check that `plugins/TheMiningQuest/` was created.
6. Join as a player and run `/mq`. Open Quest 1, accept it, and follow the requirements shown in the book.

Use a normal stop/start when installing or replacing the JAR. Use `/mq admin reload` for supported content and setting edits after installation.

## Files created on first startup

| File or directory                              | Purpose                                                               |
| ---------------------------------------------- | --------------------------------------------------------------------- |
| `config.yml`                                   | Database filename, inactivity, prices, bonuses, tree limits           |
| `language.yml`                                 | The supported configurable messages                                   |
| `quests.yml`                                   | Optional partial overrides keyed by quest ID                          |
| `quests/level-01.json` through `level-75.json` | Editable base catalog                                                 |
| `quest-data.sqlite` by default                 | Assignments, progress, reservations, payment state, and tracking data |
| `provenance-unsafe.lock`                       | Tracking safety marker; expected while running                        |

SQLite may also have companion journal files, including `-wal` and `-shm` while open. Treat the entire data folder as one backup unit.

The safety marker is removed after a safe shutdown drain. A marker left from an unresolved tracking or shutdown failure blocks enable. **Do not delete it merely to make the plugin start.** Follow [the recovery guidance](../administration/backups-upgrades.md#tracking-safety-marker).

## First administrator checks

Run these in the server console, without a leading slash:

```
mq admin help
mq admin stats
```

Test a real player turn-in on a separate test server before opening the campaign to everyone. Confirm the delivery, reward, and economy balance changes. A successful startup by itself does not establish that your economy or other plugins behave correctly.

Player commands require an in-game player. All admin commands can also run from the console. In-game administrators need [`miningquest.admin`](../reference/permissions.md).
