# Initialization Options

The following is a list of all the available options to use in customizing the implementation.

_an asterisk (*) indicates a required option property_

| Title/Category | Type | Description | Default |
| :--- | :---: | :--- | ---: |
| **credentials** |
| *`username` | String | Twitch username of bot | *n/a* |
| *`oauth` | String | Twitch oauth string for bot | *n/a* |
| *`channel` | String | Twitch channel to join | *n/a* |
| **personalization** |
| `displayName` | String | properly capitilized bot name | `"TwitchChatBot by WildcardSearch"` |
| `version` | String | the version number of your implementation | DEFAULT_INSTANCE_VERSION `"1.0.0"` |
| **subCheck** |
| `maxAttempts` | Number | maximum amount of attempts at ascertaining subbed status before giving up | `10` |
| `delay` | Number | the maximum amount of time, in milliseconds to wait before retrying the sub check | `3000` (3s/3,000ms) |
| `decay` | Number | the multiplier used to extend the delay after every fail (1 = no decay) | `1.1` |
| **database** \[[1](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Options#1)\] |
| *`type` | String | the type of database to use | `"JSON"` |
| *`table` | String | the name of the database table used to track streams | `"streams"` |
| *`credentials` | Object | credentials for the database connection | *n/a* |
| **database.credentials** |
| *`host` | String | the MySQL host name | *n/a* |
| *`user` | String | the MySQL user name | *n/a* |
| *`password` | String | the MySQL password | *n/a* |
| *`database` | String | the MySQL database to use | *n/a* |
| **messaging** |
| `cooldown` | Number | minimum time to wait between messages to chat | MESSAGING_COOLDOWN |
| **currency** |
| `type` | Null/String | specify the currency system | `null` |
| `implementation` | Null/Object | pass the fully configured currency system implementation | `null` |
| **timer** |
| `livetime` | Null/String/Number | instruct the bot when you plan to go live or to leave it alone | `null` |
| **userTracker** |
| `activeStatusCheckDelay` | Number | delay between activity checks | DELAY_ACTIVE_USERS_CHECK |
| `activeStatusTimeout` | Number | maximum time since last chat to consider a user active | DELAY_ACTIVE_TIMEOUT |
| **docs** |
| `path` | String | path of the documentation files output | `""` |
| **blocking** |
| `blocked` | Array | specifying users to prevent from playing chat games or using commands | `[]` |
| `blockBots` | Boolean | block known bots from participatin in chat games or using commands | `true` |
| `blockStreamer` | Boolean | block the broadcaster from inadvertently stealing a prize from the viewers | `true` |
| **moderation** |
| `globalCooldown` | Number | minimum time between chat commands | `5000` (5s/5,000ms) |
| `warningsTillBlock` | Number | amount of warnings before blocking a user | `3` |
| `warningsTillTimeout` | Number | amount of warnings before timing out a user | `5` |
| `warningsTillBan` | Number | amount of warnings before banning a user | `7` |
| `cooldownBlockMatrix` | Object | a progressive list of block lengths for different warning levels | *complex* |
| `cooldownTimeoutMatrix` | Object | a progressive list of timeout lengths for different warning levels | *complex* |
| `permissions` | Number | give the bot permission to time out and ban BOT_MOD_PERMISSION_ACT or recommend those actions to mods BOT_MOD_PERMISSION_NOTIFY | `0` |
| **Miscellaneous** |
| `newStreamMaxDelay` | Number | maximum time to consider a stream current | `600000` (10m/600s/600,000ms) |
| `verboseLogin` | Boolean | announce arrival in chat or stay silent | `true` |
| `verboseLogging` | Boolean | log everything to console or stay silent (chat will still be logged to console) | `5` |
| `forceDebug` | String\|Array | Boolean to enable/disable all module debugging; Array of Strings to enable debugging for a list of modules | `false` |
| `permissions` | Array | permissions to add to the bot | `[]` |
| `permissionOverrides` | Object | key:pair(s) indicating commands and their new `permissionLevel` values | `null` |

# Notes

## 1

For MySQL database, creation of the named database is on the end-user, but all other elements will be installed programmatically.

For JSON, no credentials required. Just pass a valid path.

WINDOWS USERS NOTE: if you get permissions errors when using a JSON file-based database, run node as administrator — if using a dev environment (eg. Visual Studio Code), you will need to run it as administrator, as well.

