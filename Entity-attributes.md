Entities behave like key/value pairs and are initially empty.

Further key/value pairs are called *attributes* (or *properties*) and can be added or set using this syntax:

  ```
  author(book) := "Alan Turing";
  ```

Any object can be assigned to an attribute - including other entities, recursively!

  ```
  create person called greatScientist;
  name(greatScientist) := "Alan Turing";
  println greatScientist;

  create book;
  author(book) := greatScientist;
  ```