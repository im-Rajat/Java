# Archived

Original files, kept as they were: section PDFs, course slides, zip files, and the OneNote / PDF versions of my notes.

- [Java-Programming-Course](https://github.com/im-Rajat/Java/tree/main/000-Archived/Java-Programming-Course): the Udemy course "Java Programming Masterclass for Software Developers": section PDFs, `Notes/` (slides, section PDFs, OneNote), the combined PDF, and the zip files from the JavaFX and Java 9 sections
- [OneNote-Notes](https://github.com/im-Rajat/Java/tree/main/000-Archived/OneNote-Notes): `Java-Basic-Tutorial` and `Java-Interview-Questions` (`.one` and `.pdf`)
- [Java-Backend-Development](https://github.com/im-Rajat/Java/tree/main/000-Archived/Java-Backend-Development): the OneNote and PDF of the backend notes

## Where did my old notes go?

| Old location | New topic |
|---|---|
| `Java-Programming-Course/Section_NN_*/README.md` (25 sections) | See the [section → topic map](#course-section-topic-map) below |
| `Java-Programming-Course/Section_NN_*/<project>` (the course code) | Moved into the topic folder of its section. A project with one file became one file named after the project (e.g. `Generics/src/com/rj/Main.java` → `090-Generics/Generics.java`, class renamed to match). Bigger projects keep their folder, without `src/com/rj/` (the `com.rj` package was removed; sub-packages like `com.rj.game` are now `game`). JavaFX and Java 9 module projects are unchanged. |
| `Practice-Java/README.md` (Java Basic Tutorial) | Split by heading into the topics (Printing Data, Operators, Strings in 020, Loops in 040, OOP in 050, Collections in 110, Exceptions in 120 ...). Its "Quick Notes": the public class rule went to 050, the abstract Account example to 080 |
| `Practice-Java/corejava/*.java` | Moved next to the topic note they belong to |
| `Practice-Java/Projects`, `Practice-Java/designpatterns`, `Practice-Java/leetcode`, `Practice-Java/Main.java` | [910 Projects](../910-Projects/README.md), [915 Practice Code](../915-Practice-Code/README.md) |
| `Interview-Questions/` | [900 Interview Questions](../900-Interview-Questions/README.md) |
| `Java-Backend-Development/Java-Programming-Tutorial/README.md` | [006 Java Quick Review](../006-Java-Quick-Review/README.md) (kept whole, for a quick revision) |
| `Java-Backend-Development/README.md` | [005 Backend Learning Path](../005-Backend-Learning-Path/README.md) |
| `00_Archived/` | `OneNote-Notes/` in this folder |

The old notes are still in git history, for example: `git show main:Java-Programming-Course/Section_12_Java_Collections/README.md`.

## Where did the `Practice-Java/corejava` files go?

All 34 files moved next to the topic note they belong to (the `package corejava;` line was removed, so each one runs on its own, e.g. `java VarKeyword.java`):

| Topic | Files |
|---|---|
| [010-Introduction-and-Setup](../010-Introduction-and-Setup/README.md) | `FirstCode.java` |
| [020-Data-Types-Operators-and-Strings](../020-Data-Types-Operators-and-Strings/README.md) | `VarKeyword.java` |
| [030-Expressions-Statements-and-Methods](../030-Expressions-Statements-and-Methods/README.md) | `VarargsDemo.java` |
| [040-Control-Flow](../040-Control-Flow/README.md) | `UpdatedSwitch.java`, `UserInput.java`, `UserInputScanner.java` |
| [050-Classes-Constructors-and-Inheritance](../050-Classes-Constructors-and-Inheritance/README.md) | `InheritanceDemo.java`, `ObjectDemo.java`, `SuperDemo.java` |
| [060-Encapsulation-Composition-and-Polymorphism](../060-Encapsulation-Composition-and-Polymorphism/README.md) | `EncapsulationDemo.java`, `MethodOverriding.java` |
| [070-Arrays-and-Autoboxing](../070-Arrays-and-Autoboxing/README.md) | `ArrayAndForLoop.java`, `WrapperDemo.java` |
| [080-Abstract-Inner-Classes-and-Interfaces](../080-Abstract-Inner-Classes-and-Interfaces/README.md) | `AbstractDemo.java`, `AnonymousClass.java`, `InnerDemo.java`, `InterfaceDemo.java`, `InterfacewithAnonymousClass.java`, `InterfacewithAnonymousClass2.java`, `RecordClasses.java`, `SealedClasses.java` |
| [090-Generics](../090-Generics/README.md) | `GenericWithList.java` |
| [100-Packages-Access-Modifiers-static-and-final](../100-Packages-Access-Modifiers-static-and-final/README.md) | `FinalKeywordDemo.java`, `StaticDemo.java` |
| [110-Collections](../110-Collections/README.md) | `CollectionClass.java`, `CollectionDemo.java`, `ComparableInterface.java`, `ListDemo.java`, `MapDemo.java`, `SetInterface.java` |
| [120-Exceptions](../120-Exceptions/README.md) | `ExceptionDemo.java`, `RajatException.java` |
| [140-Concurrency](../140-Concurrency/README.md) | `SyncDemo.java`, `ThreadDemo.java` |

## Course section → topic map

Course: [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)

| Section | Title | Now in |
|---|---|---|
| 1 | Course Introduction | [010 Introduction and Setup](../010-Introduction-and-Setup/README.md) |
| 2 | Software Tools Setup | [010 Introduction and Setup](../010-Introduction-and-Setup/README.md) |
| 3 | First Steps | [020 Data Types, Operators and Strings](../020-Data-Types-Operators-and-Strings/README.md) |
| 4 | Java Tutorial: Expressions, Statements, Code blocks, Methods and more | [030 Expressions, Statements and Methods](../030-Expressions-Statements-and-Methods/README.md) |
| 5 | Control Flow Statements | [040 Control Flow](../040-Control-Flow/README.md) |
| 6 | OOP Part 1 - Classes, Constructors and Inheritance | [050 Classes, Constructors and Inheritance](../050-Classes-Constructors-and-Inheritance/README.md) |
| 7 | OOP Part 2 - Composition, Encapsulation, and Polymorphism | [060 Encapsulation, Composition and Polymorphism](../060-Encapsulation-Composition-and-Polymorphism/README.md) |
| 8 | Arrays, Java inbuilt Lists, Autoboxing and Unboxing | [070 Arrays and Autoboxing](../070-Arrays-and-Autoboxing/README.md) (arrays, autoboxing) and [110 Collections](../110-Collections/README.md) (ArrayList, LinkedList, iterators) |
| 9 | Inner and Abstract Classes & Interfaces | [080 Abstract Classes, Inner Classes and Interfaces](../080-Abstract-Inner-Classes-and-Interfaces/README.md) |
| 10 | Java Generics | [090 Generics](../090-Generics/README.md) |
| 11 | Naming Conventions and Packages. static and final keywords | [100 Packages, Access Modifiers, static and final](../100-Packages-Access-Modifiers-static-and-final/README.md) |
| 12 | Java Collections | [110 Collections](../110-Collections/README.md) |
| 13 | JavaFX | [210 JavaFX](../210-JavaFX/README.md) |
| 14 | Basic Input & Output including java.util | [130 File I/O and NIO](../130-File-IO-and-NIO/README.md) (file I/O) and [120 Exceptions](../120-Exceptions/README.md) (exceptions) |
| 15 | Concurrency in Java | [140 Concurrency](../140-Concurrency/README.md) |
| 16 | Lambda Expressions | [150 Lambdas and Streams](../150-Lambdas-and-Streams/README.md) |
| 17 | Regular Expressions | [160 Regular Expressions](../160-Regular-Expressions/README.md) |
| 18 | Debugging and Unit Testing | [170 Debugging and Unit Testing](../170-Debugging-and-Unit-Testing/README.md) |
| 19 | Databases | [180 Databases and JDBC](../180-Databases-and-JDBC/README.md) |
| 20 | Java Networking Programming | [190 Networking](../190-Networking/README.md) |
| 21 | Java 9 Module System | [200 Java 9 Modules and Migration](../200-Java-9-Modules-and-Migration/README.md) |
| 22 | Migrating Java Projects to Java 9 | [200 Java 9 Modules and Migration](../200-Java-9-Modules-and-Migration/README.md) |
| 23 | Course Remaster in Progress | [030 Expressions, Statements and Methods](../030-Expressions-Statements-and-Methods/README.md) |
| 24 | Archived Videos | [210 JavaFX](../210-JavaFX/README.md) |
| 25 | Extra Information - Source code, and other stuff | [010 Introduction and Setup](../010-Introduction-and-Setup/README.md) |

In the course code, three projects from the "Remaster" and "Archived Videos" sections have the same name as older ones, so they got a suffix: `Methods_Remaster` and `IfKeywordAndCodeBlocks_Remaster.java` (in 030), and `HelloWorldFx_Archived` (in 210). Two project names with typos were fixed: `Methods2_DiffMerge` and `StatementsWhiteSpaceAndIndenting`.

In 10 projects the course had two `Main.java` files (one in the `com.rj` package, one without a package). Without the package they would clash, so the `com.rj` one is now `LessonMain.java`. Counter, ProducerConsumer and Starvation each had two copies of `ThreadColor.java` (the same code in two packages); each project now keeps one.
