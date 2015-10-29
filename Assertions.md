The **assert** statement enables a basic but effective form of [design by contract](https://en.wikipedia.org/wiki/Design_by_contract):

```
assert condition;
```

Whenever such a statement is encountered, *condition* is evaluated and, if is **false**, the program crashes, reporting such line.

Assertions are very useful to state program constraints, therefore ensuring consistency.