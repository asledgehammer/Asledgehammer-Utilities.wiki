Primitive is a library I wrote while experimenting with ways to write encryption, comprising with pseudo-number integers using metatable magic.

## Unsigned Types:
- **UINT8** - Unsigned byte. `BYTE`
    - `TYPE = 'uint8'`
    - `BIT_SIZE = 8`
    - `MIN_VALUE = 0`
    - `MAX_VALUE = 255`
- **UINT16** - Unsigned short. `WORD`
    - `TYPE = 'uint16'`
    - `BIT_SIZE = 16`
    - `MIN_VALUE = 0`
    - `MAX_VALUE = 65535`
- **UINT32** - Unsigned integer. `DWORD`
    - `TYPE = 'uint32'`
    - `BIT_SIZE = 32`
    - `MIN_VALUE = 0`
    - `MAX_VALUE = 4294967295`

## Signed Types:
- **INT8** - Signed byte. `BYTE`
    - `TYPE = 'int8'`
    - `BIT_SIZE = 8`
    - `MIN_VALUE = -127`
    - `MAX_VALUE = 128`
- **INT16** - Signed short. `WORD`
    - `TYPE = 'int16'`
    - `BIT_SIZE = 16`
    - `MIN_VALUE = -0x7FFF`
    - `MAX_VALUE = 0xFFFF`
- **INT32** - Signed integer. `DWORD`
    - `TYPE = 'int16'`
    - `BIT_SIZE = 16`
    - `MIN_VALUE = -2147483647`
    - `MAX_VALUE = 2147483648`

## Constants
- `TYPE` - The type-id of the `TableNumber`.
- `BIT_SIZE` - The size of the number in bits.
- `MIN_VALUE` - The minimum-possible value of the number.
- `MAX_VALUE` - The maximum-possible value of the number.

## Example: Overflow Addition
```lua
-- Import int8
require 'asledgehammer/primitive/int8';

-- Create our values to compare.
local byte1 = int8(128);
local byte2 = int8(128);

-- Overflow addition.
local byte3 = int8(byte1 + byte2);

-- Prints:
-- byte1=128, byte2=128, byte3=-127
print(
         'byte1=' .. tostring(byte1) 
    .. ', byte2=' .. tostring(byte2) 
    .. ', byte3=' .. tostring(byte3)
);
```

# TableNumber
TableNumber is a utility class that wraps Lua number values and handles them as table-stored values. This is to work with the primitive library above. We'll need to know if the value is a table and if this is specifically a table-wrapped number to handle it properly in the metatable.

## Methods

```lua
--- Returns the value from a TableNumber or number.
--- 
--- @param value number|table
--- @param name string? (Default is 'value')
---
--- @return number The numeric value.
TableNumber.getValue = function(value, name) end

--- @param value table | number The value to check, either a numeric value or a table.
function TableNumber.isTableNumber(value) end

--- @param value table|number The value to test.
---
--- @return number The number of bits the value needs to store.
function TableNumber.getBitCount(value) end
```