Hello user!

This page will detail how we used each class so you can understand how to access each class and class.

First, you need to know about some classes :

Vertex - 

DGraph - this class represent the directed weighted graph.

We use ArrayList data structure for it, and every vertex added to the graph, we are setting on the vertex an unique number that its also his index at the list.
if we remove vertex from the graph, we are setting 'null' on the specific index. 

For the edges we build HashMap of HashMap of Edge - this is because we needed to implements some methods on O(1) running time.
every edge added to the graph, we are setting it with source key HashMap of this edge,

 







Graph_GUI- this class represents the GUI of the project.

you can see the graph when you run the program and to execute real methods of the window.

the class allowed to display a graph, save it, run algorithms on it, and display the results.

we did functions like: print graph, add edge, add node and more.