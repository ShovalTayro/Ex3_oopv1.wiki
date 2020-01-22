in this class we implements the possibility that the game will be automatically played.
in the automatic mode the robots will find the best way to eat as much fruits as they can.
in thee auto mode we use algorithm that implements in ex2.
when you play the game , a kml file will made and saved in your project file.
in this class you can connect to the data base using the function Game_Server.login(id).
after the game is over we read the kml file that saved using bufferreader and send the information about the game and the kml to the data base.
if the stats are better then previous plays on this scenario the data base will update your stats.

**method in the class**
Void playAutomat ()- in this method we give you the option to play the game automatically. 
After painting the graph and fruits we put the robots smartly – choose the robots as close as we can to the fruits.
After putting the robots the game will start , and the robots will move automatically on the graph to collect as much fruits as the can.
To direct the robots to the fruits we use the ShortestPath algorithm.
We choose for every robot the closest fruit for him that does not have a robot that already on the way to this fruit.
 After choosing the path for every robot we paint the graph again so you could see the way the robot does.
Void moveAutomaticallyRobots (game_service game)- choose a path of nodes the robot need to go through to get a fruit in the way mentioned above.
Void putRobot (game_service game, int check) –  put a robot into the game service in a specific node , and add him to our array list of robots.
