Setting properties of entities is effective, but it presents 2 major drawbacks:

* Property names must be valid identifiers - in particular, they cannot be numbers
* Property names cannot be *dynamic* - to access the *title* property of a *book* entity, we need to write *title(book)*, which is hardwired in the code.

To overcome this limitation, at the beginning of the program it is possible to define special global variables called *maps*:

```
map mapName;
```

A map is a dictionary of properties, like an entity, but:

* Its keys can be *any primitive*, immutable value type (especially numbers)
* The key can be any expression, unknown until the very moment when it's accessed

For example:

```
map myMap;

event start {
  myMap("title") := "Chronos reference guide";

  titleProperty := "title";

  //We are accessing the map via an expression!
  println myMap(titleProperty);
}
```

Arrays are a very useful application of maps:

```
map bookArray;
bookCount := 10;

event start {
  i := 1;
  while (i <= bookCount) {
    create book;
    title(book) := "Reference Guide - Part " + i;
    bookArray(i) := book;
    i := i + 1;
  }

  i := 1;
  while (i <= bookCount) {
    println title(bookArray(i));
    i := i + 1;
  }

  i := 1;
  while (i <= bookCount) {
    destroy bookArray(i);
    i := i + 1;
  }
}
```

In this example, we didn't need to declare the "array size" - because it is actually a map: such feature is especially useful to define *sparse arrays*.

**Note**: unlike queues, maps belong to the *global namespace*, so they might be shadowed by local variables. Also, it is perfectly licit (but rather obscure and not recommendable) to overwrite them via *global assignments*.