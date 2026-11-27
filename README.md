# LogLua

> **Status: frozen, may be rewritten.** It works and it's on LuaRocks, but I'm not developing it further and I'm not using it in new projects. If I come back to it, I'll rewrite it from scratch.

A logging library for Lua: messages are collected in memory, organized by sections, grouped when consecutive, and printed (`show`), saved to a file (`save`) or streamed (`live`).

## Why it's frozen

Honestly: LogLua was a solution looking for a problem. I wanted to build *a system*, didn't know which, and picked a logging system without first understanding why I'd use one or what need it would fill. Most of it was also **vibe-coded** with AI. It works, but I don't like how it's built inside, and its features (sections, grouping, live mode) grew without a concrete use case shaping them.

## Do you need it? Probably not

For scripts, tests, small tools and games, Lua's `print` is enough. A logging library starts to pay off in long-running processes such as servers, and even there the useful parts are small:

- **levels with a filter**, so debug messages can stay in the code and be turned off;
- **stderr for diagnostics**, so they don't mix with the program's real output;
- **a timestamp**.

Writing to stdout/stderr is also what containers expect (Docker keeps it as `docker logs`), so saving to files yourself is often unnecessary. All of that fits in a few lines:

```lua
-- log.lua: levels + filter + stderr
local levels = { debug = 1, info = 2, warn = 3, error = 4 }
local min = levels[os.getenv("LOG_LEVEL") or "info"] or 2

local log = {}
for name, lvl in pairs(levels) do
  log[name] = function(fmt, ...)
    if lvl < min then return end
    local out = lvl >= 3 and io.stderr or io.stdout
    out:write(os.date("%H:%M:%S "), name:upper(), " ", fmt:format(...), "\n")
  end
end
return log
```

If a rewrite happens, it will start from a real need like this, not from a feature list.

## Using the current version

```bash
luarocks install loglua
```

```lua
local log = require("loglua")

log("App started", "v2.0")
log("Loading configurations...")

local dbLog = log.inSection("database")
dbLog("Query executed successfully")

log.error("Failed to fetch user data")

log.show()   -- nothing is printed until here (unless log.live() is on)
```

```text
[1-2][general]
 App started v2.0
 Loading configurations...

[3][database]
 Query executed successfully

[4][general]
////--error: Failed to fetch user data

Total prints: 	4
Total erros: 	1
Seções: 	database, general
```

More in [`docs/`](docs/): [API](docs/api.md), [sections](docs/sections.md), [live mode](docs/live_mode.md), [formatting](docs/formatting.md), [examples](docs/examples.md). Type definitions for lua-language-server are in [`library/`](library/), tests (busted) in [`spec/`](spec/).

## Known issues

Checked by running version 1.6:

- **Messages accumulate in memory until `log.clear()`.** 100,000 messages took about 17 MB. In a long-running server this grows forever unless you clear it.
- **Output is deferred:** `log()` stores, `show()`/`save()` print. Without `live()`, a crash before `show()` loses the log.
- **The `show()` header prints `title`** instead of the date by default, and the summary mixes Portuguese and English (`Total erros`, `Seções`).
- **Debug calls are not free when disabled:** the message is dropped, but its arguments are still evaluated.
- Errors go to stdout like everything else, not stderr.

## License

MIT. See [LICENSE](LICENSE).
