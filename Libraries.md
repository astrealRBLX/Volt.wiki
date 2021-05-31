# Libraries
Libraries are a bit different than your regular Roblox modules. Rather than being required (via `require()`) when they are imported like other modules they are required upon server start (or whenever Volt gets required on the server). However, to access the library they should still be imported same as other modules.

## Importing Libraries
```lua
local Volt = require(game.ReplicatedStorage.Volt)
local InstanceBuilder = Volt.import('Libraries/InstanceBuilder')
```

## Library Constructors
Since these libraries are required upon server start there's a constructor you can provide to be called. For example:
```lua
local MyLibrary = {}

function MyLibrary.constructor()
  print('Hello world!')
end

return MyLibrary
```
This constructor gets called immediately after the library is required.

## Volt-Provided Libraries
Volt provides a few libraries for users. Settings can be found within the libraries.

### BetterWait
Simply import `BetterWait` and the default `wait()` function will be overridden. It is used exactly the same as the default `wait()` except it is significantly optimized. The original module was created by CloneTrooper1019.

### InstanceBuilder
Exactly like `BetterWait` all you have to do is import this module (no need to assign it a variable but you can if you'd like). It will override the default `Instance` class. Here's an example of using `InstanceBuilder`:
```lua
local somePart = Instance.new('Part').Name('I am a part!').Parent(workspace).Build()

-- Using InstanceBuilder as the normal Instance
local somePart = Instance.new('Part').Build()
somePart.Name = 'I am a part!'
somePart.Parent = workspace
```
Simply chain functions as the property names to set the properties. Calling `.Build()` at the end of a chain will return the instance itself.