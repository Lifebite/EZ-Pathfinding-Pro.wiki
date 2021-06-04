# Thanks for considering EZ Pathfinding Pro!

## Setting up the module.

Download the module here before starting: https://www.roblox.com/library/6909680501/EZ-Pathfinding-Pro
Once downloaded, go to "Your Models" in the toolbox and click on the model. This will insert it into your game. Don't mess with it unless you know what you are doing.

Next, find your desired npc (this can be a rig or a part) that will be moving to a location. Insert a script into it and type this into it:

local WorkSpace = game:GetService("Workspace")
local module = require(WorkSpace:FindFirstChild("MainModule"))

local path = module.new(script.Parent, WorkSpace.Part)

path.Move()

This is just a test code so don't use it in your final product. Modifications/revisions may be made to improve the quality and efficiency of the script. Read through the documentation to learn how the module works so that you can use it properly.
