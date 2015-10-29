Chronos is a programming language based on an multi-layered architecture:

* The *parser* is in Java, generated via ANTLR.

* The concrete tree visitor, creating the AST, is written in Scala. In particular, the methods of the *BasicAstBuilder* object generate the AST from the program source code.

* The virtual machine is written in Scala as well, and it's pluggable in other applications: by implementing the traits *Input* and *Output*, and passing them to an instance of the *Interpreter* class, other software can integrate the Chronos engine.

* [Chronos-IDE](https://github.com/giancosta86/Chronos-IDE) is an application mixing the Chronos Virtual Machine into [OmniEditor](https://github.com/giancosta86/OmniEditor), an easy-to-use JavaFX library for creating custom IDEs.