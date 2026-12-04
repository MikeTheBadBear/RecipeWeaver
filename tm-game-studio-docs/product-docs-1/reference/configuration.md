---
description: Every setting, price mapping, limit, and reload behavior.
icon: sliders
---

# Configuration reference

Edit `plugins/TheMiningQuest/config.yml`. Back up the file before changing it, use spaces for YAML indentation, and run `/mq admin reload` after supported edits. A rejected reload retains the previous valid runtime settings; read the server log for the precise cause.

Changing **`database.file` requires a full server restart**. It selects a database file; it does not migrate, rename, or merge existing progress.

## Default configuration

```yaml
database:
  file: quest-data.sqlite
inactivity-days: 7
level-bonus:
  base: 100
  per-level: 50
reward:
  easy: [1, 200]
  medium: [201, 600]
  hard: [601, 10000]
  very-hard: [3001, 10000]
  quest-overrides: {}
tree:
  max-logs: 256
  max-scan-distance: 24
```

## Every setting

| Key                      | Default             | Meaning and valid values                                                                                                                                      |
| ------------------------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `database.file`          | `quest-data.sqlite` | SQLite filename in the plugin data folder. Restart required. Keep a simple filename; changing it can make the plugin open a different campaign database.      |
| `inactivity-days`        | `7`                 | Whole days without progress before a safe unfinished active job is reset and released. Minimum effective value 1; runtime validation accepts 1–2,147,483,647. |
| `level-bonus.base`       | `100`               | Nonnegative whole-dollar base for earned level bonuses.                                                                                                       |
| `level-bonus.per-level`  | `50`                | Nonnegative whole dollars multiplied by the completed level. The base plus 75 times this value must fit a signed 32-bit integer.                              |
| `reward.easy`            | `[1, 200]`          | Inclusive money range inside the Easy cap, $1–$200.                                                                                                           |
| `reward.medium`          | `[201, 600]`        | Inclusive money range inside the Medium cap, $201–$600.                                                                                                       |
| `reward.hard`            | `[601, 10000]`      | Inclusive money range inside the Hard cap, $601–$10,000.                                                                                                      |
| `reward.very-hard`       | `[3001, 10000]`     | Inclusive money range inside the Very Hard cap, $3,001–$10,000.                                                                                               |
| `reward.quest-overrides` | `{}`                | Optional stable-ID mapping to MONEY ranges within each definition's difficulty cap. IDs must exist and refer to MONEY rewards.                                |
| `tree.max-logs`          | `256`               | Whole-tree scan log bound, integer 4–4096. A tree exceeding it is rejected.                                                                                   |
| `tree.max-scan-distance` | `24`                | Maximum scan distance along each axis from the starting log, integer 1–64. A connected tree extending beyond it is rejected.                                  |

Explicit runtime integer settings must be integers, not quoted strings, decimals, or booleans. The inactivity sweep runs periodically; logging in without progress does not protect an unfinished job indefinitely.

## How money ranges work

Both endpoints are included and use **whole dollars**. A range such as `[50, 50]` gives a fixed amount. The minimum cannot exceed the maximum, and the range must remain inside the difficulty cap.

The plugin maps each quest's **authored min/max proportionally** from the difficulty cap into the configured tier range, then rolls within that quest's mapped subrange. It does not give every job a uniform roll over the entire tier. Relative differences remain when the target range has room.

For example, setting Easy to `[50, 100]` keeps new Easy money quotes inside $50–$100, but individual authored jobs can occupy smaller portions of that interval.

## Fixed per-variant price

Edit these keys under the existing `reward:` section; do not add a second top-level `reward:` key:

```yaml
reward:
  easy: [50, 100]
  medium: [201, 600]
  hard: [601, 10000]
  very-hard: [3001, 10000]
  quest-overrides:
    L01-S01-V01: [75, 75]
```

This makes newly selected assignments of that Easy MONEY variant quote exactly $75. The per-variant price takes precedence over tier mapping. An unknown ID, an ITEM/COMMAND variant, or an out-of-cap amount rejects validation.

Edit actual reward definitions in [`quests.yml` or JSON](../administration/custom-quests.md); the config override is a money-price policy, not a reward-type editor.

## When changes apply

Personal assignments keep saved work, definitions, and reward quotes. A player may already have all 30 assignments created for the current level before accepting any of them. Reloading prices or content does not rewrite those saved assignments. New assignments, including future levels and new players, use the updated catalog and price policy.

Abandoning or restarting does not reroll saved rewards. An already accrued bonus keeps its saved amount. A bonus newly earned after the change uses the applicable bonus rules.

See [rewards](../gameplay/rewards.md), [editing quests](../administration/custom-quests.md), and [safe upgrades](../administration/backups-upgrades.md).
