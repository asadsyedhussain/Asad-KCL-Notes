
**Methods** in Java are written with a return type, method name, parameter type and parameter name in the format ```returnType methodName(paramType paramName)```. For a **void return type**, the return type is just ```void```. 

Examples: ```void insertMoney(int amount)``` and ```int getPrice()```

## Class definitions

Methods, classes and attributes have different levels of accessibility - either **public** or **private**.
- If **public**, it can be accessible within and out of an object.
- If **private**, it can only be called within an object.

A class is defined with a **scope** and a **name** followed by curly braces, like ```public class Car {}```. When naming a class, it is typically in the singular form, not plural. That's just a naming convention.

Its **fields** (aka **instance variables**) are then defined, like ```private int mileage```. The names of these fields should be expressive and avoid ambiguity as to what their purposes are.

The **constructor** method is the part of a class definition that is able to create new objects. It has the same name as the class. Its parameters define the object's initial state. In Java, the constructor method is written as ```new methodName(param1Type param1Name, param2Type, param2Name, ...)```.

Then it is followed by **methods** for the object's general usage. Methods implement the behaviour of objects. **Accessor methods** provide information about an object by returning values in fields. **Mutator methods** alter the state of an object by changing fields. Other sorts of methods accomplish a variety of tasks. The use of accessor and mutator methods protect fields by enforcing input validation, and the consequence of protecting the fields is known as supporting **encapsulation**.

Overall a class definition would look something like this:

```
public class Car
{
	
	private string colour;
	private int mileage;
	private int cost;
	private boolean engineLight;
	
	public Car(string newcolour, int newcost)
	{
		colour = newcolour;
		mileage = 0;
		cost = newcost;
		engineLight = False;
	}
	
	public string getColour()
	{
		return colour;
	}
	
	public void updateEngineLight(boolean newValue)
	{
		engineLight = newValue;
	}
	
}
```

## Conditional statements

**Conditional statements** enable the program to choose between different courses of action based on the outcome of a condition. E.g.:

```
if (balance > price) {
	// Some stuff
}
else {
	// Some different stuff
}
```

## Variables

**Variables** store different types of data. There are three types of variable:
- **Local variables:** They store values which are only accessible within the **scope** in which they are defined. Each block defines a new scope. Scopes can be nested. Scope is **static** (textual), but lifetime is **dynamic** (runtime). They are defined and have values assigned to them like ```int price; price = 100```.
- **Fields:** A type of local variable where the scope is the class in which they are made. They store values through the life of an object and are accessible throughout the class.
- **Parameters:** They store values given when a method is called to help a method complete its task. Each call to the method receives a fresh set of values, and parameters' values are short lived - i.e. they are destroyed when the method is complete.
