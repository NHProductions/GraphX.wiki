# Constructors
Below are the constructors for the graphNode(), edge(), & graph() classes.

graphNode(x,y,n):
* x - X coordinate of the node
* y - Y coordinate of the node
* n - Name of the node
Important: When used, the ID is the same as the name. If you plan on having multiple nodes with the same name, make sure to change the ID. Color is defaulted to rgb(255,0,0).

edge(A,B):
* A - Starting node
* B - Ending node
Important: Undirected edges have to have 2 objects to represent them.

graph(nodes, edges):
* nodes - Array of nodes in the graph
* edges - Array of edges in the graph. All edge's nodes have to be in nodes.