
## Libraries (packages)

A **library** is a collection of useful classes and **interfaces**. They are pre-built classes that have been written, tested and optimised by other experienced developers. 

In Java, libraries are called **packages**. They use a reverse-domain dot notation, e.g. ```java.util```, ```java.io```. To use a class from a package, you use an ```import``` statement at the top of your Java file - e.g. ```import java.util.ArrayList```.

### Interfaces

**Interfaces** are similar to classes in that they provide a template for creation of something from them. However, interfaces don't provide code - they contain method names and signatures. You can create a class from an interface, and the class must provide functional code for each of the interface's method names and signatures. An example of an interface is the ```Collection<E>``` interface, from which there are classes such as ```ArrayList<E>```.

## Grouping objects

Grouping objects is a recurring requirement. In real world applications, programs almost never deal with single, isolated objects - e.g. a shopping cart would hold multiple shopping items. Basic Java has fixed-size arrays (```Type[]```), which can be clunky to use since their sizes are fixed upon creation.

Java provides the **Collections Framework** inside the ```java.util``` package. It houses specialised data structures designed to store, organise, and manipulate collections of objects flexibly. The most common one we will be using is called ```ArrayList```.

## Collections

Collection classes are known as **parameterised** or **generic** types.

- A generic type is a "blueprint". It's generically written with placeholders so it can work with any type you choose later. It makes use angle brackets, e.g. ```ArrayList<E>```.
- This is used when creating a collection type that can be instantiated later.

- A parameterised type is "specialised". A parameter is passed into a generic type to specify the type of data the collection is to store.
- It's a declaration with a type on the left, and makes use of a **diamond operator** (```<>```) when instantiating the collection so you don't have to repeat the parameter - e.g. ```ArrayList<String> alphabet = new ArrayList<>()```. This is known as **type inference**.

Essentially, the class is generic type, and the object instantiated from it is a parameterised type.
Parameterising collections prevents runtime errors by ensuring only elements of the specified type can be added, and removes the need to manually cast objects when retrieving them.

Some features of collections:
- Returning size with ```size()```.
- Checking if an item exists with ```contains(Object o)```.
- Modifying the collection's contents with ```add(E e)```, ```remove(Object o)```, and ```clear()```.
- Iterating through the collection with ```iterator()```, which returns an  ```Iterator``` object that allows you to step through every element in the collection one by one.

There is another interface called ```List``` that extends from ```Collection```. The ```ArrayList``` class is made from the ```List``` interface which also ensures that object insertion order is maintained, which is a defining feature of the ```List``` family in general.

Each item has an **index** in a ```List```, which may change if other items are inserted or removed. E.g. if we have a large collection of integers and the fourth integer is removed, all integers after it have their indices decremented by 1.

## Iteration

**Iteration** describes the process of repeating some actions repeatedly. **Loops** provide us with a way to control how many times we repeat those actions.

With a collection, we often want to repeat the actions exactly once for every object in the collection. This is done with Java's **"for-each"** loop. You can next more loops and even conditional statements, which looks like this:

```Java
for (elementType element : arrayListName) {
	// Do something with "element" - maybe an "if"
	if (element > 3) {
		// Do something
	}
}
```

Features of "for-each" iteration:
- It's easy to write this type of iteration.
- There's no need for indices.
- Termination happens naturally.
- The collection cannot be changed by the actions.
- We can't stop part way through..
- It provides **"definite iteration"** - aka **"bounded iteration"** - meaning there's a fixed number of times the nested code will run.