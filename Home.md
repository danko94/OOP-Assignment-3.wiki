## DGraph
This class represents a directed graph contains 5 private field, where 2 of them are HashMaps used store the directed graph's nodes and edges, and the others are used to count nodes number, edges number and number of changes in the given graph.
This class supports the following methods.
> ### DGraph()
This method initializes an empty DGraph data structure.
> ### node_data getNode(int)
This method returns the node at the given unique key.
> ### edge_data getEdge(int, int)
This method returns the edge between source and destination nodes.
*Note that null would be returned in case of nonexistence.*
> ### addNode(node_data)
This method adds a given node in case of key nonexistence in the nodes HashMap.
> ### connect(int, int, int)
This method connects an edge between source and destination nodes, given it's weight.
*Note that an exception would be thrown in case of nonexistence.*
> ### getV()
This method returns a collection of nodes the nodes HashMap contains.
> ### getE(int node_id)
This method returns a collection of edges connected to a given node id.
> ### removeNode(int)
This method removes and returns a node and the edges connected to that specific node, given it's unique key.
*Note that null would be returned in case of nonexistence.*
> ### removeEdge(int, int)
This method removes and returns an edge given it's source and destination nodes unique keys.
*Note that null would be returned in case of nonexistence.*
> ### nodeSize()
This method returns the number of nodes.
> ### edgeSize()
This method returns the number of edges.
> ### getMC()
This method returns the number of changes made during addition, removal and connection.
