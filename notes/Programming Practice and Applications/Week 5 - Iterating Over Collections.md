## Some notes about boolean conditions

In Java, the `String` data type is an object. Thus, `String` variables cannot be compared with the `==` operator, which compares memory addresses when used with objects. Instead, they come with a `.equals()` method, which outputs a boolean:

```Java
// This case applies to: explicitly instantiating a String
// object; taking a user's input; reading from a file; etc.
String a = new String("hello");
String b = new String("hello");

System.out.println(a == b); // false - compares memory addresses
System.out.println(a.equals(b)) // true - compares content
```

With string literals, it's different.

With two identical string literals without "new String()", Java stores a copy in a "String Constant Pool", so "c" and "d" point to the same object in memory.

```Java
String c = "hello";
String d = "hello";

System.out.println(c == d); // true
System.out.println(c.equals(d)) // true
```

So for logical consistency, you want to use ".equals()", because you're hardly going to be comparing addresses.

## Some loops
### `for-each` loops

`for-each` loops iterate through a collection:

```Java
for (elementType element : arrayListName) {
	// Do something with "element" - maybe an "if"
	if (element > 3) {
		// Do something
	}
}
```

### `while` loops

`while` loops repeat the loop body for as long as a certain boolean condition is met. It's a very flexible approach that is not tied to collections - i.e. it does not rely on a collection to start.

```Java
while (condition) {
	// Whatever you want to loop.
	// Make sure the condition can be set to false to
	// prevent an infinite loop.
}
```

A `while` equivalent of the `for-each` loop can look like this:

```Java
public void listAllFiles()
{
	int index = 0;
	while (index < files.size()) {
		String filename = files.get(index);
		System.out.println(filename);
		index++; // equivalent to "index += 1"
	}
}
```

### Comparison between `for-each` and `while`

A `for-each` loop is easier to write and is guaranteed to stop.

A `while` loop makes it so we don't have to process a whole collection, and doesn't even need to be used with a collection. However, a bug may result in an infinite loop.

## Searching

Search tasks are a fundamental activity applicable beyond collections.
- Search tasks are described as **indefinite**, meaning you cannot predict in advance how many places you will have to look in spite of the fact that there is an absolute limit - i.e. checking every possible location.
- Once an item is found, the search task stops.
- Both success (finding an item) and failure (the item doesn't exist) need to be coded. Both of these cases must make a loop's condition false to end the iteration.
- A collection might be empty to start with. The search will still work, but the loop's body won't be entered.

A search continues as long as the loop condition holds true.
If there are no more items to check or the item has been found, the loop condition is set to false to exit it.

```Java
int index = 0;
boolean found = false;
while (index < files.size && !found) {
	String file = files.get(index);
	if (file.equals(searchString)) {
		// The file is found, so exit
		found = true;
	}
	else {
		// The file hasn't been found, so check the next item
		index++;
	}
}
```

## Iterator and `iterator()`

Collections have an `iterator()` method. Calling it returns an `Iterator` object that has some useful methods:
- `boolean hasNext()`
- `E next()`
- `void remove()`

They are used like this:

```Java
Iterator<ElementType> it = myCollection.iterator();

while (it.hasNext()) {
	// Call "it.next()" to get the next object
	ElementType item = it.next();
	// Do something with it
}
```

### Using indexes vs `Iterator` objects

A `while` loop with indexes is useful for repetition that doesn't involve a collection.

A `while` loop with an `Iterator` object is often used with collections where indexed access is either impossible or not very efficient. It can also be used to remove items easily from a collection.

## Some more Java syntax/concepts
### The `null` value

The `null` value indicates "no object". It can be tested for as follows:

```Java
if (variable == null) {...}
```

### Anonymous objects

Let's say we want to add a new object to a collection. You would normally do it like this:

```Java
className a = new objectName(params);
collection.add(objectName);
```

This instantiates an object to a new variable, which is unused since it's managed through the collection. We can just search for it in the collection and manage it there. As such, it is better to create the new object inside the `add()` method:

``` Java
collection.add(
	new objectName(params)
);
```

It's better as it removes unnecessary clutter in a method and prevents accidental mutation further on in the method. Take this as an example:

```Java
import java.util.ArrayList;
import java.util.List;

public class ClassroomTracker {
    public static void main(String[] args) {
        List<Student> classroom = new ArrayList<>();
		
        // Keeping a single persistent reference variable
        Student student = new Student("Default Name", 0);
		
        // Add Alice
        student.setName("Alice");
        student.setGrade(85);
        classroom.add(student);
		
        // Add Bob
        student.setName("Bob");
        student.setGrade(92);
        classroom.add(student);
		
        // Add Charlie
        student.setName("Charlie");
        student.setGrade(78);
        classroom.add(student);
		
        // Now to check the grades
        for (Student s : classroom) {
            System.out.println(s.getName() + ": " + s.getGrade());
        }
    }
}
```

This would output the following due to the:

```
Charlie: 78
Charlie: 78
Charlie: 78
```
### Chaining method calls

Let's say we want to use the value returned from a method in another method:

```Java
class1 a = new class1(params);

// ...

class2 b = class1.getVar1();
class3 c = class2.getVar2();
```

Those last two lines can be replaced with this:

```Java
class3 b = class1.getVar1().getVar2();
```