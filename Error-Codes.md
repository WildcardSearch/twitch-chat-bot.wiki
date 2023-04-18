This is an automatically generated list of all existing internal error codes.

| **Constant/Category** | **Description** | **Value** |
| :--- | :--- | ---: |
| **General** |
| `ERROR_INVALID_CREDENTIALS` | *General: Invalid or missing credentials.* | `1000` |
| **Constructor** |
| `ERROR_CONSTRUCTOR_NO_BOT_CREDENTIALS` | *Constructor: no options passed* | `2000` |
| `ERROR_CONSTRUCTOR_NO_USERNAME` | *Constructor: no username passed* | `2001` |
| `ERROR_CONSTRUCTOR_NO_OAUTH` | *Constructor: no OAuth passed* | `2002` |
| `ERROR_CONSTRUCTOR_NO_CHANNELS` | *Constructor: no channels passed* | `2003` |
| **Event Error** |
| `ERROR_EVENT_ON_BAD_INFO` | *Event Error: bad info passed to bob.on()* | `3000` |
| `ERROR_EVENT_ON_BAD_HANDLER` | *Event Error: bad handler passed to bob.on()* | `3001` |
| `ERROR_EVENT_ON_INVALID_EVENT` | *Event Error: invalid event passed to bob.on()* | `3002` |
| `ERROR_EVENT_REGISTER_BAD_INFO` | *Event Error: bad info passed to bob.registerEvent()* | `4000` |
| `ERROR_EVENT_REGISTER_DUPLICATE` | *Event Error: duplicate event sent to bob.registerEvent()* | `4001` |
| `ERROR_EVENT_OFF_BAD_INFO` | *Event Error: bad info passed to bob.off()* | `5000` |
| `ERROR_EVENT_OFF_INVALID_EVENT` | *Event Error: bad event passed to bob.off()* | `5001` |
| `ERROR_EVENT_OFF_BAD_HANDLER` | *Event Error: bad handler passed to bob.off()* | `5002` |
| `ERROR_EVENT_FIRE_BAD_INFO` | *Event Error: bad info passed to bob.fireEvent()* | `6000` |
| `ERROR_EVENT_FIRE_INVALID_EVENT` | *Event Error: invalid event passed to bob.fireEvent()* | `6001` |
| **Modules** |
| `ERROR_EXTERNAL_MODULE_INVALID` | *Modules: External: Module Invalid* | `7000` |
| `ERROR_INTERNAL_MODULE_NO_KEY` | *Modules: Internal: missing key* | `8000` |
| `ERROR_INTERNAL_MODULE_KEY_LENGTH_BELOW_MINIMUM` | *Modules: Internal: key too short (minimum = 3 characters)* | `8001` |
| `ERROR_INTERNAL_MODULE_KEY_INVALID` | *Modules: Internal: invalid key* | `8002` |
| `ERROR_INTERNAL_MODULE_DUPLICATE_KEY` | *Modules: Internal: duplicate key* | `8003` |
| **Database Error** |
| `ERROR_DB_INVALID` | *Database Error: Invalid Database Module* | `9000` |
| `ERROR_DB_MYSQL_CONNECT_FAIL` | *Database Error: Couldn't connect to MySQL* | `9001` |
| `ERROR_DB_MYSQL_INSTALL_TABLE_FAIL` | *Database Error: Installation - couldn't install table* | `9002` |
| `ERROR_DB_MYSQL_READ_DATA_FAIL` | *Database Error: Access - couldn't read from database* | `9003` |
| `ERROR_DB_MYSQL_INSERT_DATA_FAIL` | *Database Error: Access - Couldn't insert stream record* | `9004` |
| `ERROR_DB_MYSQL_READ_ID_FAIL` | *Database Error: Access - failed to obtain insert ID* | `9005` |
| `ERROR_DB_MYSQL_READ_TABLES_FAIL` | *Database Error: Installation - failed to obtain a list of database tables* | `9006` |
| `ERROR_DB_MYSQL_STORE_TABLES_FAIL` | *Database Error: Access - failed to store table list* | `9007` |
| `ERROR_DB_MYSQL_STORE_FIELDS_FAIL` | *Database Error: Access - failed to store field list* | `9008` |
| `ERROR_DB_MYSQL_READ_FIELDS_FAIL` | *Database Error: Access - failed to read stored field list* | `9009` |
| `ERROR_DB_MYSQL_INSTALL_FIELD_FAIL` | *Database Error: Installation - failed to install field* | `9010` |
| **Currency Error** |
| `ERROR_CURRENCY_NO_SYSTEM` | *Currency Error: No currency system exists to load or loading failed* | `10000` |
| `ERROR_CURRENCY_ADD_BAD_INFO_NO_USERNAME` | *Currency Error: Add Points - no username passed* | `10001` |
| `ERROR_CURRENCY_ADD_BAD_INFO_BAD_AMOUNT` | *Currency Error: Add Points - no amount passed* | `10002` |
| `ERROR_CURRENCY_SUBTRACT_BAD_INFO_NO_USERNAME` | *Currency Error: Subtract Points - no username passed* | `10003` |
| `ERROR_CURRENCY_SUBTRACT_BAD_INFO_BAD_AMOUNT` | *undefined* | `10004` |
| **Module Error** |
| `ERROR_MODULE_INVALID_CONSTRUCTOR` | *Module Error: Passed invalid module (not instance of TwitchChatBotModule)* | `11000` |
