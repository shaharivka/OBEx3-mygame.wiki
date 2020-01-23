Welcome to the OBEx3-mygame wiki!

*Shahar glikman_*
*Rivka kakoon*

In this project we used the previous project (graph algorithms) and developed a logic way to play a game
in which a group of robots has to perform movement tasks in order to collect as many points as possible (by collecting fruit 
of different point value).
In this project you can choose:
1) Playing a manual game-the ability to choose where each robot starts and where it progresses at each stage).
2) Playing the automatic game-where the robots will go and play alone to collect as much score as possible.


In this project we used the following departments:

### GameClient- 
we have 5 main classes :
1. Playingthegame: In this class the player choose the game he wants to play- from [0-23]
  chose if it is an automatic game or a manual game. 
  if it is an automatic game- the player could see how the game actually works   
  and if it is a manual game the player will have the options to choose thing by himself- where are the robots and where  
  will each robot will go.

2.AutomaticGame:
This class represents an automatic game:
   In this class we have one function: "automatic"
  This function gets the list of robot,list of fruits,game and the graph.
  checks how much robots does the game has,used the function "puts robot" to 
  place all the robot of the game and starting the game.
  after the game is starting the function uses the function "moveRobots" until the end 
  of the game.
3. MyGameGUI:

This class represents a graphical appearance, showing the user the game he had chosen to play.
our fanction:
scale: if we want to see our points in jframe we have to sent our points to our scale fanction.
         data  denote some data to be scaled
	 r_min the minimum of the range of our data
	 r_max the maximum of the range of our data
	 t_min the minimum of the range of our desired target scaling
	 t_max the maximum of the range of our desired target scaling
MyGameGUI: Updating the features of our MyGameGOI object with our game_service INFO.
initGUI: set all our information for our window to be displayed. in that way we can run our factions Directly from the window.
paint: in this method we "paint" all the information we got so far. our graph,robots and fruits.
manual: we set our game to be manual. now we can listen to our mouse click.
nextNode2: this methods helps our robot to choose in our auto mood the closest node that have a fruit . 
placeontheline: This function is a function that helps our "paint" function,
	  to now where the text need to be, where the yellow dots.
 mouseClicked: This function helps us play the manual game,
	  The function is using the "addrobotbyclick" function,
	  and after placing the robot the game is starting and the function is 
	  using the "movemanual" function to play the game 

4. algo:
This class represents the algorithms that are being used at our games:
placing the robots, moving the robot,how much robots we have, scale that helps us with our Gui,
add robot by click, and a function for moving the manual game.
metods:
putRobot: This function helps us placing the robots of the automatic game on different nodes,
	  the function gets a param name count, witch represent how much robots we had placed till this function.
	  This function adds a robot to our game and adds this robot to our list of robot. 
moveRobots: This function helps moving our robots in the automatic game.
	  In this function each time we will move a different robot, and update 
	 our lists.
nextNode: This function helps us decide in each move where should our robot will go. 
	  The function gets the game that we are playing, and the src that our robot is on
	  and decide what will be the dest of this robot.
numrobot: This function helps calculate how many robots we have in our game.
	  This is a function that being used in moveRobots function and with the number that
	 this function returns, the moveRobots function will add and move this robots.
distance:This function helps calculate the distance between two points
scale:This function helps calculate the place we need to draw our lists of the game,
      this function is being uses in our Gui class also.
addrobotbyclick: This function helps in our manual game, placing the robots 
	        where the player choosed he wants to put the robots.  * Our function going all over our nodes of the graph 
                and finding the closest node to the Point that the player had clicked- this is the node that our function 
                is placing the robot.
movemanual:This function represents the movement of a manual game:
	  The function gets a Point that represent the src or the dest of the robot,
	  saves that point until this function gets another point.
	  after this function has the src and the des of the robot the player wants to move, 
	  we will pass all over our robot and see witch robot is the closest to the place where the player 
	  had clicked- this is the robot we will going to move.
	  we will pass all over our nodes and see witch nodes is the closest to the place where the player 
	  had clicked- this is the place we will send the robot.

This is an example of the games that are playing by this algotitms.
you can see some of our best scores on different games:

![cca2aab0-158a-4571-a384-1b8f8ebf88a8](https://user-images.githubusercontent.com/57682267/72981320-2d989180-3de5-11ea-9dfa-464d55a3a9ee.jpg)



every time that you will play in the end of the game we will tell you your score and where you stand regard all the player.
for example:



![יחס](https://user-images.githubusercontent.com/57682267/73005392-8f6ef080-3e11-11ea-9502-07269612773b.png)


 
And at the end of the game you can see all of our scores of the games:


![אחרונה לוויקי](https://user-images.githubusercontent.com/57682267/73016515-a79d3a80-3e26-11ea-93e2-85a16e88bbe8.png)





5. timethread: This class is a thread that helps us repaint while the game is running,
 it lets us see the game and the changes of the robots and fruits places.
run: this method repaint .in that way we can see all changes in the server in live

### Data structure- 
we have 8 main  classes :
1. DGraph: A graph builts by points and edges. Each graph contain a collection of node and a collectiom of edges, Our information of nodes and edges is saves on HashMaps to helps us gets information effectively.
main methods:
AddNode: This method will add a node to the graph.
Connect: This method connect between 2 node(src,des), in this way we have our new edge on the graph.
RemoveNode: This method will delete a certain node from the graph , with each node that we are deleting we will also delete all of the nodes that are connectes to it.To do so we will first delete the specific node from our collection of nodes (from the HashMap), and then we will pass on all HashMaps of edges and delete all the edges that connect to this node.
RemoveEdge: This method delete an edge from the graph.
GetV: This method will give us the collection of nodes in the graph.
GetE: This method will give us the collection of edges in the graph.
GetMC: brings the modeCount

2.Fruits: this class creating a fruits object. in that way we can take the fruits info from the server .
wherefruit: this method will search on witch edge the we have the fruit. It will use the method distance to get the closest  edge.

3. GraphListener: uptade the graph info.
4. JsonParsing: help us to read info fron json
5. Objecthelp: an object to put our edge and nodes info 
6. Robot: this class creating a robot object. in that way we can take the robots info from the server .
   initr: in this methods after we create a robot we will put in ache creating robots all the information from the server.
          it will return us a list of all our robot Synchronized with the server info.
7. edgedata: This class will build an edge between two nodes. Each Edge contain: Src the node the edge is coming from. Dest the detestation of the edge,that mean the node we are headed to . Tag the tag of the current edge ,tag is something build for us to mark in some functions if we will visit the edge Weight Each edge will have a weight that will represented the cost you have if you choose this edge. Info this is for us to have info on what we are working on. In order to build Edge 
8. nodedata: This class will build a single node,Each node contains: Key
the ID of the created node in the graph. Tag the tag of the current node. Tag is something build for us to mark in some functions if we will visit the node . Weight Each node will have a weight that will represented the cost that will take you to get throw this node. Location Each node will have his own location (x,y,z) Info A string that helps us save information about a node.

### algorithms- 
we have one main class:
1. Graph_Algo: In this class we have difrent algoritems that solve diffrents problems on our graph!
Init: This method will get a graph from the user or from a file and create the graph.
Copy: This method will copy a graph.
Save: This method saves the graph as a file.
IsConnected: This method will check if the graph is connect.
A connect graph is a graph witch each node can get to all other
node in the graph.
when we want to connect a new edge,if this edge is already exist(we have this src and dest but not the same weight) we will add the new edge with the new weight.
ShortestPathDist: This method returns the length of the shortest path between src to dest.
ShortestPath: with this method we can have the shortest pass between 2 node (src,des).
TSP: This method will get a list of nodes and will find a path that will visits all those node on the list.
We will send the graph to the IsConnect function, if the graph is not connected we have a function that will copy our graph, remove all the nodes that aren’t on the list, and then if the graph is conneded- we will send back the new graph to TSP function, if not we will return null (because TSP is working only on a connecnted list.
If the graph is connect the Tsp function works as follows:
we go over the list of targets that we got, with 2 pointers, one pointer that stands on the “src” node and one function that stands on the “dest” node. each time we will call the Shortpass function and mark this node(tag) as a node that we already visit it. and then delete this node that we marked from the return list, in that way we will go over all the targets that we got.


### utils-
kml_Logger class:
This class represnt our work as a kml file, a file you can open on the app Google erth, and see the movement 
if the robot. In this class we uses the place mark of the robot om different time , and wrote it to a string 
that represent a KML file.

for example:

![google](https://user-images.githubusercontent.com/57682267/72981005-6421dc80-3de4-11ea-935b-1f6e4f3e0f06.png)


### Tests- 
we have tests to examine our work.




