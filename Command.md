The pattern separates a procedure call from its implementation, so the caller knows only how to call the procedure, and the `Command` class implementor knows only how to execute it in his own context.

The GoF real life example looks a bit like this

![GoF Command pattern example structure](https://github.com/vitalispopoff/designPatterns/blob/master/src/command/_initialState/uml/initialState.png)

The blue thingies are probably the pattern stuff, the green `Command` is certainly the thing.

The case above presents three different situations utilizing the same pattern simultaneously.
Let's take a look at each of them in separation.

__

![GoF - command part #1](https://github.com/vitalispopoff/designPatterns/blob/master/src/command/_initialState/uml/initialState_01.png)



## Initial case



