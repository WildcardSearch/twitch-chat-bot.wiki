**Initialization Options**

| Title/Category | Type | Description | Required | Default |
| :--- | :---: | :---: | :---: | ---: |
| **credentials** |
| _username_ | String | Twitch username of bot | Yes | *n/a* |
| _oauth_ | String | Twitch oauth string for bot | Yes | *n/a* |
| _channel_ | String | Twitch channel to join | Yes | *n/a* |
| **personalization** |
| _displayName_ | String | properly capitilized bot name | No | "TwitchChatBot by WildcardSearch" |
| _version_ | String | the version number of your implementation | No | DEFAULT_INSTANCE_VERSION ("1.0.0") |
| **subCheck** |
| _maxAttempts_ | Number | maximum amount of attempts at ascertaining subbed status before giving up | No | 10 |
| _delay_ | Number | the maximum amount of time, in milliseconds to wait before retrying the sub check | No | 3000 (3s/3000ms) |
| _decay_ | Number | the multiplier used to extend the delay after every fail (0 = no decay) | No | 1.1 |
| **database** |
| _type_ | String | the type of database to use | Yes | "JSON" |
| _table_ | String | the name of the database table used to track streams | MySQL: Yes / JSON: No | "streams" |
| _credentials_ | Object | credentials for the database connection | MySQL: Yes/JSON: No | *n/a* |
| **database.credentials** |
| _host_ | String | the MySQL host name | Yes* | *n/a* |
| _user_ | String | the MySQL user name | Yes* | *n/a* |
| _password_ | String | the MySQL password | MySQL: Yes / JSON: No | *n/a* |
| _database_ | String | the MySQL database to use | MySQL: Yes / JSON: No | *n/a* |

**NOTE:**

For MySQL database, creation of the named database is on the end-user, but all other elements will be installed programmatically.

JSON is easy-peazy, no credentials required. Just pass a valid path.

WINDOWS USERS NOTE: if you get permissions errors, run node as administrator — if using a dev environment (eg. Visual Studio Code), you will need to run it as administrator, as well.

| Title/Category | Type | Description | Required | Default |
| :--- | :---: | :---: | :---: | ---: |
| **messaging** |
| _cooldown_ | Number | minimum time to wait between messages to chat | No | MESSAGING_COOLDOWN |
| **currency** |
| _type_ | Null/String | specify the currency system | No | null |
| _implementation_ | Null/Object | pass the fully configured currency system implementation | No | null |
| **timer** |
| _livetime_ | Null/String/Number | instruct the bot when you plan to go live or to leave it alone | No | null |
| **userTracker** |
| _activeStatusCheckDelay_ | Number | delay between activity checks | No | DELAY_ACTIVE_USERS_CHECK |
| _activeStatusTimeout_ | Number | maximum time since last chat to consider a user active | No | DELAY_ACTIVE_TIMEOUT |
| **docs** |
| _path_ | String | path of the documentation files output | No | "" |
| **blocking** |
| _blocked_ | Array | specifying users to prevent from playing chat games or using commands | No | [] |
| _blockBots_ | Boolean | block known bots from participatin in chat games or using commands | No | true |
| _blockStreamer_ | Boolean | block the broadcaster from inadvertently stealing a prize from the viewers | No | true |
| **moderation** |
| _globalCooldown_ | Number | minimum time between chat commands | No | 5000 (5s/5000ms) |
| _warningsTillBlock_ | Number | amount of warnings before blocking a user | No | 3 |
| _warningsTillTimeout_ | Number | amount of warnings before timing out a user | No | 5 |
| _warningsTillBan_ | Number | amount of warnings before banning a user | No | 7 |
| _cooldownBlockMatrix_ | Object | a progressive list of block lengths for different warning levels | No | *complex* |
| _cooldownTimeoutMatrix_ | Object | a progressive list of timeout lengths for different warning levels | No | *complex* |
| _permissions_ | Number | give the bot permission to time out and ban BOT_MOD_PERMISSION_ACT or recommend those actions to mods BOT_MOD_PERMISSION_NOTIFY | No | 0 |
| **Miscellenous** |
| _newStreamMaxDelay_ | Number | maximum time to consider a stream current | No | 600,000 (10m/600s/600,000ms) |
| _verboseLogin_ | Boolean | announce arrival in chat or stay silent | No | True |
| _verboseLogging_ | Boolean | log everything to console or stay silent (chat will still be logged to console) | No | 5 |
| _forceDebug_ | String|Array | Boolean to enable/disable all module debugging; Array of Strings to enable debugging for a list of modules | No | false |
| _permissions_ | Array | an Array of permission level positions to add to the bot | No | [] |
