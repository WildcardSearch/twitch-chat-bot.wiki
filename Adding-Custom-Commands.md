Commands can be added in two ways:

1. By attaching a handler to the `ready` event and accessing `addCommand()` via `this.commandCenter`

```javascript
const {
	TwitchChatBot,
} = require("twitch-chat-bot");

function main()
{
	let myBot = new TwitchChatBot({
		...
	});

	myBot.on("ready", ready);
}

function ready()
{
	this.commandCenter.addCommand({
		key: "command_name",
		description: "command description",
		parser: (options) => {
			this.sendMessage("Do something.");
		},
	});
}

main();
```

2. By invoking `addCommand()` through the module property `this.commandCenter` in the `init` method of your module.

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");


class ModuleName_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "module_key";

	init()
	{
		this.commandCenter.addCommand({
			key: "command_name",
			description: "command description",
			parser: (options) => {
				this.sendMessage("Do something.");
			},
		});
	}
}
```

## See Also
### [commandCenter.addCommand()](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Command-Center#add-command-method)
### [Command Options](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Command-Center#expected-argument)
