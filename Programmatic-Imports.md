By default, like Java, MVEL provides all `java.lang.*` classes pre-imported as part of the compiler and runtime. However, MVEL provides the ability to programmatically import individual classes, entire packages, and even static methods.

Taking advantage of this means taking a bit of a journey away from the cozy org.mvel.MVEL convenience class, but it's nothing too absurd.
## Importing Classes
Consider the following:
```java
// where someExpression is a String or char[] of the expression to be compiled.
 ExpressionCompiler compiler = new ExpressionCompiler(someExpression);  
 
ParserContext context = new ParserContext();
context.addImport("Message", Message.class);
context.addImport("MessageFactory", MessageFactory.class);
        
Serializable compiled = compiler.compile(context); // compile the expresion
```
In this example we add two imports for both the classes Message and MessageFactory. It's important to mention, as some of you may be wondering, that it is in fact possible to alias classes here, rather than using their _real_ names. For example:
```java
//...
context.addImport("Utils", ScriptUtilities.class);
//...
```
In this case, the compiler will resolve the token Utils as the ScriptUtilities class. This can be handy for cases where you may be implementing a DSL on top of MVEL, and it is not your intention to expose your implementation, but rather provide an easy, short-hand API.
## Importing Packages
Package imports can be accomplished through the addPackageImport method in ParserContext. Example:
```java
ParserContext ctx = new ParserContext();
ctx.addPackageImport("java.util"); // imports the entire java.util.* package.

ExpressionCompiler compiler = new ExpressionCompiler("map = new HashMap();");
Serializable s = compiler.compile(ctx);
```
## Importing Static Methods
MVEL does not currently support in-language function definition (this feature will appear in 2.0 – the next version of MVEL). However, MVEL supports the next best thing; the ability to import static methods from Java classes as global functions in your scripts.
```java
ParserContext ctx = new ParserContext();
try {
    ctx.addImport("time", System.class.getMethod("currentTimeMillis", long.class)); 
}
catch (NoSuchMethodException e) {
    // handle exception here.
}

ExpressionCompiler compiler = new ExpressionCompiler("time();");
Serializable s = compiler.compile(ctx);
```
As you may see from the example, static method imports are represented by a java.lang.reflect.Method object, so you will need to use the Reflection API to handle this. We know it's not as pretty and elegant as all the other integration code, but this really is the best way. 

The more cool part of this, is that we have imported the System.currentTimeMillis() method and aliased it to the global function time() in our script. Once again, a really useful way to aggregate disparate static methods as utility functions into your scripts.