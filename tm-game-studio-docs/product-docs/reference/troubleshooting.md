---
description: >-
  Diagnose commands, work, trees, reloads, rewards, storage, and shutdown
  failures.
---

# Performance and troubleshooting

Start with the exact player command, quest ID and number, plugin version, server version, timestamp, and first relevant server error. Preserve logs and saved state before a correction.

## Common problems

| Symptom                                          | Checks and next action                                                                                                                                                                          |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/mq` is unknown                                 | Confirm the JAR is in the correct server's plugins folder, inspect startup errors, and confirm the plugin enabled.                                                                              |
| Console says “Player command”                    | Player commands need an in-game player. Use `mq admin help` for console administration.                                                                                                         |
| Admin command denied                             | Check `miningquest.admin`, including permission-plugin overrides.                                                                                                                               |
| A later quest is locked                          | Complete the next unfinished quest. Only one job may be active.                                                                                                                                 |
| Work stays unchanged                             | Compare exact objective material, category, tool, Survival mode, event cancellation, and provenance. See [work rules](../gameplay/work-rules.md).                                               |
| Ore drops are collected but work does not count  | Collecting items is not block work; use the exact supported block material. Deepslate ore variants are not automatically aliases.                                                               |
| A whole tree gives no credit                     | Use a fresh supported natural tree; check all logs, one-player work, roots, matching nonpersistent leaves, previous damage, loaded chunks, and scan bounds.                                     |
| Offer expired                                    | Request another with `/mq accept <quest-number>`; use the current token within 120 seconds.                                                                                                     |
| Quest says ready but refuses turn-in             | Work-ready is not delivery-ready. Carry the full requested material in storage and check reward state, economy, or item capacity.                                                               |
| Money quest has no economy                       | Check both Vault and its registered economy provider. A pre-attempt missing-economy hold takes no delivery.                                                                                     |
| Item reward needs room                           | Free storage space before retrying; do not rely on the delivery freeing inventory space.                                                                                                        |
| Reward or bonus needs admin review               | Inspect and follow [payment recovery](../administration/payment-recovery.md). Do not automatically retry an uncertain effect.                                                                   |
| Content edit does not change a player's book     | The player may already have saved assignments. New assignments use new definitions; existing snapshots stay intact.                                                                             |
| Price does not match a full-tier random range    | Authored min/max are mapped into the configured tier. Check any per-variant override and the saved assignment quote.                                                                            |
| Reload rejected                                  | Read the log for file/key/ID, YAML/JSON syntax, duplicate YAML keys, unknown fields, reward caps, material/category mismatch, or invalid runtime limits. Previous valid settings remain active. |
| A language edit has no effect                    | Confirm the key is supported and reload. Many command/book messages are hardcoded.                                                                                                              |
| A known-looking username is rejected             | It must be server-known and unambiguous. Use `mq admin uuid` or the full UUID.                                                                                                                  |
| Current level appears new or progress is missing | Check the actual server and configured database filename. Changing the filename selects a different file and does not migrate data. Preserve all files before investigating.                    |
| Plugin refuses enable after a crash              | Read the marker and matched-restoration procedure in [backups](../administration/backups-upgrades.md#tracking-safety-marker).                                                                   |
| An admin correction reports no safe change       | Check argument bounds, target, active quest, objective count, and payout state. Do not assume a failed mutation was saved.                                                                      |

## Database statistics

Use:

```
mq admin stats
```

This snapshot does not wait for a database query.

| Counter   | How to interpret it                          |
| --------- | -------------------------------------------- |
| queued    | Requests waiting for the worker              |
| active    | Work currently active on the database worker |
| peak      | Highest queued count observed                |
| rejected  | Requests not admitted                        |
| failed    | Failed request count                         |
| processed | Processed requests                           |
| commits   | Database commit count                        |

Counters describe the current worker's observations, not a permanent payment ledger or a guaranteed player-capacity rating. Compare snapshots with workload and errors. Commit batching means one commit is not necessarily one player action.

The worker has bounded admission of up to **2,048 waiting requests** and commit batches of up to **64 isolated operations**. Database work runs asynchronously; Bukkit world, inventory, player, and economy interactions remain on the server thread.

If admission or provenance saving fails, tracked events can be cancelled and the plugin can stop tracking safely. A fatal database/commit failure can quarantine the worker. Investigate storage access, disk space, database errors, shutdown failures, and the actual load.

Do not weaken provenance or remove the safety marker to make failures disappear. Reducing avoidable world-changing load, correcting the storage fault, and testing on an isolated copy are safer than clearing tracking state.

## Tree performance

Tree scans are bounded and cached. Raising log or distance limits can increase scan work and admit larger structures; it is not a general cure for rejected planted or damaged trees. Verify the actual rejection conditions first.

## Information to include in a support report

Provide plugin/server/Java versions, the relevant sanitized log excerpt, command, quest ID and number, objective details, game mode/tool, payout state, and reproducible steps. Say whether world-edit, tree-felling, protection, economy, or custom-item plugins participate.

Never include tokens, passwords, full private database dumps, or unnecessary player data in a public report.

This guide's examples and source checks do not guarantee a specific concurrent-player count or compatibility with all external plugins. Verify your server's actual workloads before relying on them.
