## Language Guide

Note About MVEL Documentation  
This is the documentation for MVEL 1.2.x and 1.3.x. If you are using [MVEL 2.*](https://github.com/mvel/mvel), please proceed to the [Language Guide for 2.0](http://mvel.documentnode.com)

MVEL has largely been inspired by Java syntax, but has some fundamental differences aimed at making it more efficient as an expression language, such as operators that directly support collection, array and string matching, as well as regular expressions.

In addition to the expression language, MVEL serves as a templating language for configuration and string construction.

MVEL 1.x expressions may consist of:
* Property expressions
* Boolean expressions
* Method invocations
* Variable assignments

## Contents

1. [Basic Syntax](Basic+Syntax)
1. [Operators](Operators)
1. [Value Tests](ValueTests)
1. [Inline List, Maps and Arrays](ListsMapsArrays)
1. [Property Navigation](Property+Navigation)
1. [Control Flow](ControlFlow)
1. [Projections and Folds](ProjectionsFolds)
1. [Assignments](Assignments)
1. [Macros](Macros)
1. [Interceptors](Interceptors)
1. [Typing](Typing)
1. [Language FAQ](LanguageFAQ)

## Extras

[Sample Scripts](SampleScripts)

Still Stuck? [CoreConfidenceTests](/tporcham/mvel/blob/master/src/test/java/org/mvel/tests/main/CoreConfidenceTests.java
) is a good place to look for examples on all of MVEL's language capabilities.
