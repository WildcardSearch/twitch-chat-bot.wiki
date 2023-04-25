The `parser` property of a command is a Function that handles parsing the command. The supplied callback has applied context and arguments that you will need to parse the command.

# Parser Options

| Name | Type | Description |
| :--- | :---: | :--- |
| `userstate` | Object | tmi.js userstate object (info on chatter) |
| `sender` | String | sender username (properly capitalized) |
| `lcSender` | String | `sender.toLowercase()` |
| `vip` | Boolean | whether the user has VIP or not |
| `subscriber` | Boolean | whether the user is subscribed or not |
| `mod` | Boolean | whether the user is a moderator or not |
| `message` | String | the full message |
| `msgPieces` | Array | `message.split(" ")` |
| `cleanCommand` | String | `msgPieces[0].toLowercase().trim()` |
| `rUser` | String | random user (active or not) lowercase/trimmed |
| `raUser` | String | random active user |

**NOTE:** Neither `rUser` or `raUser` will return the user sending the command.
**NOTE:** If there are no users to draw from for either inactive or active users, they will be set to `false`.

## See [Command Center](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Modules-Command-Center)
