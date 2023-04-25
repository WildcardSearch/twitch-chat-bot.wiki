This is an automatically generated list of all existing internal warning codes.

| **Constant/Category** | **Description** | **Value** |
| :--- | :--- | ---: |
| Events |
| ERROR_EVENT_REGISTER_DUPLICATE | duplicate event sent to .registerEvent() | `400001` |
| ERROR_EVENT_ON_BAD_INFO | bad info passed to .on() | `400002` |
| ERROR_EVENT_ON_INVALID_EVENT | invalid event passed to .on() | `400003` |
| ERROR_EVENT_OFF_BAD_INFO | bad info passed to .off() | `400004` |
| ERROR_EVENT_OFF_INVALID_EVENT | bad event passed to .off() | `400005` |
| ERROR_EVENT_OFF_BAD_HANDLER | bad handler passed to .off() | `400006` |
| ERROR_EVENT_FIRE_BAD_INFO | bad info passed to .fireEvent() | `400007` |
| ERROR_EVENT_FIRE_BAD_HANDLER | non-function passed to .fireEvent() | `400008` |
| ERROR_EVENT_FIRE_INVALID_EVENT | invalid event passed to .fireEvent() | `400009` |
| Globals |
| ERROR_GLOBALS_REGISTER_INVALID_INFO | invalid info passed to .registerGlobal() | `900001` |
| ERROR_GLOBALS_REGISTER_INVALID_KEY | invalid key passed to .registerGlobal() | `900002` |
| ERROR_GLOBALS_REGISTER_INVALID_HANDLER | invalid handler passed to .registerGlobal() | `900003` |
| ERROR_GLOBALS_REGISTER_DUPLICATE | duplicate global passed to .registerGlobal() | `900004` |
| ERROR_GLOBALS_GET_INVALID_KEY | invalid key passed to .getGlobal() | `900005` |
| ERROR_GLOBALS_GET_UNKNOWN_KEY | invalid key passed to .getGlobal() | `900006` |
| Currency System |
| ERROR_CURRENCY_NO_SYSTEM | No currency system exists to load or loading failed | `1000001` |
| ERROR_CURRENCY_ADD_BAD_INFO_NO_USERNAME | Add Points - no username passed | `1000002` |
| ERROR_CURRENCY_ADD_BAD_INFO_BAD_AMOUNT | Add Points - no amount passed | `1000003` |
| ERROR_CURRENCY_SUBTRACT_BAD_INFO_NO_USERNAME | Subtract Points - no username passed | `1000004` |
| ERROR_CURRENCY_SUBTRACT_BAD_INFO_BAD_AMOUNT | Invalid value passed to currency system .add() | `1000005` |
| Block List |
| ERROR_BLOCK_LIST_ISBLOCKED_BAD_INFO_USERNAME | failed to do block check; missing/invalid username | `1100001` |
| Message Queue |
| ERROR_MESSAGE_QUEUE_QUEUE_MESSAGE_EMPTY_MESSAGE | failed to queue message; empty message | `1200001` |
| ERROR_MESSAGE_QUEUE_SEND_NEXT_EMPTY_MESSAGE | failed to send message; empty message from queue | `1200002` |
| ERROR_TIMER_SET_LIVE_TS_BAD_INFO | failed to queue message; setLiveTimeStampFromParams received bad info | `1200003` |
| Command Center |
| ERROR_COMMAND_CENTER_ADD_COMMAND_BAD_INFO | failed to add command; unsuitable info | `1300001` |
| ERROR_COMMAND_CENTER_ADD_COMMAND_DUPLICATE_COMMAND | failed to add command; duplicate key | `1300002` |
| ERROR_COMMAND_CENTER_ADD_COMMAND_DUPLICATE_COMMAND_ALIAS | failed to add alias; duplicate key | `1300003` |
| ERROR_COMMAND_CENTER_ADD_COMMAND_DUPLICATE_COMMAND_SHORTCUT | failed to add shortcut; duplicate key | `1300004` |
| ERROR_COMMAND_CENTER_PARSE_COMMAND_BAD_INFO | failed to parse command; bad/missing info | `1300005` |
| ERROR_COMMAND_CENTER_PARSE_COMMAND_BLANK_MESSAGE | failed to parse command; received blank message | `1300006` |
| ERROR_PERMISSIONS_CHECK_PERMISSIONS_NO_DATA | failed to check user permissions; invalid command object received | `1300007` |
| Dictionary |
| ERROR_DICTIONARY_ADD_ENTRIES_BAD_INFO | failed to add dictionary entries; unsuitable info | `1500001` |
