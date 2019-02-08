All equality checks in MVEL are based on _value_ not _reference_. Therefore the expression `foo == 'bar'` is the equivalent to `foo.equals("bar")` in Java.

## Comparing against a boolean value
Comparing only boolean values works as expected:  
```java
true == true // true
true == false // false
false == false // true
```
When numbers and strings are compared to boolean values some special rules apply:
```java
0 == true // false
"0" == true // false
1 == true // true
"1" == true // true
"" == true // false
"false" == true // false
"no" == true // false -- special MVEL feature ;)
"off" == true // false -- special MVEL feature ;)
"any other String" == true //true
```

## Testing for Value Emptiness
MVEL provides a special literal for testing for [emptiness](Value+Emptiness) of a value, cleverly named empty.  
For example:  
`foo == empty`

The example expression will be true if the value of foo satisfies any of the requirements of [emptiness](Value+Emptiness).

## Testing for Null
MVEL allows both the use of the keyword **null** or **nil** to represent a null value.  
```foo == null;
foo == nil; // same as null
```

## Value coercion
MVEL's type coercion system is applied in cases where two incomparable types are presented by attempting to coerce the right value to that of the type of the left value, and then vice-versa.  
For example:
```
"123" == 123;
```
This expression is true in MVEL because the type coercion system will coerce the untyped number 123 to a String in order to perform the comparison.