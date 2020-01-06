Hello user!

This page will detail how we used each class so you can understand how to access each class and class.

First, you need to know about some classes :

**Vertex**
***

this class implements node_data interface.(you can read about all the methods at this interface)
there are 2 fields that define the vertex - Point3D : determine the location of the vertex in the graph, key: an ID that distinguishes each vertex.
in addition , 3 more fileds for use of algorithms , tag: check if the vertex has been passed, weight: to mark the cost till this vertex, and lastKey: to mark the last vertex from which we reached this vertex.

**Edge**

***
this class implements edge_data interface.(you can read about all the methods at this interface)
there are 2 fields that define the edge , src: the source vertex by key, and dest: the destination vertex by key,
source and destination define an edge on this graph.
in addition, 2 more fields for use of algorithms, weight: the price that goes up this edge ,and tag: check if with passed on this edge.

**DGraph**
***

this class implements graph interface.(you can read about all the methods at this interface)
this class represent the directed weighted graph.
there are 5 fields that define this directed weighted graph, numKey: for count each vertex in unique key,
ver: for save all the vertexes in structure with which we will easily perform operations,
edges: for save all the edges in structure with which we will easily perform operations and an unique approach to each edge, nodeSize: for count the current size of the vertexes, and edgeSize: for count the current size of the edges.
In addition , one more field - mc: for count any changes made on the graph.


**Notice 1:** 

* We use ArrayList data structure for save the vertexes, and every vertex added to the graph, we are setting on the vertex an unique number that its also his index at the list.
* If we remove a vertex from the graph, we are setting 'null' on the specific index. 

**Notice 2:**

* For the edges we build HashMap of HashMap of Edge - this is because we needed to implements some methods on O(1) running time.
* Every vertex added to the graph, we are adding new HashMap to 'edges',and when we're connecting an edge to the graph -  we're setting it on source key HashMap of this edge, and there - setting it on destination key with this edge, therefore, every edge can be accessed in O(1) running time.
* If we remove an edge from the graph, we're remove the edge from our source key HashMap in destination key Edge.
* If we remove a vertex from the graph, we're setting 'null' on the source key HashMap, go over each HashMap and remove every organ that contains this vertex.

**Graph_Algo**
***
this class implements graph_algorithms interface . (you can read about all the methods at this interface)
this class represents the "regular" Graph Theory algorithms including: graph Connected, shortest path between to vertexes, saving the graph to a file and uploading the graph from a file, and a short path between a set of vertexes.

**Notice 1:**

* The TSP function relieves the exact calculation of the shortest path in the given set of vertices because if we have to calculate the route accurately, the running time will increase exponentially.

**Graph_GUI**
***
this class represents the GUI of the project.

you can see the graph when you run the program and to execute real methods of the window.

the class allowed to display a graph, save it, run algorithms on it, and display the results.


***

Hope you enjoy read the project, teach it and therefore you can understand intentionally directed weighted graphs and how to implement them effectively.