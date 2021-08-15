# How to install into game

_This is very simple and easy, download the [Module](https://www.roblox.com/library/7259589664/CACModule) and import it into the game, the [Module](https://www.roblox.com/library/7259589664/CACModule) itself goes into the ReplicatedStorage._



**How to set up?**

***
**Step 1: Creating the Communicator**

* Create a LocalScript and insert it inside the StarterPlayerScripts

**Step 2: Adding the Callers**

* Inside the script require the CACModule and add a variable to grab your character

```lua
 local CAC = require(game.ReplicatedStorage.CACModule);
 local plr = game.Players.LocalPlayer;
 local char = plr.Character or plr.CharacterAdded:Wait();
```
__Cool! Now we've created our Variables, now to actually enable the Anti-Cheat!__

**Step 3: Enabling the Anti-Cheat**

* Now we can Enable our Anti-Cheat

```lua
 local CAC = require(game.ReplicatedStorage.CACModule);
 local plr = game.Players.LocalPlayer;
 local char = plr.Character or plr.CharacterAdded:Wait();
 
 CAC.Enabled(true);
```

* After so, now you can enable any other Anti-Cheat you want to have in your game. For ex:

```lua
 local CAC = require(game.ReplicatedStorage.CACModule);
 local plr = game.Players.LocalPlayer;
 local char = plr.Character or plr.CharacterAdded:Wait();

 CAC.Enabled(true);
 CAC.flyAC(true,200,char);
```

__More info on what the Paramaters are in our__ [API Reference](https://github.com/CAC-Development/CAC/wiki/API-Reference)!