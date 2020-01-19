in this class we implements the possibility that the game will be automatically played.
Void playAutomat ()- in this method we give you the option to play the game automatically. 
After painting the graph and fruits we put the robots smartly – choose the robots as close as we can to the fruits.
After putting the robots the game will start , and the robots will move automatically on the graph to collect as much fruits as the can.
To direct the robots to the fruits we use the ShortestPath algorithm.
We choose for every robot the closest fruit for him that does not have a robot that already on the way to this fruit.
 After choosing the path for every robot we paint the graph again so you could see the way the robot does.
Int nextNodeauto (game_service game) – choose the next node for the robot to go through.
Void moveAutomaticallyRobots (game_service game)- choose a path of nodes the robot need to go through to get a fruit in the way mentioned above.
Void putRobot (game_service game, int check) –  put a robot into the game service in a specific node , and add him to our array list of robots
