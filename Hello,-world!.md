A minimal example is as simple as:

```
event start {
    println "Hello, world! ^__^";
}
```

The **println** statement does not require parentheses: this is a common trait in Chronos, but you can always add parentheses, if you wish.
Statements must *always* end with a semicolon, ";", unless they end with a "}" (for example, the **if** and **while** blocks).

The *start* event is always executed at time 0: the current time is represented by a double, read-only value which can be accessed via the keyword expression **now** (or **time.v**). For example:

```
println now + 5;
```