These functions deal with getting properties of vertices.

nodeHasSelfLoop(node):
Returns whether for a node A, if an edge (A,A) exists (if the node has a self loop)
* node: The node to check

isNodeIsolated(node):
Returns whether a node is isolated.
* node: Node to check

isNodeArticulationPt(node, isDirected):
Returns whether a given node is an articulation point: Whether if the node is removed, the graph's connectivity status will change.
* node: Node to check
* isDirected: Whether the graph is directed or not.

