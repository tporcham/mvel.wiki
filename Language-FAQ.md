### Why doesn't the .class reference work?
MVEL does not have a special .class identifier to refer to types like Java. Instead you refer to a class reference simply by it's name. For example, if a method accepts type Class as a parameter you would call it just like this:
```java
// MVEL
someMethod(String);

// Java-equivalent
someMethod(String.class);
```
In fact, MVEL treats ._class_ as a regular bean property. So by writing String.class the value returned will be an instance of java.lang.Class referring to java.lang.Class itself, since it would be the equivalent of writing String.class.getClass() in Java.

The principle reason for this, is that MVEL has a dynamic type system which treats types as first-class objects, rather than "special" objects like in Java (hence the need for .class). And as such, MVEL allows for class types to be referenced as ordinary variables unlike Java, allowing for type-aliasing.
