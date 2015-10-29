The general form of the **if** statement is defined as:

```
if conditionA {
  //Statements to be executed if conditionA is true
} else if conditionB {
  //Statements to be executed if conditionB is true
} else {
  //Statements to be executed if the above conditions are all false
}
```
Where:

* There can be as many **else if** branches as needed - even zero

* The **else** part is optional as well

Please, note that *condition* does not require parentheses - but it *must* be followed by a block between braces, to improve readability.

Conditional blocks do *not* define a scope: variables defined in conditional blocks get defined in the scope of the current event/procedure.