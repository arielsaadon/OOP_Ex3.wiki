# This class represents a graph.

* The mathod

| Name | Description |
|------|-------------|
| __init__ | Constructor |
| __add_node(self, node_id: int, pos: tuple = None) -> bool:__ | Adds a node to the graph |
| **remove_node**(self, node_id: int) -> bool: | removes a node from the graph |
| **add_edge**(self, id1: int, id2: int, weight: float) -> bool: | adds an edge to the graph|
| **remove_edge**(self, node_id1: int, node_id2: int) -> bool: | removes an edge from the graph |
| **get_all_v**(self) -> dict:| return a dictionary of all the nodes in the Graph, each node is represented using a pair(node_id, node_data) |
| **all_in_edges_of_node**(self, id1: int) -> dict: | return a dictionary of all the nodes connected to node_id, each node is represented using a pair |
| **all_out_edges_of_node**(self, id1: int) -> dict: | return a dictionary of all the nodes connected from node_id , each node is represented using a pair |
| **v_size**(self) -> int: | returns the number of vertices in this graph |
| **e_size**(self) -> int: | returns the number of edges in this graph |
| **get_mc**(self) -> int: | returns the current version of this graph, on every change in the graph state - the MC should be increased |

