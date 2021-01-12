This project is about developing a data structure of a directional weighted graph.
We implemented 2 interfaces and 3 class:

# _**class MyNode:**_
each node have key ,pos , one dictionary for all edges coming out of him and another dictionary for all edges to him .also he have  parent ,tag  weigh,color and connected_component for the algorithm that will do on the graph.
## The function in this class is:
 *  -set_tag-get new tag and update the tag of the node(used in bfs).
 *  -set_connected_component-get number of connected component and update the connected component in the node(used in the connected_component function in the GraphAlgo).
 *  -set_weight-get new weight and checnge the weight in the node(used in dijkstra). 
 *  -set_parent-get key node and uptade the parent of this node to the node he get.
 *  -set_pos-get new pos and update the pos of the node.
* add_edges_in-get key of node src edge that pointing to this node and the weight of this edge and add it to the dictionary of all edges to this node.
* add_edges_out-get key of node dest edge that coming out of this node and weight of this edge and add it to the dictionary of all edges out.
* remove_edges_in-get key of node src edge that point to this node and remove him from the dictionary of all the edges to this node
* remove_edges_out-get key of node dest of an edge from this node and remove it.
* eq-check if 2 nodes are equal by compare their pos and key
* lt-compare 2 node by their weight(used in dijkstra algorithm).
* to_dict- return a  dictionary that represent this node.
* my_edges-return list of all the edges that coming out of this node.
* repr-return string with the node information. 

# class DiGraph implements GraphInterface:
each graph have __mcthat count the chenges in the graph, __edges_size that count the edges in the graph and dictionary __nodes that contain all the node in the graph.
## The function in this class is:
* -v_size-return the size of nodes in the graph.
* -e_size-return the size of the edges in the graph.
* -get_all_v- return dictionary  of all the nodes in the graph.
* -all_in_edges_of_node-get id of node and return dictionary  of all the edges that is pointing to this node,if the node in the grpah return None.
* -all_out_edges_of_node -get id of node and return dictionary  of all the edges coming out of this node,if the node in the grpah return None.
* -get_mc- return the number of changes made to the graph.
* -add_edge-get id src,id dest and weight and add the edge to the edges get out of id1 and to the edges get in id2.
* -add_node-get id and pos and add the node to the nodes dictionary(if he not get pos the pos will be None).if the node id already exists the node will not be added.The function will return true if it was able to add the node.
* -remove_edge-get id1 src and id2 dest and remove the edge between them.remove the edge from the edges that coming out from id1 and from he esges that pointing to id2.
* -remove_node-get id of node and remove this node from the grpah.remove all the edges that pointing to this node and al the edges this node point to.
* -to_dict-return a dictionary  that represent this graph.
* -from_json-get dictionary  that represent graph and update this graph to be the graph in the dictionary  .
* -__eq__-equal between 2 graphs.checks if the nodes are the same (they hold the edges inside so also checks that)
* -__str__-return string with number of edges and number of nodes.

# class GraphAlgo implements GraphAlgoInterface:
this class have field named my_graph that holds a DiGraph.
## The function in this class is:
* -get_graph-return the graph on which the algorithm works in.
* -load_from_json-loads a graph from a json file.
* -save_to_json-save the graph in json format.
* -shortest_path-get 2 nodes and return the weight of the shortest path between them and list of the shortest path using Dijkstra algorithm.
 Dijkstra algorithm get node src and updates in each node in the graph his weight to be the weight of the shortest path between him and src and his parent to be the node became before him in the shortest path.this function send id1 to dijkstra and return the weight that is in th weight of id2 node and return the list of the shortest path by using the parent that the algorithm update in each node.return inf and empty list if there is no path.
* -connected_component-get node and return list of the Strongly Connected Component that this node is part of using bfs algorithm. bfs algorithm get src and Boolean that if he is true run the bfs on graph transpose and if false on the original graph. Updates in each node his tag to 0 if there is path from src to him and from him to src.this function send id to bfs with true and make list of all the node id have path to them and then send id with false and remove from that list if there is no path from the node in the list to id node. 
* -connected_components-return list of list of all the Strongly Connected Component in the graph. checks if the node is not belong to any SCC with the help of a field inside node then runs connected_component(node id) and add the list to the answer in the way its marks all the nodes that belong to this SCC.
* -plot_graph-plots the graph  If the nodes have a position, the nodes will be placed there.
             Otherwise, they will be placed in a random  x y in range (0,|v|).
