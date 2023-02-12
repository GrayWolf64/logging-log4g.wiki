* # LoggerConfig BuildDefault
```lua
local STARTING, STARTED = Log4g.Core.LifeCycle.State.STARTING, Log4g.Core.LifeCycle.State.STARTED

--- Start the default building procedure for the LoggerConfig.
-- It will first set the LoggerConfig's LifeCycle to STARTING.
-- Then a Logger based on the LoggerConfig will be registered.
-- At last the registered Logger's LoggerConfig's state will be set to STARTED, and the procedure has completed.
-- If the LoggerConfig is already started, it will simply return end.
-- `Log4g_PreLoggerConfigBuild` will be called first after the check.
-- `Log4g_PostLoggerConfigBuild` will be called after the build.
function LoggerConfig:BuildDefault()
    if IsStarted(self) then return end
    hook.Run("Log4g_PreLoggerConfigBuild", self.name)
    SetState(self, STARTING)
    local logger = GetLogger(self)
    AddLoggerLookupItem(self.name, self.loggercontext, self.file)

    function logger.loggerconfig:BuildDefault()
        return
    end

    self:Remove()
    SetState(logger.loggerconfig, STARTED)
    hook.Run("Log4g_PostLoggerConfigBuild")
end

local GetAllLoggers = Log4g.Core.Logger.GetAll
local StartedLoggerConfigSaveFile = "log4g/server/saverestore_loggerconfig_started.json"

--- Save all the built LoggerConfigs' names and associated LoggerContexts' names into a JSON file.
-- @lfunction SaveBuiltLoggerConfig
local function SaveBuiltLoggerConfig()
    local Loggers = GetAllLoggers()
    if table.IsEmpty(Loggers) then return end
    local result = {}

    for k, v in pairs(Loggers) do
        table.insert(result, {
            name = k,
            loggercontext = v.loggercontext
        })
    end

    file.Write(StartedLoggerConfigSaveFile, util.TableToJSON(result, true))
end

--- Rebuild all the LoggerConfigs that were previously built.
-- First re-register them according to the JSON file then perform BuildDefault method.
-- @lfunction RebuildLoggerConfig
local function RebuildLoggerConfig()
    if not file.Exists(StartedLoggerConfigSaveFile, "DATA") then return end
    local tbl = util.JSONToTable(file.Read(StartedLoggerConfigSaveFile, "DATA"))

    for _, v in pairs(tbl) do
        local save = "log4g/server/loggercontext/" .. v.loggercontext .. "/loggerconfig/" .. v.name .. ".json"
        if not file.Exists(save, "DATA") then return end
        RegisterLoggerConfig(util.JSONToTable(file.Read(save, "DATA")))
        GetAllLoggerConfigs()[v.name]:BuildDefault()
    end

    file.Delete(StartedLoggerConfigSaveFile)
end
```

* # File Related Funcs
```lua
--- Recursively delete a folder's content and eventually delete the folder itself.
-- @param folder The folder to delete which doesn't end with "/"
-- @param path File search path
Log4g.Util.DeleteFolderRecursive = function(folder, path)
	if not file.Exists(folder, path) then
		return
	end
	local files, folders = file.Find(folder .. "/*", path)

	if istable(files) and not table.IsEmpty(files) then
		for _, v in pairs(files) do
			file.Delete(folder .. "/" .. v)
		end
	end

	if istable(folders) and not table.IsEmpty(folders) then
		local DeleteFolderRecursive = Log4g.Util.DeleteFolderRecursive

		for _, j in pairs(folders) do
			DeleteFolderRecursive(folder .. "/" .. j, path)
			file.Delete(folder .. "/" .. j)
		end
	end

	file.Delete(folder)
end
```

* # LoggerConfig Based on Game events
In `LoggerConfig:Initialize()`
``` lua
	self.eventname = tbl.eventname
	self.uid = tbl.uid
        self.loggercontext = tbl.loggercontext
	self.level = tbl.level
	self.appender = tbl.appender
	self.layout = tbl.layout
	self.logmsg = tbl.logmsg
```

* # LoggerConfig JSON Wizard
```lua
	SubMenuB:AddOption("LoggerConfig JSON Wizard", function()
		local Window = CreateDFrame(400, 300, "New LoggerConfig", "icon16/application_lightning.png", Frame)
		local Entry = vgui.Create("DTextEntry", Window)
		Entry:SetMultiline(true)
		Entry:Dock(FILL)
		local ButtonA = CreateDButton(Window, BOTTOM, 150, 0, 150, 0, 100, 50, "Submit")

		ButtonA.DoClick = function()
			local Content = Entry:GetValue()
			if #Content == 0 or not isstring(Content) then
				return
			end
			net.Start("Log4g_CLUpload_LoggerConfig_JSON")
			local Data = util.Compress(Content)
			local Len = #Data
			net.WriteUInt(Len, 16)
			net.WriteData(Data, Len)
			net.SendToServer()
			Window:Close()
		end
	end):SetIcon("icon16/cog_add.png")
```
SV
```lua
net.Receive("Log4g_CLUpload_LoggerConfig_JSON", function(_, ply)
	if IdentChk(ply) then
		local tbl = util.JSONToTable(util.Decompress(net.ReadData(net.ReadUInt(16))))
		local contextname = tbl.loggercontext
		CreateLoggerContext(contextname)
		RegisterLoggerConfig(tbl)
	end
end)
```

* # Util
```lua
Log4g.Util.SQLQueryRow = function(tbl, name)
    return sql.QueryRow("SELECT * FROM " .. tbl .. " WHERE Name = '" .. name .. "';")
end

Log4g.Util.SQLQueryValue = function(tbl, name)
    return sql.QueryValue("SELECT Content FROM " .. tbl .. " WHERE Name = '" .. name .. "';")
end

Log4g.Util.SQLUpdateValue = function(tbl, name, str)
    sql.Query("UPDATE " .. tbl .. " SET Content = " .. sql.SQLStr(str) .. " WHERE Name = '" .. name .. "';")
end

Log4g.Util.SQLInsert = function(tbl, name, str)
    sql.Query("INSERT INTO " .. tbl .. " (Name, Content) VALUES('" .. name .. "', " .. sql.SQLStr(str) .. ")")
end

Log4g.Util.SQLDeleteRow = function(tbl, name)
    sql.Query("DELETE FROM " .. tbl .. " WHERE Name = '" .. name .. "';")
end

--- Write simple compressed data.
-- Must be used between net start and send.
-- @param content The content to compress
-- @param bits The number of bits for net.WriteUInt() to write the length of compressed binary data
Log4g.Util.WriteDataSimple = function(content, bits)
    local bindata = util.Compress(content)
    local len = #bindata
    net.WriteUInt(len, bits)
    net.WriteData(bindata, len)
end
```