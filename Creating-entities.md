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