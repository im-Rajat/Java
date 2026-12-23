# Data Types, Operators and Strings

First steps in Java: JDK/JRE, printing, primitive types, casting, operators, strings and Math.

## First Steps

  * **JRE**: Java Runtime Environment enables Java code execution.
  * **JDK**: Java Development Kit is the software used to create and run/execute Java Programs.
  * **IDE**: Integrated Development Environment. Used to edit, build, run, and debug.

**Execution Flow:**
`IDE -> JDK -> (Java App -> JRE -> Host Environment)`

**Keywords** are case-sensitive.

```java
public class Hello {
}
```

  * `public` and `class` are two Java keywords.

-----

## Core Concepts

  * **Method**: A collection of statements that performs an operation.
  * **Main method**: The entry point of any Java code.
  * `"Hello World"`: This is a **literal string**.

## Printing Data

```java
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```

> **Note:** Java is case-sensitive: "MyClass" and "myclass" have different meanings.

-----

## Data Types

### Primitive Types

A primitive data type specifies the size and type of variable values, and it has no additional methods.

There are 8 primitive types: `int`, `boolean`, `byte`, `char`, `short`, `long`, `float`, and `double`.

  * **Wrapper Classes**: For each primitive type, there is a corresponding wrapper class (e.g., `Integer` for `int`).

### Size and Precision

| Type | Size | Width | Notes |
| :--- | :--- | :--- | :--- |
| **Byte** | 8 bits | 8 | |
| **Short** | 16 bits | 16 | |
| **Int** | 32 bits | 32 | Generally the best data type for whole numbers. |
| **Long** | 64 bits | 64 | For very big whole numbers (add `L` at the end, e.g. `100L`). |
| **Char** | 16 bits | 16 | Stores Unicode characters (65,536 possibilities). |
| **Boolean** | - | - | Represents `true` or `false`. |
| **Float** | 32 bits | 32 | Single-precision floating-point number. |
| **Double** | 64 bits | 64 | Double-precision floating-point number. |

### Non-Primitive Data Types

Non-primitive data types are called **reference types** because they refer to objects.

### Casting

Casting means to treat or convert a number from one type to another. Java uses `int` by default for whole number values in expressions.
*Example:* `(byte) (myMinByteValue / 2);`

#### Widening Casting (automatically)

This involves converting a smaller type to a larger type size. It's done automatically when passing a smaller size type to a larger size type:
`byte` -\> `short` -\> `int` -\> `long` -\> `float` -\> `double` (and `char` -\> `int`)

#### Narrowing Casting (manually)

This involves converting a larger type to a smaller size type. It must be done manually by placing the type in parentheses in front of the value:
`double` -\> `float` -\> `long` -\> `int` -\> `char` -\> `short` -\> `byte`

-----

## Operators

  * **Operator**: A symbol that performs a specific operation (e.g., `+`, `-`, `*`, `/`).
  * **Operand**: The object that is manipulated by an operator.
  * **Expression**: A combination of operators, operands, variables, and literals.

Java divides operators into the following groups:

  * Arithmetic operators
  * Assignment operators
  * Comparison operators
  * Logical operators
  * Bitwise operators

### Abbreviating Operators

  * `a = a + 1` can be written as `a++`.
  * `a = a + 2` can be written as `a += 2`.

### Other Operators

  * **Logical AND & OR**: `&&` and `||`, which operate on boolean operands.
  * **Ternary Operator**: `? :` is a shortcut for an `if-then-else` statement.

**Note**: Operator Precedence is also important to understand the order of operations.

-----

## Strings

  * **Strings**: A data type in Java that is not a primitive type; it's a **Class**.
      * If you add a string with an integer, Java will convert the integer to a string.
      * Strings in Java are **immutable**.

  - Use the `length()` method to find the length of a string.
    ```java
    String txt = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    System.out.println(txt.length());
    ```
  - Use `toUpperCase()` to convert a string to uppercase.
    ```java
    System.out.println(txt.toUpperCase());
    ```
  - The `indexOf()` method returns the index (the position) of the first occurrence of a specified text in a string.
  - Use the `concat()` method to concatenate two strings.

## Java Math

  - `Math.max(x,y)`
  - `Math.min(x,y)`
  - `Math.sqrt(x)`
  - `Math.abs(x)`
  - `Math.random()`

## See Also

- [Var Keyword (Java 10)](../006-Java-Quick-Review/README.md#51-var-keyword-java-10-feature) in the Java Quick Review

## Code Files

- [ByteShortIntLong.java](ByteShortIntLong.java) - byte, short, int, long
- [CharAndBoolean.java](CharAndBoolean.java) - char and boolean
- [FloatAndDouble.java](FloatAndDouble.java) - float and double
- [HelloWorld.java](HelloWorld.java) - first Hello World project
- [Operators.java](Operators.java) - operators
- [PrimitiveTypesChallenge.java](PrimitiveTypesChallenge.java) - primitive types challenge
- [Strings.java](Strings.java) - strings
- [VarKeyword.java](VarKeyword.java) - the `var` keyword

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
