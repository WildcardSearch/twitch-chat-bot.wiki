# Welcome

This wiki is a work-in-progress. The intent is to document all features of this package and to provide assistance in getting up and running with this bot framework.

# Getting Started

In order to start using this package as the framework for a custom bot, you will need to install `twitch-chat-bot` to your Node.js project with NPM and then, in your code you must create a new TwitchChatBot with your preferences.

If you haven't already done so, choose a folder for your project and use `npm init` to initialize your project package.

## Install twitch-chat-bot

Navigate to the folder where your project is located. Then use the following command to install `twictch-chat-bot` to your local package.

`npm i twitch-chat-bot` or

`npm install twitch-chat-bot`

NPM will install this package into your local project and you'll be ready to reference it in code.

## Create a new chat bot

Navigate to your entry point (usually `index.js`) and include and customize the following code. You will need the credentials of your bot; to have acquired an OAuth key; and supply the name of the Twitch channel to join, at minimum.

The bot emits events that correspond to the internal state of the bot core. When the bot has been initialized, an event will fire that allows the implementation to register any external modules in use in the project. When the bot is fully ready to operate, another event will fire to allow implementation code to react.

In this example, we are simply sending a message once the bot is fully loaded and ready for use.

```javascript
const {
	TwitchChatBot,
} = require("twitch-chat-bot");

function main()
{
	let myBot = new TwitchChatBot({
		credentials: {
			username: "bot_username",
			oauth: "oauth_string",
			channel: "twitch_channel",
		},
	});

	myBot.on("ready", ready);
}

function ready()
{
	this.sendMessage("is online", { action: true });
}

main();
```

# Customization

[Initialization Options](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Initialization-Options)

[Adding Custom Commands](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Adding-Custom-Commands)

[Creating Custom Modules](https://github.com/WildcardSearch/twitch-chat-bot/wiki/Creating-Modules)

# API References

## [TwitchChatBot](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-TwitchChatBot)
## [TwitchChatBotModule](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-TwitchChatBotModule)
## [Error Codes](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Error-Codes)
## [Warning Codes](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Warning-Codes)
## [Event Priorities](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Event-Priorities)
## [Moderation](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Moderation)
## [Time](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Time)
## [Functions](https://github.com/WildcardSearch/twitch-chat-bot/wiki/API-Reference-Functions)