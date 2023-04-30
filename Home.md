## **Welcome To Log4g Documentation Page**

Some brief introduction to using this logging system:

Use ```Log4g.GetPkgClsFuncs(packageName, className)``` to get functions provided by a class from a package.
The packages installed by default can be viewed by running `lua_run PrintTable(Log4g.GetAllPackages())` in server console.
Basically, every `.lua` file contains class(es) named in the way that the file is named, e.g. `LoggerContext.lua` defines a class named `LoggerContext`.
The class implementation is kindly provided by `MiddleClass`.



