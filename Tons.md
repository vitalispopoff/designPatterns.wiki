## Singleton

![Singleton scheme](https://github.com/vitalispopoff/designPatterns/blob/master/src/Singleton/uml/singleton.png)

This one is probably the easiest in terms of both: usage, and code.
One and only entity of a class, widely available, stored in it's class static field, with encapsulated constructor reachable exclusively through a declared `instance` method that returns the static field squatter, whether there is any, or initializes and locates one, whether the field is empty... and then of course returns it.

Depending on an implementation the pattern breaks the encapsulation more or less severely.

[code](https://github.com/vitalispopoff/designPatterns/blob/master/src/Singleton/Single.java)

## Multiton

The pattern takes the idea of the `singleton` a bit further: the static field is now a conglomerate of the class entities, and inner logic of the `instance` method includes iterating through this mess in search of a defined one.

