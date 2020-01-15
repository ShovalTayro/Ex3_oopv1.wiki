Game gui
This package give you the option to get a scenario of game from the server, and play the game on your graph. 
In this package we have two main classes: kml and MyGameGUI.
MyGameGui: in this class we "communicate" with the server and get a scenario of game from the server and play this scenario.
We have two options for play a scenario: auto and manual.
In this class we have many properties, for example: 
ArrayList<ourFruit> fruits- array list that represent our fruits, getting them from the server.
ArrayList<ourRobots> rob- array list of robots representing our robots of a specific game, getting the robots from the server.
graph gr- the graph we paint, the graph is getting from the server.
	Graph_Algo a – init the graph above to graph algo so we could make algorithms on him that helps us to play.
All method of MyGameGUI:
Void initGUI ()- In this method we init the graph from the server and find the scale for painting the game. and the window will show up to give you the option to choose how to play , and what scenario you want to play.


![bar](https://user-images.githubusercontent.com/57350330/72453633-15fb5080-37c8-11ea-99e8-7918c1bbcf51.jpeg)


![choosescen](https://user-images.githubusercontent.com/57350330/72453654-1eec2200-37c8-11ea-9a6d-bc99b2c67188.jpeg)

MyGameGUI() – default constructor.
MyGameGUI (DGraph gr)- constructor that get graph and then use initGUI.
Void paint (game_service game) – this is the main method of the class.
In this method we paint the game at every moment.
After getting game from the server we init the graph , nodes and fruits and then paint them all on the window.
for init the graph we use the init function from DGraph, and then paint the graph as like previous project.
For init the robots and fruits we use the init function of them and add the robots and fruits to array list , then go through all the list and paint every fruit and robot in his position.
Void initRob(game_service game) – in this method we init the robots from the server using json.
We init every robot using the init function from ourRobots class , and then add the robot to array list of robots. 
Void findFruitEdge(ourFruit f)-  in this method we find on wich edge on the graph the fruit is placed on.
 For finding the edge we go through all the nodes in the graph , for every node we check all the edges getting out of this node , if the distance from the  fruit to  source of the edge+ the distance between the fruit to the dest of the edge are equals (or epsilon difference)to the  distance between edge src to edge dest ,   the fruit is on the edge. 
After finding the edge we set this edge to be the fruit edge.
Void playmanual()-  in this method we give you the option to play the game by yourself.
For playing by yourself we first paint the graph and the fruits for the scenario you choose . 
After painting we  give you the option to choose on which node you want to place the robots , you put the robot by clicking on the chosen node.
After placing the robots  the game will start , and a clock with the time left for this game will show on the screen.
 For moving robots you need to click on the robot you want to move and then on the dest you want to move him
**the move of the robots is only from one node to node that connect to him with direct edge**
For placing the robot and the movement of the robot we use mouse listener.
Void moveManualRobots(game_service game)- we use this method for the playManual method.
For move robot from one node to another we need to choose the robot we want to move , for choosing the robot you need to click on the robot and move him to node that connect to the node the robot is on with direct edge. After choosing where to move the robot we paint again.
![addrobots](https://user-images.githubusercontent.com/57350330/72453666-24496c80-37c8-11ea-8da3-dd2d49324af4.jpeg)


Void playAuto ()- in this method we give you the option to play the game automatically. 
After painting the graph and fruits we put the robots smartly – choose the robots as close as we can to the fruits.
After putting the robots the game will start , and the robots will move automatically on the graph to collect as much fruits as the can.
To direct the robots to the fruits we use the ShortestPath algorithm.
We choose for every robot the closest fruit for him that does not have a robot that already on the way to this fruit.
 After choosing the path for every robot we paint the graph again so you could see the way the robot does.
Int nextNodeauto (game_service game) – choose the next node for the robot to go through.
Void moveAutomaticallyRobots (game_service game)- choose a path of nodes the robot need to go through to get a fruit in the way mentioned above.
Void putRobot (game_service game, int check) –  put a robot into the game service in a specific node , and add him to our array list of robots.

![gameover](https://user-images.githubusercontent.com/57350330/72453687-2f040180-37c8-11ea-8150-1aa8e94a11b7.jpeg)
** when the game is over there will be a kml file named as the scenario number on the project folder location**



KML_Logger- in this class we make serialization to the game , and save him into kml file.
Keyhole Markup Language (KML) is an XML notation for expressing geographic annotation and visualization within Internet-based, two-dimensional maps and three-dimensional Earth browsers.  KML is an international standard of the Open Geospatial Consortium. 
you can use Google Earth  to be able to view and graphically edit KML files.
KML_Logger methods:
Void kmlGraph() – serialize the graph into the kml file , move through all nodes and edges in the graph and save them as kml format
Void saveToFile (String filename)- after the game is finished the kml file will saved with all the data in him, with the given name
Void setfruit (String name)- set the fruits of the game into kml format
Void setRobot (String name) – set the robots of the game into kml format.


For drawing the graph we use stdDraw ("https://introcs.cs.princeton.edu/java/stdlib/javadoc/StdDraw.html).


