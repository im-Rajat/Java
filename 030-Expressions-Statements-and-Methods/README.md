# Expressions, Statements and Methods

Keywords, statements, methods, method overloading and constants (includes the course Remaster notes).

## Keywords

A **keyword** is one of the \~57 reserved words in Java that have a specific meaning to the compiler. New keywords are occasionally added in new versions of the language.

### Helpful Links & Resources

  * **List of Java Keywords:** [https://en.wikipedia.org/wiki/List\_of\_Java\_keywords](https://en.wikipedia.org/wiki/List_of_Java_keywords)
  * **Google Java Style Guide:** [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)
  * **Java Operator Precedence Table:** [http://www.cs.bilkent.edu.tr/\~guvenir/courses/CS101/op\_precedence.html](http://www.cs.bilkent.edu.tr/~guvenir/courses/CS101/op_precedence.html)

-----

## Statements

**Statements** are like sentences in natural language; they form a complete unit of execution.

There are three main types of statements in Java:

1.  **Declaration Statement:** Declares a variable.

      * Example: `int finalScore = 50;`

2.  **Expression Statements:** Expressions that can stand alone as a full instruction.

      * **Assignments:** `groupAge = 5;`, `salary *= 2;`
      * **Increment/Decrement:** `num++;`, `result--;`
      * **Method Calls:** `System.out.println("Testing");`
      * **Object Creation:** `Car ownerCar = new Car();`

3.  **Control Flow Statement:** Directs the order in which statements are executed.

      * Examples: `if-then-else`, looping statements (`for`, `while`), and branching statements (`break`, `continue`, `return`).

-----

## Methods (Functions)

  * **Methods** in Java are similar to functions in other programming languages. They are blocks of code that perform a specific task and can be called from other parts of the program.
  * **Tool Tip**: You can use software like **DiffMerge** to compare 2 files or folders, which is helpful for tracking changes in your code.

**Methods** are a way to organize code into reusable blocks. This reduces duplication and makes your code easier to maintain.

A method is a block of code which only runs when it is called.

### Method Signature

The general format for defining a method in Java is:

```java
<MODIFIER> <RETURN TYPE> methodName(<PARAMETERS>) {
    // Method body
}
```

### Java Methods Example

```java
public class Main {
  static void myMethod() {
    System.out.println("I just got executed!");
  }

  public static void main(String[] args) {
    myMethod();
  }
}
// Outputs "I just got executed!"
```

### Example Explained

  * `myMethod()`: The name of the method.
  * `static`: The method belongs to the `Main` class and not an object of the `Main` class.
  * `void`: This method does not have a return value.

-----

## Method Overloading

**Method overloading** is a feature that allows a class to have more than one method with the same name, as long as their parameter lists are different (i.e., they have different numbers or types of arguments).

  * It is considered **good practice** to use method overloading where appropriate.
  * It improves code **readability** and **re-usability**.

```java
int myMethod(int x)
float myMethod(float x)
double myMethod(double x, double y)
```

-----

## Defining a Constant in Java

A **constant** is a variable whose value cannot be changed after it has been assigned. You can define one in Java using the `static` and `final` keywords.

```java
public static final String INVALID_VALUE_MESSAGE = "Invalid Value";
```

## Code Files

- [KeywordsAndExpressions.java](KeywordsAndExpressions.java) - keywords and expressions
- [KeywordsAndExpressions_Operators.java](KeywordsAndExpressions_Operators.java) - keywords and expressions, operators
- [Statements.java](Statements.java) - statements
- [Whitespace.java](Whitespace.java) - whitespace
- [Indentation.java](Indentation.java) - indentation
- [StatementsWhiteSpaceAndIndenting.java](StatementsWhiteSpaceAndIndenting.java) - statements, whitespace and indenting
- [IfKeywordAndCodeBlocks.java](IfKeywordAndCodeBlocks.java) - the `if` keyword and code blocks
- [IfKeywordAndCodeBlocks_Remaster.java](IfKeywordAndCodeBlocks_Remaster.java) - `if` keyword and code blocks (remaster)
- [Methods.java](Methods.java) - methods
- [Methods_Remaster](https://github.com/im-Rajat/Java/tree/main/030-Expressions-Statements-and-Methods/Methods_Remaster) - methods (remaster)
- [Methods2_DiffMerge.java](Methods2_DiffMerge.java) - methods, DiffMerge compare
- [MethodOverloading.java](MethodOverloading.java) - method overloading
- [SecondsAndMinutesChallenge](https://github.com/im-Rajat/Java/tree/main/030-Expressions-Statements-and-Methods/SecondsAndMinutesChallenge) - seconds and minutes challenge
- [SpeedConverter](https://github.com/im-Rajat/Java/tree/main/030-Expressions-Statements-and-Methods/SpeedConverter) - speed converter challenge
- [VarargsDemo.java](VarargsDemo.java) - varargs demo

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
