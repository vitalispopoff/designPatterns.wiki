**DISCLAIMER: This article is a set of unverified notes.**

--

We might engroup, I guess, those (almost) three patterns into one, as their objective is to replace and reorganize the recognition of a contenxt, a context-based decisions, and return of a decision results from the business logic.
Am i right?

## [Initial case](https://github.com/vitalispopoff/designPatterns/tree/master/src/factories/_initialCase) 

is a `ToyProducer` class delivering two subclasses of `Toy` objects.

![Initial case structure scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/_initialCase/uml/Factories_initialCase.png)

The aggregation of a context data, the context-based decision on the class of a to-be-delivered object, and the return of the result objects, are all hard-coded in one method declared in the business logic class `ToyProducer` : `public Toy produceToy(String toyName)`, as a simple `if` `else if` `else` set of statements.

The problem with the code arises with every new toy subclass added: the method `produceToy(...)` needs a modification.

# Simple Factory

This scheme is said to be so basic, that actually not even a design pattern, but rather a technique, and the main idea behind it is to take the processes of context-based decision and construction of the objects, and separate from an actual business logic.

Also It seems like the factory class needs to be abstract or even an interface. This calls for a deeper dig - probably in later commits.

## Implementations

The most straightforward idea that probably represents the `Simple Factory` would be to move the `produceToy` method's body into another method, which would have to be declared in a brand newclass, called like `Factory` or whatever...

![Implementation_01 scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/simpleFactory/implementation_01/uml/Factory_01.png)

On one hand this step results in literal taking the responsibility of a context recognition and object construction off the `ToyProducer`, hence keeping it safe from unnecessary refactorisations caused by strictly operational issues.

On the other hand, this ain't the real solution: as there is still a class requiring a daily-basis interventions whenever the list of toys changes, and this new class will eventually get messy.

### Implementation_02

![Implementation_02 scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/simpleFactory/implementation_02/uml/Factory_02.png)

This implementation is a bit weird.

Class `ToyType` should be probably a class responsible for a delivery of a context logic. 

However it seems that this function may be neatly implemented with an enum, which (bonus!) has to implement an interface responsible for the proper construction method declaration in order to guarantee uniformity of the key method implementation across its entities.

BTW - we could declare `constructToy(...)` as an abstract method inside the enum rather, than doin' it in a separate interface, but eventually we'll need the interface anyway I guess.

So the `ToyType` is `enum` providing a separate constant for each `Toy` subclass. Each `ToyType` entity contains a local `@Override` of a `Factory` interface declared `constructToy` method.
The `ToyProducer` class knows about the `ToyType`, and uses its entities as a context data.

Supposedly nothing changes, yet the `Factory` interface forces the enum to be formatted in a specific way, also it is not a regular class we're about to maintain anymore - it's an enum.

### Implementation_03

![Implementation_03 scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/simpleFactory/implementation_03/uml/Factory_03.png)

Watch out! This is a sidequest - testing how far we can go with an enum exploitation.

Each toy list update requires not only the enum updated, but also adding a new Toy-family class.
There's no much we can do, but still there's something to mess around with, as the Toy-ihneriting classes may be moved into the `ToyType` entities, to become nested classes.

The scheme doesn't change much except for the `ToyDoll` and `ToyBall` becoming `private`, but, the `ToyType` entities `BALL` and `DOLL` grow in terms of their body code. Also they both are now self-sufficient carrying classes wich objects they construct, and deliver. 

So we're left with 

 * `Toy` - superclass defining toys;
 * `ToyProducer` - a client class that calls for the `Toy` objects;
 * `ToyType` - a combine-harvester-like monster responsible for the recognizing the context, and providing proper objects of the carried around `Toy` subclasses;
 * `Factory` - a factory-atrocities interface, which actually doesn't do a thing yet...

## Factory Method

According to the [binpress](https://www.binpress.com/factory-design-pattern/) the Factory Method differs from the Simple Factory in introducing a dedicated interface, that takes the responsibility of connecting between the business logic, and the classes doing the factory stuff. Wait what ?

Keep calm, and check the [implementation_03.ToyFactory](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/simpleFactory/implementation_03/ToyFactory.java) : in the declaration of the `produceToy` we're directly calling out the enum.

The business logic is connected to the factory class, and has now idea about the interface, which - let's be clear - is there only to force the enum to implement the methods. It least that's what I reckon at this point.

Switching the declaration to the interface changes the situation drammatically:
the business logic doesn't know about the factory classes anymore, the responsibility of connecting those two are now the interface's thing.

![Implementation_04 scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/factoryMethod/implementation_04/uml/Factory_04.png)

This is actually the implementation_04, and we're probably indeed in the factory method domain now.
Also - the Toy subclasses are now extracted back from the enum, and put in the Toys package. This part of the implementation_03 was to check out how far we could move with the enum madness...

_Ad rem_: this description of the factory method seems to be consistent with the GoF:DesignPatterns[...] definition with this single exception, that the _concrete creator classes_ are embedded in a single enum class as its entities.
What can I say except for that I feel the urge to explore this solution...

## Abstract Factory 

This one needs additional complication of the scheme, that's why we extract one of the parameters and promote to the independent context variable, so instead of a factory chosing between two (or more) products, we'll end up with two (or more) factories which provide two (or more) products each.

We'll provide toys profiled by their target gender.

![Abstract factory - implementation_05 scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/factories/abstractFactory/implementation_05/uml/AbstractFactory_implementation_05.png)

Now for the short explanation:
according to my elusive knowledge certain elements and relations depicted in the scheme are not a part of a canonical version of the abstract factory design pattern: these were presented in black (relation arrows) and white (classes).
The ToyProducer class is greyed as it is considered a client class.



---
## Sources:

1. [Wiki, Factory Method](https://en.wikipedia.org/wiki/Factory_method_pattern)
2. [Wiki, Abstract Factory](https://en.wikipedia.org/wiki/Abstract_factory_pattern)
3. [Gary Woodfine, Simple Factory Pattern.](https://garywoodfine.com/simple-factory-pattern/)
4. [Binpress, Factory Design Pattern](https://www.binpress.com/factory-design-pattern/)
5. [simpleDeveloper, How To Use Simple Factory Design Pattern In Java](http://simpledeveloper.com/simple-factory-design-pattern-in-java/)