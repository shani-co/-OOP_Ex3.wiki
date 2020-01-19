 *  private void askScenarioNum()-  ask from the player in which map he want to play.

* private void checkScenarioNum(int scenario_num)-  check that the player chose an existing map.

*  private void init() - Rebooting the show window.

* private void explainGame()- pop a message that explain the game.

* private void drawEdges()- draw all the edges that come out of each vertex.

* private void drawVertices() -draw each vertex & it's key.

* private void drawFruits()- add fruits (banana & apple) to the GUI, on it's places.

* private void initRobots()-take data from the json file, and build a list of all robots(with all the data).

* private void drawRobots() -draw the robots on the show window.

* private void posRobot_manual(int count)- add the robots (in their first location) to the graph.

*  private void showTime(double maxX, double minY, double minX, double maxY)- show how much time left to play.

*  private void moveRobots()-  build a new robots from json file. every time we initializing the next step of the robots.

* private int nextNode()- listen to the mouse click- and find the nearest node. the nearest node is the next dest of the robot.

*  private Node findNearestNode(double x, double y)- find the nearest vertex to the click location (with epsilon) and move there the robot.

* private void paint()-paint the show window.

* public void run() -activate the game. while the time not end, the robot will keep moving.

* private void gameOver()- paint the message -game over- when the game is over.

* public static void music()- start play the background music when the game begging.

* private void askKML()- ask if we want to keep the data in KML file. if yes- activate another function.
