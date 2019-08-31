# Prim's Minimum Spanning Tree, Dijkstra Path Finding

## Project Overview:

This project visualizes the implementation of two famous algorithms. Prim's algorithm, for finding the minimum spanning tree. As well as Dijkstra's algorithm, for finding the shortest path.

It provides 2 modes to run the visualisation, one that is updated in real time with each move (live update mode), while the other breaks down the algorithm and slows it down, to show you how it actually works (debug algorithm mode).

## About The Algorithms:

One of the main differences between the 2 algorithms is that Prim's algorithm can only be used with an undirected graph. While Dijkstra's algorithm can be used with both directed and undirected graphs. However, Dijkstra's algorithm was used here with a directed graph.

The other main difference is the graph used with Prim's algorithm doesn't have a starting point. The minimum spanning tree, by definition, connects all the nodes with the least tree weight possible. While with Dijkstra's algorithm, the graph has a unique starting point, and the goal is to find the shortest path from this particular point to every other node in the graph. Provided that a path exists between them, of course.

Both algorithms use weighted graphs here.

## Controllers:

### Live Update:
#### Prim's MST:-
- Left click anywhere to create a new node. 
- Left click and hold a node to move it.
- Right click a node to delete it.

#### Dijkstra Path Finding:-
- Left click anywhere to create a new node. 
- Left click a node to select it.
- Left click and hold a node to move it.
- Right click a node to delete it.
- To create a path, select the source node, and then with the ctrl key held down, either create a new node or select an existing one. The latter node will be the destination of that particular path.
- Make complex networks and merge as many paths as you wish. A source node can have numerous destinations, and a destination node can have numerous sources. A node can be both a source and a destination in the same time.
- Hold the space bar and left click a node to set it as the starting point of the network. 

### Debug Algorithm:
The debug mode uses the same controllers as the live update mode. The only difference is that you have to press the space bar to start the algorithm after building your network. 

In this mode, you can't edit the nodes while the algorithm is working.