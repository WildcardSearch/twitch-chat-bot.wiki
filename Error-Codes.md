This is an automatically generated list of all existing internal error codes.

| **Constant/Category** | **Description** | **Value** |
| :--- | :--- | ---: |
| **Credentials** |
| ERROR_INVALID_CREDENTIALS | invalid or missing credentials | `201001` |
| ERROR_CONSTRUCTOR_NO_BOT_CREDENTIALS | no credentials passed | `201002` |
| ERROR_CONSTRUCTOR_NO_USERNAME | no username passed | `201003` |
| ERROR_CONSTRUCTOR_NO_OAUTH | no OAuth passed | `201004` |
| ERROR_CONSTRUCTOR_NO_CHANNELS | no channels passed | `201005` |
| **Events** |
| ERROR_EVENT_ON_BAD_HANDLER | bad handler passed to .on() | `401001` |
| ERROR_EVENT_REGISTER_BAD_INFO | bad info passed to .registerEvent() | `401002` |
| **Modules** |
| ERROR_MODULE_INVALID_CONSTRUCTOR | Passed invalid module (not instance of TwitchChatBotModule) | `501001` |
| ERROR_MODULE_CURRENCY_REQUIREMENT_FAILED | module cannot load because it requires the currency system, which is not available | `501002` |
| **External Modules** |
| ERROR_EXTERNAL_MODULE_INVALID | Module Invalid | `601001` |
| **Internal Modules** |
| ERROR_INTERNAL_MODULE_INVALID | Module Invalid | `701001` |
| ERROR_INTERNAL_MODULE_NO_KEY | missing key | `701002` |
| ERROR_INTERNAL_MODULE_KEY_LENGTH_BELOW_MINIMUM | key too short (minimum = 3 characters) | `701003` |
| ERROR_INTERNAL_MODULE_KEY_INVALID | invalid key | `701004` |
| ERROR_INTERNAL_MODULE_DUPLICATE_KEY | duplicate key | `701005` |
| **Database** |
| ERROR_DB_INVALID | Invalid Database Module | `801001` |
| ERROR_DB_MYSQL_CONNECT_FAIL | Couldn't connect to MySQL | `801002` |
| ERROR_DB_MYSQL_INSTALL_TABLE_FAIL | Installation - couldn't install table | `801003` |
| ERROR_DB_MYSQL_READ_DATA_FAIL | Access - couldn't read from database | `801004` |
| ERROR_DB_MYSQL_INSERT_DATA_FAIL | Access - Couldn't insert stream record | `801005` |
| ERROR_DB_MYSQL_READ_ID_FAIL | Access - failed to obtain insert ID | `801006` |
| ERROR_DB_MYSQL_READ_TABLES_FAIL | Installation - failed to obtain a list of database tables | `801007` |
| ERROR_DB_MYSQL_STORE_TABLES_FAIL | Access - failed to store table list | `801008` |
| ERROR_DB_MYSQL_STORE_FIELDS_FAIL | Access - failed to store field list | `801009` |
| ERROR_DB_MYSQL_READ_FIELDS_FAIL | Access - failed to read stored field list | `801010` |
| ERROR_DB_MYSQL_INSTALL_FIELD_FAIL | Installation - failed to install field | `801011` |
| **Command Center** |
| ERROR_COMMAND_CENTER_PARSE_COMMAND_USERTRACKER_MISSING | failed to parse command; userTracker module is not loaded | `1301001` |
