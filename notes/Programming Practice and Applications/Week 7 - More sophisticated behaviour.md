## The Java class library and packages

There are thousands of prebuilt, often inter-related classes and tens of thousands of methods organised into packages. You just need to know key classes by name and how to look up others. Then you'll slowly find yourself learning more of the classes as you gain programming experience.

Library classes are brought in with an `import` statement, except classes in the `java.lang` library (which contains classes like `String`) which are imported automatically. E.g.:

```Java
// A specific class like
import java.util.ArrayList;
// ... or every class in the library like
import java.util.*;
```

This does not insert source code into your file. Libraries should be available on the computer that the code is being executed on.
## Interface vs implementation

**Interface** describes what is shown in documentation - all the details of something. The standard for making (HTML) documentation makes use of a tool called `javadoc`. The official Java documentation shows:
- Class names.
- General descriptions.
- Constructors.
- Methods.
- Parameters.
- Return types.
- What a class/method does.
They do **not** include:
- Private fields.
- Private methods.
- Source code.
... though you can typically read the source code of a library if it's open source.

**Implementation** is what's hidden from the documentation - i.e. how the code fundamentally works.

This is an application of **abstraction** - you only need to understand a class's interface to use it.

There is a concept called **information hiding** which makes use of **access modifiers**.
- **Public** elements are accessible to other classes. Only methods intended for external use should be public.
- **Private** elements are accessible only within the same class. By default, you should make a class's fields private.
Hiding an object's internal data and workings increases module independence, making large systems easier to maintain.
## Key library classes and collections

Parameterised/Generic classes use type placeholders in documentations (e.g. `ArrayList<E>`) that are replaced by real types in your code (e.g. `ArrayList<String>`). Lists, sets and maps are types of collections that are different ways to group objects - you'll see them in the second word of class names.
### Strings and immutability

Methods:
- `startsWith`
- `endsWith`
- `contains`
- `indexOf`
- `substring`
- `toUpperCase`
- `toLowerCase`
- `trim`
- `split`
- ... etc. See [the Java docs.](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

Strings are **immutable**, which means that once created `String` objects cannot be changed in place. The above methods that "transform" it effectively create a new `String` object.
### Random

Requires `import java.util.Random`. It is used to generate random integers, doubles and booleans. You create a new `Random` object which can be used to do this. E.g.:

``` Java
import java.util.Random;
import java.util.ArrayList;

ArrayList<String> list = new ArrayList<>();
list.add("hi");
list.add("omg");
list.add("ilysm <3");

Random rand = new Random();
String response = list.get( rand.nextInt( list.size() ) );
```
### HashSet

A HashSet stores a collection of unique elements and automatically ignores duplicates. Works similarly to an `ArrayList`, but refuses to add duplicates and isn't indexed.
### HashMap

A HashMap stores "key + value" pairs and  takes two type parameters when an object is instantiated, e.g:

```Java
HashMap<String, String>;
```
### Wrapper classes and autoboxing

Generic collections can only store objects, not primitive types. However, every primitive type has a corresponding wrapper class to wrap its value into an object, e.g.:
- `int` $\to$ `Integer`
- `char` $\to$ `Character`
- `float` $\to$ `Float`
**Autoboxing** automatically wraps a primitive into an object when added to a collection. **Unboxing** automatically extracts the primitive value back out.
## Writing documentation (`javadoc`)

Your classes should be documented the same way library classes are. The implementation shouldn't need to be read for other people to use the classes.
### Class-level comments

Should include:
- A comment describing the overall purpose and characteristics of the class.
- A version number.
- Author names.
- Documentation for each constructor and each method.

Looks like this:

```Java
/**
 * Description of class
 *
 * @author Asad Hussain and Michael Kollig
 * @version 1.0 (04/12/2026)
 */
```
### Method-level comments

Should include:
- Parameter names.
- A description of the purpose and function of the method.
- A description of each parameter.
- A description of the value returned.

Looks like this:

```Java
/**
 * Method description
 * @param param1 This parameter does...
 * @return This is what's returned:...
 */
public String method1(String param1) {
	//...
}
```
## Class-level members and constants

### Class variables (`static`)

A **class variable** is shared between all instances of a class. It actually belongs to the class and exists independent of any instances. It is designated by the `static` keyword. Public static variables are accessed via the class name, e.g.:

```Java
public class Class1
{
	public static String var1 = "hi";
	// ...
}

public class Class2
{
	private String var2;
	
	public Class2()
	{
		var2 = Class1.var1;
	}
}
```
### Class methods (`static`)

Similar to class variables, you can add `static` to a method's definition so it belongs to the class:

```Java
public static void method1()
{
	//...
}
```

However, a static method exists independent of any instances. As such, they cannot access instance fields within their class and cannot call instance methods within their class. They can access static variables, though.
### Constants (`final`)

A **constant** is a variable with a fixed, unchangeable value. It is denoted with the keyword `final` and can be chained with `static` like:

```Java
public static final String VAR1 = "hi";
```

In naming convention, constant variable names are in all caps.