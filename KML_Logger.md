## This class created for exporting<a href="https://github.com/elci98/Ex3---the-maze-of-waze/wiki/autoGaming"> autoGame</a> and <a href="https://github.com/elci98/Ex3---the-maze-of-waze/wiki/MyGameGUI">ManualGame</a> to KML file.
## _methods_
### public static String createFile(String file_name, int game_number)
* if the file_name does not exists, it prints the name that the file saved as.
* it creats a new KML file with valid KML file start.
* if file_name already existing this method will add arbitrary number before the suffix to file_name,<br> and call this method again in recursion with the new file_name.
### public static void write(String file_name, double x, double y, String objType, long TimeToEnd)
* writes the given x,y as point inside KML placemark.
* objType - in order to give different icon to each object we need to know his type.
* TimeToEnd - helps to give the correct timeSpan for this object.
* **this method cannot be called before createFile, otherwise throws FileNotFoundException.**
### public static void closeFile(String file_name) throws IOException 
* closes the given file properly as KML file.
* **if the file does not contains three must have starting lines throws IOException.**
* **this method cannot be called before createFile, otherwise throws FileNotFoundException.**

<h2> IMPORTANT NOTE: MUST READ <br>this class contains three methods, in order to create a valid KML file you must: <br><br>
<ul>
<li> first call createFile method. </li>
<li> write as much as you like.</li>
<li>finally you must close the file with closeFile method.</li>
</ul>
</h2>