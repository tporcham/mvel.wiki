# Operators
The following chart is a complete list and description of all operators present in MVEL.
## Unary Operators
| Operator  | Description | Example |
| --------- | ----------- | ------- |
| `new`       | Object instantiation  | `new String("foo")` |
| `with`       | [Block WITH Operator](BlockWithOperator). Perform multiple operations on a single object instance  | `with (value) { name = 'Foo', age = 18, sex = Sex.FEMALE }` |
| `assert`       | Assert that a value is true or fail with an AssertionError  | `assert foo != null` |
