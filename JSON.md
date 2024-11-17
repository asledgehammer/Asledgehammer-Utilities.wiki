A simple JSON parser is provided, thanks to rxi from 2020. Modifications were made to 
make this library work in Project Zomboid's Kahlua environment.

To use the library, require as follows:

```lua
-- Import the library as a module.
local JSON = require 'asledgehammer/util/json';
```

## Methods

```lua
--- @param tbl table The table-object to serialize into a JSON-encoded string.
--- 
--- @return str The result JSON-encoded string.
function JSON.stringify(tbl) end

--- @param str string The JSON-encoded string to deserialize.
--- 
--- @return table The result Lua table object.
function JSON.parse(str) end
```

## Notes
- Do not provide data linking back to itself through references as these will not serialize 
in the JSON library and are handled as errors.
- Userdata and threads will simply be printed out as their names. These cannot be handled 
as data.