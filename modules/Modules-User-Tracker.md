The `userTracker` internal module tracks user activity; categorizes users by those metrics; and provides access to that data.

# Globals

*none*

# Methods

## `getChatters`

retrive a list of all chatters, active or not

### Expected Argument

*none*

### Return

`Array`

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
		let chatterList = this.userTracker.getAllChatters();
	}
}
```

## `getActiveChatters`

retrive a list of all the active chatters

### Expected Argument

*none*

### Return

`Array` - all active chatters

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
		let activeChatters = this.userTracker.getActiveChatters();
	}
}
```

## `getInactiveChatters`

retrive a list of all the inactive chatters

### Expected Argument

*none*

### Return

`Array` - all inactive chatters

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
		let activeChatters = this.userTracker.getInactiveChatters();
	}
}
```

## `getRandomChatter`

get a single, random chatter, pulled from a list of all chatters, active or not

### Expected Argument

`exclude` - an `Array` of username `Strings` to exclude from the random drawing

### Return

`String` - username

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
		let chatter = this.userTracker.getRandomChatter();
	}
}
```

## `getRandomActiveChatter`

get a single, random chatter, pulled from a list of active chatters

### Expected Argument

`exclude` - an `Array` of username `Strings` to exclude from the random drawing

### Return

`String` - username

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
		let activeChatter = this.userTracker.getRandomActiveChatter();
	}
}
```

## `getRandomInactiveChatter`

get a single, random chatter, pulled from a list of inactive chatters

### Expected Argument

`exclude` - an `Array` of username `Strings` to exclude from the random drawing

### Return

`String` - username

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
		let inactiveChatter = this.userTracker.getRandomInactiveChatter();
	}
}
```

## `getChatterCount`

get a count of all chatters, inactive or not

### Expected Argument

*none*

### Return

`Number` - chatter count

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
		let chatterCount = this.userTracker.getChatterCount();
	}
}
```

## `getActiveChatterCount`

get a count of all active chatters

### Expected Argument

*none*

### Return

`Number` - active chatter count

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
		let activeChatterCount = this.userTracker.getChatterCount();
	}
}
```

## `getInactiveChatterCount`

get a count of all inactive chatters

### Expected Argument

*none*

### Return

`Number` - inactive chatter count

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
		let inactiveChatterCount = this.userTracker.getInactiveChatterCount();
	}
}
```

## `isActive`

determine if a user is active

### Expected Argument

`user` - a `String` username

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
		if (this.userTracker.isActive("username)) {
			// do awesome stuff, here
		}
	}
}
```

