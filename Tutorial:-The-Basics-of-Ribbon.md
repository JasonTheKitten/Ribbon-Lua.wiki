If you have not read the "Getting Started" tutorial, please read that first.

Here are a few useful paths to remember. These paths can be edited in the launcher file.
* `<project>/[somefile].lua` - the launcher file (not a path configuration).
* `<project>/ribbon` - the ribbon installation.
* `<project>/app/app.lua` - the main code for your program.
* `<project>/app/crash.lua` - an override for Ribbon's default fatal error handling code.
* `/debug.log` - a file for debugging. Some stupid guy named EveryOS put it in the root directory of the computer, so you might want to change this path...

In a code file, you may obtain the current Ribbon instance by including the following code:

```local ribbon = require()```

You may import Ribbon modules with `ribbon.require`

For example: 

```local environment = ribbon.require "environment"```

You may import other files with either `ribbon.reqpath` or `loadfile`. Please note that `ribbon.reqpath` does not re-run the file when called multiple times.

For example:

```local myapi = ribbon.reqpath "${APP}/api/myapi"```

There are more arguments to this function, including whether you would like to disable Ribbon's path resolving system.
