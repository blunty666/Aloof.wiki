For Aloof to run our program, it needs to know 2 things, the classes it needs to load, and the class it needs to use to start the program.

We let it know the classes it needs to load by passing a semi-colon delimited string of folders to add classes from.
In the case of our tutorial, this would be the **AloofTutorial/classes** folder.

The class Aloof uses to start our program needs to include a Main function that Aloof will call to start our program, hence we call it our 'Main' class, in our example the most basic 'Main' class will look like this:
```lua
package = "blunty666.aloof_tutorial"

class = "Main"

methods = {
	Main = function(self)
		-- this is the starting function Aloof will call to run our program
		print("Welcome to the Aloof Tutorial program")
	end,
}
```
We will save this class as **AloofTutorial/classes/Main.lua**

Bringing this all together we can now create the start file for our program where we let Aloof know how to run our program:
```lua
local PROGRAM_PATH = fs.getDir(shell.getRunningProgram())
local classPath = fs.combine(PROGRAM_PATH, "classes")
shell.run("aloof/run.lua", classPath, "blunty666.aloof_tutorial.Main")
```
We start off by getting the running directory, in our current example this would be the AloofTutorial folder.
We then run the aloof program **aloof/run.lua** passing the class path as the first argument, and the 'Main' class as the second.
We will save this file as **AloofTutorial/run.lua** and when we run this file we should see the output:
```
Welcome to the Aloof Tutorial program
```

We have now just ran our first Aloof program!

Next
Prev
