Commands must be added ***after*** the `commandCenter` module has been initialized.

When added in a `TwitchChatBotModule`, the module's `init` method is not called until after the internal modules (including `commandCenter`) have responded to the `initialized` event.

When commands are added through attaching an event handler, outside of a `TwitchChatBotModule`, they must be added ***after*** the `ready` event has been fired because that is the only way to ensure that the `commandCenter` internal module is initialized and ready to accept new commands.

# Using An Event

You can add a command by  attaching a handler to the `ready` event and accessing `addCommand()` via `this.commandCenter`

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

# Via A Custom Module

You can add a command by invoking `addCommand()` through the module property `this.commandCenter` in the `init` method of your module.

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

# See Also

## [commandCenter.addCommand()](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Modules-Command-Center#add-command-method)
## [Command Options](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Command-Center#expected-argument)
