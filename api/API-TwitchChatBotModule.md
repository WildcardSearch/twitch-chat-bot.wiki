# Description

The `TwitchBotModule` class is designed to afford separation for individually related code to extend the base bot. While you can fully customize the bot to your liking without using modules, there are benefits in doing so.

`TwitchChatBotModule` is pre-loaded with all of the internal modules stored as properties, by key; have their `this` value set to the module; and can use installation features to automate database column installation/use.

# Properties

| Name | Description | Default |
| :--- | :--- | :---: |
| `id` | unique String | `null` |
| `valid` | Boolean | `false` |
| `installable` | Boolean | `false` |
| `installed` | Boolean | `false` |
| `requiresCurrencySystem` | Boolean | `false` |
| Internal |
| `bot` | `TwitchChatBot` instance | `null` |
| `client` | tmi.js instance | `null` |
| `db` | Database handler | `null` |
| `options` | options Object | `null` |
| `debugMode` | Boolean | `null` |
| Internal Modules |
| `permissions` | `TwitchChatBotModule` | `null` |
| `commandCenter` | `TwitchChatBotModule` | `null` |
| `dictionary` | `TwitchChatBotModule` | `null` |
| `userTracker` | `TwitchChatBotModule` | `null` |
| `timer` | `TwitchChatBotModule` | `null` |
| `blockedList` | `TwitchChatBotModule` | `null` |

# Methods

_none_

# See Also

## [Creating Custom Modules](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Creating-Modules)
