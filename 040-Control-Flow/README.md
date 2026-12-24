# Control Flow

if / else, switch, loops (for, while, do-while, for-each), break/continue, ternary operator and reading user input.

In Java, there are four key control flow statements used for looping and selection. 🔄

1.  **Switch** statement
2.  **For** statement
3.  **While** statement
4.  **Do-while** statement

-----

## `if`, `else if`, `else`

These statements are used to control the flow of execution based on certain conditions.

  * **Indentation is Important**: Proper indentation makes code much more readable, especially within control flow blocks.

-----

## Short Hand If...Else (Ternary Operator)

```java
variable = (condition) ? expressionTrue : expressionFalse;

// Example
String result = (time < 18) ? "Good day." : "Good evening.";
```

-----

## Switch Statement

The `switch` statement executes a block of code depending on the value of a variable or an expression.

The `switch` statement selects one of many code blocks to be executed.

```java
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}

// Example
int day = 4;
switch (day) {
  case 6:
    System.out.println("Today is Saturday");
    break;
  case 7:
    System.out.println("Today is Sunday");
    break;
  default:
    System.out.println("Looking forward to the Weekend");
}
// Outputs "Looking forward to the Weekend"
```

```java
int switchValue = 5;
switch(switchValue) {
    case 1:
        System.out.println("Value was 1");
        break;
    case 2:
    case 3:
    case 4:
        System.out.println("was a 2, or a 3, or a 4");
        System.out.println("Actually it was a " + switchValue);
        break;
    default:
        System.out.println("Was not 1, 2, 3, or 4");
        break; // Technically don't need this break at the end
}
```

-----

## For Statement

The `for` loop is used to iterate over a range of values or a collection. Its syntax consists of initialization, a termination condition, and an increment/decrement step.

**Syntax:** `for(initialization; termination_condition; increment)`

### For-Each Loop

This is used exclusively to loop through elements in an array (or other collections).

```java
for (type variableName : arrayName) {
  // code block to be executed
}

// Example
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
for (String i : cars) {
  System.out.println(i);
}
```

-----

## While Statement

A `while` loop executes a block of code as long as its condition is true. The condition is checked *before* the loop body is executed.

**Syntax & Example:**

```java
// Syntax
while(condition) {
    // statements
}

// Example
int count = 0;
while(count != 5) {
    System.out.println("Count value is " + count);
    count++;
}
```

-----

## Do-While Statement

A `do-while` loop is similar to a `while` loop, but it checks the condition *after* executing the loop body. This means the loop will always run at least once.

This loop will execute the code block once, before checking if the condition is true, then it will repeat the loop as long as the condition is true.

**Syntax & Example:**

```java
// Syntax
do {
    // statements
} while(condition);

// Example
int count = 1;
do {
    System.out.println("Count value is " + count);
    count++;
} while (count != 6);
```

```java
// Another example
int i = 0;
do {
  System.out.println(i);
  i++;
}
while (i < 5);
```

-----

## Loop Control: `continue` & `break`

  * **continue**: Skips the current iteration of a loop and proceeds to the next one. Any code below the `continue` statement in the current iteration will not be executed.
  * **break**: Exits the loop entirely, regardless of the loop's condition.

-----

## Reading User Input ⌨️

You can read input from the user using the `Scanner` class.

```java
import java.util.Scanner;

// Create a scanner object
Scanner scanner = new Scanner(System.in);

System.out.println("Enter your name: ");
String name = scanner.nextLine(); // Reads a line of text

// Note: If reading numbers before a string, you might need an extra scanner.nextLine()
// to handle the newline character left by the previous read.
// scanner.nextLine();

// Close the scanner to prevent resource leaks
scanner.close();
```

## See Also

- [Updated Switch Statement and Expression](../006-Java-Quick-Review/README.md#52-updated-switch-statement-and-expression) in the Java Quick Review

## Code Files

- [Switch.java](Switch.java) - switch statement
- [UpdatedSwitch.java](UpdatedSwitch.java) - updated switch
- [DayOfTheWeekChallenge](https://github.com/im-Rajat/Java/tree/main/040-Control-Flow/DayOfTheWeekChallenge) - day of the week challenge
- [ForStatement.java](ForStatement.java) - for statement
- [Sum3And5](https://github.com/im-Rajat/Java/tree/main/040-Control-Flow/Sum3And5) - sum of numbers divisible by 3 and 5
- [WhileAndDoWhile.java](WhileAndDoWhile.java) - while and do-while
- [DigitSumChallenge](https://github.com/im-Rajat/Java/tree/main/040-Control-Flow/DigitSumChallenge) - digit sum challenge
- [ParsingValuesFromString](https://github.com/im-Rajat/Java/tree/main/040-Control-Flow/ParsingValuesFromString) - parsing values from a string
- [ReadingUserInput.java](ReadingUserInput.java) - reading user input
- [ReadingUserInputChallenge.java](ReadingUserInputChallenge.java) - reading user input challenge
- [MinAndMaxInputChallenge](https://github.com/im-Rajat/Java/tree/main/040-Control-Flow/MinAndMaxInputChallenge) - min and max input challenge
- [UserInput.java](UserInput.java) - user input demo
- [UserInputScanner.java](UserInputScanner.java) - user input with Scanner

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [W3Schools Java Tutorial](https://www.w3schools.com/java/default.asp)
