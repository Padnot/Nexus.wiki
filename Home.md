# Nexus // Main Framework

`nexus.GetProxy(name: string, timeout: number?): ServerProxy?, ClientProxy`

Returns a created proxy that has shared utilities (Server)

Returns a proxy fetched from the server that contains the function listed in the server (Client)

Example :
```lua
--server
local server, client = nexus.GetProxy("Name")
--lua
local client = nexus.GetProxy("Name")
```

`nexus.GetPostProxy(name: string, timeout: number?): ServerProxy?, ClientProxy`

NOTE : Use this function if you want to get a proxy WITHOUT the risk of creating and colliding with a pre-existing one, this function is used to fetch an already in-post proxy.

Example :
```lua
--server
local server, client = nexus.GetProxy("Name")
--lua
local client = nexus.GetProxy("Name")
```

`nexus.LoadProxy(name: string): ServerProxy?, ClientProxy`

Note : Use this function if you want to create a proxy. When doing GetProxy in client, it fetches the server proxy instead, use this for shared-module type of proxy. DO NOT LOAD A PROXY IN CLIENT IF YOU DO NOT INTENT TO MAKE A SHARED-MODULE!

Example :
```lua
--server
local server, client = nexus.LoadProxy("Name")
--lua
local client = nexus.LoadProxy("Name")
```


