MVEL is an expression language based on Java-syntax, with some marked differences specific to MVEL.  Unlike Java however, MVEL is dynamically typed (with optional typing), meaning type qualification is not required in the the source. 

An MVEL expression can be as simple as a single identifier, or as complicated as a full blown boolean expression with method calls and inline collection creations.

## Simple Expressions
MVEL is an expression language and hence supports expressions like
```java
pi = 3.1415 //assigns the value 3.1415 to the variable named "pi"
3 + 5 // the expression result is 8
firstName = "John"
````
As shown above MVEL does support numbers and Strings in expressions. Numbers can be integers or real numbers - '.' is used as the decimal point separator. Strings start with single or double quote. The starting quote needs to match the closing quote:
```java
name = 'John' // ok
name = "Tom" // ok
name = "Mike' // illegal expression 
name = '"Berti' // ok results in the string "Berti
name = ''Kunibert''// results in an empty String - looks like a bug in MVEL (?)
```

## Comments
MVEL support Java style comments, single line comments starting with //, for example
```java
a = 3 + 5; //comment until end of line
//single line comments can also start at beginning of the line
```
and multi line comments starting with /* and ending with */, for example
```java
/* this is a multi line
comment that is ignored by the MVEL interpreter/compiler */
a = 3 + 5;
```

## Simple Property Expression
`user.name`  
In this expression, we simply have a single identifier (user.name), which by itself, is what we refer to in MVEL as a a property expression, in that the only purpose of the expression is to extract a property out of a variable or context object.  Property expressions are one of the most common uses, allowing MVEL to be used as a very high performance, easy to use, reflection-optimizer.  

MVEL can even be used for evaluating a boolean expression:
`user.name == 'John Doe'` 
 
Like Java, MVEL supports the full gambit of operator precedence rules, including the ability to use bracketing to control execution order.  
`(user.name == 'John Doe') && ((x * 2) - 1) > 20`

## Multiple statements
You may write scripts with an arbitrary number of statements using the semi-colon to denote the termination of a statement. This is required in all cases except in cases where there is only one statement, or for the last statement in a script.  
`statement1; statement2; statement3`  
Note the lack of semi-colon after statement3.

New lines are not substitutes for the use of the semi-colon in MVEL.

## Returned Values
MVEL is designed to be an integration language at it's core, allowing developers to provide simple scripting facilities for binding and logic. As such, MVEL expressions use a last value out principle. This means, that although MVEL supports the return keyword, it is almost never needed. For example:  
`a = 10;`  
`b = (a = a * 2) + 10;`  
`a;`  
In this particular example, the expression returns the value of a as it is the last value of the expression. It is functionally identical to:  
`a = 10;`  
`b = (a = a * 2) + 10;`  
`return a;`  
## See Also
* [Property Navigation](Property+Navigation)