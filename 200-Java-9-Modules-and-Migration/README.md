# Java 9 Modules and Migration

Notes on the Java 9 module system (Project Jigsaw) and migrating projects to Java 9.

## Java 9 Module System

Java 9 introduced a new program component known as a **module** through **Project Jigsaw**. A Java application can be seen as a collection of modules.

A **Module** is a named collection of data and code. Every module includes a **module descriptor file** named `module-info.java`, which is located in the module's root folder and contains metadata about the module.

---

## Normal vs. Open Modules

There are two main types of modules:

* A **Normal Module** (without the `open` modifier) grants access at compile-time and run-time *only* to types in packages that are explicitly exported.

* An **Open Module** (with the `open` modifier) grants compile-time access *only* to explicitly exported packages, but it grants run-time access to types in *all* its packages, as if they were all exported. This is particularly useful for reflection.

---

## Project Jigsaw

Project Jigsaw had four primary goals:

1.  **Scalable Platform:** Make Java more scalable for smaller devices.
2.  **Security and Maintainability:** Improve security and make the platform easier to maintain.
3.  **Improved Application Performance:** Enhance application performance.
4.  **Easier Developer Experience:** Simplify the development process.

---

## Module Terminology

Project Jigsaw and the community use several terms to describe different types of modules:

* **Named Modules:** A module that has a name: a standard module that has a `module-info.java` descriptor file (also called an explicit module), or an automatic module.

* **Unnamed Modules:** A module that does not have a name and is not explicitly declared.

* **Automatic Module:** Created when a regular JAR file (one without a `module-info.java` file) is placed on the module path.

* **Basic Modules:** An informal term for any module that is not an `open` module.

* **Aggregator Modules:** Convenience modules that usually contain no code of their own. They simply have a module descriptor that collects and re-exports the contents of other modules.

---

## Module Path vs. Class Path

* A **Module Path** is used by the compiler to find and resolve modules. Every module on the module path must have a module declaration (`module-info.java`); a plain JAR without one is treated as an automatic module.

* A **Class Path** represents a sequence of JAR files, used in pre-modular Java for locating classes.

---

## Migrating Java Projects to Java 9

When migrating projects to Java 9, you'll need to focus on **structuring the project** to support the module system.

### JDK 9 Releases

For resources and downloads, the official page was: [https://jdk.java.net/9/](https://jdk.java.net/9/).

However, please note the following:

> JDK 9 has been superseded. Please visit **[jdk.java.net](https://jdk.java.net/)** for the current version. Older releases, which do not include the most up-to-date security vulnerability fixes and are no longer recommended for use in production, remain available in the **[OpenJDK Archive](https://jdk.java.net/archive/)**.

## Code Files

- [music-ui-start](https://github.com/im-Rajat/Java/tree/main/200-Java-9-Modules-and-Migration/music-ui-start) - music UI project (starting point for migration)
- [Migrating-Java-Projects-to-Java-9-Transitive-Dependencies-Source-code](https://github.com/im-Rajat/Java/tree/main/200-Java-9-Modules-and-Migration/Migrating-Java-Projects-to-Java-9-Transitive-Dependencies-Source-code) - migration project with transitive dependencies

## Sources

- [Java Programming Masterclass for Software Developers (Udemy)](https://www.udemy.com/course/java-the-complete-java-developer-course/)
