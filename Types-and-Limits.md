[[Home]] | [[Server]] | [[Client]] | [[Security]] | **Types and Limits**

---

## Supported Types

| Type | Notes |
|------|-------|
| `boolean` | `true` / `false` |
| `nil` | Absent keys |
| `int` | Integers within `-2147483648` to `2147483647` |
| `float` | Any decimal number, 17-digit precision |
| `string` | Any string, chunked if large |
| `table` | Nested up to depth 10, up to 2000 total entries |
| `Instance` | Any Polytoria Instance |
| `Vector2` | Transmitted via `AddVector2` / `GetVector2` |
| `Vector3` | Transmitted via `AddVector3` / `GetVector3` |
| `Color` | Transmitted via `AddColor` / `GetColor` *(r, g, b, a)* |

> **Note:** Functions, threads, and any other types are **silently dropped.**

---

## Limits

| Constant | Default | Description |
|----------|---------|-------------|
| `MaxStringSize` | `60000` | Max bytes per JSON chunk |
| `RequestTimeout` | `30` | Seconds before InvokeServer times out |
| `MaxTotalEntries` | `2000` | Max key/value pairs across the entire table tree |
| `MaxInstances` | `256` | Max Instances per packet |
| `MaxVector2s` | `256` | Max Vector2s per packet |
| `MaxVector3s` | `256` | Max Vector3s per packet |
| `MaxColors` | `256` | Max Colors per packet |
| `MaxChunks` | `50` | Max JSON chunks per packet |
| `MaxDepth` | `10` | Max nested table depth |

---

> **Warning:** Only change these if you know what you are doing. Values set too high can cause memory issues or allow packet abuse.