NOTE: Properties that are prepended with a hash symbol (#) are private properties.

| Name | Description | Default |
| :--- | :--- | ---: |
| `#valid` |  Is core fully loaded and checked out? | `false` |
| `#connected` |  Is chat client connected to Twitch? | `false` |
| `#subbed` |  Is the bot account subscribed to Twitch | `false` |
| `options` |  initialization options (See: [options](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Options)) | `{}` |
| `displayName` |  Properly capitalized bot username (falls back to default if empty) | `""` |
| `channel` |  Twitch channel String | `""` |
| `client` |  the Twitch chat client | `null` |
| `version` |  the current version of the package | `VERSION` |
| `instanceVersion` |  a fallback value for implementation version String | `DEFAULT_INSTANCE_VERSION` |
| Debug |
| `forceDebug` |  Boolean | `false` |
| `debugList` |  Array of internal modules to force into debug mode | `[]` |
| Credentials |
| `username` |  bot username (lowercase) | `null` |
| `#oauth` |  OAuth String | `null` |
| Sub Check |
| `#subChecks` |  How many times to try the initial sub check | `1` |
| `#subCheckWait` |  If the sub check fails, how long to wait before trying, again? | `SUB_CHECK_DEFAULT_RETRY_DELAY` |
| Events |
| `#eventList` |  Array - all events | `[]` |
| `#eventHandlers` |  Array - all event handlers | `{}` |
| `#firedEvents` |  Array - all fired events | `[]` |
| `#singularEvents` |  Array - all events the happen only once | `[]` |
| `#boundClientConnectEvent` |  bound event stored to allow removal of event listener | `this.onClientConnect.bind(this)` |
| `#boundSubCheckEvent` |  bound event stored to allow removal of event listener | `this.subCheck.bind(this)` |
| `#boundChatEvent` |  bound event stored to allow removal of event listener | `this.onChat.bind(this)` |
| Globals |
| `#globals` |  Object - all globals | `{}` |
| `#globalKeys` |  Array - keys of all globals | `[]` |
| Modules |
| `#internalModuleKeys` |  keys of all internal modules | `[]` |
| `messaging` |  internal module | `null` |
| `blockedList` |  internal module | `null` |
| `permissions` |  internal module | `null` |
| `commandCenter` |  internal module | `null` |
| `timer` |  internal module | `null` |
| `dictionary` |  internal module | `null` |
| `userTracker` |  internal module | `null` |
| `docs` |  internal module | `null` |
| Database |
| `db` |  Database Object | `null` |
| `streamId` |  Number indicating stream db index | `null` |
| `streamData` |  Object containing stream data | `null` |
| Currency System |
| `currency` |  Class currency system | `null` |
| `hasCurrencySystem` |  Boolean | `false` |