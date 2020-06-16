## Initial case

Bored and tired of making up all these cases studies already, so the starting point for the Bridge pattern is gonna be very basic, so this is gonna be our case study for now.

![The lamest case study so far](https://github.com/vitalispopoff/designPatterns/blob/master/src/bridge/uml/initial.png)

the cause for the pattern is somewhat similar to the factory family : want different implememtations of an interface depending on the context. The accessibility may differ from case to case.

## Implemenation_01

We get to the point straight away - for more subtle analysis just go to the factories. Once there take a closer look at the connection between the factory class and the customer : this connection is in a matter of fact the bridge pattern.

![Gotcha](https://github.com/vitalispopoff/designPatterns/blob/master/src/bridge/_implementation_01/uml/implementation_01.png)

Ad rem: the `Client` class keeps the method, but instead of processing anything, now it links the `Client` with the `Abstraction` class, which executes the method by refering to a proper implementation class with regards to the context.

I've cut some corners here by adding a HashMap which naturally connects the context as the key with a particular implementation class object to be called out and ask politely to perform the method for the client.

