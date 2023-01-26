* ## Script file names start with an upper case, folder names start with a lower case.
For example, myfolder/special/ActualFile.lua is valid though the `include("myfolder/special/ActualFile.lua")` seems to treat it as `myfolder/special/actualfile.lua`.

* ## Use Upper Camel Case (Pascal) to name local or global function names.
Use lower cases to name parameters of functions, and use lower cases for variables when declaring functions. When using functions, upper cased function variables or parameters can be used. See the example below.
```lua
local function GetProductName(prod)
      local prodnum = prod:getNum()
      return prod:getName(), prodnum
end

local Product = LocalPlayer()
print(GetProductName(Product))
```

* ## Use VSCode built-in formatter (to remove trailing whitespaces and so on) to format code.

* ## Use [LDoc](https://github.com/lunarmodules/LDoc) to generate documents.
1. Summary and description lines start with an upper case and end with a dot.
2. "@param" line's description starts with an upper case and end without a dot.
3. "@return" line will always be lower-cased.
```lua
--- This summary will talk about packing a Product.
-- Some description, can be over several lines, which is about the Product.
-- @param prod The first parameter
-- @return tab finalprod
function PackProduct(prod)
   local finalprod = prod:pack()
   return finalprod
end
```
Example of generating docs using a .bat file:
```bash
lua X:\ldoc.lua X:\SteamLibrary\steamapps\common\GarrysMod\garrysmod\addons\gmod-logging-log4g --dir X:\output --project "logging-log4g" --title "Log4g"
pause
```

* ## Optimize performance when necessary.
Follow [Lua Performance Tips](https://www.lua.org/gems/sample.pdf), and profilers can also be used.
[Lua Programming Gems](https://www.lua.org/gems/lpg.pdf)

* ## Net message strings or hooks begin like this: "Log4g_Xxx".
