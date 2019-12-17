* This interface represents a directional weighted graph.
*  The interface has a road-system or communication network in mind - and should support a large number of nodes.
* The implementation should be based on an efficient compact representation (should NOT be based on a n*n matrix).

# **objects:**
1.  HashMap<Integer,node_data> **v**;  --------->shows all the nodes in the directional weighted graph. 
2.  ArrayList<edgeData> **e**; ----------------->shows all the edges in the directional weighted graph. 