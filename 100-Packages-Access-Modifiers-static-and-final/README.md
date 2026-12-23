# Packages, Access Modifiers, static and final

Naming conventions, packages, access modifiers, and the `static` and `final` keywords.

## Naming Conventions

1.  **Packages**: Lower case, unique, and should not start with a number. Can start with `com`.
    * *Example*: `com.rj`
2.  **Class Names**: `CamelCase`, typically nouns, and start with a capital letter.
    * *Examples*: `ArrayList`, `LinkedList`
3.  **Interface Names**: `CamelCase`.
    * *Examples*: `List`, `Comparable`, `Serializable`
4.  **Method Names**: `mixedCase` (camel case starting with a lowercase letter), often verbs.
    * *Examples*: `size()`, `getName()`, `addPlayer()`
5.  **Constants**: `ALL_UPPER_CASE`, with words separated by an underscore (`_`). Declared using the `final` keyword.
    * *Example*: `static final int MAX_INT`
6.  **Variable Names**: `mixedCase`, should be meaningful and indicative, starting with a lowercase letter. Do not use underscores.
    * *Examples*: `i`, `league`, `boxLength`
7.  **Type Parameters**: Single, capital letters (used in Generics).
    * *Examples*: `E` (Element), `K` (Key), `T` (Type), `V` (Value)

---

## Packages

Packages make it easy to locate classes and interfaces, organizing code into a logical structure. 📦

A package is used to group related classes.

  * **Built-in Packages**: Packages from the Java API.
  * **User-defined Packages**: Packages you create yourself.

### Built-in Packages

```java
import package.name.Class;   // Import a single class
import package.name.*;     // Import the whole package

// Example
import java.util.Scanner;

class MyClass {
  public static void main(String[] args) {
    Scanner myObj = new Scanner(System.in);
    System.out.println("Enter username");

    String userName = myObj.nextLine();
    System.out.println("Username is: " + userName);
  }
}
```

### User-defined Packages (Library)

We can create our own code package (saved as a `.jar` file) and import it into another project as a library. This allows us to reuse functions across different projects.

#### Creating Your Package (Library)

1.  Select the desired package (e.g., `com.your.package`) in your project structure.
2.  Navigate to **File** -> **Project Structure** -> **Artifacts**.
3.  Click the **+** icon, select **JAR**, and then choose **From modules with dependencies...**.
4.  Confirm the settings and default location, then click **OK**.
5.  To build the file, go to **Build** -> **Build Artifacts...** and select the **Build** action from the menu.

The `.jar` file will be created in the `out/artifacts/ProjectName_jar/` directory.

#### Using a Created Package (Library) in Other Projects

1.  Navigate to **File** -> **Project Structure** -> **Libraries**.
2.  Click the **+** icon and select **Java**.
3.  Locate and select your created `.jar` file.
4.  Click **OK** through the dialogs to confirm.

The library is now added to the project and can be found under "External Libraries".

---

## Scope

Scope refers to the **visibility** of a class, member, or variable.

> **Note:** To call an outer class method from an inner class when the inner class has a method with the same name, use the following syntax:
> `MainClass.this.functionName();`

---

## Java Modifiers

For more details, visit [W3Schools](https://www.w3schools.com/java/java_modifiers.asp).

Modifiers are divided into two groups:

  * **Access Modifiers**: Controls the access level.
  * **Non-Access Modifiers**: Provides other functionality.

### Access Modifiers

#### At Top Level

At the top level of a source file, only classes, interfaces, and enums can exist.

* **`public`**: The object is visible to all classes everywhere.
* **Package-private (default)**: The object is only available within its own package. This is the default access level if you don't specify a modifier (like `public`). There is no `package-private` keyword.

#### At Member Level

This applies to variables, methods and constructors within a class (attributes, methods, and constructors: `public`, `private`, `default`, `protected`).

* **`public`**: Visible everywhere.
* **Package-private (default)**: Visible only to classes within the same package.
* **`private`**: The member is only visible **within the class** it is declared in. It is not accessible anywhere else, including subclasses.
* **`protected`**: The member is visible within its own package (like package-private) and also in subclasses, even if they are in a different package.

> **Interface Exception**: All methods and variables in an interface are implicitly **`public`**. The lack of an access modifier here does *not* mean package-private. It is not possible to have `protected` methods in an interface (`private` methods are allowed since Java 9).

### Non-Access Modifiers

  * **For classes**: `final` or `abstract`.
  * **For attributes and methods**: `final`, `static`, `abstract`, `transient`, `synchronized`, `volatile`.

---

## `static` Keyword

**Static members belong to the class, not to an instance of the class.** This means you can access them using the class name directly, without creating an object.

* **Accessing static members**: `ClassName.staticMethodName();`
* The `main` method must be `static` so the Java Virtual Machine (JVM) can call it without creating an instance of the class.

**Key Rules:**
* Non-static methods and fields **cannot** be referenced from a static context (like the `main` method). This is because non-static members require an object instance to exist, but a static context is not tied to any specific object.
* However, you can call static methods from a non-static method without any issues.
* Static methods *can* access non-static fields and methods of *another* class, but only by creating an instance of that class first.

> **Execution Order Note**: `static` initialization blocks are executed first, in the order they appear in the code. The constructor is called only after all static initializers have completed.

### Static vs. Instance Members

  * **Static Methods/Variables**:
      * Belong to the **class itself**, not to any specific instance.
      * Declared with the `static` keyword.
      * A **static variable** is shared among all instances of a class. If one instance changes it, the change is visible to all other instances.
      * **Static methods** can be called directly on the class (`ClassName.methodName()`) without creating an instance. They cannot directly access instance variables or methods.
  * **Instance Methods/Variables**:
      * Belong to a specific **instance (object)** of a class.
      * Each object gets its own copy of instance variables.
      * **Instance methods** must be called on an object (`objectName.methodName()`) and can access both instance and static members.

---

## `final` Keyword

The `final` keyword is used to create constants and restrict modification.

* **`final` variables**: Used to define constant values. A `final` variable can only be assigned a value **once**. This assignment must happen either at declaration or within the class constructor (for a `static final` variable: at declaration or in a `static` block).
* **`final` classes**: A class marked as `final` **cannot be subclassed** (extended).
* **`final` methods**: A method marked as `final` in a superclass **cannot be overridden** by its subclasses.

---

## Code Files

- [AccessModifiers](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/AccessModifiers) - access modifiers project
- [Final](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/Final) - `final` keyword project
- [FinalKeywordDemo.java](FinalKeywordDemo.java) - `final` keyword demo
- [GameTest.java](GameTest.java) - game test project
- [PackageChallenge](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/PackageChallenge) - packages challenge
- [PackageDemo](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/PackageDemo) - packages demo
- [Packages.java](Packages.java) - packages project
- [Scope](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/Scope) - scope project
- [ScopeChallenge](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/ScopeChallenge) - scope challenge
- [SeriesTest.java](SeriesTest.java) - series test project
- [Static](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/Static) - `static` keyword project
- [StaticDemo.java](StaticDemo.java) - `static` keyword demo
- [WinDemo](https://github.com/im-Rajat/Java/tree/main/100-Packages-Access-Modifiers-static-and-final/WinDemo) - win demo project

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
