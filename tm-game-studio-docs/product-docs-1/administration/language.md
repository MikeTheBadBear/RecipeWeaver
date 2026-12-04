---
description: Supported language keys, placeholders, and message customization.
---

# Language customization

Edit `plugins/TheMiningQuest/language.yml`, then run `/mq admin reload`. Keep valid YAML and quote message strings, especially strings containing `&`, `:`, or braces.

## All supported keys and placeholders

| Key          | Used for                                                   | Supplied placeholders |
| ------------ | ---------------------------------------------------------- | --------------------- |
| `prefix`     | Added to messages sent through the language-message helper | None                  |
| `welcome`    | Opening the quest book                                     | `{player}`            |
| `not-ready`  | Work or required delivery is incomplete                    | None                  |
| `no-economy` | Money quest ready while Vault economy is unavailable       | None                  |
| `accepted`   | Quest acceptance                                           | `{title}`             |
| `completed`  | Successful quest completion                                | `{title}`, `{reward}` |
| `advanced`   | Completion of a nonfinal level                             | `{level}`, `{bonus}`  |
| `final`      | Campaign completion                                        | None                  |

Placeholders are supplied per message. Putting `{player}` in every key or in the prefix does not make it universally available. `{level}` in `advanced` is the level just completed; `{bonus}` describes the earned bonus and is not proof its economy deposit succeeded.

Unknown placeholders remain literal text. This file is not a general PlaceholderAPI configuration.

## Default file

```yaml
prefix: '&6[The Mining Quest] &f'
welcome: '&eWelcome, {player}! Your next chapter is waiting.'
not-ready: '&cFinish the work and bring every required item before turning this in.'
no-economy: '&cNo Vault economy is available. Your quest remains ready; no items were taken. An admin has been warned.'
accepted: '&aAccepted {title}. Good luck!'
completed: '&aCompleted {title}. Reward: {reward}.'
advanced: '&6Level {level} complete! Bonus earned: {bonus}. Your next 30 jobs are ready.'
final: '&6You completed all 75 levels of The Mining Quest!'
```

Ampersand color and formatting codes are translated, for example `&6` for gold, `&a` for green, `&c` for red, and `&r` to reset formatting.

## What this file does not change

Many command responses, book labels, progress messages, bonus-payment messages, and recovery messages are hardcoded in version 2.13. They do not become configurable merely by adding a guessed key.

Edit quest titles, requests, acceptance dialogue, and completion dialogue through [quest customization](custom-quests.md). Keep custom wording concise for the book.

After reloading, reopen the book to see updated messages. Existing assignments keep their saved quest prose, so changing catalog wording does not rewrite an already saved request.

See [configuration](../reference/configuration.md) and [troubleshooting](../reference/troubleshooting.md).
