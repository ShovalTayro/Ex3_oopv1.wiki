In this class we implement a connection between our game to the data base.
As you know from the readme , when playing you can connect to the data base login with your i.d., play some scenarios and see your stats and your components stats.
After every game you play we connect to the data base and check if your stats in this game are  better then previous tries , if they do we change the stats in the data base.
you can see the stats and info about your play and the components in a window by choose this option in the gui.
in this classwe have the folowwing parameters:
String jdbcUrl - the adress for the data base we wnt to connect to.
String jdbcUser - the user name on the data base.
String jdbcUsserPassword- the password for connectiong the data base.
int [] gradeMove- array that represent the required points and moves for every stage , we use it to check if we pass every level.

**methods in the class**
static int numberOfGames(int id)- 
this method returns an information about the given i.d. - the numbere of games this player played , the current stage of the player. for checking the current stage and the umber of games you played we read the information about the player i.d. from the data base.
***
static int bestCase(int id) -
 in this method we read from the data base all of the player plays and save for every stage the best score of the stage (only when the player stand in the conditions of moves required in the stage.
the method will return an array with the size[3][12] represent the points of the player , his moves and his rank compare to the other players.
<img width="960" alt="stats" src="https://user-images.githubusercontent.com/57350330/72982591-160ed800-3de8-11ea-90fb-59c625171800.png">
***
static int findStage(int num)- in this method we check on which scenario you are in the server compare to the information of the data base.
for example scenario 11 is stage 5 on the data base.
the stages in thee data base:0,1,2,3,4,5,6,7,8,9,10,11
the scenarrios played:0,1,3,5,9,11,13,16,19,20,null,23
stage 10 is for every scenario that does not in the data base.(you can play the scenario but it wont change a thing in the data base).
***
static int findcase(int num)- this method do the reverse of the method above.

example for rank

<img width="960" alt="rank" src="https://user-images.githubusercontent.com/57350330/72982590-15764180-3de8-11ea-888d-c756cdf48b56.png">