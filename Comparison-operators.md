*Comparison operators* are **=** (equality, whereas assignment is **:=**), **!=**, **>**, **>=**, **<**, **<=**:

  * *Double*, *Int* and infinities are comparable

  * *Strings* are comparable

  * **true** > **false**

  * *Entities* and *event notices* (which are a kind of entity) are comparable, but the comparison is performed on their memory address: consequently, only **=** and **!=** are meaningful, to understand if two entity variables refer to the very same object

Comparison operators have more priority than logical operators, but, as usual, it is best to use parentheses.