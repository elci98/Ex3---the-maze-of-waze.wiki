## This class created for exporting<a href="https://github.com/elci98/Ex3---the-maze-of-waze/wiki/autoGaming"> autoGame</a> and <a href="https://github.com/elci98/Ex3---the-maze-of-waze/wiki/MyGameGUI">ManualGame</a> to KML file.
## IMPORTANT NOTE: this class contains three methods, in order to create a valid KML file you must call the three of them in specifiec order.
## _methods_
### public static String createFile(String file_name, int game_number)
* if file_name already existing this method will add arbitrary number before the suffix to file_name, and call this method again in recursion with the new file_name.
* if the file_name does not exists, it prints the name that the file saved as.
* it creats a new KML file with valid KML file start.
* 