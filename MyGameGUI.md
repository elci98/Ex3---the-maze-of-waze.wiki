this GUI class uses the GameServer to display Graphic interface of the game.<br>
the user can play in 2 different game modes: manual and auto.<br>
here you can find explanation of the MyGameGUI java code.

## Constructors
* public MyGameGUI()
an emtpy constructor to open the GUI window and recive from user the scenario number(can be between 0-23).<br>
after choosing scenario number the user need to choose a game mode between auto Game and Manual Game.<br>
about autoGame please check <a href="https://github.com/elci98/Ex3---the-maze-of-waze/wiki/autoGaming">autoGaming wiki page</a>
## Manual Game:
the manual game is running inside a Thread that in charge of lunching the game using the following steps:<br> 
* draw the graph given from the GameServer according to the scenrio number.
* open an input window to ask the user to place the robots in their starting positions.
* draw the robots according to user input.
* ask the user whether to export the game to KML file or not (<a href="https://github.com/elci98/Ex3---the-maze-of-waze/wiki/KML_Logger">about KML</a>)<br>
### when those step finished we are ready to start the game.<br>
now we enter a while (game is running) loop,<br>
in order to process the user mouse clicks and refresh the GUI window to present the robots and fruits movments.<br>
when the game is finished the thread present the final results and finishes his job.
## Auxiliary methods
### public static void updateXY(double mouseX, double mouseY)
* when user click the mouse the GUI window process the x,y coordinations and call this methos, to update the game that the user wants one of the robots to move.
### private node_data searchForDest(double mouseX, double mouseY)
* using the x,y coordinations given from updateXY method we iterate over all vertices to find the closest to x,y.
### private RobotG searchForRobot(node_data dest)
* using the vertex found in searchForDest we iterate over the robots to locate all robots that has a edge
 
* private RobotG getRobot(String JSONRobot)
* private void drawRobots(List<String> robots)
* private void drawRobots()
* private void drawGraph(graph G)
* private Fruit getFruit(String JSONFruit)
* private void drawFruits(List<String> fruits) 
* private void drawFruits()
* private edge_data findEdge(Point3D Fruit, int type)
* private static int getRobotsNumber(String s) 
* private void askRobotsLocation(int numberOfRobots)
* private void RefreshFrame()
* private Range findRx(graph g)
* private Range findRy(graph g)
* public static void startKMLExport(String file_name)
* public static boolean KMLexporting()

















