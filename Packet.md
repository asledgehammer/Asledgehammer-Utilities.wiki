Packet is a library that wraps `OnClientCommand` and `OnServerCommand` data sent through Project Zomboid's LuaNetwork API, providing additional tools and resources for mods to manage and secure data when sent over the network.

To use the library, require as follows:

```lua
-- Import the library as a module.
local Packet = require 'asledgehammer/network/Packet';
```

## Constructor
The constructor for packet objects are as follows:
- **module** - `string` The name of the module listening for the packet.
- **command** - `string` The packet's ID.
- **data** - `table` The args-like Lua table passed containing the contents of the packet.

```lua
local packet = Packet(module, command, data);
```

## Fields
- **module** - `string` The module of the packet.
- **command** - `string` The command or ID of the packet.
- **data** - `table` The contents of the packet packaged as a Lua table.
- **encrypted** - `table | nil` If encrypted, the packet's encrypted data is stored here.

## Transmission
To send the packet from client to server, use this:

```lua
--- Sends the packet to the server.
--- 
--- @return void
packet:sendToServer();
```

Pretty simple, right? Sending players packets from the server is also simple:
- player - The IsoPlayer object of the player.

```lua
--- Sends the packet to a player.
--- 
--- @param player IsoPlayer The player to send the packet.
--- 
--- @return void
packet:sendToPlayer(player);
```

## Encryption
Packet exists not only to store information that could be sent multiple times. Encryption is also supported for packets. This keeps other mods and compromised clients using hacks from sniffing out their contents. 

- **key** - The key required to encrypt & decrypt the packet.
- **callback** - The function called once the packet is fully processed. 
    > **NOTE**: The Packet object is passed as the first parameter to the callback function.
- **options** - (Optional) A Lua table with the argument **priority** that's either:
    - **PRIORITY_IMMEDIATE** - The packet is processed immediately in one tick. For larger packets this could freeze the game somewhat.
    - **PRIORITY_NORMAL** - `Default` The packet is processed over a period of ticks
using a coroutine. For larger packets this is ideal as the game doesn't freeze.
```lua

--- @param key string The key to encrypt the packet.
--- @param callback fun(packet: Packet): void The function called once the packet is encrypted.
--- @param options { priority: 0 | 1 } | nil (Optional) Options for processing the packet.
--- 
--- @return void
packet:encrypt(key, callback, options);

--- @param key string The key to decrypt the packet.
--- @param callback fun(packet: Packet): void The function called once the packet is decrypted.
--- @param options { priority: 0 | 1 } | nil (Optional) Options for processing the packet.
--- 
--- @return void
packet:decrypt(key, callback);
```

> **NOTE**: Make sure to take care in keeping your keys safe. If your key is known, other mods can read your data!

## Example: Foobar

This is a ping-pong *"message-response"* example where the client starts the conversation and the server responds. In this example, the packets are encrypted to protect their contents.

### Client-Side:
```lua
-- (In some event)
Events.SomeEvent.Add(function()
    
    -- Create the packet.
    local packet = Packet('foobar_example', 'foobar', {
        message = 'foo'
    });

    -- Encrypt before sending to the server.
    packet:encrypt('foobar_key', function()
        packet:sendToServer();
    end);

);

Events.OnServerCommand.Add(function(module, command, args)

    -- Make sure that only packets on our module are handled.
    if module ~= 'foobar_example' then return end

    -- Create the packet.
    local packet = Packet(module, command, args);

    -- Decrypt the packet & figure out what it is and how to handle it.
    packet:decrypt('foobar_key', function()

        if packetReceived.command == 'foobar' then
            print('[Foobar] :: The server replied with: ' .. packet.data.message);
        else
            print('[Foobar] :: Received unknown packet: ' .. packet.command);
        end

    end);

end);
```

### Server-Side:
```lua
Events.OnClientCommand.Add(function(module, command, player, args)

    -- Make sure that only packets on our module are handled.
    if module ~= 'foobar_example' then return end

    local packetReceived = Packet(module, command, args);
    packetReceived:decrypt('foobar_key', function()

        if packetReceived.command == 'foobar' then

            print('[Foobar] :: The client said: ' .. packetReceived.data.message);

            local packetResponse = Packet('foobar_example', 'foobar', {
                message = 'bar'
            });

            -- Encrypt & Send repsonse message to the player.
            packetResponse:encrypt('foobar_key', function()
                packetResponse:sendToPlayer(player);
            end);

        else
            print('[Foobar] :: Received unknown packet: ' .. packet.command);
        end

    end);

end);
```
