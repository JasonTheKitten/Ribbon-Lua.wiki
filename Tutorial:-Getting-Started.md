# Getting Started
If you have not used Ribbon before, you have come to the right place.

Ribbon uses a library modeled after that of Lua 5.2.
OC and CC interfaces may not be available unless explicitly requested by the program, depending on your setup.

One day, there will be a program to set up your app.
For now, clone this repo into a folder called ribbon inside a folder named after your project.
Rename `sample.lua` to have the same name as your app's root folder, and move it directly into your app's root folder. This file will be referred to as the launcher file.

If using git, remove `app` and instead add `ribbon` from/to your `.gitignore` file. Later, we will discuss how you can put Ribbon in a separate folder than your app.

In the directory you have cloned, create a folder named `app`.
In this file, create a file called `app.lua`.
This file will be the one were we place all of our code for now, and will be referred to as the app file.

In the app file, you can write `print("Hello, World!")`.
If all goes well, attempting to run the launcher file will print a loading message followed by `Hello, World!`

At this point, you may wonder why your code must be in `app/app.lua`. This path is defined in the launcher file. We will discuss later how you may edit paths in the launcher file.