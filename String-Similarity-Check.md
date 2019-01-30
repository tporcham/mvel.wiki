String similarity is measured as a percentage of how similar two strings are, character-for-character.

Consider the following:
```java
"foo" strsim "foo"     //(1)
"foobar" strsim "foo"  //(2)
"bar0" strsim "bar"    //(3)
"oobar" strsim "bar"   //(4)
```
1. has a similarity of: 1.00 (or 100%)
1. has a similarity of: 0.50 (or 50%)
1. has a similarity of: 0.75 (or 75%)
1. has a similarity of: 0.60 (or 60%)

You get the idea.