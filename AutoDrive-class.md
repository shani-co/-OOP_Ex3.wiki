*  private void askScenarioNum()- ask from the player in which map he want to play.

* private void checkScenarioNum(int scenario_num)- check that the player chose an existing map.

* private void findFirstLocationToRobot()- this function locate the best start node for the robots. she locate the src node of each fruit, and put the robot on that src.

* private int initRobots() -method that makes a JSONObject and checks the robot's size.

* private int initFruits()- add all the fruits to the FC.

* private void init()- build the show window. draw on the window: the graph, all the robots, fruits.

* private void backgroundImg() -add background image to the game window.

* private void drawEdges()- draw all the edges of the graph in the show window.

*  private void drawVertices()- draw all the vertices of the graph in the show window.

* private void drawFruits() - draw all the fruits of the graph in the show window. we took a picture of a banana and apple, and locate them in the coordinates that we get.

* private void drawRobots()-  draw all the robots of the graph in the show window. we took a picture of marvel characters, and locate them in the coordinates that we get.

* private void paint()-  paint all in the show window.

* private void showTime() -show how much time left to play.

* public void run()- this function start the game.while the game is running, the robots will move to the next fruits and the show window draw himself all over again. when the game is end, all the data of the robots saved in KML file.

* private void askKML()- ask if we want to keep the data in KML file. if yes- activate another function.

* private void gameOver()- draw message -game over, in the end of the game.

*  private void moveRobots() - this function always Renews the fruits and bots from the  Json file,and send the data to KML file. its also check if know what the next step that they need do do (To get to the fruits). if they dont know (the list that contains the way is empty), we go to another function that find the next dest.

* private List<node_data> nextStep(Robot SRC)- we build a list of node_data that contains the way from the robot src to his dest.we using the function shortestPath-> to find the shortest path from one vertex to onenter vertex on a graph.

*  public static void music()- start play the background music when the game begging.


