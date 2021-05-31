# Getting Started

## Volt Installation
1. Get Volt [here](https://www.roblox.com/library/6892133318/).
2. Use the Toolbox to place it in your game under ReplicatedStorage.
3. That's it!

## Importing using Volt
Volt has a useful module made specifically for importing other modules. Think of it like require() except specifically made to interact with the Volt framework. Here's an example of using `import`:
```lua
local Volt = require(game.ReplicatedStorage.Volt)
local MyModule = Volt.import('MyModule')
```
In this example we assume `MyModule` is directly placed within `ReplicatedStorage`. That is the default root path for all imports. You can change this path in the Config module. What if the module was placed like so:

![image](https://user-images.githubusercontent.com/80359818/120235399-e4055580-c227-11eb-9ded-76e87c3236bb.png)

All you need to do to import it then is:
```lua
local MyModule = Volt.import('Some/Directory/MyModule')
```

### Reserved Module Keys
* `importable`: When attempting to import a module, if the module table has a key called `importable` set to false then Volt will error that the module cannot be imported. This is primarily used internally.
* `OnImport`: Called when the module is imported should be provided as a function.

### Priority Order
When importing a module it's important to note there's an order of directories in which Volt will check if it exists.
First Volt will check if when you called `import` you provided the optional second argument `from`. All `from` is is an instance that will temporarily override the root path when importing. If `from` is not provided then the set root in the Config will be checked. If that fails then Volt will check to see if the module exists within itself.

So to summarize order of priority:
1. `from` argument
2. Root path
3. Volt