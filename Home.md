# NetworkModule
**Version:** V1.1 | **Author:** GplateGam

A clean networking module for Polytoria that handles serialization, security, and type checking on top of the raw `NetMessage` API.

---

## Quick Start
1. Get the module from the GitHub
   - **GitHub:** https://github.com/GplateGummy/Polytoria-NetworkModule/blob/main/Source.lua
   - **Raw GitHub:** https://raw.githubusercontent.com/GplateGummy/Polytoria-NetworkModule/refs/heads/main/Source.lua
2. Require it at the top of your script. Replace `PATH` with the actual location of the module in your game tree:
```lua
local NetworkModule = require(PATH)
local Server = NetworkModule.Server
local Client = NetworkModule.Client
local Security = NetworkModule.Security
-- OR
local NetworkModule = require(PATH)
local Network = NetworkModule.Server -- Change to .Client if on the client
local NetworkSecurity = NetworkModule.Security
```
3. You're ready to go!

---

## Wiki Pages
- [[Server]]
- [[Client]]
- [[Security]]
- [[Types and Limits]]