##Instructions
Although the shapes need to be polygons (with curved lines simulated by series of small straight lines), it's much easier to initially create the shapes using curved lines where curved lines are needed. The curved lines are easily converted to series of straight lines.

[import background image](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#import-background-image)

[create shapes](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#create-shapes)

[convert shapes to polygons](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#convert-shapes-to-polygons)

[rename paths](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#rename-paths)

[Save file](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#save-file)

###Import Background Image
![Import Background Image](images/inkscapeImportImage.png)

**Import the background image that will be used for the custom filled map.**

![Resize Canvas](images/inkscapeResizeImage1.png)

![Resize Canvas](images/inkscapeResizeImage2.png)

**Resize the canvas to fit the image**

[back to top](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#instructions)

###Create Shapes
![Shapes](images/inkscapeShapes1.png)

**Create the custom shapes in InkScape**

See [InkScape tutorials](https://inkscape.org/en/learn/tutorials/) for how to create shapes in InkScape. It doesn't matter what fill or stroke (line) color is used. However, it's easiest to see where the edges of shapes really are if you use a fill color with no stroke. Changing the opacity of the shapes (or the layer the shapes are created on) is also useful to see where the shapes should be in relation to the background image.

[back to top](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#instructions)

###Convert Shapes to Polygons
![Select curved lines](images/inkscapeCurve1.png)

**Using the 'Edit paths by node' tool (F2), select a curved line.**

![Add nodes](images/inkscapeCurve2AddNode.png)

**Add nodes to the curved line by clicking the 'Add Node' button several times** _The more nodes, the smoother the 'curve' will appear in the filled map._

![Nodes added](images/inkscapeCurve3AddNode.png)

InkScape will keep the line(s) selected until you deselect them. Each time the 'Add Node' button is clicked, it splits each selected line. It doesn't take many clicks to add lots of nodes. It took 6 clicks to add the nodes in the above screenshot.

![Convert lines](images/inkscapeCurve4AddNode.png)

**While the lines are still selected, click the 'Make lines' button. Repeat these steps for all curved lines.**

It's also a good idea at the end to select all the lines/shapes and click the 'Make lines' button again to make sure no curves are missed.

[back to top](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#instructions)

###Rename Paths
It's not required to change the path names to use the script. The path names can be changed in the .csv file. However, it saves some time to do it here.

![XML editor](images/inkscapeNamePaths1.png)

**Open the XML editor**

![Rename paths](images/inkscapeNamePaths2.png)

![Match data source](images/inkscapeNamePaths3.png)

**Select a polygon. In the XML editor, select 'id,' change the id name to match the shape's corresponding value in the data source, and click 'Set.' Repeat this step for each polygon**

[back to top](https://github.com/AFulkerson/Coordinate-Mapper/wiki/03---Create-Polygons-in-InkScape#instructions)

###Save File

**Save the file in .svg format and run Coordinate Mapper**

[Back to How to Use Coordinate Mapper](https://github.com/AFulkerson/Coordinate-Mapper/wiki/02---How-to-Use-Coordinate-Mapper)