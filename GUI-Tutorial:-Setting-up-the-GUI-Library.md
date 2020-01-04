The Ribbon GUI Library is currently under heavy development, and is subject to change.

This tutorial will help you get started with building GUIs.

To start off with, we need to create some template code. It is as follows:
```
local ribbon = require()

local basecomponent = ribbon.require "component/basecomponent"
local class = ribbon.require "class"
local statics = ribbon.require "statics"

local COLORS = statics.get("colors")

local running = true
local baseComponent, viewport = class.new(basecomponent.BaseComponent):getComponents()

--Your code here

--Main
while running do
	baseComponent:renderUpdated()
	coroutine.yield()
end)
ctx.clear(COLORS.BLACK)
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