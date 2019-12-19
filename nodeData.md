This class represents the set of operations applicable on a
node (vertex) in a (directional) weighted graph.

## objects:
* int key - the number of the node (not necessarily sequential, final).
* int tag - assistant tag for functions.
* double weight - to save the weight of the node.
* String info - save extra info (might be empty).
* Point3D location - to present the node on the graph.

## functions:
### there are 3 constructors:
* nodeData() - dipultive constructor
* nodeData(int key) - this constructor is used at the read file (Graph_Algo Class) , to create same node with same key!
* nodeData(Point3D location, double weight)
### getters and setters:
To adjust the basic parameters. key object havent set function! it mustn't change.


