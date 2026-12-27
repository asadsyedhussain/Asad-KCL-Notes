
## Abstraction and modularisation

**Abstraction** is the ability to ignore details of parts to focus attention on a higher level of a problem. E.g. a map shows routes but omits details like trees and road lines.

**Modularisation** is the process of dividing a problem into smaller, well-defined parts that:
- Can be built and examined separately.
- Can interact in well defined ways.
E.g. a digital clock can be modularised from a four digit display with a colon into two separate two-digit displays with a colon separating them.

(Genuinely the coding concepts after this are so simple I can't write good notes)

## Some more Java

### Modulo operator

The **modulo** operator ```%``` returns the remainder of a division operation. E.g. ```5 % 3 = 2``` because ```5 / 3 = 1 remainder 2```.

### Division with different data types

Performing division between two values of an **integer** data type will return the floored value of the result. E.g. ```19 / 5 = 3```.

If you want a decimal value, one of the values should be a **double** or a **float**.

### The ```null``` value

```null``` is a special value in Java to which all object variables are initialised. You can test for ```null``` with the equivalence operator (```==```).

### Object interaction

Two objects **interact** when one object calls a method on another. Such an interaction can make an object do something or request data. It is performed with the syntax ```objectName.methodName(parameters)```.

### Equating one variable to another

There are two types of data type: **primitive** types and **object** types.
- A primitive type holds data in memory.
- An object type holds a **memory address** (a pointer/reference) that tells the computer where to find the actual data somewhere else.

With primitive types, equating variables copies the latter to the former as follows:

``` Java
int a = 5;
int b = a;

a += 1;
System.out.println(a); // 6
System.out.println(b); // 5
```

If you made a new object on variable ```a``` and wrote ```object b = a```, the variable ```b``` will point to the object at ```a``` - i.e. any changes made to ```b``` will appear to be made to ```a``` and vice versa. This is because both variables point to the same thing in memory. It's not the case that a new, identical object is made for ```b``` from ```a```.

``` Java
Person a = new Person("Asad");
Person b = a;

a.changeName("Saad");
System.out.println(a.getName()); // Saad
System.out.println(b.getName()); // Saad
```

To clone an object, it's common practice to create a new **copy constructor**:

``` Java
public class Person {
    private String name;
    private int age;
	
    // Normal constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
	
    // Copy constructor: takes an existing instance and copies its values
    public Person(Person other) {
        this.name = other.getName;
        this.age = other.getAge;
    }
    
	// ...
}
```

### The debugger

The **debugger** is a tool used in an IDE that's useful for gaining insights into program behavior, whether there's an error or not. Some features:
- Setting **breakpoints** (terminates the program).
- Examining **variables**.
- **Stepping** (yes, that's the name) through code line by line.