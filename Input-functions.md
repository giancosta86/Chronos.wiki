Input is performed by functions:

* **readDouble**(*prompt*)
* **readInt**(*prompt*)
* **readBool**(*prompt*)
* **readString**(*prompt*)

where *prompt* is an expression that will be converted to *String* and shown to the user. It is usually a string literal.

The actual implementation of these functions depends on the underlying environment, but it's reasonable to assume, for example, that **readInt** will not return until the user has typed an integer value, and that it will terminate the program in case of interrupted input.