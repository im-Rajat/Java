# Classes, Constructors and Inheritance

Classes, objects, constructors, inheritance, `this` / `super`, and overriding / overloading.

## Class vs. Object

  * **Class**: A **class** is a "blueprint" or template for creating objects (e.g., Fruit). It defines the properties (fields) and behaviors (methods) that its objects will have. Every class you create implicitly inherits from Java's base `Object` class.
  * **Object**: An **object** is a specific instance of a class (e.g., Apple, Banana, Mango). It represents a physical or logical entity with state and behavior. You create an object (instantiate a class) using the `new` keyword.
    `Class_Name object_Name = new Class_Name();`

**Classes** and **objects** are the two main aspects of OOP.

  * If a class is `public`, it must be in a file with the same name as the class.

### Java Classes and Objects

```java
public class Main {
  int x = 5;

  public static void main(String[] args) {
    Main myObj = new Main();
    System.out.println(myObj.x);
  }
}
```

If you don't want the ability to override existing values, declare the attribute as `final`.

-----

## Key Concepts: Reference, Object, Instance, Class

This analogy helps clarify the terms:

  * **Class**: A blueprint for a house. 🏡
  * **Object/Instance**: A physical house built from that blueprint. Each house you build is an object, also known as an instance.
  * **Reference**: The address of a house. You can have many copies of the address (references), but they all point to the same single house (object).

In Java, you **never access objects directly**; you always work with **references** that point to objects in memory.

-----

## Classes, Encapsulation, and Constructors

**Encapsulation** is the practice of bundling an object's data (fields) and methods together. It restricts direct access to an object's components, which is a fundamental principle of OOP. This is often achieved by making fields `private` and providing `public` methods (getters and setters) to access and modify them.

**Example:** Using `this` to distinguish between a class field and a method parameter.

```java
public class Car {
    private int doors;
    private int wheels;
    private String model;
    private String engine;
    private String colour;

    // A "setter" method to modify the private 'model' field
    public void setModel(String model) {
        this.model = model; // 'this.model' refers to the class field
    }
}
```

You would use this method in your `main` method like so:
`porsche.setModel("Carrera");`

### Constructors

A **constructor** is a special method that is called when a new object is created. It's primarily used to initialize the object's state.

  * A **default (or empty) constructor** is automatically provided if you don't define any constructors yourself.
  * Constructors are the preferred way to initialize an object's fields for the first time.
  * **General Rule**: It's better to call another constructor using `this()` from within a constructor, rather than calling a setter method.

```java
public class Main {
  int x;  // Create a class attribute

  // Create a class constructor
  public Main() {
    x = 5;  // Set the initial value
  }

  public static void main(String[] args) {
    Main myObj = new Main(); // This will call the constructor
    System.out.println(myObj.x); // Outputs 5
  }
}
```

#### Constructor Parameters

Constructors can also take parameters to initialize attributes.

```java
public class Main {
  int modelYear;
  String modelName;

  public Main(int year, String name) {
    modelYear = year;
    modelName = name;
  }

  public static void main(String[] args) {
    Main myCar = new Main(1969, "Mustang");
    System.out.println(myCar.modelYear + " " + myCar.modelName); // Outputs 1969 Mustang
  }
}
```

-----

## Inheritance

**Inheritance** is a mechanism where a new class (subclass or child class) inherits properties and methods from an existing class (superclass or parent class). It allows one class to inherit attributes and methods from another.

  * **subclass** (child): The class that inherits.
  * **superclass** (parent): The class being inherited from.
  * **`super` Keyword**: The `super` keyword is used to refer to the immediate parent class. `super()` calls the parent class's constructor and is essential for initializing the inherited part of the object.

Use the `extends` keyword to inherit from a class.

```java
class Vehicle {
  protected String brand = "Ford";
  public void honk() {
    System.out.println("Tuut, tuut!");
  }
}

class Car extends Vehicle {
  private String modelName = "Mustang";
  public static void main(String[] args) {
    Car myCar = new Car();
    myCar.honk();
    System.out.println(myCar.brand + " " + myCar.modelName);
  }
}
```

-----

## `this` vs. `super`

| Keyword | Purpose | Common Use Case |
| :--- | :--- | :--- |
| **`super`** | Accesses members (fields, methods) of the **parent class**. | Used in method overriding to call the parent's version of a method. |
| **`this`** | Accesses members of the **current class**. | Used in constructors and setters to differentiate between instance variables and parameters. |
| **`super()`** | Calls a constructor from the **parent class**. | Must be the *first statement* in a child class's constructor. |
| **`this()`** | Calls an overloaded constructor from the **current class**. | Must be the *first statement* in a constructor. |

**Note**: A constructor can have a call to `super()` or `this()`, but **never both**.

-----

## Method Overriding vs. Overloading

  * **Method Overloading (Compile-Time Polymorphism)**: Having two or more methods in the **same class** with the same name but **different parameters** (different number, type, or order of parameters).
  * **Method Overriding (Runtime Polymorphism)**: Defining a method in a **child class** that has the **same name and signature** as a method in its parent class. This allows the child class to provide a specific implementation of that method.
      * Use the `@Override` annotation just above the method definition for clarity and compiler checks.
      * You can only override instance methods, not `static` methods.

## Code Files

- [Classes](https://github.com/im-Rajat/Java/tree/main/050-Classes-Constructors-and-Inheritance/Classes) - course project: classes and objects
- [Constructors](https://github.com/im-Rajat/Java/tree/main/050-Classes-Constructors-and-Inheritance/Constructors) - course project: constructors
- [Inheritance](https://github.com/im-Rajat/Java/tree/main/050-Classes-Constructors-and-Inheritance/Inheritance) - course project: inheritance
- [InheritanceChallenge](https://github.com/im-Rajat/Java/tree/main/050-Classes-Constructors-and-Inheritance/InheritanceChallenge) - course project: inheritance challenge
- [InheritanceDemo.java](InheritanceDemo.java) - inheritance demo
- [ObjectDemo.java](ObjectDemo.java) - object demo
- [SuperDemo.java](SuperDemo.java) - `super` keyword demo

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
