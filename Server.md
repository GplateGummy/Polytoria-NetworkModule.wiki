[[Home]] | **Server** | [[Client]] | [[Security]] | [[Types and Limits]]

---

## Setup
```lua
local Network = require(game["Hidden"]["Modules"]["NetworkModule"]).Server
local Event = Network.New(game["Hidden"]["NetworkEvent"])
```

---

## Network.New(NetInstance, RateLimitPerSecond?)
Creates a new Server wrapper around a NetworkEvent instance.

The *RateLimitPerSecond* argument is **optional**. When set, a **token bucket rate limiter** is applied per player. If a player exceeds the limit their packets are silently dropped until their tokens refill.

```lua
local Event = Network.New(game["Hidden"]["NetworkEvent"], 20)
```

---

## Event.OnServerEvent
Called when a client fires the server.

```lua
Event.OnServerEvent = function(Player, ...)

end
```

---

## Event.OnServerInvoke
Called when a client invokes the server. The **return values** are sent back to the client as a response.

```lua
Event.OnServerInvoke = function(Player, ...)
    return "Hello back"
end
```

---

## Event:FireClient(Player, ...)
Fires an event to a **specific player**.

```lua
Event:FireClient(Player, "Hello", 42)
```

---

## Event:FireAllClients(...)
Fires an event to **every connected player**.

```lua
Event:FireAllClients("Round started")
```

---

## Event:ClearPlayerData(PlayerID)
Clears the rate limiter bucket for a player.

> **Note:** Call this when a player leaves to avoid memory buildup.

```lua
Event:ClearPlayerData(Player.Id)
```