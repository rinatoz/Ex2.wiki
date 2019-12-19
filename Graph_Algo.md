This class represents the "regular" Graph Theory algorithms.

## objects:
* graph p

## methods:
### Constructor:
* Graph_Algo()-dipultive constructor

### Methods:
* init(graph g) - Init this set of algorithms on the parameter - g (kind of constructor).
* copy() - Compute a deep copy of this graph.
* init(String file_name) - Init a graph from file.
* save(String file_name) - Saves the graph to a file.
* isConnected() - Returns true if and only if there is a valid path from EVERY node to each other node.
* double shortestPathDist(int src, int dest) - Return the length of the shortest path between src to dest.
* List<node_data> shortestPath(int src, int dest) - Return the shortest path between src to dest - as an ordered List of nodes.
* List<node_data> TSP(List targets) - Computes and return a relatively short path which visits each node in the targets List.

### my helpful functions - implement at the init function (from file)
* public nodeData readS(String s) 
* public edgeData readSt(String s)
