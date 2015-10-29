To declare and initialize a variable in Chronos, just assign it a value. For example:

```
myVariable := 5;
```

When assigning a variable, it is visible, starting from that line, within the current event/procedure (the *local scope*).

Identifiers must begin with a letter (uppercase or lowercase) or an underscore ("\_"), and can also include digits starting from the second character.

The *primitive data types* are immutable:

  * *Double*: for example, 9.4. Maps to *double* on the JVM
  * *Int*: for example, 7. Maps to *int* on the JVM
  * *Bool*: **true** and **false**. Maps to *boolean* on the JVM.
  * *String*: for example, "Hello world" - with double quotation marks. String currently do not support escape sequences. Maps to *String* on the JVM
  * *[+/-]inf*: infinity values. They can be mixed with numbers in expressions.


Variables can be reassigned, even to different value types:

    ```
    X := "Hello"; //Now X refers to a String
    X := 80; //Now an Int
    X := -inf; //Now an infinity
    ```

When a binary operation relates an *Int* and a *Double*, the result is *Double*.

If both operands are *Int*, the result is *Int* - especially in *a / b*. For example:

  ```
  println 2 / 3; //Prints 0
  println 2.0 / 3; //Prints 0.6666666666666666
  ```

In *a + b*, if either operand is a *String*, the result will always be a *String*. You can alter this behaviour by using type conversions. For example:

  ```
  println 7 + "10";  //Prints 710
  println 7 + toInt("10"); //Prints 17
  ```

A global assignment can be achieved in 2 ways:

  * Via a normal assignment *before* any procedure/event declaration (that is, in the *global statements* section of the program)

  * By employing the **global** keyword before the assignment within the event/procedure block:

    ```
    global alpha := 9; //Assigns global var Y, creating it if needed
    ```

When a variable is employed in an expression, it will be looked for in 2 different scopes:

  1. the current local scope - which also includes:
    * in the case of a procedure, the parameter names
    * in the case of an event, the event name itself (see below)

  2. the global scope

Therefore, a local variable can *shadow* a global variable - by design, the only way to avoid the issue is to
choose a different name for the local variable.