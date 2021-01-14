# This class
* The method:

| Name | Description |
|------|-------------|
| __init__(self, graph: DiGraph = None)-> None: | Init the graph on which this set of algorithms operates on |
| **get_graph**(self) -> GraphInterface: | return: the directed graph on which the algorithm works on |
| **connected_component**(self, id1: int) -> list: | Finds the Strongly Connected Component(SCC) that node id1 is a part of |
| **connected_components**(self) -> List[list]: | Finds all the Strongly Connected Component(SCC) in the graph |
| **shortest_path**(self, id1: int, id2: int) -> (float, list): | Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm |
| **save_to_json**(self, file_name: str) -> bool: | Saves the graph in JSON format to a file |
| **load_from_json**(self, file_name: str) -> bool: | Loads a graph from a json file |
| **plot_graph**(self) -> None: | Plots the graph |
| **set_location**(self) -> None:| Set random location for vertices |
| **bfs**(self, src: int, out: bool) -> list: | BFS algorithm |
| **dijkstra**(self, src)-> Dict: | Dijkstra algorithm |
| __str__(self): | Print the graph |

In this class we use algorithms.<br>
* connected_component:<br>
  Sand to bfs first out_edges then sand the in_edges, stored in tow lists what is comes back from bfs one for out_edges other for in_edges.
  Do and intersection between them and return a list.
* BFS
This non-recursive implementation is similar to the non-recursive implementation of depth-first search, but differs from it in two ways:
1. it uses a queue (First In First Out) instead of a stack and
2. it checks whether a vertex has been discovered before enqueueing the vertex rather than delaying this check until the vertex is dequeued from the queue
 time complexity can be expressed as O(|V|+|E|)

* connected_components:<br>
  Store all the keys in a list(temp) and pass in loop countinue until is not empty and sends to "connected_component" stored in tow list(scc) what is comes back and remove from list(temp) the vertices that appear in the list(scc).

* BFS algorithm:<br>

![](https://upload.wikimedia.org/wikipedia/commons/4/46/Animated_BFS.gif)

https://en.wikipedia.org/wiki/Breadth-first_search

* Dijkstra's Algorithm:<br>

![](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
