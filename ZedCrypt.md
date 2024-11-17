ZedCrypt is a simple key-expanded cypher library for Project Zomboid mods. A fast & weak encryption support is needed for Project Zomboid's Lua environment because it is slow and doesn't provide exposed crypto libraries from the Java Runtime Environment.

To use the library, require as follows:

```lua
-- Import the library as a module.
local ZedCrypt = require 'asledgehammer/network/ZedCrypt';
```

## Constants
- **DEFAULT_STEPS** - The Default amount of steps for coroutine-processing.
    > **NOTE**: If ran on the server, the default steps is multiplied by 8. (Server TPS is way lower than clients) I'd strongly recommend you do the same if you provide your own step values on the client and server-side.

## Encrypt
```lua
--- Immediately encrypts data using a key.
--- 
--- @param data string The data to encrypt.
--- @param key string The key used to encrypt the data.
--- 
--- @return void
ZedCrypt.encrypt(data, key);

--- Passively encrypts data using a key over a coroutine.
--- 
--- @param data string The data to encrypt.
--- @param key string The key used to encrypt the data.
--- 
--- @return thread The coroutine thread to process each tick. Returns the encrypted result as a string when completed.
ZedCrypt.encryptAsync(data, key, steps);
```

## Decrypt
```lua
--- Immediately decrypts data using a key.
--- 
--- @param data string The data to decrypt.
--- @param key string The key used to decrypt the data.
--- 
--- @return void
ZedCrypt.decrypt(data, key);

--- Passively decrypts data using a key over a coroutine.
--- 
--- @param data string The data to decrypt.
--- @param key string The key used to decrypt the data.
--- 
--- @return thread The coroutine thread to process each tick. Returns the decrypted result as a string when completed.
ZedCrypt.decryptAsync(data, key, steps);
```

## Example: Encrypt Async

```lua
--- Runs a thread until completion.
--- 
--- @param thread thread The coroutine to run.
--- @param callback fun(result: any): void The result-callback when the thread completes.
--- 
--- @return void
local function run(thread, callback)

    local onTick = nil;
    onTick = function()

        if coroutine.status(thread) ~= 'dead' then

            -- Execute the next pass.
            local success, r = coroutine.resume(thread);

            -- Handle failure of the thread here.
            if not success then
                error(result);
                Events.OnFETick.Remove(onTick);
                Events.OnTickEvenPaused.Remove(onTick);
                return;
            end
            
            -- If a result is returned then assign it.
            result = r;

        else
            print('[WARNING]: Coroutine died unexpectedly without result!!!');
            Events.OnFETick.Remove(onTick);
            Events.OnTickEvenPaused.Remove(onTick);
        end

        -- The job is not complete.
        if not result then return end

        Events.OnFETick.Remove(onTick);
        Events.OnTickEvenPaused.Remove(onTick);

        -- Handle result here
        callback(result);

    end

    Events.OnFETick.Add(onTick);
    Events.OnTickEvenPaused.Add(onTick);
    
end


-- Create the coroutine thread.
local thread = ZedCrypt.encryptAsync('{"message":"foobar"}', 'foobar_key');

run(thread, function(result)
    print('Result: ' .. tostring(result));
end);
```