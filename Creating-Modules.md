Modules allow you to encapsulate new functionality into its own file/files/folder. Modules are also provided with all of the internal modules as properties assigned to the internal module's key value.

# Example Modules

A simple module example:

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");

class My_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "my_module";

	init()
	{
		// module initialization, here
	}
}
```

# Installation

Modules can install database columns to track data during the stream and/or define new errors:

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");

class My_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "my_module";

	install()
	{
		this.db.registerField([{
			key: "my_column1",
			type: "number",
		}, {
			key: "my_column2",
			type: "json_a",
		}]);

		// categories
		this.errorHandler.registerCategories([{
			key: "my-category-key",
			title: "My Category Title",
		}]);

		// warnings
		this.errorHandler.registerWarnings([{
			key: "WARNING_KEY_IN_CONSTANT_CASE_AND_STYLE",
			message: "warning message to log",
			category: "my-category-key",
		}]);

		// errors
		this.errorHandler.registerCodes([{
			key: "ERROR_KEY_IN_CONSTANT_CASE_AND_STYLE",
			message: "error message to log",
			category: "my-category-key",
		}]);
	}

	init()
	{
		// module initialization, here
	}
}
```

## Database Column Types

Database columns can be one of several predefined types:

| Type | Definition |
| :--- | :--- |
| `boolean` | binary |
| `number` | numeric |
| `id` | numeric |
| `json` | text from `JSON.stringify(Object)` |
| `json_a` | text from `JSON.stringify(Array)` |

## Event Listeners

Modules can attach handlers to events and react to them.

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");

class My_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "my_module";

	init()
	{
		this.bot.on("chat", this.onChat.bind(this));
	}

	onChat(channel, userstate, message, self)
	{
		// parse message here
	}
}
```

## Adding Globals

Modules can establish global variables that link to a provided getter function. Once added, globals will be available anywhere the bot is, by accessing `TwitchChatBot.getGlobal()`.

```javascript
const {
	TwitchChatBotModule,
} = require("twitch-chat-bot");

class My_TwitchChatBotModule extends TwitchChatBotModule
{
	id = "my_module";

	init()
	{
		// your internal variable
		this.myKey = "key";

		// register getter
		this.bot.registerGlobal({
			key: "my_key",
			get: this.getMyKey.bind(this),
		});
	}

	getMyKey()
	{
		// return the value
		return this.myKey;
	}
}
```

# Registering Modules

Modules should be registered any time after the `initialized` event has fired. While initializing later is possible, initializing earlier (for example, directly after creating the bot) will cause malfunctions in many cases.

```javascript
const {
	TwitchChatBot,
} = require("twitch-chat-bot");

const My_TwitchBotModule = require("./modules/my-module/my-module.js");

function main()
{
	let myBot = new TwitchChatBot({
		...
	});

	myBot.on("initialized", init);
}

function init()
{
	this.registerModule(My_TwitchBotModule);
}

main();
```

## Debug Mode

When you register a module, it is then put into a queue and sorted by priority. You can adjust the priority of your module by passing a priority to `TwitchChatBot.registerModule`

You may also choose to run your module in debug mode. You can do that by passing a third, `Boolean` argument to the `registerModule` method. When passed `true`, your module's `this.forceDebug` property will be set to true and can be reacted to.

```javascript
const {
	TwitchChatBot, eventPriority,
} = require("twitch-chat-bot");

const {
	EVENT_PRIORITY_DEFAULT, EVENT_PRIORITY_HIGH, EVENT_PRIORITY_EXTERNAL_MODULE_MAX,
} = eventPriority;

const My_TwitchBotModule = require("./modules/my-module/my-module.js");

function main()
{
	let myBot = new TwitchChatBot({
		...
	});

	myBot.on("initialized", init);
}

function init()
{
	this.registerModule(
		My_TwitchBotModule,			// your module
		true,					// debug?
		EVENT_PRIORITY_EXTERNAL_MODULE_MAX	// priority
	);
}

main();
```