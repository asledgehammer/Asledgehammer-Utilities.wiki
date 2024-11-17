ZedUtils is a loose collection of micro-utilities useful for Project Zomboid mods.

## Methods

```lua
--- Prints a LuaCommand to the console.
---
--- @param module string
--- @param command string
--- @param player IsoPlayer | nil
--- @param args table
---
--- @return void
function ZedUtils.printLuaCommand(module, command, player, args) end

--- Delays a task by x ticks.
--- 
--- @param ticks number The amount of ticks delayed before invoking the callback. <br>NOTE: If ticks is zero then the callback is invoked immediately.
--- @param callback fun(): void The callback to invoke after the delay.
--- 
--- @return void
function ZedUtils.delay(ticks, callback) end
```
