## composite.

The pattern enables to order objects into tree based recursive data structures which are built out of objects sharing a common interface, and the super class of the hierarchy (the interface provider) is the point of reference for interaction with the outter objects (clients).

The interface provider class is abstract, and called the composite. On the other side of the implementation is a class implementing the the archetype, which provides a virtual root of the tree structure, and is called the composite.

Additionally - depending on a implementation details, more classes implementing the component might be needed, eg. tree structure leafs, branches, and other variations of the local root, wich would, depending on the needs, reimplement particular interface methods.

Whether the pattern defined data structure is supposed to be a bidirectional one, in order to gruarantee the functionoalities of adding/removing or updating the status of the super elements, the reference call may be provided by the `chain of responsibility` pattern.

If the reference to the neighbour objects is stored in a certain order, the `iterator` pattern may be used in order to help in maintaining them.

