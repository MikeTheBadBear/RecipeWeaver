---
description: >-
  Inspect and correct saved state with the complete administrator command
  reference.
icon: graduation-cap
---

# Administrator commands

All commands below require **`miningquest.admin`**, which defaults to operators. They also support the server console. Use a leading slash in game and omit it in a normal console.

Angle brackets are required arguments; `paid|unpaid` means choose exactly one of those words. Correction commands can change another player's saved campaign. Inspect and back up relevant state first.

## Targeting players

Player targets accept a full UUID or a **case-insensitive server-known username**, including a previously joined offline player. No remote profile lookup is used. An unknown name fails; if cached names are ambiguous, use the UUID. A full UUID can be used even when its name is unknown.

Suggestions show `UUID (username)` and match name or UUID prefixes. A selected label works directly without shifting subsequent numeric arguments.

`ExamplePlayer` below is a placeholder for a real known username.

## Reference

| Command                                                          | Arguments, effect, and main failure cases                                                                                                                                                                                                                              |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/mq admin help`                                                 | Show administrator usage. Also shown by `/mq admin`.                                                                                                                                                                                                                   |
| `/mq admin uuid <player\|uuid>`                                  | Resolve identity and display `UUID (username)` when known. Unknown or ambiguous names fail.                                                                                                                                                                            |
| `/mq admin inspect <player\|uuid>`                               | Show level and completion summary, active or uncertain assignment details, and unpaid bonuses. Loading a previously unseen identity can initialize its saved campaign view; this command does not pay rewards.                                                         |
| `/mq admin stats`                                                | Show database queue and processing counters without waiting for a database query. See [troubleshooting](../reference/troubleshooting.md).                                                                                                                              |
| `/mq admin reload`                                               | Validate and reload catalog, overrides, prices, bonuses, language, inactivity, and tree settings. Invalid content retains the previous valid runtime snapshot. Database filename changes require a restart.                                                            |
| `/mq admin release <variant-id>`                                 | Release a stale reservation or reset its owner's safe unfinished active job. Can erase another player's unfinished work. A payout-locked active job is refused; an absent reservation may report no safe reservation found.                                            |
| `/mq admin setlevel <player\|uuid> <1-76>`                       | Set current level. Levels 1–75 are campaign levels; 76 means finished. Resets a safe active job and creates missing assignments for the requested level. Existing saved levels/completions are not a clean reset. Invalid levels and active payment locks are refused. |
| `/mq admin setprogress <player\|uuid> <quest-number> <count>`    | Set an active job's work count. Quest number is 1–30; count is 0 through that job's objective count. Requires the matching active quest with reward state NONE. Does not give delivery items, turn in, or pay.                                                         |
| `/mq admin reconcile <player\|uuid> <quest-number> paid\|unpaid` | Resolve an uncertain active quest reward for quest number 1–30. `paid` records completion without paying that reward again; `unpaid` allows a later attempt. Requires an appropriate uncertain job; ordinary jobs are not reconciled.                                  |
| `/mq admin reconcilebonus <player\|uuid> <level> paid\|unpaid`   | Resolve an uncertain earned level bonus, level 1–75. `paid` records payment; `unpaid` returns it to NEW for a future payment attempt. An absent or non-uncertain bonus is refused.                                                                                     |

For a whole-tree job, `setprogress` counts completed trees. For a BREAK job, it counts matching breaks. The command refreshes the progress timestamp.

`setlevel` is an administrative correction, **not a harmless campaign reset**. It does not clear historical completions or undo economy effects. It does not automatically award the skipped levels' quest rewards or bonuses. Inspect current and historical state before changing levels.

## Examples

Read status:

```
/mq admin uuid ExamplePlayer
/mq admin inspect ExamplePlayer
/mq admin stats
```

Apply a reviewed content edit:

```
/mq admin reload
```

Console correction examples — run only when the chosen player, level, quest number, count, and reservation are correct:

```
mq admin setprogress ExamplePlayer 1 5
mq admin setlevel ExamplePlayer 2
mq admin release L01-S01-V01
```

The progress example needs Quest 1 to be active with an objective count of at least 5. The release example targets a variant ID, not a player's assignment UUID.

Payment commands are documented as decision-based procedures on [Payment recovery](payment-recovery.md). Never select `unpaid` just to unlock a player without verifying the prior side effects.

## Command results

“Change saved” confirms a successful correction. “No safe change was made” means the requested transition did not meet the saved-state conditions. A command error stating that no success was confirmed requires checking the server log; do not assume it committed.

Administrative corrections and reconciliation are logged. Repeated reload requests share an in-progress load. For any failed reload, fix the reported file or setting and retry; do not delete assignments to make a catalog edit take effect.

See [permissions](../reference/permissions.md), [configuration](../reference/configuration.md), and [backups](backups-upgrades.md).
