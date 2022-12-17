Here is a list of all the coding conventions, which may be changed at anytime.

* ## Use Upper Camel Case (Pascal) to name local or global function names.
> Use lower cases to name parameters of functions, and use lower cases for variables when declaring functions. When using functions, upper cased function variables or parameters can be used. See the example below.
```lua
local function GetProductName(prod)
      local prodnum = prod:getNum()
      return prod:getName(), prodnum
end

local Product = LocalPlayer()
print(GetProductName(Product))
```

* ## Use Prettier for code formating (to remove trailing whitespaces and so on).
> [Prettier VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

* ## Use LDoc to generate documents.
> [LDoc](https://github.com/lunarmodules/LDoc)
```lua
--- This summary ends with a period.
-- Some description, can be over several lines.
-- @param a First parameter
-- @param b Second parameter
-- @return String value
-- @see AnotherFunction
function ExampleFunc(a, b)
   return a, b
end
```