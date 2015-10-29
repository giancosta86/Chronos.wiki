Procedures are top-level, named blocks of statements.

A procedure can define zero or more parameters and can contain any number of statements.

For example:
```
procedure procedureWithNoParams {
  //Statements here
}

procedure updateStats(book, quantity) {
  //Statements here
}
```

Procedures cannot be nested.

To call a procedure, employ the **call** statement:

```
call procedureWithNoParams;

call updateStats(myReferenceGuide, 5);
```

User-defined functions are, by design, *not* supported, but entities provide a way to simulate them:

```
event start {
  create result;
  call sum(6, 8, result);
  println "The sum is: " + value(result);

  destroy result;
}

procedure sum(x, y, result) {
  value(result) := x + y;
}
```

Incidentally, the example above shows that events and procedures can be declared in any order.

To return from a procedure, just employ the **return** statement.

```
return;
```