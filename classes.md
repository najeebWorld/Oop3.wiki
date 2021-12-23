# In this project we have 5 classes:
### node, edges, DiGraph, GraphAlgo and main
______________________________________________________
#### node
the node has a (x,y,z) coordinance Id, Tag and Dictionaries.
<br>there is dictionary to hold all the edges going into the node and another for all the edges leaving the node.
<br>the node has getters for all the attributes and a setter for the tag.

#### edges
the edge is made up of 2 nodes-src and dest and a weight.
<br>there is a getter for all of attributes, and a seeter for the weight.

#### DiGraph 
the DiGraph has 2 dictionaries, 1 for the nodes the other for the edges, it also has a mode counter.
the functions in this class are:
<br> v_size returns the amount of nodes in the graph
<br> e_size returns the amount of edges in the graph
<br> get_all_v returns a dictionary of all the nodes in the graph
<br> all_in_edges_of_node returns a dictionary of all the edges that go into this node
<br> all_out_edges_of_node returns a dictionary of all the edges that leave this node
<br> get_mc returns the mode count of the graph - each time that the graph changes the mode count gets 1 bigger 
<br> add_edge adds an edge to the graph
<br> add_node adds a node to the graph, if the node given doesnt have a coordinance, we will give it random values between 0 and 1 for each element in the coordinance .
<br> remove node removing the node from the graph
<br> reomve edge removeing the edge from the graph and from all dictionary that may have the edge in it.

#### GraphAlgo
the GraphAlgo contains a DiGraph.
<br> this class has all the algorithms that we needed to implement
<br> get_graph return the graph
<br>load_from_json loads a graph from a json file
<br>save_to_json saves the graph to a json file
<br>shortest_path find the shortest distance between 2 nodes in the graph
<br> centerPoint finds the most center point in the graph by weight
<br>TSP find a short path that goes to all the nodes in the given list
<br>plot_graph plots the graph
<br> to implement these function we were told to create a function for Dijsktras algorithm.
<br> here is a link explaing the algorithm https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
<br> we also created the functions isConnected and flipGraph to check if there is a center oint in the graph.

#### main
this class was given to us to make sure that we implemented all of the functions
    