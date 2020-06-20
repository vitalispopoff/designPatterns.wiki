
## Initial Case

We don't have it yet, but we get the general idea of the situation : there is a function needing an implementation, but we'd rather have like more implementation of it, and keep the ability to switch between'em.

For the initial case let us have a data structure class.

![Bidirectionaly linked list](https://github.com/vitalispopoff/designPatterns/blob/master/src/strategies/_initialCase/uml/_initialCase.png)

Starting with a bidirectionaly linked list, that soon will turn out to be not enough.

_TL;DR: many different algorithms, each available straight away on demand._

## Null Object

The main motivation of this pattern is to somehow counteract the aftermath of introducing a `null` to the business logic.
In many cases `null` becomes a must-have, but not without a cost: `null` does bow to no one. No interface will work with `null`, any interaction will end up in NullPointerException, which calls for either additional logic in the algorithms, or faking the null.

And that's essentially what the Null Object pattern is: faking the null.

![Null Object implementation for the Node](https://github.com/vitalispopoff/designPatterns/blob/master/src/strategies/nullObject/implementation_01/uml/nullObject_implementation_01.png)

There are a number of advantages of the pattern:

* the null part of the implementation is separated, and its definition as "doin' nothing" depends on the designers intentions,
* the pattern structure may consist of several equivalent null object classes used interchangeably depending on the context,
* the null object implementation may need neither separate logic nor testing procedures,
* the separation of the null object classes makes the code easier to read and maintain,

>Null Object is a concrete collaborator class that acts as thecollaborator for a client which needs one. The null >behavior is not designed to be mixed into anobject that needs some do nothing behavior. It is designed for a class >which delegates to acollaborator all of the behavior that may or may not be do nothing behavior.
 
[3]>p.5

_This is somewhat troubling, as the Node example may indeed be not a proper one..._
_Need further investigation._


On the other hand according to the [_jwalker_](http://www.cs.oberlin.edu/~jwalker/nullObjPattern/) the null object is regarded as a special case for two related design patterns:
* Whole Value
* Exceptional Value

both described in [The Checks (:) Pattern Langauge of Information Integrity](http://c2.com/ppr/checks.html) - this needs further reading.


## State

A good description calls for a good example, the example for the state pattern will be taken from the Minecraft.

Yup.

In the overworld one of the most common blocks of the top layer of ground is the dirt block. Actually it's a family of blocks, which switch with one another depending on the context (placing, and interaction).
So we've got:

* dirt,
* coarse dirt,
* mycelium,
* grass,
* grass path,
* farmland...

Different types of the block differ in their interaction with tools, animals, plants, and even the player. A good part of these interactions causes one type of the block to become another, like 

* hoeing the grass turns it to the farmland, 
* shoveling the grass turns it into the grass path,
* jumping on the farmland causes it to become dirt
* one may produce a coarse dirt with the formula including the dirt,
* spilling the water over grass or mycelium turns it into the dirt,
* in a daylight dirt may turn into mycelium or grass,
* certain plants will grow or spread on different blocks,
* some of the types prevent animals from spawning.

So the name of the game is apparently to build a logic enabling these mechanics straight in the real-time game-play, while keeping all of the types close enough to respond to interaction as if it was a single type of block changing its state with a change of the context.




## Strategy

### Bibliography

* [null_1] [Null Object, Wiki](https://en.wikipedia.org/wiki/Null_object_pattern)
* [null_2] [Null Object, KWoyke > Baeldung](https://www.baeldung.com/java-null-object-pattern)
* [null_3] [Null Object, JWalker > Oberlin.edu](http://www.cs.oberlin.edu/~jwalker/nullObjPattern/)
* [null_4] [Null Object Pattern, Bobby Woolf](http://www.cs.ox.ac.uk/people/jeremy.gibbons/dpa/nullobject.pdf)
* [Strategy, Wiki](https://en.wikipedia.org/wiki/Strategy_pattern)
* [Strategy, Bealdung](https://www.baeldung.com/java-strategy-pattern)

