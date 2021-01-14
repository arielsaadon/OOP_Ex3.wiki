# This class
* The method:

| Name | Description |
|------|-------------|
| __init__(self, graph: DiGraph = None)-> None: | Init the graph on which this set of algorithms operates on |
| get_graph(self) -> GraphInterface: | return: the directed graph on which the algorithm works on |
| connected_component(self, id1: int) -> list: | Finds the Strongly Connected Component(SCC) that node id1 is a part of |
| connected_components(self) -> List[list]: | Finds all the Strongly Connected Component(SCC) in the graph |
| shortest_path(self, id1: int, id2: int) -> (float, list): | Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm |
| save_to_json(self, file_name: str) -> bool: | Saves the graph in JSON format to a file |
| load_from_json(self, file_name: str) -> bool: | Loads a graph from a json file |
| plot_graph(self) -> None: | Plots the graph |
| set_location(self) -> None:|
| bfs(self, src: int, out: bool) -> list: | BFS algorithm |
| dijkstra(self, src)-> Dict: | Dijkstra algorithm |
| __str__(self): | Print the graph |
