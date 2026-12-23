# Encapsulation, Composition and Polymorphism

Encapsulation (private data with getters and setters), composition vs inheritance, and polymorphism.

## Composition vs. Inheritance

A key design choice in OOP is deciding whether to use inheritance or composition. A simple way to think about it is through relationships:

* **Inheritance ("is-a" relationship)**: A `Car` **is a** `Vehicle`. This is used when a class is a more specific type of another class.
* **Composition ("has-a" relationship)**: A `Computer` **has a** `Motherboard`. This is used when an object is made up of other objects.

**Composition** is the practice of creating objects within other objects.

---

## Encapsulation 🛡️

**Encapsulation** is the concept of hiding the data members (fields) of a class by making them `private`. This prevents them from being accessed directly from outside the class. It means hiding "sensitive" data from users.

These hidden members can only be accessed and modified through `public` methods, such as **getters**, **setters**, or **constructors**. This protects the object's integrity and controls how its data is used.

  * Declare class variables/attributes as `private`.
  * Provide public `get` and `set` methods to access and update the value of a `private` variable.

### Get and Set

```java
public class Person {
  private String name; // private = restricted access

  // Getter
  public String getName() {
    return name;
  }

  // Setter
  public void setName(String newName) {
    this.name = newName;
  }
}
```

### Why Encapsulation?

  * Better control of class attributes and methods.
  * Attributes can be made read-only or write-only.
  * Increased flexibility and security of data.

---

## Polymorphism 🎭

**Polymorphism** (from Greek, meaning "many forms") is the mechanism that allows an action or method to behave differently based on the actual object it is being performed on. For example, a `draw()` method could produce a circle for a `Circle` object and a square for a `Square` object.

It occurs when many classes are related by inheritance. It allows us to perform a single action in different ways.

A core part of how this works in Java is through method resolution:

* If a method is called on an object of a child class and that method isn't defined in the child class, Java will automatically look for and execute the method from its **base/parent class**.

```java
class Animal {
  public void animalSound() {
    System.out.println("The animal makes a sound");
  }
}

class Pig extends Animal {
  public void animalSound() {
    System.out.println("The pig says: wee wee");
  }
}

class Dog extends Animal {
  public void animalSound() {
    System.out.println("The dog says: bow wow");
  }
}
```

## Code Files

- [Composition](https://github.com/im-Rajat/Java/tree/main/060-Encapsulation-Composition-and-Polymorphism/Composition) - course project: composition
- [Encapsulation](https://github.com/im-Rajat/Java/tree/main/060-Encapsulation-Composition-and-Polymorphism/Encapsulation) - course project: encapsulation
- [EncapsulationChallenge](https://github.com/im-Rajat/Java/tree/main/060-Encapsulation-Composition-and-Polymorphism/EncapsulationChallenge) - course project: encapsulation challenge
- [EncapsulationDemo.java](EncapsulationDemo.java) - encapsulation demo
- [MethodOverriding.java](MethodOverriding.java) - method overriding demo
- [OOPTest](https://github.com/im-Rajat/Java/tree/main/060-Encapsulation-Composition-and-Polymorphism/OOPTest) - course project: OOP test
- [Polymorphism](https://github.com/im-Rajat/Java/tree/main/060-Encapsulation-Composition-and-Polymorphism/Polymorphism) - course project: polymorphism

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
