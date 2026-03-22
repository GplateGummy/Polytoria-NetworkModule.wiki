[[Home]] | [[Server]] | **Client** | [[Security]] | [[Types and Limits]]

---

### `Network.New(NetInstance)`

Creates a new Client wrapper around a NetworkEvent instance.

| Parameter | Type | Description |
|---|---|---|
| `NetInstance` | `NetworkEvent` | The NetworkEvent to wrap. |

```lua
local Network = require(PATH).Client
local Event = Network.New(game["Hidden"]["NetworkEvent"])
```

---

### `Event.OnClientEvent`

Called when the server fires this client.

```lua
Event.OnClientEvent = function(...)

end
```

---

### `Event:FireServer(...)`

Fires an event to the server. **No response is expected.**

```lua
Event:FireServer("Hello", Vector3.New(1, 2, 3))
```

---

### `Event:InvokeServer(...)`

Sends a request to the server and **yields** until a response is received or the request times out.

> **Default timeout:** 30 seconds. Configurable via `RequestTimeout` at the top of the module.

Returns whatever the server's `OnServerInvoke` returns.

```lua
local Response = Event:InvokeServer("GetData", Player.UserID)
```