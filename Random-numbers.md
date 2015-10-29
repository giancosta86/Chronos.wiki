Chronos supports random numbers via 3 predefined functions:

* *uniformRandom(min, max)*: returns a random *Double* value with uniform distribution in the range [min; max). Please note that *max* is *excluded*

* *uniformIntRandom(min, max)*: returns a random *Int* value with uniform distribution in the range [min; max]. In this case, *max* is *included*

* *expRandom(averageValue)*: return a random *Double* value with exponential distribution having the given average value

Whenever a program starts, a new random seed is chosen; you can set the random seed at any time by using the **setRandomSeed** statement:

```
setRandomSeed numericExpression;
```
