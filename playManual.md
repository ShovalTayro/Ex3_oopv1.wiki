in this class we implements the possibility that the customer will play a manual game.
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
