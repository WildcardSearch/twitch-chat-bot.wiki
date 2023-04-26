The `dictionary` internal module provides a simple service to modules, allowing the implementation to store various synonymous/interchangeable terms/replies and retrieve them randomly.

# Globals

*none*

# Methods

## `add`

add an `Object` of `Array`s of String dialogue entries

### Expected Argument

`data` - an `Object` containing key/pair sets of keyed `Array`s of dialogue entries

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
		let myDictionary = {
			greetings: [
				"Hi!",
				"Hello, there.",
				"Yo what's up?",
			],
		};

		this.add(myDictionary);
	}
}
```

### Notes

Adding information for an existing key will overwrite the original values. If you want to merge new entries, use `.get("key", true)` to get all entries, add your entries and then store them with `.add(entries)`, assuming those keys were relevant.

## `get`

retrieve a single random entry from the named list

### Expected Arguments

`id` - String

The key of the `Array` of `String` dialogue entries

`all` - Boolean

Instead of retrieving a single random entry, this option will retrieve the entire list. Can be replicated by using `.getAll()` without the necessity of a second argument.

### Return

`String` - a dictionary dialogue entry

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
		// get a String element of the Array keyed as "greetings"
		let greeting = this.dictionary.get("greetings"); // "..."

		// get the entire Array keyed as "greetings"
		let greetingList = this.dictionary.get("greetings", true); // [...]

		// this does the same thing as the last example
		let greetingList = this.dictionary.getAll("greetings"); // [...]
	}
}
```

## `getAll`

Shortcut to `.get()` with second argument forced to `true`.

`this.dictionary.get("key", true) === this.dictionary.getAll("key")`
