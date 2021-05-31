# Bridges
Bridges are used to communicate between the client & server. They replace the need for the creation of remote events & functions.

## Creating a Bridge
Bridges are expected to be created within an executable. Here's a server executable creating a bridge:
```lua
local MyExe = { Name = 'MyExe', Async = false }

local function RegisterBridges()
  MyExe.Volt.RegisterBridge('MyBridge', function(player)
    print('From client to server!')
  end)
end

function MyExe.OnExecute()
  RegisterBridges()
end

return MyExe
```
Here's the client getting the bridge and firing it:
```lua
local MyExe = { Name = 'MyExe', Async = false }

function MyExe.OnExecute()
  MyExe.Volt.GetBridge('MyBridge'):Fire()
end

return MyExe
```

### Server -> Client
Going server to client is also possible. All bridges must be registered on the server including these. So within your `RegisterBridges` function or wherever else you register your bridges you can just do:
```lua
local someBridge = MyExe.Volt.RegisterBridge('DoStuff')

-- Somewhere else in your executable if you want to fire the bridge:
someBridge:Fire(player) --> Passing in a client to fire the bridge on is required
```
On the client executable in `OnExecute`:
```lua
MyExe.Volt.GetBridge('DoStuff'):Hook(function()
  print('From server to client!')
end)
```

## Organizing Bridges
Similar to `import` bridges use Volt's directory system. So let's say you wanted to register a bridge called `MyBridge` under a folder called `SomeBridges` under another folder called `MyExe`. This is easy:
```lua
MyExe.Volt.RegisterBridge('MyExe/SomeBridges/MyBridge')
```
If you press `Play` you can actually see Volt created all these directories and the bridge instance (a remote function):

![image](https://user-images.githubusercontent.com/80359818/120241532-f3d56780-c230-11eb-8c5e-1f8d64fb0617.png)

**Note: Bridges are not bound to their executables. What this means is you can actually get and use a bridge from another executable!**