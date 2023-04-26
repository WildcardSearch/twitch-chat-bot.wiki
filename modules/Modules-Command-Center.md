The `commandCenter` internal module serves to store, sort, permit, and parse commands, as well as providing an interface that allows extension.

# Globals

| Name | Type | Description |
| :--- | :---: | :--- |
| commands | Object | all commands and their properties |
| commandList | Array | all command names |

# Add Command Method

`addCommand` - deploy a new chat command

## Expected Argument

`command` - Object

_an asterisk (*) indicates a required command property_

| Name | Type | Description |
| :--- | :---: | :--- |
| `permissionLevel` | Number | one of an existing set of permission levels as defined in `Permissions_TwitchChatBotModule` |
| `disabled` | Boolean | disable command if true |
| *`key` | String | the command name |
| `description` | String | short description |
| `aliases` | Array | all commands names in array are replaced by `key` on parse |
| `shortcuts` | Array | array of Objects containing keys and expansions to be done on parse |
| `inputRequired` | Boolean | if true, lack of input will result in command abort and error message display |
| `inputErrorMessage` | String | message to display on error - if blank will use generic error message |
| `textOutput` | String | If present, parser is ignored and value is output to chat |
| `parser` | Function | parser callback handles command and receives [info as an argument Object](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Command-Parser-Arguments) |

_NOTE: either the `textOutput` or `parser` properties must be set for the command to perform any work_

## Examples

### Text Output

To simply output text, just pass a key and description and the text to output.

```javascript
function ready()
{
	this.commandCenter.addCommand({
		key: "say",
		description: "output custom text",
		textOutput: "Say something!",
	});
}
```

### Function Parser

If you require some processing for your command, you can use a callback.

```javascript
function ready()
{
	this.commandCenter.addCommand({
		key: "say",
		description: "say whatever the user types in",
		parser: (options) => {
			let message = "";

			if (options.msgPieces.length > 1 &&
				typeof options.msgPieces[1] === "string" &&
				options.msgPieces[1].length > 0) {
				options.msgPieces.shift();
				message = options.msgPieces.join(" ");
			}

			this.sendMessage(message);
		},
	});
}
```

### Input Required

In the previous example, input checking was done in our parser. However, if we use `inputRequired: true` we don't need to check (although it is a good idea, anyway.)

```javascript
function ready()
{
	this.commandCenter.addCommand({
		key: "say",
		description: "say whatever the user types in",
		inputRequired: true,
		parser: (options) => {
			let message = "";

			options.msgPieces.shift();
			message = options.msgPieces.join(" ");

			this.sendMessage(message);
		},
	});
}
```

#### Input Required Error Message

If the `inputErrorMessage` property is not supplied, a default message will be sent. A proper error message would include usage of the command, as well.

`inputErrorMessage: "Usage: !say {text} eg. !say hi`

### Command Aliases

Back to the first `textOutput` command, we can add aliases, so that we can use the command through the original `!say` command or any of the aliases: `!speak`, `!talk`, or `!noise`.

```javascript
function ready()
{
	this.commandCenter.addCommand({
		key: "say",
		description: "output custom text",
		aliases: [ "speak", "talk", "noise" ],
		textOutput: "Say something!",
	});
}
```

### Command Shortcuts

Sometimes you want to provide a quicker route to a lengthy command that gets used often. With shortcuts, it is easy to do just that. In an earlier example, we use the `!say` example to output the arguments typed in after the command. We could have the bot say a particular phrase with a new shortcut labeled `!sayhi` and provide a custom message when that shortcut is used.

```javascript
function ready()
{
	this.commandCenter.addCommand({
		key: "say",
		description: "say whatever the user types in",
		inputRequired: true,
		parser: (options) => {
			let message = "";

			options.msgPieces.shift();
			message = options.msgPieces.join(" ");

			this.sendMessage(message);
		},
		shortcuts: [
			{
				key: "sayhi",
				fullCommand: "say Well, hi there!",
			}, {
				key: "saybye",
				fullCommand: "say Well, bye then!",
			},
		],
	});
}
```

## See Also

[Parser Arguments Reference](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Modules-Command-Center-Command-Parser-Arguments)
