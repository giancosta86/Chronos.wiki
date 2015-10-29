Events are the cornerstone of a simulation system, which is why Chronos is very flexible in this regard.

An event is a named, global, non-nestable block defining a local scope, exactly like procedure. But, unlike procedures, events cannot be called via the **call** statement and, consequently, they do not support parameters.

First of all, every program requires a *start* event, which is its entry point - a sort of *main* function, found in many traditional programming languages. The duty of the *start* event is to *schedule event notices*.

An *event notice* is simply *an entity whose type matches the name of an event*; being an entity, an event notice can be assigned properties.

For example:

```
event start {
  /*
  Creates an event notice bound to additionalEvent and assigns it
  to a local variable named "additionalEvent"
  */
  create additionalEvent;

  /*
  Creates an event notice bound to additionalEvent, assigning it
  to the local variable "myEventNotice"
  */
  create additionalEvent called myEventNotice;
}


event additionalEvent {

}
```

The first form is lighter, the second form is preferred to create multiple event notices referencing the same event within the same local context.

An event notice can also be *scheduled* - that is, the code of its related event will be executed at a given instant.

To schedule an event notice there are 4 variants of the **schedule** statement:

* **schedule** *eventName* **at** *instant*
* **schedule** *eventName* **called** *eventNotice* **at** *instant*

* **schedule** *eventName* **after** *interval*
* **schedule** *eventName* **called** *eventNotice* **after** *interval*

The first 2 forms schedule event notices by instant, the other 2 forms schedule by interval from the current instant. For example:

```
schedule additionalEvent at 90;
schedule additionalEvent called myEventNotice after 10;
```


To pass data to events, apart from (fairly inelegant) global variables, one can use *attributes of the triggering event notice*: in other words, every event has a local variable named like the event itself and referencing *the event notice created to schedule the event* - this means that it's possible to set attributes of the event notice while scheduling it, and retrieve such attributes within the event body. For example:

```
event start {
  //This creates an event notice referring customEvent
  //and assigned to the customEvent local variable
  create customEvent;
  magicNumber(customEvent) := 42;

  //This creates an event notice referring customEvent
  //and assigned to the myNotice local variable
  create customEvent called myNotice;
  magicNumber(myNotice) := magicNumber(customEvent) + 1;

  schedule customEvent at 10;
  schedule customEvent called myNotice at 15.5;
}


event customEvent {
  println magicNumber(customEvent);

  //Always destroy the event notice if you do not reschedule it
  destroy customEvent;
}
```

In the event block, the event notice can be rescheduled, or it can be destroyed, just like other entities; anyway, event notices *must* be destroyed at some point - unless the deallocation check is disabled via global directive, of course.

In both events and procedures, the special constants *now* and *time.v* both return the double value of the current simulation time - which is 0 in the *start* event and is automatically increased by the engine as the events flow.

The **return** keyword stops the current event, making the execution proceed to the next event in the schedule, if available.