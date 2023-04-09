the `commandCenter` internal module serves to store, sort, permit, and parse commands, as well as providing an interface that allows extension.

# Initialization Options

_none_

# Globals

| Name | Type | Description |
| :--- | :---: | :--- |
| commands | Object | all commands and their properties |
| commandList | Array | all command names |

# Properties

_none_

# Methods

## Add Command

`addCommand` - deploy a new chat command

### Expected Argument

`command` - Object

#### Properties

_an asterisk (*) indicates a required command property_

| Name | Type | Description |
| :--- | :---: | :--- |
| `permissionLevel` | Number | one of an existing set of permission levels as defined in `Permissions_TwitchChatBotModule` |
| `disabled` | Boolean | disable command if true |
| *`key` | String | the command name |
| `description` | String | short description |
| `aliases` | Array | all commands names in array are replaced by `key` on parse |
| `shortcuts` | Array | array of Objects containing keys and expansions to be done on parse |
| `parser` | Function | parser callback handles command and receives info as argument Object |
| `inputRequired` | Boolean | if true, lack of input will result in command abort and error message display |
| `inputErrorMessage` | String | message to display on error - if blank will use generic error message |
| `textOutput` | String | If present, parser is ignored and value is output to chat |

_NOTE: either the `textOutput` or `parser` properties must be set for the command to perform any work_
