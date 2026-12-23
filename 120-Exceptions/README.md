# Exceptions

How to handle errors in Java with `try`, `catch`, `finally` and `throw`.

## `try`, `catch`, `finally` and `throw`

An exception is an error that occurs during the execution of a program.

### Java try and catch

The `try` statement defines a block of code to be tested for errors. The `catch` statement defines a block of code to be executed if an error occurs.

```java
try {
  //  Block of code to try
}
catch(Exception e) {
  //  Block of code to handle errors
}
```

### Finally

The `finally` statement executes code after `try...catch`, regardless of the result.

```java
try {
  int[] myNumbers = {1, 2, 3};
  System.out.println(myNumbers[10]);
} catch (Exception e) {
  System.out.println("Something went wrong.");
} finally {
  System.out.println("The 'try catch' is finished.");
}
```

### The throw keyword

The `throw` statement allows you to create a custom error.

```java
static void checkAge(int age) {
  if (age < 18) {
    throw new ArithmeticException("Access denied - You must be at least 18 years old.");
  }
  else {
    System.out.println("Access granted - You are old enough!");
  }
}
```

### Throwing an Exception

Instead of just catching an exception, you can `throw` a new, more specific one to be handled by the calling code.

```java
try {
    return x / y;
} catch (ArithmeticException e) {
    throw new ArithmeticException("Attempt to divide by zero");
}
```

-----

## LBYL vs. EAFP

Exception handling is crucial for writing robust applications. There are two main philosophical approaches:

1.  **LBYL (Look Before You Leap)**: You check for potential errors *before* performing an operation. This involves using conditional statements to avoid exceptions.

    ```java
    private static int divideLBYL(int x, int y) {
        if (y != 0) {
            return x / y;
        } else {
            return 0; // Return a default value on failure
        }
    }
    ```

2.  **EAFP (Easier to Ask for Forgiveness than Permission)**: You assume the operation will succeed and handle the exception if it fails. This is common in Python; in Java, a simple check (LBYL) is usually preferred, and exceptions are kept for unexpected errors.

    ```java
    private static int divideEAFP(int x, int y) {
        try {
            return x / y;
        } catch (ArithmeticException e) {
            return 0; // Handle the exception and return a default value
        }
    }
    ```

-----

## Code Files

- [ExceptionDemo.java](ExceptionDemo.java) - exception demo
- [RajatException.java](RajatException.java) - custom exception class

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
