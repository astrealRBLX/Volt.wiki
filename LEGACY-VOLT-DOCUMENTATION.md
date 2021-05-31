### NOTICE: This is the legacy documentation for Volt. If you are for some reason still using an older version of Volt use this documentation as Volt was completely reworked from version to version.

# Welcome to Volt
***Note: Please keep in mind Volt is still in pre-alpha stages and things are bound to be broken. Documentation may also be missing. The entire planned feature set for Volt is not currently available and is also still in development.*** 

## Getting Started
1. Download volt over [here](https://www.roblox.com/library/6869044733/Volt) and place it in `ReplicatedStorage`.
2. Configure your `Volt.Settings` file. Here you can select the paths to your libraries & services folders. There's also a debug option that will provide information in the output about how long Volt took to load on the server as well as each client.
3. That's it! You're ready to move onto the next section.

## Initializing Volt & Creating a Service
To begin using Volt you need to actually initialize it. This is done in a server script. The cool thing about Volt is that this is fairly straightforward and entirely optional. If your game doesn't use any Volt services then you can feel free to skip this step. You defined the path to your services & libraries in the `Getting Started` section so now you only need to do a few things to actually get Volt working.

Create your new server script and name it something like `VoltStartup`. Every time you have a script that uses Volt you'll start it like so:
```lua
local Volt = require(game.ReplicatedStorage.Volt).Server()
```
Notice the `.Server()` call at the end. This basically tells Volt that this particular script is running on the server. If you're doing something with Volt on the client you would call `.Client()`. Now that you have a server instance of Volt you can use the `import` function to import libraries. Let's say we want our game to have a service. We can import the `Service` library:

```lua
local Service = Volt.import('Service')
```

Pretty simple right? Now the `Service` library can do *a lot*. It was the inspiration behind creating Volt. After we've imported it we need to tell it to load all our services then call `.Begin()`. You only need to do this **once** in your game. So this script will be the only time you'll be loading and beginning the `Service` library. Here's how to do that:
```lua
Service.BulkLoad()
Service.Begin()
```

If you ran that code right now nothing would happen because no services currently exist. Let's actually create a service now. So to create a service simply make a module script within your `Services` folder. In this example a `MoneyService` is created.

First let's look at a full service and then we'll break down the various parts of it:
```lua
local MoneyService = {
	name = 'MoneyService',
	public = {
		players = {},
		client = {}
	}
}

function MoneyService:OnAwake()
	print('MoneyService has awoken.')
	game.Players.PlayerAdded:Connect(function(plr)
		MoneyService.public.players[plr] = 0
	end)
end

function MoneyService:OnStart()
	print('MoneyService has started.')
end

function MoneyService.public:Add(plr, amount)
	self.players[plr] += amount
end

function MoneyService.public.client:GetMoney(plr)
	return self.players[plr]
end

return MoneyService
```
So this might look overwhelming at first but it's actually pretty simple. First we define our service table. We'll specify that the name of the service is `MoneyService`. We then provide a `public` table. Every service requires both a name and public table. Within the public table a client table is also created which is also required. The client table is exposed to the client instance of Volt.

You might then notice two unique methods `:OnAwake()` and `:OnStart()`. This is part of the order that Volt executes tasks in. First Volt will asynchronously call `:OnAwake()` on all services then it will asynchronously call `:OnStart()`. So in `:OnAwake()` we connect the `PlayerAdded` event and just say that when a player joins the game their money gets set to 0.

We then create two more methods. One within the public table and one within the client. The `Add` method simply adds a provided amount to a player's money. The `Get` method returns the money of a player. What's actually happening behind the scenes here is a `RemoteFunction` is generated for all function(s) within the client table and some metamethod magic is used to turn it into a function. So now in a local script we can write:
```lua
local Volt = require(game.ReplicatedStorage.Volt).Client()
local Service = Volt.import('Service')
local Money = Service.Get('MoneyService')

print(Money.GetMoney(game.Players.LocalPlayer)) --> Prints 0
```
**NOTE:** Please notice how `GetMoney()` was called with dot notation rather than a colon. This is intentional and how you are expected to call client methods from the client. Opposite to this, the server is expected to use colon notation.

## Bridge
Bridge is a library for Volt with the intention of simplifying the client/server boundary. Just import it and use as shown:
```lua
-- Server
local Volt = require(game.ReplicatedStorage.Volt).Server()
local Bridge = Volt.import('Bridge')

local myBridge = Bridge.new('Test', Bridge.Types.OPPOSITE)
```
```lua
-- Client
local Volt = require(game.ReplicatedStorage.Volt).Client()
local Bridge = Volt.import('Bridge')

Bridge.Get('Test'):Connect(function()
  print('From server -> client!')
end)
```
## Custom Libraries
Still aren't satisfied with Volt's current features? Why not take a look at making your own libraries! Libraries are simple and incredibly powerful. Here's an example:
```lua
local MyLibrary = { id = 'my-library' }

function MyLibrary.IsThisTheServer()
  return not MyLibrary.Volt.isClient
end

function MyLibrary.OnImport()
  print('I got imported!')
end

return MyLibrary
```
Libraries, similar to services, have a table that defines them. You need to provide an `id`. This is how dependencies are handled in Volt. Yes you heard that right libraries can have dependencies. We'll get into that in a second. Another attribute you can assign your library table is `serverSideOnly` (true/false). If this is true your library can only be imported on the server. You'll also notice the `OnImport` function. This gets called whenever a library is imported. There's also a `.OnLoaded()` function that gets called upon its initial load. This means once for the server regardless of how many scripts import it and several times for the clients (each time a client requires() the library).

Let's talk about dependencies. This is a neat little feature that libraries in Volt have. You can actually assign dependencies that each library needs to function. For example:
```lua
local MyLibrary = { id = 'my-library', dependencies = {'bridge'} }
```
Each dependency is just a string containing the id of the library. Once a library is loaded it gets injected with its respective dependencies. Therefore the example above can call the `Bridge` dependency like so:
```lua
MyLibrary.Bridge
```
Volt itself also gets injected into each library. You have access to `.import()`, `.isClient`, `.Settings`, and `.debugMsg()`.