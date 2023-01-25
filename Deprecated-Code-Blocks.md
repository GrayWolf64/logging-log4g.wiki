* # LoggerConfig Wizard (ClientGUI.lua)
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