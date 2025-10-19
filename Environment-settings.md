This page documents all the settings that can be set by the host of the bot through environment variables.

| **Setting**        | **Type** | **Description**                                                                                                                                 | **Required?** |
|--------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| BOT_TOKEN          | String   | Discord token for the bot                                                                                                                       | Yes           |
| MAIN_SERVER_ID     | Long     | ID of the main server for the bot. The main server will have access to host-only commands, and will be trusted by all other servers by default. | Yes           |
| MAIN_ERROR_CHANNEL | Long     | ID of the channel where detailed error logs will be posted to.                                                                                  | No            |
| DB_HOST            | String   | Database host address.                                                                                                                          | Yes           |
| DB_PORT            | String   | Database port.                                                                                                                                  | Yes           |
| DB_USER            | String   | Database username.                                                                                                                              | Yes           |
| DB_PASSWORD        | String   | Database password.                                                                                                                              | Yes           |
| DB_DATABASE        | String   | Database name.                                                                                                                                  | Yes           |
| LOG_LEVEL          | Level    | Minimum log level to log to the console while the bot runs. Possible levels are OFF, ERROR, WARN, INFO, DEBUG, TRACE, and ALL. Defaults to INFO. | No            |
| COMMAND_TEST_MODE  | Bool     | Used for debugging. If enabled, slash commands will only be registered for the main server.                                                     | No            |