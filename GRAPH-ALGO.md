## Graph_Algo
This class defines a DGraph field and operates methods on a directed graph.
This class supports the following methods.
> ### Graph_Algo()
This method initializes an empty DGraph data structure.
> ### init(graph)
This method initializes graphAlgo with a given directed graph's values.
> ### init(String)
This method initializes graphAlgo from a file.
> ### save(String)
This method saves graphAlgo to a file.
> ### isConnected()
This method check whether graphAlgo is strongly connected using graph's transpose and DFS private methods.
> ### shortestPathDist(int, int)
This method returns the shortest path distance between any two nodes in the given graph, starting from any node using Dijkstra's algorithm.
> ### shortestPath(int, int)
This method returns a LinkedList represents the shortest path between chosen nodes, using Dijkstra's algorithm (shortestPathDist).
> ### TSP(List)
This method returns a LinkedList represents the path between the nodes in the given pathList.
*Note that null would be returned in case the graph is not strongly connected.*
> ### copy()
This method returns a deep copy of graphAlgo's field.