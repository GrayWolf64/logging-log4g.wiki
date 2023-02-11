* # LoggerConfig Wizard
`ClientGUI.lua`
```lua
    SubMenuB:AddOption("LoggerConfig Wizard", function()
        local Window = CreateDFrame(400, 300, "New LoggerConfig", "icon16/application_view_list.png", Frame)
        local DProp = vgui.Create("DProperties", Window)
        DProp:Dock(FILL)
        local RowA, RowB = DPropNewRow(DProp, "Hook", "Event Name", "Combo"), DPropNewRow(DProp, "Hook", "Unique Identifier", "Generic")
        local RowC, RowD = DPropNewRow(DProp, "Logger", "LoggerContext", "Generic"), DPropNewRow(DProp, "Logger", "Level", "Combo")
        local RowE, RowF = DPropNewRow(DProp, "Logger", "Appender", "Combo"), DPropNewRow(DProp, "Logger", "Layout", "Combo")
        local RowG, RowH = DPropNewRow(DProp, "Logger", "Name", "Generic"), DPropNewRow(DProp, "Logger", "Function", "Generic")
        SendEmptyMsgToSV("Log4g_CLReq_Hooks")

        net.Receive("Log4g_CLRcv_Hooks", function()
            for k, _ in pairs(util.JSONToTable(util.Decompress(net.ReadData(net.ReadUInt(16))))) do
                RowA:AddChoice(tostring(k))
            end
        end)

        --- Receive a Net table and add the given choices to a RowControl's DComboBox.
        -- @lfunction AddChoiceViaNetTbl
        -- @param start The message to request the server to send another Net message
        -- @param receive The message containing the table to receive
        -- @param row The row containing the DComboBox
        local function AddChoiceViaNetTbl(start, receive, row)
            local box = GetRowControl(row)
            box:Clear()
            net.Start(start)
            net.SendToServer()

            net.Receive(receive, function()
                for _, v in pairs(net.ReadTable()) do
                    box:AddChoice(v)
                end
            end)

            box:SetValue("Select...")
        end

        AddChoiceViaNetTbl("Log4g_CLReq_Level_Names", "Log4g_CLRcv_Level_Names", RowD)
        AddChoiceViaNetTbl("Log4g_CLReq_Appender_Names", "Log4g_CLRcv_Appender_Names", RowE)
        AddChoiceViaNetTbl("Log4g_CLReq_Layout_Names", "Log4g_CLRcv_Layout_Names", RowF)
        local ButtonA = CreateDButton(Window, BOTTOM, 150, 0, 150, 0, 100, 50, "Submit")

        ButtonA.DoClick = function()
            local InputName = GetRowControlValue(RowG)
            local InputEventName = GetRowControlValue(RowA)
            local InputUID = GetRowControlValue(RowB)
            local InputLoggerContextName = GetRowControlValue(RowC)
            local InputFunc = GetRowControlValue(RowH)
            if HasNumber(InputName) or HasNumber(InputLoggerContextName) or #InputName == 0 or #InputLoggerContextName == 0 or #InputEventName == 0 or #InputUID == 0 or #InputFunc == 0 then return end
            net.Start("Log4g_CLUpload_LoggerConfig")

            net.WriteTable({
                name = string.lower(InputName),
                eventname = InputEventName,
                uid = InputUID,
                loggercontext = string.lower(InputLoggerContextName),
                level = GetRowControlValue(RowD),
                appender = GetRowControlValue(RowE),
                layout = GetRowControlValue(RowF),
                func = InputFunc
            })

            net.SendToServer()
            Window:Close()
        end
    end):SetIcon("icon16/cog_add.png")
```
`ClientGUIConfigurator.lua`
```lua
SendTableAfterRcvNetMsg("Log4g_CLReq_Level_Names", "Log4g_CLRcv_Level_Names", table.Add(table.GetKeys(GetStandardLevel()), table.GetKeys(GetCustomLevel())))
SendTableAfterRcvNetMsg("Log4g_CLReq_Appender_Names", "Log4g_CLRcv_Appender_Names", table.GetKeys(Log4g.Core.Appender))
SendTableAfterRcvNetMsg("Log4g_CLReq_Layout_Names", "Log4g_CLRcv_Layout_Names", table.GetKeys(Log4g.Core.Layout))

net.Receive("Log4g_CLReq_Hooks", function(len, ply)
    net.Start("Log4g_CLRcv_Hooks")
    WriteDataSimple(util.TableToJSON(hook.GetTable()), 16)
    net.Send(ply)
end)

net.Receive("Log4g_CLUpload_LoggerConfig", function(len, ply)
    if not IdentChk(ply) then return end
    local ConfigContent = net.ReadTable()
    local ContextName, ConfigName = ConfigContent.loggercontext, ConfigContent.name
    RegisterLoggerContext(ContextName)
    RegisterLoggerConfig(ConfigContent)
    AddLoggerContextLookupItem(ContextName, ConfigName)
end)
```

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