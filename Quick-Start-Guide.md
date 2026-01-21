LibPrettyPrint exists to solve a fundamental limitation of Lua debugging in World of Warcraft: print() is effectively useless for inspecting anything beyond simple values. Tables are shown as opaque memory references, nested data is unreadable, cyclic structures can crash naive printers, and ad-hoc debugging quickly turns into copy-paste chaos. LibPrettyPrint provides a safe, readable, and developer-friendly way to print Lua values—especially tables—so you can see real data structures at runtime, understand state instantly, and debug complex addons without writing one-off dump code every time.

## Formatter

The Formatter is the core entry point of LibPrettyPrint. It converts Lua values—especially tables—into readable, formatted strings that are safe to print during development. Unlike print(), it expands table contents, respects nesting, and avoids crashes from cyclic references.

### Quick Start

```
local fmt = LibPrettyPrint:Formatter()

local data = {
  a = 1,
  b = {
    c = 2,
    d = { 3, 4, 5 },
  }
}

print('Data:', fmt(data))
```

What you get:
- Human-readable table output
- Nested structures expanded safely
- No infinite loops from cyclic tables
- Output suitable for chat, logs, or dev consoles

The formatter returns a string, so you can pass it to print(), DEFAULT_CHAT_FRAME:AddMessage(), or any custom logging system.