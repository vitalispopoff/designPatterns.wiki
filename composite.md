## composite.

The pattern enables to order objects into tree based recursive data structures which are built out of objects sharing a common interface, and the super class of the hierarchy (the interface provider) is the point of reference for interaction with the outter objects (clients).

The interface provider class is abstract, and called the composite. On the other side of the implementation is a class implementing the the archetype, which provides a virtual root of the tree structure, and is called the composite.

Additionally - depending on a implementation details, more classes implementing the component might be needed, eg. tree structure leafs, branches, and other variations of the local root, wich would, depending on the needs, reimplement particular interface methods.