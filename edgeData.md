This class represents the set of operations applicable on a
directional edge(src,dest) in a (directional) weighted graph.
## objects:
* int src - the source-node of this edge.
* int dest - the destination-node of this edge
* int tag - assistant tag for functions.
* double weight - the weight of the edge.
* String info - save extra info (might be empty).

## methods:
### there are 2 concstructors
* edgeData(int src, int dest, double w).
* edgeData(int s,int d,double w,String i,int t) .

### getters and setters:
to adjust an existing edge (src, dest and weight cannot be changed).