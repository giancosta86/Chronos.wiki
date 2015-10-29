### Creating entities

To create an entity and assign it to a local variable, you need to *allocate* it with the **create** statement, which comes in 2 forms:

  * the basic form is, for example:
    ```
    create book;
    ```

    This creates an entity of type *book* and also assigns it to the local variable named *book*.


  * the extended form supports the declaration of both an entity type and a local variable, and it's preferable in order to declare 2 entities of the same type in the same scope:

    ```
    create book called exampleBook;
    create book called anotherBook;
    ```

    Now the local context contains 2 variables - *exampleBook* and *anotherBook*, both of type *book*.

Strictly speaking, the entity type does not affect the internal structure of entities. It has just 2 main purposes:

 * in a domain-driven approach, it participates in the description of the entity - for example, printing an entity shows its type and its attributes

 * if the entity type coincides with an event name, an entity notice is created instead; we'll return on this concept later.

After creating an entity, you can assign it to other local/global variables. Please, keep in mind that only the *reference* to the entity will be copied, therefore all the variables will point to the very same entity in memory.


### Entity attributes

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


### Deallocating entities

Entities *should* be deallocated, via the following statement:

```
destroy localOrGlobalVariable; //Must reference an entity
```

Deallocating the same entity twice results in a failure.

If the program successfully terminates, Chronos will report all the entities that were not deallocated: this check has actually no effect, but it is due to the didactic nature of Chronos.

To optimize performances and memory requirements, this check can be turned off via the **$disableHeapCheck** global statement at the beginning of the program:

```
$disableHeapCheck;
```