LibPrettyPrint exists to solve a fundamental limitation of Lua debugging in World of Warcraft: print() is effectively useless for inspecting anything beyond simple values. Tables are shown as opaque memory references, nested data is unreadable, cyclic structures can crash naive printers, and ad-hoc debugging quickly turns into copy-paste chaos. LibPrettyPrint provides a safe, readable, and developer-friendly way to print Lua values—especially tables—so you can see real data structures at runtime, understand state instantly, and debug complex addons without writing one-off dump code every time.

LibPrettyPrint is intended for development and debugging, not user-facing UI output.

## Interface Definition File
- [Interface.lua][1]

## When to use Printer vs Formatter

* Use **Formatter** when you need a string (logs, tooltips, saved output)
* Use **Printer** when you want a drop-in replacement for `print()` with better output and structure

The Printer is ideal for day-to-day debugging and tracing during addon development, keeping your debug output readable and consistent without extra boilerplate.

## Formatter

The Formatter is the core entry point of LibPrettyPrint. It converts Lua values—especially tables—into readable, formatted strings that are safe to print during development. Unlike print(), it expands table contents, respects nesting, and avoids crashes from cyclic references.

### Quick Start

```lua
local fmt = LibPrettyPrint:Formatter()

local data = {
  a = 1,
  b = {
    c = 2,
    d = { 3, 4, 5 },
  }
}

-- Without LibPrettyPrint, this would print: Data: table: 0x...
print('Data:', fmt(data))
```

#### Output:

<img width="666" height="131" alt="image" src="https://github.com/user-attachments/assets/a10bc96e-d1b1-4cb8-a6c5-babb6fabdfa2" />

#### With Additional Options

```lua
function()
  local fmt = LibPrettyPrint:Formatter({
    multiline_tables = true, depth_limit = 3
  })

  local data = {
    a = 1,
    b = {
      c = 2,
      d = { 3, 4, 5 },
    }
  }

  print('Data:', fmt(data))
end,
```

#### Output:

<img width="668" height="154" alt="image" src="https://github.com/user-attachments/assets/0820775e-6246-4a85-8755-d817adbe11b7" />

#### What you get:

- Human-readable table output
- Nested structures expanded safely
- No infinite loops from cyclic tables
- Output suitable for chat, logs, or dev consoles

The formatter returns a string, so you can pass it to print(), DEFAULT_CHAT_FRAME:AddMessage(), or any custom logging system.

## Printer

The Printer builds on top of the Formatter and is designed for direct output, so you don’t have to manually wrap print() or chat-frame calls yourself. It combines formatting, prefixing, and output routing into a single, reusable utility.

### Quick Start

```lua
local printer = LibPrettyPrint:Printer({
  prefix = "MyAddon",
})

printer({ foo = 1, bar = { baz = 2 } })
```
#### Output

<img width="666" height="158" alt="image" src="https://github.com/user-attachments/assets/97f86d9c-ddce-4292-9eee-6238a9e21e4b" />

#### Multi-line

You have an option to enable multi-line tables.

```lua
function()
  local printer = LibPrettyPrint:Printer({
    prefix = "MyAddon",
    formatter = { multiline_tables = true }
  })

  printer('Data:', { foo = 1, bar = { baz = 2 } })
end
```

#### Output:

<img width="668" height="132" alt="image" src="https://github.com/user-attachments/assets/8247a1e9-9125-42d3-9565-fa5f77f06196" />

#### What you get:

- Automatically formatted output (tables, nested values, etc.)
- A consistent addon prefix for easy filtering
- Safe handling of complex or cyclic data
- Cleaner debug code with fewer `print()` calls

By default, the printer writes to the standard chat output, but it can be configured to use custom destinations or conditional predicates (for example, only printing in development mode).

#### Sub-Printers with `WithSubPrefix()`

For larger addons, it’s common to share one main printer and derive **sub-printers** for internal modules or features.
`WithSubPrefix()` creates a new printer instance that inherits the parent configuration and appends a sub-prefix.

```lua
local printer = LibPrettyPrint:Printer({
  prefix = "MyAddon",
})

local dbPrinter   = printer:WithSubPrefix("DB")
local uiPrinter   = printer:WithSubPrefix("UI")
local corePrinter = printer:WithSubPrefix("Core")

dbPrinter({ loaded = true })
uiPrinter("Frame initialized")
corePrinter({ state = "READY" })
```

#### Output:

<img width="668" height="125" alt="image" src="https://github.com/user-attachments/assets/91333b09-ff06-47d8-b216-2a7b86501121" />

#### Why this matters:

* Keeps all output under a single addon prefix
* Clearly identifies which subsystem produced the message
* Avoids creating multiple unrelated printers
* Maintains consistent formatting across the entire addon

Each call to `WithSubPrefix()` returns a **new printer instance**.
The original printer remains unchanged, making this ideal for modular addon architectures where submodules want structured, readable debug output without duplicating setup code.

This pattern scales cleanly from small addons to large, multi-module systems.

## Conditional Printing with Predicates

The **Printer** can be optionally gated by a **predicate function**, allowing output only when certain conditions are met. This is useful for enabling debug output in development builds, behind feature flags, or based on runtime state—without sprinkling `if` statements throughout your code.

#### Basic Example

```lua
local printer = LibPrettyPrint:Printer(
  { prefix = "MyAddon" },
  function()
    return MyAddon:IsDevMode()
  end
)

printer("This will only print in dev mode")
```

If the predicate returns `false`, the printer becomes a **no-op**—the call is safely ignored.

#### Why use a predicate?

* Centralizes debug enable/disable logic
* Avoids repetitive conditionals at call sites
* Allows dynamic runtime control
* Keeps production code clean

Predicates are evaluated **at call time**, so changes to state (such as toggling a debug flag) take effect immediately. This makes the Printer a powerful and low-friction tool for controlled debugging throughout your addon. This allows debug output to be toggled on/off without recreating the printer.

[1]: /kapresoft/wow-addon-LibPrettyPrint/tree/main/LibPrettyPrint/Libs/Developer/Interface.lua