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
* using the vertex found in searchForDest we iterate over the robots to locate all robots that has shared edge with dest vertex.
* between all robots found we return the one with the smallest edge weight.
### private void drawRobots(List<String> robots)
* send every JSON string in robots to getRobot and insert every returned RobotG objest into robots_List.
* when robots_List contains all robots calls drawRobots().
### private RobotG getRobot(String JSONRobot)
* parse the JSON string into new RobotG object with the values inside the JSON string.
* the given string is the return value of game.move().
### private void drawRobots()
* iterate over robots_List to draw a point on every robot x,y coordinations.
### private Fruit getFruit(String JSONFruit)
* parse the JSON string into new Fruit object with the values inside the JSON string.
* calls findEdge method in order to locate the edge this fruit is located on.
* the given string is the return value of game.getFruits().
### private void drawFruits(List<String> fruits)
* send every JSON string in robots to getFruit and insert every returned Fruit objest into fruits_List.
* when fruits_List contains all fruits calls drawFruits(). 
### private void drawFruits()
* iterate over fruits_List to draw a point on every robot x,y coordinations.
### private edge_data findEdge(Point3D Fruit, int type)
* iterate over all edges to find the one which fruit Point3D is located on.
* calculats whether the distance from fruit to src + the distance from fruit to dest = distance from dst to src
### private static int getRobotsNumber(String s) 
* parse from game.toString() the number of robots in this current game scenario
### private void askRobotsLocation(int numberOfRobots)
* opens a JOptionPane.showInputDialog to ask the user to place the robots in their starting positions.
### private void RefreshFrame()
* this method being called 10 times a second in order to repaint the frame and present the changes in the game on the GUI window.
* we use StdDraw double Buffering to do so.
### private void drawGraph(graph G)
* simple method to draw a given graph on current window using StdDraw functions.
### private Range findRx(graph g)
* this method iterate over all vertices in current graph to find min and max of x values for correct scaling of the window.
###  private Range findRy(graph g)
* this method iterate over all vertices in current graph to find min and max of y values for correct scaling of the window.
### public static void startKMLExport(String file_name)
* in order to create valid KML file this method being called first.
* if file_name suffix is not ".kml" this method will add valid kml suffix.
* calls KML_Logger.createFile and recives from it the actual file name.
### public static boolean KMLexporting()
* return true if we already exporting this game to KML file.