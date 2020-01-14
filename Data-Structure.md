The data structure of the project is build from 5 main classes: nodeData , edgeData, DGraph , ourFruit , ourRobots.
nodeData , edgeData and are the same classes from the previous project (for more information about their data structure : https://github.com/ShovalTayro/Ex2_OOP/wiki/Data-Structure) .
Dgraph  is the same data structure from the previous project , but in this project we add to Dgraph one function: init.
void init (String g)- this function init a graph and paint him , the init is  from a string  getting from the server of the game.

ourFruit
in this class  we create the fruits in our graph , getting them from the server.
The fruits are the points you need to get in the game , for getting points you need to eat the fruit .
For eating fruit you need to go in the edge the fruit is placed on.
We have two types of fruits : banana and apple.
The difference between the fruits is the way you can get them and their points.
For eating banana you need to go in the edge from the low node key to the high node key of the edge, for eating apple the opposite.
Every fruit have the following  properties: 
*int value- the value of the fruit , this value add to the sum of the  points you achieve in the game.
*int type – the type of the fruits represent the type of fruit it is banna or apple , the diferrence between them is mention above.
*Point3D pos – the position of the fruit on the graph;
*edge_data edge – the edge the banana is placed on , we use it to find the way to eat the fruit.;
	*boolean visited- we use this in the auto play to check if there is a robot on his way to this fruit.
In ourFruit we have getters&setters and one main method: 
void initFruit(String g)- in this method we init a fruit from the server to show him in our graph.
The init is from a string(getting from json)  we init the fruit type , pos and value using JSONobject.
ourRobots
 In this class we create the robots in our graph , getting them from the server.
The robots are the players of the game that helps us gain points. Every robot has the following properties:
int id – the i.d. of the robot
Point3D pos – the position of the robot on the graph;
double speed- the speed the robot moves on the graph;
 node_data node- the node the robot is on
edge_data edge- the edge the robot is on.;
 graph g- the graph the robot is on;
	List<node_data> path- a list of node_data the robot is going through to get the closest fruit to him.
In ourRobots we have standard settesrs&getters and one main  method.
void initRobots(String g)- in this method we init a robot from the server to show him in our graph.
The init is from a string(getting from json)  we init the robot  id , pos , speed , src using JSONobject.

