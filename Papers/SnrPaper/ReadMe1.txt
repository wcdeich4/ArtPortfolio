******************************************
Hello, & Welcome to the wonderful world of
	MODEL MAKER 2.0
******************************************

Model Maker 2.0 is an open source computer graphics model maker, with the goal 
of becoming as user friendly as professional packages like Maya or 3D Studio Max.
It's not there yet, but with your help, it can get better.  
(Note for Maya users: following the math & engineering convetion,
Model Maker 2.0 displays the Z-Axis "UP")

OK, here's what you need to know:

How to move the camera position:
(change the angle from which you view the objects)
=================================================================
Simply press the CONTROL button, press the left mouse button down
and them drag up/down, left/right

Also, you can use the arrow keys to move the camera position

The button 'C' will bring you closer to the center of the scene,
and button 'D' will back the camera away (increase the distance)


How to create new models:
===============================================================
To the right side of the screen, you will see a vertical column
with small shapes.  Click on one of those shapes, and the 
corresponding model will be created in the center of the screen.
(Note: because some models are bigger than others, if you create 
more than one object at once, some models may be hidden inside 
another one)

How to Modify Models:
===============================================================
To the left side of the screen you will see four (4) icons for:
Rotate, Move, Scale and EXTRUDE.   Rotate, Move & Scale activate 
screen manipulators which allow you to modify an object, or a face,
edge or vertex on an object.

To use Extrude, first select a face on an object (in face mode)
then click the Extrude icon.  This will attach extra faces 
between the selected face and the rest of the object - this way 
when you go to modify the original face, the new faces will be 
dragged along with it, and the other faces on the surface will 
not be changed.

When the Extrude icon is clicked, the Move option is activated by 
default, but you can click on the Rotate or Scale icon to Rotate 
or Scale the face instead.


You can also modify Whole Objects with Numerical Dialg Boxes 
by going to the Modify Menu

===============================================================
	HOW TO SELECT IN MODEL MAKER 2.0

To select something in Model Maker (whether the whole Object 
or an edge or vertex) just click on it.

Each time you click on a new selection, it should change color
with those that you already clicked on.  Whole objects and Faces 
turn purple when selected.  Edges turn green and vertices turn 
light blue.

If you click twice on a selection, it will de-select it.  
Any miss click in the background will de-select all objects
 & give you a chance to start over w/ your selections.


	How to Use Materials
===============================================================
To the right side of the screen, next to the shape icons you 
will see the letters "MTL" and a gray square with a green border 
just below them.  This is the "MATERIAL LIST"

To create a new material go to Modify>Create Material.  This adds 
another material to the list and opens the Material Dialog to let 
you modify it as you like.

To select a different material, just click on one of the materials 
on the list, and the green border will appear around it.

To apply a material select the material, and select an object or 
face, and then go to Modify>Apply Material.

Also, Modify>Set Image Quick lets you apply an image as a material
to a whole object quick and easy.


THE MAIN MENU
===============================================================
File>Open will open .obj files 
which contain the models

File>Save_ALL will save all of the 
 models you have made

File>Save_Selected will save 
whichever model you have currently 
clicked on

File>Exit will end the program


The Edit Menu
---------------------------------------------------------------
Edit>Undo - not currently supported
Edit>Delete_Selected - deletes selected model or faces on a model
Edit>Select_ALL - selects all Models & all faces on each Model
Edit>De-Select_ALL - de-selects all Models & all faces on each Model


The Create menu has the following options:
---------------------------------------------------------------
Create>Plane
Create>Circle
Create>Cube
Create>Pyramid
Create>Cone
Create>Cylinder
Create>Sphere
These are the same as the icons on the right column


The View menu has 3 check / uncheck options:
---------------------------------------------------------------
Axies
Screen Buttons
Materials

Click or unclick them to change which are displayed on the screen.
You probably want all of them displayed all of the time.


The MODE menu determines what kind of objects can be Selected 
---------------------------------------------------------------
Mode>Object lets you select a whole "object" or "model" at 
a time (this is the default) The model should appear more 
purple when selected

Mode>Face lets you select one "Face" at a time.

Mode>Edge lets you select edges (An Edge is the line 
between two squares or triangles on the surface of 
the model.)

Mode>Vertex lets you select verticies (a "vertex" is the 
'corner' between different squares or triangles on the 
surface of the model)  In Vertex mode, the program 
displays white nodes at the location of each vertex.  
When you click on a node, it should turn purple.


The MODIFY menu
-------------------------------------------------------
Under Modify on the main menu, the first three options are:
Rotate, Move, Scale.  These are the same 3 operations that 
you get if you click on the 3 screen buttons on the left 
side of the program window.

If you click on "Rotate" you get a rather funny dialog box, 
which gives you the option to rotate around the 
"X-Axis"  "Y-Axis"  "Z-Axis"  or a "Custom Axis"

NOTE: make sure you click the radio button (*) next to the 
option you want, otherwise it won't take effect


Image Coordinates Sub-menu
--------------------------
Modify>Image Cordinates>Planar XY - set planar image coordinates 
paralllel to the XY plane over the whole object or selected face(s)

Modify>Image Cordinates>Planar YZ - set planar image coordinates 
paralllel to the YZ plane over the whole object or selected face(s)

Modify>Image Cordinates>Planar XZ - set planar image coordinates 
paralllel to the XZ plane over the whole object or selected face(s)


Modify>Image Cordinates>Cylindrical (Z) - set Cylindrical image 
coordinates around the Z axis.

Modify>Image Cordinates>Spherical XY - set Spherical image coordinates 
paralllel to the XY plane over the whole object or selected face(s)

Modify>Image Cordinates>Spherical YZ - set Spherical image coordinates 
paralllel to the YZ plane over the whole object or selected face(s)

Modify>Image Cordinates>Spherical XZ - set Spherical image coordinates 
paralllel to the XZ plane over the whole object or selected face(s)


NOTE 1: The Planar & Spherical options work in Object & Face MODE.  
In Face MODE, if you click only one face, the program will attempt to 
apply the entire image to that face.  If you click on 2 or more faces,
the program will streatch the image over the entire surface, but only 
apply it the the selected faces.


NOTE 2: Cylindrical (Z) only works in OBJect mode


Material Dialog Options
------------------------
Modify>Modify Material - opens the OpenGL Material Screen Dialog to edit 
the selected material.

Modify>Create New Material - adds a new material to the list and opens the 
OpenGL Material Screen Dialog to let you edit it.

Modify>Apply Material - applies the selected material to the selected 
object or selected face(s)

Modify>Set Image Quick - Opens a File Dialog to let you apply an image 
quickly to an Object


How to use the OpenGL Material Screen Dialog
============================================
This dialog has 5 main text buttons:
Ambient Color
Diffuse Color
Specular Color
Emissive Color
Add Image

When you click on one of the Color buttons, 
it opens the windows Color Chooser Dialog 
which lets the user pick a color.  This color 
is then applied to the appropriate material 
property of the select property, and the 
color area across from the button changes 
to match.

When you click "Add Image" it opens a File Dialog 
to let you choose an image file, which is then 
added to the selected material, and displays the 
image inside the dialog box.

The Close and [X] buttons just close the dialog.

Please see ReadMe2.txt for an explination of the 
terms Ambient, Diffuse, Specular and Emissive


The Help menu 
-------------
simply pops up 2 message boxes for now.




THE KEYBOARD
===============================================================
F1 - Set light source to white (same as default)
F2 - Set light source to red
F3 - Set light source to orange
F4 - Set light source to yellow
F5 - Set light source to green
F6 - Set light source to blue
F7 - Set light source to indigo
F8 - Set light source to violet

F9 - Toggle Back Face Culling (Off by default)

F11 - Saves a copy of what's in the window to ScrnShot.bmp 
      in the currently active directory

Arrow keys - Rotate camera position around origine

C - move camera closer to origine
D - increase camera distance from origine

J & K -- "roll" camera

Control -- hold down while dragging left mouse button to 
rotate the camera position faster




