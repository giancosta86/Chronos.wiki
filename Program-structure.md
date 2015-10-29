The program structure can be outlined as follows:

```
<global statements>

<one or more event/procedure definition, in any order>

event start {
  <startup code>
}
```

where *global statements* can be, in any order:

* assignments - in this case, the **global** keyword is forbidden - this is the only case where a basic assignment creates a global variable

* queue creation statements (see below)

* map creation statements (see below)

* the **$disableHeapCheck** directive, to turn off deallocation checks at the end of a program (see below)


The *start* event is automatically called when the program starts, like the *main* function in Java or Scala: it must schedule other events, which, in turn, can schedule other events.

The program terminates when:

* there are no more events scheduled
* the user does not provide required input
* a wrong operation is performed (for example, an invalid type conversion)