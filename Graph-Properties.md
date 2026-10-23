These functions deal with obtaining data from the graph itself.

isDirected():
Returns whether a graph has a directed edge or not.

containsSelfLoop():
Returns whether a graph contains atleast 1 node with a self loop.

getIsolatedNodes():
Returns all isolated nodes in the graph.

getDirectedComponents():
Returns a list of the components in the graph. A component is an array of nodes that make up the component.

isCompleteGraph(isDirected):
Returns whether a graph is complete (Whether for all vertices N, N has an edge with all other vertices).
* isDirected: Whether the graph is directed

isConnected(isDirected):
Returns a graph's connectivity status. If isDirected is true, returns whether it's "Strongly Connected", "Weakly Connected", or not connected ("No"). If it's false, returns a "Yes"/"No".
* isDirected: Whether the graph is directed

isCycleGraph(isDirected):
Returns whether a graph is directed (All nodes have degree 2 and form a cycle).
* isDirected: Whether the graph is directed

isWheelGraph(isDirected):
Returns whether the graph is a cycle with a node in the center connected to all other vertices.
* isDirected: Whether the graph is directed.

isPathGraph(isDirected):
Returns whether the graph is a path graph; whether the vertices form a straight path, and the start/ends have degree 1, and the middle nodes all have degree 2.
* isDirected: Whether the graph is directed or not.

isBipartiteGraph(isDirected):
Returns 2 sets of the graph wherein elements in set A only have a connection with elements in set B. returns null if 2 sets are not found. (Sets A and B are commutable)
* isDirected: Whether the graph is directed or not.

isCompleteBipartite(biSet):
Returns whether the graph is complete bipartite; whether all nodes in set A has edges with all elements in set B. (Set A and B are commutable)
* biSet: The result returned from isBipartiteGraph.

isAcyclic(isDirected):
Returns whether the graph is acyclic.
* isDirected: Whether the graph is directed or not.

isTree(isDirected):
Returns whether the graph is a tree. If it's not connected, returns whether its a forest. Returns either 0, 1, or 2. 0 in the case of not being a tree, 1 if it's a tree, 2 if it's a forest.
