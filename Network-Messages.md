| Internal Net Messages (Client GUI)         | Type       | Info                                                                                     |
| ------------------------------------------ | ---------- | ---------------------------------------------------------------------------------------- |
| "Log4g_CLUpload_LoggerConfig"              | Table      | Client uploads a loggerconfig to server                                               |
| "Log4g_CLReq_Hooks"                        | None       | Client requests the list of hooks avaliable on server                                 |
| "Log4g_CLRcv_Hooks"                        | UInt, Data | Client receives the list of hooks avaliable on server (compressed data)               |
| "Log4g_CLReq_LoggerConfigs"                | None       | Client requests the list of content of all the loggerconfigs on server                |
| "Log4g_CLRcv_LoggerConfigs"                | UInt, Data | Client receives the list of content of all the loggerconfigs on server (compressed data) |
| "Log4g_CLReq_LoggerConfig_Remove"          | Str, Str   | Client requests the loggerconfig to be removed                                        |