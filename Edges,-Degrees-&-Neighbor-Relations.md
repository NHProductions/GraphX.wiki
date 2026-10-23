These functions deal with edges, degrees, and neighbor relations.

isEdgeBi(idx):
For an edge (A,B) obtained by doing graph.edges[idx], checks if (B,A) is also in the graph.
* idx - Index of the edge to check

getEdgeCount():
Gets the total amount of edges. If the graph is undirected, gets the total amount of undirected edges. If you are using an undirected graph and want to use all of the edges, do graph.edges.length.

isEdgeParallel(idx):
For an edge (A,B) obtained by doing graph.edges[idx], checks if (A,B) exists in the graph at an index i that is not equal to idx.
* idx - Index of the edge to check.

getRecipNeighbors(node):
For a node, gets all neighbors of it who it is also a neighbor of. e.x if a graph is (V=(A,B,C), E=( (A,B), (B,A), (C,A) ), getRecipNeighbors(A) would return B, because B has an edge to A.
* node - Node to check.

getVertexInDegree(node):
Gets a vertex in-degree.
* node - Node to get the in-degree for.

getVertexOutDegree(node):
Gets a vertex out-degree.
* node - Node to get the out-degree for.

getDegree(node):
Gets a vertex's total degree (in + out degree)
* node - Node to get the total degree for.

getSuccessors(node):
Gets a vertex's successors: For a vertex A, gets all vertices where (A,N) exists.
* node - Node to get successors for.

getPredecessors(node):
Gets a vertex's successors: For a vertex A, gets all vertices where (N,A) exists.
* node - Node to get predecessors for.

getNeighbors(node):
Returns a list of all neighbors of the node.
* node - Node to get the neighbors for.

