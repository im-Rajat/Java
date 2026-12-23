# Collections

Java collections: lists, maps, sets, iterators, ordering, copying and immutable classes.

## Collection Interfaces

We can declare collections using their interface type, which allows for flexibility in choosing the specific implementation.

```java
// Using the Collection interface provides flexibility
private Collection<Seat> seats = new ArrayList<>();
private Collection<Seat> seats = new LinkedList<>();
private Collection<Seat> seats = new HashSet<>();
private Collection<Seat> seats = new LinkedHashSet<>();
```

  * **[Interfaces Java Docs](https://docs.oracle.com/javase/tutorial/collections/interfaces/index.html)**: The official documentation for core collection interfaces.

-----

## Lists

### Java ArrayList

An **ArrayList** is a resizable array. It provides more flexibility than a standard array as it can grow and shrink in size dynamically. It's similar to a `vector` in C++.

#### Defining an ArrayList

You must use wrapper classes (e.g., `Integer`, `Double`) for primitive types, as generics do not work with primitives (e.g., `int`, `double`).

```java
// Correct: Defining an ArrayList of Strings
private ArrayList<String> myArrayList = new ArrayList<String>();

// Incorrect: This will not work because 'int' is a primitive type
// private ArrayList<int> myArrayList = new ArrayList<int>();

// Correct: Use the 'Integer' wrapper class for int values
private ArrayList<Integer> myArrayList = new ArrayList<Integer>();
```

#### Common ArrayList Methods

```java
import java.util.ArrayList;
import java.util.Collections;

ArrayList<String> cars = new ArrayList<>();
cars.add("Mazda");
cars.get(0);
cars.set(0, "Opel");
cars.remove(0);
cars.clear();
cars.size();
Collections.sort(cars); // Sorts the list
```

### Java LinkedList

A **LinkedList** is a data structure that stores elements in a sequence of nodes. Java's implementation is a **doubly linked list**, meaning each node has a reference to both the next and the previous element in the list.

```java
LinkedList<String> list = new LinkedList<String>();
```

The `LinkedList` is almost identical to the `ArrayList` but is more efficient for manipulating data (adding/removing elements from the beginning; at the end both are fast).

  - `addFirst()`
  - `addLast()`
  - `removeFirst()`
  - `removeLast()`
  - `getFirst()`
  - `getLast()`

> **When to Use**: Use `ArrayList` for storing and accessing data. Use `LinkedList` to manipulate data.

#### List Iterator

A **ListIterator** is a more powerful type of iterator available for lists. It supports bidirectional traversal (forward and backward) and element modification.

```java
ListIterator<String> listIterator = list.listIterator();
```

#### Traversing with ListIterator

To move backward using `hasPrevious()` and `previous()`, the iterator's cursor must first be moved forward. A common pattern is to use a flag to manage the direction of traversal.

```java
boolean goingForward = true;

// Example traversal logic
if (!goingForward) {
    if (listIterator.hasNext()) {
        listIterator.next(); // Nudge the cursor forward
    }
    goingForward = true;
}

if (listIterator.hasNext()) {
    System.out.println("Output: " + listIterator.next());
} else {
    System.out.println("Reached the end of the list.");
    goingForward = false; // Switch direction
}
```

-----

## Shallow Copy vs. Deep Copy

  * **Shallow Copy**: Creates a new collection, but it points to the **same objects** as the original collection. Changes to the shared objects will be reflected in both collections.
  * **Deep Copy**: Creates a new collection and also creates **new copies of the objects** within it. The two collections are completely independent.

-----

## `Comparable` and `Comparator`

These interfaces are used to define the ordering of objects.

  * **`Comparable`**: An object's class implements this interface to define its "natural ordering". It has a single method, `compareTo()`.
  * **`Comparator`**: This is an external object that can define custom or multiple orderings for objects. It's useful when you can't modify the class or need to sort in different ways. It has a single method, `compare()`.

-----

## Maps

Maps store data in **(Key, Value)** pairs. Keys must be unique; if you insert a new value with an existing key, the old value will be **overridden**. 🗺️

  * **[Maps Interface Java Docs](https://docs.oracle.com/javase/tutorial/collections/interfaces/index.html)**

### Java HashMap

A `HashMap` stores items in "key/value" pairs and does not guarantee any specific order for its elements.

```java
import java.util.HashMap;

HashMap<String, String> capitalCities = new HashMap<String, String>();
capitalCities.put("England", "London");
capitalCities.get("England");
capitalCities.remove("England");

// Print keys
for (String i : capitalCities.keySet()) {
  System.out.println(i);
}
```

Another example, with more methods:

```java
// Creating and populating a HashMap
Map<String, String> languages = new HashMap<>();
languages.put("first language", "hindi");
languages.put("second language", "english");

// To get a value by its key
System.out.println(languages.get("first language")); // Outputs: hindi

// To check if a key exists
if (languages.containsKey("first language")) {
    System.out.println("Key found!");
}

// putIfAbsent() only adds the entry if the key is not already present
languages.putIfAbsent("first language", "punjabi"); // This will do nothing

// To iterate over a map
for (String key : languages.keySet()) {
    System.out.println(key + " : " + languages.get(key));
}
```

Other useful methods include `.remove()`, `.replace()`, etc.

-----

## Sets

A `Set` is a collection that **cannot contain duplicate elements** and does not define a specific ordering for them.

  * **[Performance Enhancements Guide](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/performance-enhancements-7.html)**
  * **[Set Interface Docs](https://docs.oracle.com/javase/tutorial/collections/interfaces/set.html)**

### Java HashSet

A `HashSet` is a collection of unique items.

```java
import java.util.HashSet;

HashSet<String> cars = new HashSet<String>();
cars.add("Volvo");
cars.contains("Mazda");
```

### `HashSet`, `equals()`, and `hashCode()`

To prevent object duplication in a `HashSet`, you must override both the `equals()` and `hashCode()` methods in your custom class. The `Set` uses `hashCode()` to quickly check for potential duplicates before confirming with `equals()`.

  * **[Object Class Docs (`equals()` and `hashCode()`)](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#equals-java.lang.Object-)**

Here's an example of overriding `hashCode()`:

```java
@Override
public int hashCode() {
    System.out.println("hashCode called");
    // Combine the object's hashcode with another number (e.g., 57)
    // (adding a fixed number does not improve the hash distribution).
    return this.name.hashCode() + 57;
}
```

### Set Theory: Symmetric & Asymmetric Difference

  * **Symmetric Difference**: The set of elements that are in either of the sets, but not in their intersection (Union - Intersection).
  * **Asymmetric Difference**: The set of elements that are in one set but not the other.

Java's `Set` interface has methods for union, intersection, and asymmetric difference (`removeAll`), but not directly for symmetric difference.

-----

## Other Map & Set Implementations

  * **`LinkedHashMap` / `LinkedHashSet`**: Stores elements in **insertion order**.
  * **`TreeMap` / `TreeSet`**: Stores elements in **sorted order** (natural order or by a `Comparator`).
  * **Unmodifiable Wrappers**: You can create read-only versions of your collections using methods like `Collections.unmodifiableMap()` to prevent further changes.

-----

## Java Iterator

An **Iterator** is an object that enables you to traverse through a collection (like an `ArrayList` or `LinkedList`) and access its elements sequentially.

```java
// Get the iterator
Iterator<String> it = cars.iterator();

// Print the first item
System.out.println(it.next());

// Loop through a collection
while(it.hasNext()) {
  System.out.println(it.next());
}

// Removing items
Iterator<Integer> it = numbers.iterator();
while(it.hasNext()) {
  Integer i = it.next();
  if(i < 10) {
    it.remove();
  }
}
```

> **Note**: It's safer to use an `Iterator` to remove items from a collection while looping to avoid issues.

-----

## Immutable Classes

Immutable classes are a great way to improve encapsulation and create more robust, thread-safe code.

**Rules for creating an immutable class:**

1.  Don't provide "setter" methods.
2.  Make all fields `final` and `private`.
3.  Don't allow subclasses to override methods. The simplest way is to declare the class as `final`.

<!-- end list -->

  * **[Immutability Strategy Docs](https://docs.oracle.com/javase/tutorial/essential/concurrency/imstrat.html)**

> **Note**: Marking a method as `final` means it **cannot be overridden** in a subclass.

-----

## Code Files

- [Banking](https://github.com/im-Rajat/Java/tree/main/110-Collections/Banking) - course project: banking (ArrayList of branches and customers)
- [LinkedList](https://github.com/im-Rajat/Java/tree/main/110-Collections/LinkedList) - course project: linked list
- [LinkedListChallenge](https://github.com/im-Rajat/Java/tree/main/110-Collections/LinkedListChallenge) - course project: linked list challenge
- [ListAndArrayList](https://github.com/im-Rajat/Java/tree/main/110-Collections/ListAndArrayList) - course project: list and ArrayList
- [Adventure](https://github.com/im-Rajat/Java/tree/main/110-Collections/Adventure) - adventure game project
- [Adventure_Challenge](https://github.com/im-Rajat/Java/tree/main/110-Collections/Adventure_Challenge) - adventure challenge
- [Adventure_ImmutableClasses](https://github.com/im-Rajat/Java/tree/main/110-Collections/Adventure_ImmutableClasses) - adventure game with immutable classes
- [Adventure_ImmutableClasses_Challenge](https://github.com/im-Rajat/Java/tree/main/110-Collections/Adventure_ImmutableClasses_Challenge) - immutable classes challenge
- [CollectionClass.java](CollectionClass.java) - collection class demo
- [CollectionDemo.java](CollectionDemo.java) - collection demo
- [Collections](https://github.com/im-Rajat/Java/tree/main/110-Collections/Collections) - collections project
- [Collections_BinarySearch](https://github.com/im-Rajat/Java/tree/main/110-Collections/Collections_BinarySearch) - binary search on collections
- [Collections_ComparableAndComparator](https://github.com/im-Rajat/Java/tree/main/110-Collections/Collections_ComparableAndComparator) - `Comparable` and `Comparator`
- [Collections_ListMethods](https://github.com/im-Rajat/Java/tree/main/110-Collections/Collections_ListMethods) - list methods
- [Collections_Maps](https://github.com/im-Rajat/Java/tree/main/110-Collections/Collections_Maps) - maps
- [ComparableInterface.java](ComparableInterface.java) - `Comparable` interface demo
- [HashSet_EqualsAndHashCode](https://github.com/im-Rajat/Java/tree/main/110-Collections/HashSet_EqualsAndHashCode) - `HashSet` with `equals()` and `hashCode()`
- [ListDemo.java](ListDemo.java) - list demo
- [MapDemo.java](MapDemo.java) - map demo
- [SetAndHashSet](https://github.com/im-Rajat/Java/tree/main/110-Collections/SetAndHashSet) - sets and `HashSet`
- [SetAndHashSet_Challenge](https://github.com/im-Rajat/Java/tree/main/110-Collections/SetAndHashSet_Challenge) - sets and `HashSet` challenge
- [SetInterface.java](SetInterface.java) - `Set` interface demo
- [Sets_Challenge](https://github.com/im-Rajat/Java/tree/main/110-Collections/Sets_Challenge) - sets challenge
- [Sets_SymmetricAndAsymmetric](https://github.com/im-Rajat/Java/tree/main/110-Collections/Sets_SymmetricAndAsymmetric) - symmetric and asymmetric difference
- [SortedCollections](https://github.com/im-Rajat/Java/tree/main/110-Collections/SortedCollections) - sorted collections
- [SortedCollections_Challenge](https://github.com/im-Rajat/Java/tree/main/110-Collections/SortedCollections_Challenge) - sorted collections challenge

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
