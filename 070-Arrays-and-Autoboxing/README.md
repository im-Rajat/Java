# Arrays and Autoboxing

Arrays, multidimensional arrays, wrapper classes, autoboxing and unboxing.

## Arrays

An **array** is a data structure that allows you to store multiple values of the same type in a single variable. Arrays have a fixed size once created.

### Declaration and Initialization

There are several ways to declare and initialize an array:

```java
// Declare an array and then allocate memory
int[] myIntArray;
myIntArray = new int[10];
```

```java
// Declare and allocate memory in one line
int[] myIntArray = new int[10];
```

```java
// Declare and initialize with values (literal syntax)
int[] myNumbers = {1, 2, 3, 4, 5};
```

```java
// Declare and initialize with values (alternative syntax)
int[] anotherArray = new int[]{1, 2, 3, 4, 5};
```

### Accessing and Storing Values

You access elements using their zero-based index.

```java
// Saving a value
myIntArray[5] = 50;

// Creating an array of Double objects
Double[] myDoubleArray = new Double[10];
```

### Printing an Array

To print the contents of an array, use the `Arrays.toString()` static method.

```java
System.out.println("array= " + Arrays.toString(myIntArray));
```

> **Note on `static`**: The `toString()` method is **static**, which means you can call it on the `Arrays` class itself without needing to create an instance of the class.

### More Array Examples

```java
// Declaration and instantiation (the [] can also come after the name)
int a[] = new int[5];

// Declaration with initialization
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

// Access an element
System.out.println(cars[0]);

// Change an element
cars[0] = "Opel";

// Array length
System.out.println(cars.length);

// Loop through an array
for (int i = 0; i < cars.length; i++) {
  System.out.println(cars[i]);
}
```

### Multidimensional Arrays

A multidimensional array is an array of arrays.

```java
int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };
int x = myNumbers[1][2];
System.out.println(x); // Outputs 7

// Loop through a multidimensional array
for (int i = 0; i < myNumbers.length; ++i) {
  for(int j = 0; j < myNumbers[i].length; ++j) {
    System.out.println(myNumbers[i][j]);
  }
}
```

-----

## Autoboxing and Unboxing

### Java Wrapper Classes

Wrapper classes provide a way to use primitive data types (e.g., `int`, `boolean`) as objects.

| Primitive Data Type | Wrapper Class |
| :------------------ | :------------ |
| `byte`              | `Byte`        |
| `short`             | `Short`       |
| `int`               | `Integer`     |
| `long`              | `Long`        |
| `float`             | `Float`       |
| `double`            | `Double`      |
| `boolean`           | `Boolean`     |
| `char`              | `Character`   |

### Autoboxing

**Autoboxing** is the automatic conversion that the Java compiler makes between a primitive type (e.g., `int`) and its corresponding object wrapper class (e.g., `Integer`).

```java
// The compiler converts the primitive 'int' to an 'Integer' object.
Integer myIntegerObject = 100; // This is autoboxing

// The above is shorthand for the explicit conversion:
Integer anotherIntegerObject = Integer.valueOf(100);
```

### Unboxing

**Unboxing** is the reverse process, where the compiler automatically converts an object of a wrapper class back to its corresponding primitive type.

```java
// The compiler converts the 'Integer' object back to a primitive 'int'.
int myPrimitiveInt = myIntegerObject; // This is unboxing

// The above is shorthand for the explicit conversion:
int anotherPrimitiveInt = myIntegerObject.intValue();
```

-----

## Code Files

- [ArrayAndForLoop.java](ArrayAndForLoop.java) - array and for loop demo
- [Arrays](https://github.com/im-Rajat/Java/tree/main/070-Arrays-and-Autoboxing/Arrays) - course project: arrays
- [AutoboxingAndUnboxing.java](AutoboxingAndUnboxing.java) - course project: autoboxing and unboxing
- [ReferencesVsValueTypes](https://github.com/im-Rajat/Java/tree/main/070-Arrays-and-Autoboxing/ReferencesVsValueTypes) - course project: references vs value types
- [WrapperDemo.java](WrapperDemo.java) - wrapper classes demo

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
