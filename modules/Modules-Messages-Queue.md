The `messaging` internal module provides services to send messages to Twitch chat.

# Globals

*none*

# Methods

## `queueMessage`

add a message to the queue

### Expected Argument

`text` - a `String` containing the text of the message
`options` - an `Object` containing the options for the message

| Message Options |
| Key | Description | Default |
| :--- | :--- | :---: |
| action | send as \``/me ${text}`\` | `false` |
| skipQueue | don't respect chat cooldown | false |
| onSend | callback `Function` | `()=>{}` |
| announcement | send as \``/announce ${text}`\` | `false` |
| announcementColor | send as \``/announce${color} ${text}`\` | `false` |

### Return

`void`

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
		// outputs "Hello!" in Twitch chat
		this.messaging.queueMessage("Hello!");

		// does the same thing using a built-in shortcut
		this.bot.sendMessage("Hello!");

		// outputs "Hello!" in Twitch chat, skipping all missages ahead of it in the queue, if any
		this.bot.sendMessage("Hello!", {
			skipQueue: true,
		});
	}
}
```