Readonly is a simple method that embeds tables within another table with metatable configuration to prevent changes to values, effectively making tables freeze, or become *read-only*. This is useful for packet information and module libraries to prevent tampering.

## Example: Data Tampering.
```lua
local readonly = require 'asledgehammer/util/readonly';

local ourTable = readonly({
    message = 'foobar'
});

-- (Errors out as 'Attempt to modify read-only object.')
ourTable.message = 'We modified your message. kthx bye! =D';
