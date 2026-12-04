---
description: The administrator permission and ordinary player access.
icon: book-open
---

# Permissions

The plugin declares one permission node:

| Permission          | Default          | Controls                    |
| ------------------- | ---------------- | --------------------------- |
| `miningquest.admin` | Server operators | Every `/mq admin …` command |

Ordinary player commands have **no explicit Mining Quest permission requirement**. They require an in-game player. There are no declared `miningquest.use`, `miningquest.reload`, or separate per-player-command nodes in version 2.13.

Grant `miningquest.admin` to a trusted administrator through your permissions plugin. For example, with LuckPerms and a group actually named `admin`:

```
lp group admin permission set miningquest.admin true
```

That is a permissions-plugin console command, not a Mining Quest command. Use the group name and administration workflow appropriate to your own permissions setup.

The admin node includes powerful corrections and payout reconciliation. It does not offer separate read-only inspection and write permissions. Granting it gives access to the full administrative command set.

Console use is supported for admin commands. Normal console commands omit the leading slash:

```
mq admin stats
mq admin help
```

If an ordinary player command is blocked despite having no plugin permission check, inspect your command-management or permissions plugins and server policy.

See [administrator commands](../administration/admin-commands.md).
