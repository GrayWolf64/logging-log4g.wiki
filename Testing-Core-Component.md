* # LoggerConfig
Run the following command in engine console:
```lua
lua_run print(util.TableToJSON({
  name = "testlogger",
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
	"layout": "PatternLayout",
	"logmsg": "Player Died!",
	"loggercontext": "testcontext",
	"appender": "ConsoleAppender",
	"name": "testlogger",
	"level": "ERROR"
}
```

* # Appenders and Layouts
```lua
ConsoleAppender = ConsoleAppender:New("ConsoleAppender", include("log4g/core/appender/ConsoleAppender.lua"))
PatternLayout = PatternLayout:New("PatternLayout", include("log4g/core/layout/PatternLayout.lua"))
```