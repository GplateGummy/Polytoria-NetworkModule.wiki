[[Home]] | **Server** | [[Client]] | [[Security]] | [[Types and Limits]]

---

### `Network.New(NetInstance, RateLimitPerSecond?)`

Creates a new Server wrapper around a NetworkEvent instance.

| Parameter | Type | Description |
|---|---|---|
| `NetInstance` | `NetworkEvent` | The NetworkEvent to wrap. |
| `RateLimitPerSecond` *(optional)* | `number` | Max packets per second per player. Uses a **token bucket** so bursts are smoothed out. Packets are silently dropped when the limit is exceeded. |

```lua
local Network = require(PATH).Server
local Event = Network.New(game["Hidden"]["NetworkEvent"], 20)
```

---

### `Event.OnServerEvent`

Called when a client fires the server.

```lua
Event.OnServerEvent = function(Player, ...)

end
```

---

### `Event.OnServerInvoke`

Called when a client invokes the server. The **return values** are automatically sent back to the client as a response.

```lua
Event.OnServerInvoke = function(Player, ...)
    return "Hello back"
end
```

---

### `Event:FireClient(Player, ...)`

Fires an event to a **specific player**.

```lua
Event:FireClient(Player, "Hello", 42)
```

---

### `Event:FireAllClients(...)`

Fires an event to **every connected player**.

```lua
Event:FireAllClients("Round started")
```

---

### `Event:ClearPlayerData(UserID)`

Clears the rate limiter bucket for a player.

> **Note:** Call this when a player leaves to avoid memory buildup.

| Parameter | Type | Description |
|---|---|---|
| `UserID` | `number` | The ID of the player to clear. |

```lua
game["Players"].PlayerRemoved:Connect(function(Player)
    Event:ClearPlayerData(Player.UserID)
end)
```