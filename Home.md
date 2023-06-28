# Nexus // Main Framework

`nexus.GetProxy(name: string, timeout: number?): ServerProxy?, ClientProxy, Internal?`

Returns a created proxy that has shared utilities (Server) 

Returns a proxy fetched from the server that contains the function listed in the server (Client)

Example :

```lua
--server
local server, client = nexus.GetProxy("Name")
--lua
local client = nexus.GetProxy("Name")
```
##

`nexus.GetPostProxy(name: string, timeout: number?): ServerProxy?, ClientProxy`

Returns a created posted-proxy that has shared utilities (Server) 

Returns a posted-proxy fetched from the server that contains the function listed in the server (Client)

NOTE : Use this function if you want to get a proxy WITHOUT the risk of creating and colliding with a pre-existing one, this function is used to fetch an already in-post proxy.

Example :

```lua
--server
local server, client = nexus.GetProxy("Name")
--lua
local client = nexus.GetProxy("Name")
```
##

`nexus.LoadProxy(name: string): ServerProxy?, ClientProxy`

Returns and creates a new proxy

Note : Use this function if you want to create a proxy. When doing GetProxy in client, it fetches the server proxy instead, use this for shared-module type of proxy. DO NOT LOAD A PROXY IN CLIENT IF YOU DO NOT INTENT TO MAKE A SHARED-MODULE!

Example :

```lua
--server
local server, client = nexus.LoadProxy("Name")
--lua
local client = nexus.LoadProxy("Name")
```
##

`nexus.GetHost(name: string, timeout: number?): Host`

Returns a host

Example :

```lua
local host = nexus.GetHost("Name")
```
##

`nexus.LoadHost(name: string, link: string?): Host`

Returns and creates a host with the optional parameter of link

Example :

```lua
local host = nexus.LoadHost("Name","name")
```
##

`nexus.GetNode(name: string, timeout: number?): Node`

Returns a node

Example :

```lua
local node = nexus.GetNode("name")
```
##

`nexus.LoadNode(name: string, link: string?): Node`

Returns and creates a node with the optional parameter of link

Example :

```lua
local node = nexus.LoadNode("name","Name")
```
##

`nexus.CheckType(argsTable: {any : any}, typeTable: {any : any}, hook: (status: string) -> ()|nil))`

Returns and check the native type of every index in argsTable according to typeTable (type(any))

Example :

```lua
nexus.CheckType({"hi"},{"string"}) --false, wont call hook
nexus.CheckType({1},{"string"}, print) --true, prints the status code
```
##

`nexus.CheckTypeOf(argsTable: {any : any}, typeTable: {any : any}, hook: (status: string) -> ()|nil))`

Returns and check the roblox type of every index in argsTable according to typeTable (typeof(any))

Example :

```lua
nexus.CheckTypeOf({game},{"Instance"}) --false, wont call hook
nexus.CheckTypeOf({1},{"Instance"}, print) --true, prints the status code
```
##
