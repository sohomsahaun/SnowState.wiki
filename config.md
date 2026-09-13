# Configuration

Client configuration is defined in the `__SnowLogger_Config` script. Configuration values are compile-time macros.

## Available settings

| Setting | Default | Description |
| --- | --- | --- |
| `SNOW_LOGGER_PORT` | `9124` | Local TCP port used to connect to the SnowLogger IDE plugin. The client connects to SnowLogger through `127.0.0.1:<SNOW_LOGGER_PORT>`.<br/>The client port must match the listener port configured under **Preferences > SnowLogger** in the GameMaker IDE. |
| `SNOW_LOGGER_STACKTRACE_MAX_DEPTH` | `32` | Maximum number of stack frames captured for each log.<br />Set to 0 to disable capturing stacktrace. |
| `SNOW_LOGGER_INHERITED_NAME_DELIMITER` | `"."` | Separator used when creating a logger from another named logger. |