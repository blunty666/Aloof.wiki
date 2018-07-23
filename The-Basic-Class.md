A class is a Lua file with several properties defined within it.

## The Class Property ##
The most basic class only has a name (in Aloof class names must start with a capital letter), e.g.
```lua
class = "MyFirstClass"
```
But that's not very interesting so let's add a bit more.

## The Package Property ##
Firstly we can group classes together into packages. This helps to keep things organised and becomes important when we have different classes across different packages that we want to access from within our current class. This is why package names need to be as unique as possible. Package names must be lowercase with letters, numbers, and underscores only, with sub-package names separated by full stops. For this package I will use my username, along with the name 'aloof-tutorial'.
So now we have out class as:
```lua
package = "blunty666.aloof_tutorial"

class = "MyFirstClass"
```
This would give our class the full class name of **blunty666.aloof_tutorial.MyFirstClass**

This class still doesn't do much so let's add some variables.

## Variables ##
### Static Variables ###
We can add static variables by adding the following to the class:
```lua
static = {
	variables = {
		myFirstStaticVariable = 100,
	},
}
```
This adds a static variable called **myFirstStaticVariable** with the starting value of **100**
Static variables are shared throughout the class and any instances of the class, changing the value of myFirstStaticVariable from one instance will change it for all instances of the class.

### Instance Variables ###
We can add instance variables by adding the following to the class:
```lua
variables = {
	myFirstInstanceVariable = "hello world",
}
```
This adds an instance variable called **myFirstInstanceVariable** with the starting value of **"hello world"**
Instance variables are unique to each class instance, changing the value of myFirstInstanceVariable in one instance will not change it in any others. Instance variables cannot be accessed without first creating an instance of the class.

Note: If we want to create a variable with a 'nil' starting value, we currently have to define it as:
```lua
variable = NIL
```
This let's Aloof know this variable is there as if it was set to 'nil' it would miss it when building the class.

## Methods ##
We can also define static and instance methods in the same way:
```lua
static = {
	methods = {
		myFirstStaticMethod = function(out)
			print("myFirstStaticMethod =  ", out)
		end,
	},
}

methods = {
	myFirstInstanceMethod = function(out)
		print("myFirstInstanceMethod =  ", out)
	end,
}
```

## The MyFirstClass Class ##
Putting that all together we now have:
```lua
package = "blunty666.aloof-tutorial"

class = "MyFirstClass"

static = {
	variables = {
		myFirstStaticVariable = 100,
	},
	methods = {
		myFirstStaticMethod = function(out)
			print("myFirstStaticMethod =  ", out)
		end,
	},
}

variables = {
	myFirstInstanceVariable = "hello world",
}

methods = {
	myFirstInstanceMethod = function(out)
		print("myFirstInstanceMethod =  ", out)
	end,
}
```

We can now save this file as our first class. We will save it as **AloofTutorial/classes/MyFirstClass.lua**

Now we want to be able to use this class in our first program, to do this we need to let Aloof know how to start and run our program.

Next ->