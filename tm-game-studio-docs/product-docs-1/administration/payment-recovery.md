---
description: Investigate uncertain reward outcomes before reconciling payments.
icon: globe
---

# Payment recovery

Use this procedure when a quest or bonus has an **UNCERTAIN** outcome. It applies to MONEY, ITEM, and COMMAND quest rewards as well as money bonuses. Administrator commands require `miningquest.admin` or console access.

## Understand the states

| Record         | State       | Meaning                                                                       |
| -------------- | ----------- | ----------------------------------------------------------------------------- |
| Quest          | `NONE`      | No payout is currently locked; work and delivery checks still apply           |
| Quest or bonus | `IN_FLIGHT` | A durable attempt marker exists; the external outcome may not yet be recorded |
| Quest or bonus | `UNCERTAIN` | An attempt's outcome cannot safely be assumed; manual investigation required  |
| Quest or bonus | `PAID`      | Payment/completion is recorded                                                |
| Bonus          | `NEW`       | Earned and pending; no attempt has begun                                      |

Restart recovery changes in-flight attempts to UNCERTAIN rather than blindly repeating them. UNCERTAIN records are **never automatically retried**. Opening the book does not resolve them.

A money quest blocked by missing economy before the attempt is different: it can remain ready in NONE with no delivery taken. A NEW bonus waits for a normal opportunity to pay.

## Investigate before correcting

1. Capture the player's UUID and run `/mq admin inspect <player|uuid>`.
2. Record the quest number, version and saved-job details, bonus level if relevant, and displayed payment state.
3. Review the server log around the attempt, including provider and database errors.
4. Verify the real side effects: economy ledger and balance history for money; inventory and nearby drops for items; the receiving plugin's state for command rewards.
5. Check delivery removal or restoration. A caught failure attempts to restore it, but a crash can interrupt recovery. Item matching uses material, so metadata-sensitive items need particular attention.
6. Back up the affected state before a correction. Resolve the underlying provider, command, or storage failure.

A current balance alone may not identify one payment when the player had other transactions. Use transaction history and the relevant timestamps whenever available.

If the result is still unknown, keep it UNCERTAIN while gathering evidence. Neither option is a universal “unlock” command.

## Quest reward already happened

After confirming the reward was delivered, record the quest as paid:

```
mq admin reconcile ExamplePlayer 1 paid
```

Use the actual player and quest number. This completes the uncertain quest **without paying that quest reward again or consuming another delivery**. It can advance the campaign and accrue a level bonus if it completes Quest 30. Any resulting bonus is a separate record with its own payment state.

The command requires the matching active uncertain quest whose required work is complete. If it reports no safe change, inspect again rather than trying a different quest number blindly.

## Quest reward definitely did not happen

After proving no reward was delivered and checking delivery restoration, permit a new attempt:

```
mq admin reconcile ExamplePlayer 1 unpaid
```

This returns the reward to an ordinary retryable state. It does not grant compensation or automatically turn the quest in. The player must meet the work and **full delivery** conditions for the next `/mq turnin`. That later attempt can take a delivery and pay or execute the reward again.

If the earlier attempt actually paid, marking it unpaid risks a duplicate reward. If the delivery was lost, establish and correct that loss separately before telling the player to submit again.

## Level bonus recovery

After checking the economy ledger, choose one:

```
mq admin reconcilebonus ExamplePlayer 1 paid
```

Use `paid` when that earned level-1 bonus was already deposited. It marks the bonus paid without a new deposit.

```
mq admin reconcilebonus ExamplePlayer 1 unpaid
```

Use `unpaid` only when it definitely was not deposited. It changes an uncertain earned bonus back to NEW. A later normal bonus-payment flow, such as joining or opening the book with the economy available, can then attempt payment.

Bonus levels are **1–75**, not the player's next campaign level. For example, a player now on level 2 may have a pending bonus for completed level 1.

## Confirm the result

Inspect the player again. For a retry, verify the real reward and updated saved state after that attempt. Record the evidence and correction in your administrator records. Do not edit SQLite payment columns directly, delete assignments, or repeatedly restart to force a payout.

See [administrator commands](admin-commands.md), [rewards](../gameplay/rewards.md), and [backups](backups-upgrades.md).
