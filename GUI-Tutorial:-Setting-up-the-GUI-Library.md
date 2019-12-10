The Ribbon GUI Library is currently under heavy development, and is subject to change.

This tutorial will help you get started with building GUIs.

To start off with, we need to create some template code. It is as follows:
```
local ribbon = require()

local basecomponent = ribbon.require "component/basecomponent"
local class = ribbon.require "class"
local statics = ribbon.require "statics"
local process = ribbon.require "process"

local COLORS = statics.get("colors")

local running, doRefresh, doGraphicsRefresh = true, true, true
basecomponent.execute(function(gd)
	local ctx = gd()
	local baseComponent = class.new(basecomponent.BaseComponent, ctx, process)
	local viewport = baseComponent:getDefaultComponent()
	
        --Your code here

	--Main
	while running do
		if doRefresh or baseComponent:update() then 
			baseComponent:render()
			doRefresh, doGraphicsRefresh = false, false
		elseif doGraphicsRefresh then
			baseComponent:renderGraphics()
			doGraphicsRefresh = false
		end
                coroutine.yield()
	end
	
	ctx.clear(COLORS.BLACK)
end)
```

The code required to setup a GUI will be reduced in later versions of Ribbon.

The functionality of this code is as follows:
1. Get the Ribbon object
2. Import required modules
3. Get the static list of colors, to avoid magic numbers
4. Define doRefresh - which indicates if the screen has been update - and running - which indicates if the application has not been closed.
5. Set up the system that automatically manages our displays
6. Get the component system associated with the default display and events. Create a new component.
7. Execute your code
8. While your application is running, redraw the application if it has been updated or resized, and then process any event listeners registered by your application.
9. Once the application has finished running, clear the screen, exit the context manager, and then end the program.