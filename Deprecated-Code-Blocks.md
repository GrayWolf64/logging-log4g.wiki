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
```

```lua
--- Get a line's content text(s) at specific columns.
-- @param num The number of the line
-- @param listview The DListView containing the line
-- @param ... The texts of the specific column headers
-- @return tbl results
function ClientGUIDerma.GetColumnSpecialText(num, listview, ...)
    local line = listview:GetLine(num)
    if not IsValid(line) then return end

    local tbl, args = {}, {...}

    for m, n in ipairs(listview.Columns) do
        local text = n:GetChild(0):GetText()
        local str = line:GetColumnText(m)

        for _, v in pairs(args) do
            if v == text then
                tbl[text] = str
            end
        end
    end

    return tbl
end

--- Set a DListView's line's text correctly using the given table with string keys and string values.
-- @param tbl The table containing the needed text values, and its keys must be the same with the column texts
-- @param line The line to set the texts in
-- @param panel The DListView
function ClientGUIDerma.SetProperLineText(tbl, line, panel)
    if table.IsEmpty(panel.Columns) then return end

    for i, j in pairs(tbl) do
        for m, n in ipairs(panel.Columns) do
            if i == n:GetChild(0):GetText() then
                line:SetColumnText(m, j)
            end
        end
    end
end
```