* # LoggerConfig
Run the following command in engine console:
```lua
lua_run print(util.TableToJSON({
  name = "testlogger",
  eventname = "PlayerDeath",
  uid = "testuid",
  loggercontext = "testcontext",
  level = "ERROR",
  appender = "ConsoleAppender",
  layout = "PatternLayout",
  logmsg = "Player Died!"
}, true))
```
It will generate a string which you can put into LoggerConfig JSON Wizard like this:
```json
{
	"eventname": "PlayerDeath",
	"layout": "PatternLayout",
	"uid": "testuid",
	"logmsg": "Player Died!",
	"loggercontext": "testcontext",
	"appender": "ConsoleAppender",
	"name": "testlogger",
	"level": "ERROR"
}
```