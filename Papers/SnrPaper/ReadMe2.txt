Welcome to Model Maker's Read Me #2

This file contains background information for
people who do not already have a background 
in computer graphics.


1) What is a "face"
--------------------
A 'Face' is a polygon (think rectangle or triangle)
on the surface of a model.  


2) What is "Rotation"?
----------------------
Well, think of things we deal with on a daily basis which 
rotate -- tires on a car.  The tires on your car can't 
"rotate" without an Axel.  The Axel serves as the 
center of motion.  Mathematically, all rotations are 
around some "Axel" or Axis.

The red, green & blue lines comming from the center of the 
screen are the X-Axis, Y-Axis & Z-Axis.  In the Rotate 
Dialog Box you can choose to rotate some number of 
degrees around one of them.  You can also chose to
 rotate around a custom axis of your own choice by 
putting in the vector coordinates for a new axis.


3) How do I know what direction the object is giong to rotate in?
-----------------------------------------------------------------
You may be wondering ""  The answer is 'The right 
hand rule from physics."  :o)  Imagine sticking out your right 
thumb in the direction of one of the axes w/ your fingers out.
Now curl the fingers & that's the direction of rotation.
FOR EXAMPLE: imagine sticking your thumb out on the y-axis. (green)
The fingers stick up in the direction of the z-axis.  When you 
curl your fingers in, the close in the direction of the x-axis 
and that's the direction the object will rotate.


4)  So, what are "Image Coordinates"?  
-------------------------------------
When the computer applies an image to the surface of a model, 
it needs to know 'what part of the image goes w/ what 
part of the model???'  The basic layout is below:

(0,1)----(1,1)
|           |
|           |
|           |
|           |
(0,0)----(1,0)

However, there are many ways to interpolate between these 
"four corners."

With a "planar" mapping, it's like you took the square sheet,
and dropped it over the object, and let the points fall where 
they may.  But where did you drop it from????

If you're looking down from the Z-axis & drop the sheet toward the 
X-Y plane, then you've got a Planar XY projection.

If you're looking down from the X-axis & drop the sheet toward the 
Y-Z plane, then you've got a Planar YZ projection

If you're looking down from the Y-axis & drop the sheet toward the 
X-Z plane, then you've got a Planar XZ projection


You also have the Option to set Cylindrical (Z) image coordinates.
This means that the image will be wrapped around the Z-Axis of the 
model like a lable on a coke can.


You also have the option to set Spherical XY, Spherical YZ or Spherical XZ
image coordinates.  "Spherical coordinates" means that it attempts to 
wrap the image around the shape like a big sphere (actually, there will 
be 2 copies of the image -  one on each side)

The XY, YZ or XZ tell you which plane the image will appear parallel to. 
Suppose you're trying to apply an image of a smile face.  If you choose 
Spherical XY, then the image will appear parallel th the X-Y plane
(That also means you will see the face most clearly looking down on the
Z-Axis.)

Likewise, YZ means that the image will be parallel w/ the Y-Z plane, and
XZ means that the image will be parallel with the X-Z plane

If that's too hard to remember, here's another way of thinking about it:
the center of the image will point in the direction of the axis NOT 
in the menu name.  I.e., Spherical XY will put the center of the image on 
the Z-axis; Spherical YZ will put the center of the image on the X-Axis; 
Spherical XZ will put the center of the image on the Y-Axis.


5) What are Ambient, Diffuse, Specular and Emissive?
----------------------------------------------------
In computer graphics it's very slow to use physics 
based lighting.  Therefore, it's common to approximate 
lights and materials with these 4 componnets.

Ambient means light which has bounced around so much 
that it has totally lost its origional direction 
-- it "just comes from everywhere"

Diffuse means light which comes from a specific source 
but scatters (bounces off) in all directions

Specular means light which comes from one direction,
and bounces off at a specific angle.

Emissive means light which is given off from the 
object itself (Think light bulb).  Emissive is the 
only property of a material which is totally independiant 
of a light source.


In the Phong lighting model, both the light source, and 
and the material have Ambient, Diffuse, and Specular
components -- each of which have a Red, Green, Blue value.

So when you set the Ambient Value to Full Red you are saying 
that 100% of red-ambient light will be reflected, but 
0% of the green-ambient light and 0% of the blue-ambient 
light.  Likewise for diffuse and specular.

The default lighting in this program is 
20% Ambient red,green,blue
80% Diffuse red,green,blue
100% Specular red,green,blue

However, these can be changed using the F-Keys.

NOTE: It may be confusing that the Windows Color Chooser Dialog 
does not deal with 0->100%, instead it deals with 0->255
This is because the red,green or blue variable is only given 
1 byte (256 bits) on most traditional systems..





