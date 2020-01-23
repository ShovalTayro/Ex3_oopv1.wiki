Game gui
This package give you the option to get a scenario of game from the server, and play the game on your graph. 
In this package we have four main classes: MyGameGUI, playManual, playAuto and KML_Logger.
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
MyGameGUI (graph gr)- constructor that get graph and then use initGUI.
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

kml example:

![knl](https://user-images.githubusercontent.com/57350330/72983135-53279a00-3de9-11ea-825e-5be2c63cd4d7.jpeg)

For drawing the graph we use stdDraw ("https://introcs.cs.princeton.edu/java/stdlib/javadoc/StdDraw.html).


