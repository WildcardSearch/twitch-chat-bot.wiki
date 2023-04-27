The `timer` internal module is primarily intended to track the time that the stream will go live. As this implies, you must set a time for the stream to go live for this module to do anything productive.

You may set the stream to go live:
- in `x` minutes from starting the bot up
- at the top of the hour (eg. realTime = 5:30; output = 6:00)
- at the bottom of the hour (eg. realTime = 6:05; output = 6:15)
- at the next quarter hour (eg. realtime = 6:00; output = 6:15)

# Globals

*none*

# Methods

## `isLive`

reports if the stream is live or not

### Expected Argument

*none*

### Return

`Boolean`

### Example

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");

class My_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "my_module";

	init()
	{
		if (this.timer.isLive() === true) {
			// do all of the cool stuff
		}
	}
}
```

## `getLiveTime`

reports the live timestamp

### Expected Argument

*none*

### Return

`Number` - the live timestamp (in milliseconds)

### Example

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");

class My_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "my_module";

	init()
	{
		let liveTimestamp = this.timer.getLiveTime();

		// quantum physics, here
	}
}
```