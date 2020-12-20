## The game is based on two parts:  

## api-  

### Data Structures:  
#### NodeData:  
The NodeData class implements the node_data interface with an inner class- geoLocation that implements the geo_location interface.  
This class represents a vertex in a directed weighted graph.  
Each node has a unique id number (key), info and tag (that were used only during the algorithms).  
The geoLocation represents a 3D point for the location of each node.  

#### edgeData:  
The edgeData class implements the edge_data interface with an inner class- edgeLocation implements the edge_location interface.    
This class represents an edge between 2 nodes in a directed weighted graph.  
Each edge contains src, dest, weight and edge location.  
The edgeLocatin represents an edge with a point on it with a ratio of the location of this point.  

#### DWGraph_DS:
The DWGraph_DS implements the weighted_graph interface:  
This class represents a directed weighted graph.  
The nodes and edges are implemented in a "HashMap" data structure.  
There are functions for adding/removing nodes and edges, getting a collection of the nodes in the graph/collection of neighbors for each node. additionally, you can get the number of nodes/edges that are in the graph and also get the number of actions done on the graph (MC).  

### Algorithms:
The DWGraph_Algo class implements the weighted_graph_algorithms:  
The DWGraph_Algo class contains a graph to operate the algorithms on.  
This class represents the Graph algorithms including:  
**init-** Initializes the graph a given graph.  
**getGraph-** Return the underlying graph the class works on.  
**copy-** Deep copy of the graph.  
**isConnected-** Checks whether the graph is connected.  
  this method using the BFS and check randomly on one node from the graph if he is connected to every other node in the graph, if not returns false, else check if all the nodes in the graph are also connected to that node in the opposite direction.  
**shortestPathDist-** Calculates the shortest path distance between 2 given nodes.  
**shortestPath-** Finds the shortest path (by list of nodes) between 2 given nodes in the graph.  
**save-** Saves the graph into a JSON file.  
**load-** load a graph from a JSON file to the graph that class works on.  
*isConnected, shortestPath and shortestPathDist using Dijkstra's algorithm method.*

# gameClient- 

#### Agent:  
This class represents an agent in the game, contains an src and dest node of the agent, his value, id, speed, location and a list of pokemons he is going to eat.  
All the details are updating with any changes.  

##### time method- 
This method calculates the time each agent needs until the next move.
The calculation is affected by the agent's speed and edge weight.  
For each agent, we check his situation on the next step:  
- arriving the next node on his way from the current node.  
- arriving to his pokemon on the next edge.  
- arriving the next node on his way from the pokemon on the edge.  

##### findClosestPokemon method- 
This method finds the closest pokemon to the agent using the shortestPathDist method from DWGraph_Algo (if the pokemon doesn't associate with other agents).  

##### setPath method-  
This method set the path (in a queue) to the closest pokemon that founds in the findClosestPokemon method using the shortestPath method from DWGraph_Algo.  

#### Pokemon:  
This class represents a Pokemon in the game, contains an src and dest node of the pokemon, his value, location, edge location and an agent that will eat him.  
All the details are updating with any changes.  

##### is_in_the_game method- 
This method checks if the given pokemon is still in the game or he has been eaten already.

#### GameData:  
This class keeps all the list of the Pokemons and agents, the graph of this level and the info of the game - time to end, the points that have been collected until now, and the level number.  

#### Ex2:  
This class is responsible to build the game and run it using the GUI.  
The game is automatic - our algorithm decides for each agent where to go and when.  
this class implements Runnable, the run method calls init - to init the game with all the start details like the first place of each agent, build the pokemon and agent list according to the game data before starting it.  

after set each agent a start node we start running the game:    
we check for each agent what is his situation right now if he on a node or on an edge.  
if the agent is on a node we need to promote him to the next node on his way to the pokemon or if he ate his pokemon already - give him a new pokemon and path.   
to use the move method on the game service interface for a limited number of times,  we check the time each agent needs to his next destination and take the minimum from all.  

### GUI  
The GUI is divided into 2 parts:  
LoginFrame - the login part with id and game number.  
GameFrame - the class that paints the game running based on the GameData details.  


#### How to run the game?  
after cloning the project, you have 2 options to run the game:  
1.by the jar file.  
2.by running the class Ex2.  

if you are using the first option, make a folder that contains a folder called "data" (the data folder from the project) and drag the Ex2.jar to the same folder that contains the data folder. run by double click or by the command "java -jar Ex2.jar <id, Game number>" or just "java -jar Ex2.jar" in the command line.  

### a simple for running the game by the login frame:  
 
Enter an id and the game number you want to play:    
  
  
<img src="https://user-images.githubusercontent.com/74586829/102700875-fc754b00-4259-11eb-847a-01b884f441b8.JPG" width="450" height="300">  
  
If the details are ok you will get that message->        
  
  
<img src="https://user-images.githubusercontent.com/74586829/102700898-2d558000-425a-11eb-96b7-71667bf63754.JPG" width="450" height="300">  

The game running:     
  
<img src="https://user-images.githubusercontent.com/74586829/102700904-3a726f00-425a-11eb-95e1-404c66f8f2a1.JPG" width="500" height="350">    

and then you can see your final score:

<img src="https://user-images.githubusercontent.com/74586829/102716555-41928f00-42e5-11eb-8ce0-abf07d57cf0f.JPG" width="300" height="170"> 

 Our best scores ->  

|  Game number  |     Score     |
|     :---:     |     :---:     |
|       0       |      152      |
|       1       |      679      |
|       2       |      300      |
|       3       |      1000     |
|       4       |      356      |
|       5       |      742      |
|       6       |      85       |
|       7       |      442      |
|       8       |      130      |
|       9       |      524      |
|      10       |      169      |
|      11       |      2057     |
|      12       |       79      |
|      13       |       511     |
|      14       |       135     |
|      15       |       406     |
|      16       |       261     |
|      17       |      1153     |
|      18       |       40      |
|      19       |      401      |
|      20       |      224      |
|      21       |      445      |
|      22       |      248      |
|      23       |      1128     |


