The Ribbon GUI Library is currently under heavy development, and is subject to change.

This tutorial will help you get started with building GUIs.

To start off with, we need to create some template code. It is as follows:
```
local ribbon = require()

local basecomponent = ribbon.require "component/basecomponent"
local class = ribbon.require "class"
local statics = ribbon.require "statics"
local process = ribbon.require "process"

local BlockComponent = ribbon.require("component/blockcomponent").BlockComponent
local Button = ribbon.require("component/button").Button
local Label = ribbon.require("component/label").Label

local COLORS = statics.get("colors")

local running, doRefresh = true, false
basecomponent.execute(function(gd)
	local baseComponent = class.new(basecomponent.BaseComponent, ctx, process)
	local viewport = baseComponent:getDefaultComponent()
	
        --Your code here

	--Main
	baseComponent:render()
	coroutine.yield()
	while running do
		coroutine.yield()
		if doRefresh or baseComponent:update() then 
			baseComponent:render()
			doRefresh = false
		end
	end
	
	ctx.clear(COLORS.BLACK)
end)
```

The code required to setup a GUI will be reduced in later versions of Ribbon.
