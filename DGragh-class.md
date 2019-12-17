* This interface represents a directional weighted graph.
*  The interface has a road-system or communication network in mind - and should support a large number of nodes.
* The implementation should be based on an efficient compact representation (should NOT be based on a n*n matrix).

## # **objects:**
1.  HashMap<Integer,node_data> **v**;  --------->shows all the nodes in the directional weighted graph. 
2.  ArrayList<edgeData> **e**; ----------------->shows all the edges in the directional weighted graph. 

## mathods:
public DGraph() - dipultive Constructor.

public node_data getNode(int key) -return the node_data by the key.

public edge_data getEdge(int src, int dest)- return the data of the edge (src,dest), null if none.

public void addNode(node_data n)- add a new node to the graph with the given node_data.

public void connect(int src, int dest, double w)-Connect an edge with weight w between node src to node dest.

public Collection<node_data> getV()-This method return a pointer (shallow copy) for the collection representing all the nodes in the graph. 

public Collection<edge_data> getE(int node_id)- This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node). 

public node_data removeNode(int key)-Delete the node (with the given ID) from the graph and removes all edges which starts or ends at this node.

public edge_data removeEdge(int src, int dest)-Delete the edge from the graph.

public int nodeSize()- return the number of vertices (nodes) in the graph.

public int edgeSize()-return the number of edges (assume directional graph).

public int getMC() -return the Mode Count - for testing changes in the graph.
