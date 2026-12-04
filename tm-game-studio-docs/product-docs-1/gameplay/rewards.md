---
description: Money, item, command rewards, delivery, and earned level bonuses.
icon: lock
---

# Rewards and economy

A quest reward and a level-completion bonus are separate payments. The quest's saved definition determines whether its reward is MONEY, ITEM, or COMMAND.

| Reward  | What the player receives                               | Requirements                                       |
| ------- | ------------------------------------------------------ | -------------------------------------------------- |
| MONEY   | The saved whole-dollar quote                           | Vault plus a compatible registered economy service |
| ITEM    | A fixed amount of one configured item material         | Sufficient normal inventory storage capacity       |
| COMMAND | One console-command execution with `{player}` replaced | A valid command and any plugin that supplies it    |

See [custom quest examples](../administration/custom-quests.md) to author each type.

## Work and delivery

Completing work makes a quest ready for turn-in. It does not automatically consume a delivery or award the reward. If a delivery exists, the player must carry the **full amount** when turning in.

The plugin checks normal inventory storage by material type. Do not rely on armor or offhand for deliveries. Material matching is not a custom-name, lore, or metadata filter: custom items of the same material can count toward a delivery and be consumed. Keep valuable matching custom items out of storage before turning in.

The full delivery is checked before any removal. Partial deliveries are refused. Items already owned can satisfy a delivery, but do not satisfy unfinished block-breaking or tree work.

For ITEM rewards, free enough storage capacity **before** turn-in, even when consuming the delivery might later free inventory space.

## Money setup

Install Vault and a compatible economy provider, then verify that the provider registers successfully. The Mining Quest uses the provider's Vault deposit operation; installing Vault alone does not create an economy.

If the economy is unavailable before a money turn-in, the quest stays ready, the player receives the configurable no-economy message, the server is warned, and the delivery is not taken. Restore the provider and try a normal turn-in again if the reward remains in its ordinary NONE state.

If an attempt has become **UNCERTAIN**, fixing the provider alone does not permit an automatic retry. Use [payment recovery](../administration/payment-recovery.md).

The plugin displays dollar-style whole amounts. Your economy provider may display balances in a different format.

## Saved reward quotes

Money is rolled once when a personal assignment is created. Every assignment has a stored quote. The book and `/mq active` show that quote.

Prices changed by a reload apply to new assignments, not existing current-level jobs. Abandoning or restarting does not reroll an amount. Replacement offers save their own quote and do not inherit the previous reward's amount or type.

Tier mapping and fixed per-variant pricing are explained in [configuration](../reference/configuration.md#how-money-ranges-work). ITEM rewards use their fixed amount; COMMAND rewards run their saved command rather than a money roll.

## Level bonuses

After all 30 quests in a level are completed, the plugin records a separate earned MONEY bonus:

```
bonus = base + per-level × completed level
```

Defaults are base 100 and per-level 50:

| Completed level | Bonus  |
| --------------- | ------ |
| 1               | $150   |
| 2               | $200   |
| 75              | $3,850 |

Bonuses require Vault and an economy service even if every quest reward in that level is an item or command.

A pending **NEW** bonus has not begun a payment attempt. Eligible flows, including joining, opening the quest book, and level advancement, attempt NEW bonuses when an economy is available. An earned bonus keeps its recorded amount after a configuration change.

An **UNCERTAIN** bonus is never automatically retried. Administrators must verify the economy ledger before reconciling it. Quest reconciliation and bonus reconciliation are separate actions.

## Failure handling

Payout attempts are marked durably before external effects are attempted. Money providers and reward commands can succeed externally even when a response or later save fails. The plugin therefore preserves uncertainty instead of risking an automatic duplicate.

After a caught quest reward failure, the plugin attempts to restore the delivery. Restored items can drop near the player if inventory space is unavailable. A crash can interrupt that process. Inspect the actual inventory, nearby drops, provider ledger, and command effects before deciding what happened.

Do not promise that an error always means “nothing was paid” or that every delivery was restored. See [Payment recovery](../administration/payment-recovery.md) for the administrator procedure.
