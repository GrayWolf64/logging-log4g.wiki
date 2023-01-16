# Here is a list of all the coding conventions, which may be changed at anytime.

* ## Script file names start with an upper case, folder names start with a lower case.

* ## Use Upper Camel Case (Pascal) to name local or global function names.
> Use lower cases to name parameters of functions, and use lower cases for variables when declaring functions. When using functions, upper cased function variables or parameters can be used. See the example below.
> ```lua
> local function GetProductName(prod)
>       local prodnum = prod:getNum()
>       return prod:getName(), prodnum
> end
> 
> local Product = LocalPlayer()
> print(GetProductName(Product))
> ```

* ## Use Prettier (to remove trailing whitespaces and so on) or by hand to format code.
> [Prettier VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

* ## Use [LDoc](https://github.com/lunarmodules/LDoc) to generate documents (may use Doxygen later).
> 1. Summary and description lines start with an upper case and end with a dot.
> 2. "@param" line's description starts with an upper case and end without a dot.
> 3. "@return" line will always be lower-cased.
> ```lua
> --- This summary will talk about packing a Product.
> -- Some description, can be over several lines, which is about the Product.
> -- @param prod The first parameter
> -- @return tab finalprod
> function PackProduct(prod)
>    local finalprod = prod:pack()
>    return finalprod
> end
> ```
> Example of generating docs using a .bat file:
> ```bash
> lua X:\ldoc.lua X:\SteamLibrary\steamapps\common\GarrysMod\garrysmod\addons\gmod-logging-log4g --dir X:\output --project "logging-log4g" --title "Log4g"
> pause
> ```

* ## Optimize performance when necessary.
> Follow [Lua Performance Tips](https://www.lua.org/gems/sample.pdf), and profilers can also be used.

* ## A table to store instances should be named "_xxx", a table to store consts should be named "___xxx" (3 underlines).