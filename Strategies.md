
## Initial Case

We don't have it yet, but we get the general idea of the situation : there is a function needing an implementation, but we'd rather have like more implementation of it, and keep the ability to switch between'em.

Like a proper polish style of a hybrid automobile: You buy a japanese hybrid car with a double diesel/electric engine, and then customize it to work with autogas, and add a generator to enable a use of a regular petrol.

You end up with 4 different sources of energy for your car:

* burnt fish'n'chips oil from a local fastfood restaurant (diesel engine should cope with that, whether the fishbones, and burnt breadcrumbs are filtered out),
* diesel,
* regular gas (via generator to charge the batteries for the electric engine),
* autogas,
with a bit of unconventional engineering ideas You may even enable switching between different fuel modes on the fly.

TL;DR: as many different algorithms as possible, and all available straight away on demand.


## Null Object

The main motivation of this pattern is to somehow counteract the aftermath of introducing a null to the business logic.

On the other hand according to the [_jwalker_](http://www.cs.oberlin.edu/~jwalker/nullObjPattern/) the null object is regarded as a special case for two related design patterns:
* Whole Value
* Exceptional Value

both described in [The Checks (:) Pattern Langauge of Information Integrity](http://c2.com/ppr/checks.html) - this needs further reading.


## State


## Strategy

### Bibliography

* [null_1] [Null Object, Wiki](https://en.wikipedia.org/wiki/Null_object_pattern)
* [null_2] [Null Object, KWoyke > Baeldung](https://www.baeldung.com/java-null-object-pattern)
* [null_3] [Null Object, JWalker > Oberlin.edu](http://www.cs.oberlin.edu/~jwalker/nullObjPattern/)
* [null_4] [Null Object Pattern, Bobby Woolf](http://www.cs.ox.ac.uk/people/jeremy.gibbons/dpa/nullobject.pdf)
* [Strategy, Wiki](https://en.wikipedia.org/wiki/Strategy_pattern)
* [Strategy, Bealdung](https://www.baeldung.com/java-strategy-pattern)

