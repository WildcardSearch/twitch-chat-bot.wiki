# Description

`TwitchChatBot` is the base upon which we can build a customized bot to behave as we prefer. This is a list of components of the core class that are available to the implementation.

# Properties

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
| `#subChecks` |  How many times to try the initial sub check | `10` |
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

# Methods

This is a list of all of the available methods to the implementation. Internal methods that are not intended for use externally, are not included because they may become private methods before stable release and should not be relied upon.

## Events

Several default events are available in the core, such as `chat` and `connect` that allow the implementation to customize behavior and add new functionality to the bot. Attach a listener to an event and execute code that makes you shine. Easy-peasy.

### `TwitchChatBot.on`

Use the `on` method to attach listeners to events:

```javascript
this.bot.on("event", myFunction);
```

### `TwitchChatBot.off`

To remove the listener, use `off`:

```javascript
this.bot.off("event", myFunction);
```

NOTE: If you have altered the bindings of your function, and you plan to use the `off` method, you will need to retain a copy of the bound function and use it in the bot's `on` and `off` methods. This is intended and emulates the behavior of `Node.Events.EventEmitter`

An example inside a custom Module:
```javascript
...
this.boundChatHandler = this.chatHandler.bind(this);

this.bot.on("chat", this.boundChatHandler);
...
this.bot.off("chat", this.boundChatHandler);
...
```

### `TwitchChatBot.registerEvent`

It is easy to create new events that will be shared, project-wide. Other code can attach a listener and react to your custom events.

```javascript
this.bot.registerEvent("myevent");
```

If your event can only happen once, declare it as `onetimeonly`:

```javascript
this.bot.registerEvent("myevent", true);
```

Once the event has been registered, code from any module can react to this event.

NOTE: Priority is flat for external module loading, unless you specify priority in `TwitchChatBot.registerModule`. So, if you have code or modules that will depend on your event, then you must prioritize the event creation either through logical sequence or passing a priority value to `TwitchChatBot.registerModule` to ensure that the event is created before your other modules attempt to register listeners for the custom event.

### `TwitchChatBot.fireEvent`

Once you have registered your custom event, you will need to detect when conditions are met and then use `TwitchBotModule.fireEvent` to allow any listeners to handle the event.

```javascript
this.bot.fireEvent("myevent");
```

NOTE: The `fireEvent` method accepts a second argument, so that the firing code can pass an arguments Object or an Array of arguments to pass to the event handlers. Use `fireEvent("myevent", [ 1, 2 ,3 ] )` to send those values to every handler on the list.

## Getters

To provide access to a few private properties of `TwitchChatBot`, getter functions are provided to grab the current value.

### `TwitchChatBot.isValid`

returns `this.#valid`

### `TwitchChatBot.isConnected`

returns `this.#connected`

### `TwitchChatBot.isSubbed`

returns `this.#subbed`

## Logging & Errors

In order to allow the implementation to control the volume of logging and error reporting, an internal logger is included that respects the options set by the implementation.

### `TwitchChatBot.log`

To log information, just pass as many arguments as you like to `TwitchChatBot.log`

```javascript
this.bot.log(info, data, stuff, ...);
```

### `TwitchChatBot.error`

Error handling is currently only done, internally, using a stored list of codes. In future versions, the implementation will be able to introduce new error codes with corresponding messages and maps.
