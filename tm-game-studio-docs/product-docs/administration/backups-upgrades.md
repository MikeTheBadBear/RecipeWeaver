---
description: Protect worlds, progress, provenance, and provider state during maintenance.
icon: gear
---

# Backups and upgrades

Quest progress and block provenance describe the same world history. Back up and restore **worlds and plugin data together**. Keep economy and reward-provider records consistent as well when recovering payments.

## Make a backup

The simplest reliable procedure is a normal stopped-server backup:

1. Announce maintenance and prevent new activity.
2. Stop the server normally; wait for shutdown to finish.
3. Check logs for database drain or tracking failures.
4. Copy every relevant world and the entire `plugins/TheMiningQuest/` folder into the same dated backup set.
5. Keep the installed JAR/version and any economy or command-reward plugin data needed for a consistent recovery.
6. Verify the backup is readable and periodically test restoration on an isolated server.

Include custom JSON, `quests.yml`, config, language, the configured SQLite database, and any SQLite companion files present. Do not copy just an open database file and assume it is a consistent backup.

The plugin does not provide a `/mq backup` command or a scheduled-backup setting. Use your hosting or server backup tools.

## Upgrade to 2.13

1. Read the release notes and take a matched backup.
2. Stop normally and inspect shutdown results.
3. Archive the older JAR outside `plugins/`.
4. Replace only the enabled plugin JAR with 2.13.
5. Keep the existing plugin folder and every custom file.
6. Start and inspect catalog validation, migration, and safety errors.
7. Check an existing player's level, active work, reward quote, and payment status.
8. Test representative turn-ins and tree rules on an isolated copy before broad rollout.

Do not install a fresh default data folder over an existing campaign. Do not use a test server snapshot to overwrite newer live progress.

Shipped historical catalog definitions may be refreshed when they match known release versions; custom definitions are preserved by those matching rules. Saved assignments remain snapshots. Historical wording upgrades can refresh recognized shipped prose while preserving requirements, reward values, progress, instance identities, and payment state.

## Database version and rollback

Version 2.13 uses **schema 5**, unchanged from 2.12. Retaining an older JAR does not mean it can safely open the current database. In particular, a 2.11 binary is not a schema-5 downgrade mechanism.

Plan rollback as a coordinated world, plugin-data, and relevant provider-state recovery, or obtain a separately validated migration. Restoring only an old database can make placements, trees, payments, and current world contents disagree. An old backup also loses legitimate changes made after it.

Keep historical releases and backup sets. Do not treat switching JARs or changing `database.file` as a data migration.

## Tracking safety marker

`plugins/TheMiningQuest/provenance-unsafe.lock` is expected **while the plugin is running**. It is removed after a safe tracking/database drain on shutdown.

A retained unresolved marker can indicate a crash, tracking-save failure, interrupted shutdown, or drain timeout. On startup it blocks quest enable so unknown provenance is not accepted as safe work.

If startup is blocked:

1. Stop the server and preserve logs plus the current worlds and plugin data.
2. Identify the first tracking/database/shutdown error.
3. Audit whether world changes and saved provenance correspond.
4. Restore a consistent matched set, or complete a documented audit/repair that establishes consistency.
5. Resolve the marker only after that consistency is established, then start and verify.

**Do not blindly delete the marker.** Its presence during normal operation is not an error, and a stale-looking timestamp does not prove it is safe to discard.

## Shutdown timing

The database shutdown caller has a **five-second deadline**. This bounds the caller's wait, not the entire server shutdown or every native database operation. A timeout or interrupted drain retains the safety marker and prevents a late success acknowledgement.

An uncooperative native operation can outlive that deadline. Do not copy its files or force a restart while assuming the save finished successfully. Investigate the log and recover consistent world/provenance state.

See [troubleshooting](../reference/troubleshooting.md) and [payment recovery](payment-recovery.md).
