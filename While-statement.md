The **while** statement is defined as:

```
while condition {
  //Statements to be executed
}
```

Please, note that *condition* does not require parentheses - but it *must* be followed by a block between braces, to improve readability.

The loop body does *not* define a scope: variables defined within such block get defined in the scope of the current event/procedure.