## Static Variables + Methods ##
The static variables and methods of a class can be accessed without having to create an instance of that class.
In our example we can access the static members of MyFirstClass from the Main class quite easily.
Because they are part of the same package we don't have to worry about importing them using the 'imports' property, we can access them straight away as below:
```lua
package = "blunty666.aloof_tutorial"

class = "Main"

methods = {
	Main = function(self)
		-- this is the starting function Aloof will call to run our program
		print("Welcome to the Aloof Tutorial program")
		
		-- STATIC Variables + Methods
		local value = MyFirstClass.myFirstStaticVariable
		print("myFirstStaticVariable = ", value)
		
		print("Calling myFirstStaticMethod")
		MyFirstClass.myFirstStaticMethod("hello world")
	end,
}
```

## Instance Variables + Methods ##
However if we tried the above to access the instance variables and methods we would get an error as we first need to create an instance of MyFirstClass.
To do this in our Main class we can do the following:
```lua
package = "blunty666.aloof_tutorial"

class = "Main"

methods = {
	Main = function(self)
		-- this is the starting function Aloof will call to run our program
		print("Welcome to the Aloof Tutorial program")
		
		-- STATIC Variables + Methods
		local staticValue = MyFirstClass.myFirstStaticVariable
		print("myFirstStaticVariable = ", staticValue)
		
		print("Calling myFirstStaticMethod")
		MyFirstClass.myFirstStaticMethod("hello world")

		-- CREATING an Instance
		local myFirstClass = MyFirstClass() -- create an instance of MyFirstClass
		
		-- INSTANCE Variables + Methods
		local instanceValue = myFirstClass.myFirstInstanceVariable
		print("myFirstInstanceVariable = ", instanceValue)
		
		print("Calling myFirstInstanceMethod")
		myFirstClass.myFirstInstanceMethod("hello world")
	end,
}
```