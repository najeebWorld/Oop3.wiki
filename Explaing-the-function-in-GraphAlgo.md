# Expalnation to the functions in GraphAlgo
### get_graph
returns the graph
<br>the run time is O(1)
### load_from_json

Loads a graph from a json file.
<br>we will check if the nodes in the json have a pos,
<br>if they do we will create  the nodes with the id and pos,
<br> if they don't have a pos we will make a pos with random number between 0 and 1.
<br> then we will add the edges
<br> the run time is O(|v|+|e|) v=vertexes, e=edges .

### save_to_json
Saves the graph in JSON format to a file
<br>the run time is O(|v|+|e|) v=vertexes, e=edges 

### shortest_path
Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm
<br>we will check if id1 and id2 are in the graph.
<br>if they arent in the graph we will return (inf,[])
<br>we will checkif they are the same, if they are we will return (0,[id1])
<br>if they are in the graph we will run dijsktra
<br>dijsktra will return a tuple with 2 dictionarys
<br>we will accesses the dictionary and get the values that we need.
<br>we will put them in a tuple and return them
<br>the run time is O(|v|^2) v=vertexes

### centerPoint
Finds the node that has the shortest distance to it's farthest node.
<br>we will run dijesktra for each node.
<br>we will find the longest path in each dictionary and add it to a new dictionary.
<br>that holds the node and the distance.
<br>we will go through the dictionary and find the the smallest value.
<br>and return the key and value
<br>the run time is O(|v|^3) v=vertexes

### TSP
Finds the shortest path that visits all the nodes in the list
<br>we will make a copy of the list.
<br>we will create 2 dictionaries, 1 for the length the other for the list.
<br>we will run dijesktra on all the nodes in the list.
<br>each time we run dijesktra we will get a tuple with 2 dictionaries
<br>we will enter these dictionaries into the dictionaries we created
<br>we will find the pair of nodes in the list with the shortest distance
<br>we will create a list and add the pair in, inorder,
<br>and we wil create a variable to hold the distance.
<br>we will take the pair out of the copy of the list.
<br>while the copy of the list isn't empty
<br>we will take the first value of the list and check if its better to add it in the beginning of the list of nodes or at the end.
<br>we will check if its better in beginning or end by finding the distance in the dictiory
<br>we will add the the list of nodes that represents the path to the respective side of the list.
<br>and remove the nodes that we added that were from the given list from the copy.
<br>we will return the distance and the list
<br>the run time is O(k*|v|^2) v=vertexes k=size of the list of nodes

### plot_graph
Plots the graph.
<br>we will make a list of th x,y coordinates and the id of the nodes.
<br>we will make a list of the x,y coordinates if both edges of the edges.
<br>if the graph has more then 1000 nodes or more than 2000 edges we will print the nodes and the id,
<br>and then print the edges.
<br>else we will print the nodes the edges and then the keys
<br>the run time is O(|v|+|e|) v=vertexes, e=edges


### dijasktra
an algorithm to find the shortest distance and path from 1 node to all other nodes in the graph
<br>we implemented this algorithm with a priority queue
<br>to reed more about this algorithm https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
<br>the run time of this function is O(|v|^2+|e|

### isConnected
we will check if you can get from every Vertex to Every Vertex
<br>if the graph has no nodes by default it is connected
<br>if the graph has fewer edges than vertexes it can not be connected
<br>if neither of the if give us an answer
<br>we will start by marking each vertex as not seen
<br>we will create a list and add the first vertex to it
<br>while the list isnt empty
<br>we will take out the first value from the list
<br>we will mark the vertex as seen and iterate through the vertexes edges and add the edges dest to the list
<br>after we will iterate through the Vertexes and make sure that all the Vertexes have been seen
<br>if we find a vertex that hasn't been seen the graph isn't connected
<br>if all the vertexes have been seen we will flip the graph
<br>and repeat on the flipped graph

### flipGraph
we will start by creating a new graph
<br> we will copy the vertexes from the given graph to our new graph
<br>we will copy the edges from the given graph to our new graph
<br>BUT we will switch the src and dest
<br>run time O(|v|+|e|) v=vertexes, e=edges