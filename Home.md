Welcome to the Ex3 wiki! 

  
## table of contents:
- brief about the project
- algorithms
- graph comparison 
- how to clone the project 
- how to install the libraries



## Project purpose -  
The purpose of this project was to take our Java programming skills and graphs knowledge  
and translate them into a Python program.  
Initially the Python program represents a directed weighted graph that supports various kind of algorithms.  
(more info about the kind of algorithms and functions in the ReadMe file)  
Eventually the main goal of the project was to create a time complexity comparison between our  
Java graph representation, the new Python graph representation and an existing Python library graph representation  
of [NetworkX](https://networkx.org/).   
  
# Algorithms
## Shortest path / Shortest path distance:  
in order to obtain the shortest path or shortest path distance in a directed weighted graph,  
we have implemented [Dikstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) 
to investigate every edge weight from source node to destination node with [breadth traversal](https://en.wikipedia.org/wiki/Breadth-first_search).  
  
## Strongly connected components:  
in order to obtain the [Strongly connected components](https://en.wikipedia.org/wiki/Strongly_connected_component) list/s in a directed weighted graph,  
we have implemented [Trajan's Algorithm](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm) recursively    
to investigate every edge's neighbor while tracking back edges by using [depth traversal](https://en.wikipedia.org/wiki/Depth-first_search).
  
  
# Comparison tables  
quick understanding of how the comparison works-  
the tests shown below are preformed over a total of 5 different graphs, each contains a different amount of vertexes and edges.  
each table will provide time difference data in seconds comparing a single algorithm between the 3 platforms.

##### Graph A5 -  48 Vertexes / 166 Edges
##### Graph G1k - 1000 Vertexes / 8000 Edges
##### Graph G20k - 20,000 Vertexes / 160,000Edges
##### Graph G30k - 30,000 Vertexes / 240,000 Edges

- ![#f03c15](https://via.placeholder.com/15/EC953E/000000?text=+) `Python`
- ![#c5f015](https://via.placeholder.com/15/1AC536/000000?text=+) `Java`
- ![#1589F0](https://via.placeholder.com/15/5286DC/000000?text=+) `NetworkX`

## table A - (Dijkstra's algorithm)
![](https://github.com/ShalevAsor/Ex3/blob/master/data/Shortest%20Path.png)  
  
## table B - (Trajan's algorithm)
![](https://github.com/ShalevAsor/Ex3/blob/master/data/Num%20of%20strongly%20connected%20components.png)  
  
## table C - (Trajan's algorithm)  
![](https://github.com/ShalevAsor/Ex3/blob/master/data/Strong%20connectivity%20group%20of%20node.png)  
  



  


 