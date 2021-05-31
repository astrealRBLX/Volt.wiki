# Executables
These are the bread and butter of Volt. If you're familiar with other frameworks such as AGF & Knit think of executables as a replacement for Services & Controllers as well as server & local scripts. They are *powerful*.

## Background Information
When Volt was being created the idea was to create a game framework that focused on organization and gave users the ability to manipulate the control flow of their games. How Roblox currently works is that your server scripts are called in a random order. You have no control over which gets called first, second, third, etc. What if you could control this though? That's where Volt comes in and introduces executables.

## Creating an Executable
All an executable really is is a module script. In the module table though it requires a `Name` property. This is used internally to allow you to access executables from other executables. There's also a `OnExecute` function every exe should have but is optional. Same goes for the `Async` property which determines whether an executable will run asynchronously or not. Here's an example of a basic exe:
```lua
local MyExe = { Name = 'MyExe', Async = false }

function MyExe.OnExecute()
  print('Executed!')
end

return MyExe
```

## Organizing Executables
Organizing your executables is important. That's what Volt is all about after all. While Volt doesn't require you to follow a specific organization pattern it is recommended you create a folder containing the server-side and client-side executables appending their respective side to their names. For example:

![image](https://user-images.githubusercontent.com/80359818/120240103-c2a76800-c22d-11eb-907d-37edaf763d2e.png)

Once again this is entirely optional but is the pattern found to be best when organizing your game.

## Executing Executables
Executing your executables is very straightforward. Smaller games might make their games up of only executables. In that case you really only need a single server script to handle your game's control flow. Here's how you can execute your executables:
```lua
local Volt = require(game.ReplicatedStorage.Volt)
local PlayerMoney = Volt.import('Money/PlayerMoney.Server')

-- Control flow of the server
Volt.Server.Execute({
  PlayerMoney,
}, false)
```
The second argument of the `Execute` function is optional and defaults to `false`. It defines whether all the executables in the first argument are ran in their own threads. If this is `false` but the `Async` property of an executable is `true` the executable will be ran asynchronously regardless.

### Client Executables
These are ran exactly the same as the server except using the `Client` table of Volt. You are expected to run these within a local script, the `Client` table is not accessible to the server and vice versa.
```lua
local Volt = require(game.ReplicatedStorage.Volt)
local PlayerMoney = Volt.import('Money/PlayerMoney.Client')

-- Control flow of the client
Volt.Client.Execute({
  PlayerMoney,
}, false)
```