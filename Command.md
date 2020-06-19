The pattern separates a procedure call from its implementation, so the caller knows only how to call the procedure, and the `Command` class implementor knows only how to execute it in his own context.

Let's just make it more understandable, shall we?

Suppose we've got a method that may be reimplemented in many different places, contexts, and ways (i.e. using different algorithms, right?). It may be also a macro/combo of methods, or even an interface - what matters is that it's a the thing that does things: changes states, counts, rewrites, translates, opens, closes, reads, reverses...
For the sake of this pitty lecture we'll call it an operation.

We cut the operation into three separate elements, each of them takes an exclusive responsibility for one aspect of the operation: 

* client - he knows the ones who operate, and knows whom to call whether the things need to be done
* invoker - he's the one who calls, he neither knows who, nor what, he knows when
* receiver - he gets things done





### nope

The block below is just thrash-pile of notes I was writing to wrap my head around the idea of the pattern.
Don't bother.

___

> The GoF real life example looks a bit like this
> 
> ![GoF Command pattern example structure](https://github.com/vitalispopoff/designPatterns/blob/master/src/command/_initialState/uml/initialState.png)
> 
> The blue thingies are probably the pattern stuff, the green `Command` is certainly the thing.
> 
> The case above presents three different situations utilizing the same pattern simultaneously.
> Let's take a look at each of them in separation.
> 
> ![GoF - command part #1](https://github.com/vitalispopoff/designPatterns/blob/master/src/command/_initialState/uml/initialState_01.png)
> 
> 