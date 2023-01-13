### Here is a list of all the coding conventions, which may be changed at anytime.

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

* ## Use LDoc to generate documents (may use Doxygen later).
> 1. Summary and description lines start with an upper case and end with a dot.
> 2. "-- @param" line's description starts with an upper case and end without a dot.
> 3. "-- @return" line will always be lower-cased.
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
>> 1. [LDoc](https://github.com/lunarmodules/LDoc)
>> 2. [LDoc Docs](https://github.com/lunarmodules/LDoc/blob/master/doc/doc.md)

* ## Optimize performance when necessary.
> Follow [Lua Performance Tips](https://www.lua.org/gems/sample.pdf), and profilers can also be used.

* ## Comment in this way:
> ```lua
> function MakeProduct(prod) ------ This function will make products,
>    return prod:make() ----------- and it will return the resulted product.
> end
> ```
> The number of "-" isn't limited.