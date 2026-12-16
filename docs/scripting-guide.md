# Windrose+ scripting guide

Write Lua mods that add commands, react to player events and run scheduled tasks. Mods run in the same UE4SS Lua state as Windrose+ itself.

---

## Where mods go

Mods go in `R5\Binaries\Win64\ue4ss\Mods\WindrosePlus\Mods` in your server folder. The `WindrosePlus` folder you extracted from the release zip is only the installer's copy: mods added there later are not loaded.

```text
R5\Binaries\Win64\ue4ss\Mods\WindrosePlus\
  Mods\
    mods_registry.json  # the list of mods to load (required)
    my-mod\
      mod.json          # manifest (required)
      init.lua          # entry point
      helpers.lua       # optional additional files
```

Windrose+ loads the folders named in `mods_registry.json`, a JSON array of folder names:

```json
["my-mod", "announcements"]
```

A folder that is not in the list is not loaded, and neither is a listed folder without a `mod.json`. The list is needed because the mod cannot read a folder's contents without opening a command window. `install.ps1` writes the list the first time it finds mod folders (the bundled `example-welcome` stays off), and on later runs it names any folder that is missing from the list. Add `"example-welcome"` to try the example.

Mods load in alphabetical order by folder name. A mod that fails to load doesn't stop the others, but whatever it did before the error stays.

---

## Manifest (mod.json)

```json
{
    "name": "My Mod",
    "version": "1.0.0",
    "author": "YourName",
    "description": "What this mod does",
    "main": "init.lua"
}
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `name` | No | folder name | Display name in logs |
| `version` | No | `?` | Semver version string |
| `author` | No | `?` | Author name |
| `description` | No | - | Short description |
| `main` | No | `init.lua` | Entry point Lua file |

---

## API reference

All API functions are on `WindrosePlus.API`. Store a local reference at the top of your mod:

```lua
local API = WindrosePlus.API
```

### Commands

```text
API.registerCommand(name, handler, description, usage [, opts])
```

Register an RCON command. The handler receives an `args` table (string array, 1-indexed) and must return a string response.

```lua
API.registerCommand("wp.ping", function(args)
    return "pong"
end, "Test connectivity", "wp.ping")
```

Commands registered by mods appear in `wp.help` alongside built-in commands. `opts` is optional:
`{ category = "debug" }` groups the command in `wp.help` (default `server`), `{ hidden = true }` keeps it out of
`wp.help` and `commands.json` (`wp.help all` still lists it).

#### Subcommands

A command with several actions registers them as subcommands, each with its own usage and description, instead of
one long usage string:

```lua
API.registerCommand("wp.mymod", nil, "What my mod does", nil, {
    category = "admin",
    subcommands = {
        { name = "status", description = "Show the current state",
          handler = function(args, caller) return "running" end },
        { name = "set", usage = "<player> <value>", description = "Set a value for a player",
          handler = function(args) return "set " .. tostring(args[1]) end },          -- args = words after "set"
        { name = "list items", usage = "<filter>", description = "Find item names",
          handler = function(args) return "matching " .. tostring(args[1]) end },
    },
})
```

- A subcommand's `handler` gets the words after the subcommand. Without a `handler`, the command's own handler gets
  every call with all words (handy when one function already parses everything).
- `wp.mymod` alone answers the list of subcommands; an unknown subcommand is an error with that list.
- `usage` (4th argument) may be nil: it becomes `wp.mymod <status|set|list>`.
- A name may have two words (`list items`); it is matched before a one-word name with the same first word.
- `wp.help` shows one line per command, `wp.help wp.mymod` one line per subcommand; `commands.json` and
  `API.listCommands()` carry `subcommands = { { name, usage, description }, ... }`.

To describe the subcommands of a command you did not write (e.g. a built-in one) without replacing it:
`API.setSubcommands("wp.config", { { name = "show", description = "..." } })`. Its own handler keeps getting every
call; only the help and the command list change.

**Suggested naming** for commands with subcommands: `wp.<area> <verb> [object] [target] [args]`, verbs `list`,
`get`, `set`, `show`, `find`, `status`, `on` / `off`, `start` / `stop`, `clear`, e.g. `wp.mymod set <player> <value>`,
`wp.mymod list items <filter>`. No positional shortcuts: every action has a named subcommand, so `wp.help` and
autocomplete can show it.

Add-ons that offer commands through another channel (e.g. an in-game console) can list and run commands:

```lua
for _, c in ipairs(API.listCommands()) do  -- sorted by name
    -- c = { name = "wp.status", usage = "...", description = "...", category = "server", hidden = false,
    --       subcommands = nil or { { name = "status", usage = "", description = "..." }, ... } }
end

local status, message, opts = API.executeCommand("wp.status", {})  -- args: table or "a b c"
-- status "ok" / "error": message is the answer
-- status "deferred": message is a token; the answer arrives as event command.completed { token, ok, message }
API.on("command.completed", function(e) end)
```

`API.executeCommand` does no access control: the caller decides who may run what.

#### Answering later (deferred answers)

A handler must not wait inside the call (it holds the Lua lock). When the result only arrives later, for example
from an event, return `{ deferred = token }` and answer with `API.completeDeferred`:

```lua
API.registerCommand("wp.mything", function(args)
    if not API.deferredSupported() then return "wp.mything needs RCON" end
    local id = startSomething()                       -- e.g. a task whose result arrives as an event
    return { deferred = "mymod:" .. id, timeout = 8,  -- seconds, capped at API.deferredMaxSeconds() (10)
             timeout_message = "No answer in time" }
end, "Does something that takes a moment", "wp.mything")

API.on("mything.result", function(e)
    -- true/false or "ok"/"error"; returns false if the command already timed out
    API.completeDeferred("mymod:" .. e.id, e.ok, e.message)
end)
```

- Tokens are strings and must be unique: prefix them with your mod name. A second command with a token that is still
  waiting is refused with an error.
- Without `timeout` the command waits 10 s, which is also the upper limit: the dashboard serves one request at a time,
  so a waiting answer holds its other routes until it arrives. For anything that takes longer, answer right away
  ("started …") and let the player check the outcome with another command.
- The activity log gets the command's record when it is answered or times out.
- On timeout the caller gets `timeout_message` (or a default) as an error.
- Only RCON (dashboard, spool clients) can wait; `API.deferredSupported()` is false without it.

### Events

```lua
API.onPlayerJoin(function(player)
    -- player = { name = "PlayerName", x = 100, y = 200, z = 50 }
end)

API.onPlayerLeave(function(player)
    -- same structure
end)
```

Windrose+ compares the player list every few seconds: join fires for a new name, leave for a name that is gone. You can register several callbacks.

#### Event bus

`API.on` subscribes to any named event; `API.emit` publishes one. `player.join` and `player.leave` are emitted on the
bus too (same payload as above). Add-ons can define their own events. An optional native (C++) mod can deliver game
events from native hooks through the same bus: its Lua side registers a poll function with
`API.registerEventSource`, and the bus drains it on its own loop. That loop only starts once a source is registered,
so without one only Lua events exist and nothing extra runs.

```lua
local sub = API.on("player.join", function(payload, meta)
    -- meta = { ev = "player.join", ts_unix = ..., seq = ..., source = "lua" | "native" }
end, { key = "greeting" })  -- optional: re-subscribing with the same key replaces the old handler
sub.cancel()

API.once("myaddon.ready", function(payload) end)  -- fires once, then unsubscribes
API.emit("myaddon.ready", { value = 1 })           -- payload: plain table, no UObjects
local info = API.listEvents()                      -- { events = { name -> owners }, stats = {...}, sources = {...} }
```

- Handlers run on the async loop, never inside a game hook, one after the other; an error in one handler is logged
  and does not affect the others. A handler that fails 10 times in a row is disabled.
- `API.emit` calls the handlers right away. Events from a source arrive with the next poll (`events.poll_ms`, default
  100 ms; every 500 ms while nobody is online); their `meta.source` is `"native"`.
- Subscriptions are attributed to the add-on that made them (logs, `API.listEvents`). On hot reload the Lua state
  restarts, so add-ons subscribe again from scratch.

#### Event sources

Events that do not start in Lua reach the bus through a source: a function the bus calls from its own loop.
`API.registerEventSource(name, poll[, { version = "…" }])` registers it; the same name again replaces it. `poll(max)`
returns a list of at most `max` events and, optionally, the number of events it had to drop since the last call
(reported as `events.dropped`). Each event is a table with `ev` (the event name), optionally `seq` and `ts` (Unix
time, default now); all other fields are the payload.

A native mod captures game events in its hooks, queues them, and its Lua side registers a function that hands over
that queue. The same works in plain Lua, for example for lines another program appends to a file:

```lua
local INBOX = WindrosePlus._gameDir .. "windrose_plus_data\\inbox.txt"   -- lines like "announce Storm in ten minutes"
local offset = 0

API.registerEventSource("inbox", function(max)
    local f = io.open(INBOX, "rb")
    if not f then return nil end
    if f:seek("end") < offset then offset = 0 end   -- the file was emptied: start over
    f:seek("set", offset)
    local events = {}
    while #events < max do
        local line = f:read("l")
        if not line then break end
        local name, text = line:match("^(%S+)%s*(.-)%s*$")
        if name then events[#events + 1] = { ev = "inbox." .. name, text = text } end
    end
    offset = f:seek()
    f:close()
    return events, 0
end, { version = "1.0" })

API.on("inbox.announce", function(payload, meta)
    API.log("info", "Inbox", payload.text)
end)
```

### Tick callbacks

```lua
API.registerTickCallback(function()
    -- runs every 10 seconds
end, 10000)  -- interval in milliseconds (default: 5000)
```

Tick callbacks are checked every 2 seconds (every 5 seconds when RCON is off) and run when their interval has passed. With the Windrose-safe UE4SS settings (`HookEngineTick = 0`) they run on UE4SS's background loop, not the game thread. Keep them fast: a slow callback delays every other writer and command.

### Delayed UE4SS hooks

```lua
API.registerHookWhenAvailable(path, preHook, postHook, options)
```

Register a UE4SS hook immediately if possible, or retry for Blueprint/game functions that exist before their function pointer is hookable. This is useful for reverse-engineering server-side game surfaces that may only become hookable after the world finishes loading.

```lua
local handle = API.registerHookWhenAvailable(
    "/Script/R5.R5BuildingCenterStorageComponent:OnInventoryViewChanged",
    function(context)
        API.log("debug", "StorageProbe", "storage view changed")
    end,
    {
        intervalMs = 5000,
        maxAttempts = 24,
        onRegistered = function(h)
            API.log("info", "StorageProbe", "hooked after " .. h.attempts .. " attempt(s)")
        end
    }
)
```

`postHook` is optional. You may pass the options table as the third argument when you only need one callback:

```lua
API.registerHookWhenAvailable("/Script/R5.SomeClass:SomeFunction", function(context)
    -- keep hook work fast
end, { maxAttempts = 12 })
```

The returned handle includes `path`, `attempts`, `registered`, `failed`, `cancelled`, `lastError`, `preHookId`, `postHookId`, and `cancel()`. Call `handle.cancel()` only when you want to stop future retries; already-registered hooks remain owned by UE4SS for the life of this Lua state.

### Data access

```lua
-- Current online players (array of {name, display_name, player_id, session_id, actor_id, alive, x, y, z})
local players = API.getPlayers()

-- Server info table (name, version, invite_code, password_protected, max_players)
local info = API.getServerInfo()

-- Read a config value from windrose_plus.json
local value = API.getConfig("section", "key")

-- Run fn() after windrose_plus.json changed (seen on the next RCON command or wp.reload);
-- read the new values with API.getConfig inside it. Not called for a file that does not parse
-- (e.g. half-saved); the next good save calls it.
API.onConfigReload(function() end)

-- True once nobody has been online for about half a minute (false while the server is still starting)
local idle = API.isIdle()

-- Windrose+ version string
local ver = API.VERSION

-- Your server folder, with a closing backslash. Build file paths from it: a relative path counts from
-- R5\Binaries\Win64, not from the server folder
local gameDir = WindrosePlus._gameDir
```

### Logging

```lua
API.log("info", "MyMod", "Something happened")
```

Levels: `debug`, `info`, `warn`, `error`. Logs go to the UE4SS console and log file.

```lua
API.logEvent("mymod.reward", { player = name, item = id })
```

`API.logEvent` adds a line to the server activity log (`windrose_plus_data\logs\YYYY-MM-DD.log`), under the event name you give it.

---

## Activity log

Windrose+ writes one line of JSON per event to `windrose_plus_data\logs\YYYY-MM-DD.log`, a new file each day (UTC). Old files are not deleted.

| `ev`                | Fires on                                              |
|---------------------|--------------------------------------------------------|
| `mod.boot`          | Windrose+ initializes (version, game dir, hook avail.) |
| `config.load`       | `windrose_plus.json` is loaded or reloaded             |
| `config.load.fail`  | `windrose_plus.json` can't be read; the last good settings stay in use (at the first start, the defaults) |
| `player.join`       | A player connects                                      |
| `player.leave`      | A player disconnects                                   |
| `admin.command`     | Any `wp.*` command runs (caller, args, result, ms)     |
| `heartbeat`         | Every 5 minutes: uptime, mode, player count, config    |
| `tick.beat`         | Every 30 seconds: uptime, mode, player count           |
| `module.load.fail`  | A Windrose+ module fails to load                       |
| `poiscan.*`         | The scan for points of interest starts, ends, fails or waits for a player |

Each line carries a fixed envelope: `ts` (UTC ISO-8601), `ts_unix`, `sid` (per-boot session id), `ev`, and `payload`. External tools can tail the current day's file or read past days.

Two examples with [`jq`](https://jqlang.org/), run in the `logs` folder:

```bash
# Which multipliers were set, and when?
jq 'select(.ev=="heartbeat") | {ts, mult: .payload.multipliers}' 2026-12-01.log

# Who ran which admin commands?
jq 'select(.ev=="admin.command") | {ts, admin_user: .payload.admin_user, command: .payload.command, status: .payload.status}' 2026-12-01.log
```

---

## Hot reload

Every 30 seconds Windrose+ checks `mods_registry.json` and, for each loaded mod, its `mod.json`, `init.lua`, `main.lua` and the main file named in `mod.json`. Any change to their contents counts. When one changes, all of Windrose+ restarts through UE4SS's `RestartMod()`. Changes to other files in a mod folder are not noticed; touch `init.lua` or run `wp.modreload`.

`wp.modreload` restarts the mod straight away (it is a debug command, listed by `wp.help all`). `wp.reload` only reloads `windrose_plus.json`.

**What happens on reload:**
- All Lua state is torn down and re-initialized
- All mods re-execute their `init.lua` from scratch
- Commands, event callbacks, and tick callbacks are re-registered
- UE4SS shared variables (if used) persist across reloads

**Development workflow:**
1. Edit your mod files
2. Wait up to 30 seconds (or run `wp.modreload`)
3. Check UE4SS console for load errors

---

## Example: a line in the log every 5 minutes

This mod writes a line to the UE4SS log every 5 minutes while players are online. Players don't see it: Windrose gives mods no way to send a message in the game.

`announcements\mod.json`:

```json
{
    "name": "Announcements",
    "version": "1.0.0",
    "author": "YourName",
    "description": "Writes a line to the log every 5 minutes",
    "main": "init.lua"
}
```

`announcements\init.lua`:

```lua
local API = WindrosePlus.API

local messages = {
    "Restart tonight at 4 AM",
    "Back up the world before the next update",
}
local index = 1

API.registerTickCallback(function()
    if API.isIdle() then return end
    API.log("info", "Announce", messages[index])
    index = index % #messages + 1
end, 300000)  -- 5 minutes
```

---

## Example: playtime and joins per player

Counts each player's joins and total playtime and keeps them in a JSON file.

```lua
local API = WindrosePlus.API
local json = require("modules.json")

local STATS_FILE = WindrosePlus._gameDir .. "windrose_plus_data\\player_stats.json"
local stats = {}

-- Load existing stats
local f = io.open(STATS_FILE, "r")
if f then
    local ok, data = pcall(json.decode, f:read("*a"))
    f:close()
    if ok then stats = data end
end

local function save()
    local f = io.open(STATS_FILE, "w")
    if f then f:write(json.encode(stats)); f:close() end
end

API.onPlayerJoin(function(player)
    if not stats[player.name] then
        stats[player.name] = { joins = 0, totalMinutes = 0 }
    end
    stats[player.name].joins = stats[player.name].joins + 1
    stats[player.name].lastJoin = os.time()
    save()
end)

API.onPlayerLeave(function(player)
    local s = stats[player.name]
    if s and s.lastJoin then
        s.totalMinutes = s.totalMinutes + math.floor((os.time() - s.lastJoin) / 60)
        s.lastJoin = nil
        save()
    end
end)

API.registerCommand("wp.stats", function(args)
    if args[1] then
        local s = stats[args[1]]
        if not s then return args[1] .. ": no data" end
        return args[1] .. ": " .. s.joins .. " joins, " .. s.totalMinutes .. " min total"
    end
    local lines = {"Player Stats:"}
    for name, s in pairs(stats) do
        table.insert(lines, "  " .. name .. ": " .. s.joins .. " joins, " .. s.totalMinutes .. "m")
    end
    return #lines > 1 and table.concat(lines, "\n") or "No stats yet"
end, "Show player stats", "wp.stats [player]")
```

---

## Example: coins for time online

Players earn 10 coins every 5 minutes online. `wp.balance` shows them.

```lua
local API = WindrosePlus.API
local json = require("modules.json")

local WALLET_FILE = WindrosePlus._gameDir .. "windrose_plus_data\\wallets.json"
local wallets = {}

local f = io.open(WALLET_FILE, "r")
if f then
    local ok, data = pcall(json.decode, f:read("*a"))
    f:close()
    if ok then wallets = data end
end

local function save()
    local f = io.open(WALLET_FILE, "w")
    if f then f:write(json.encode(wallets)); f:close() end
end

-- Award 10 coins every 5 minutes to online players
API.registerTickCallback(function()
    local players = API.getPlayers()
    for _, p in ipairs(players) do
        wallets[p.name] = (wallets[p.name] or 0) + 10
    end
    if #players > 0 then save() end
end, 300000)

API.registerCommand("wp.balance", function(args)
    local name = args[1]
    if not name then
        local players = API.getPlayers()
        if #players == 0 then return "No players online" end
        local lines = {}
        for _, p in ipairs(players) do
            table.insert(lines, p.name .. ": " .. (wallets[p.name] or 0) .. " coins")
        end
        return table.concat(lines, "\n")
    end
    return name .. ": " .. (wallets[name] or 0) .. " coins"
end, "Check coin balance", "wp.balance [player]")
```

---

## Sharing a mod

Publish your mod in your own repository or on a mod site, and update it when you like. Nothing in Windrose+ has to change for it.

1. Zip the mod's folder (`my-mod`, with `mod.json` and `init.lua` in it).
2. Server owners extract it into `R5\Binaries\Win64\ue4ss\Mods\WindrosePlus\Mods` and add the folder name to `mods_registry.json` there.
3. The mod loads within 30 seconds, or at the next server start.

---

## Limitations

- **Keep work short.** Commands, writers and tick callbacks share one loop, so a slow operation (large files, `io.popen`) delays everything else. Keep tick callbacks under a few milliseconds.
- **No sandbox.** A mod can use `FindAllOf`, `RegisterHook` and the other UE4SS globals, but they can change between UE4SS versions. Prefer the `WindrosePlus.API` functions.
- **Windrose's own classes give Lua no functions to call.** Mods read properties instead. Functions of the engine itself do work, such as `K2_SetActorLocation`, which `wp.tp` uses. Wrap reads in `pcall`: a property may not exist in every game version.
- **Load order is alphabetical.** If mod B needs mod A, name the folders to match, such as `01-core` and `02-economy`.
- **Nothing in memory survives a reload.** Save what you need to a file. UE4SS shared variables (`ModRef:SetSharedVariable`) are the exception.
- **Don't keep large tables in memory.** They share the game's process.
