# Welcome to the perfectcircle wiki!

This package by wraps the algorithm described in [Judging Freehand Circle Drawing Competitions](http://staff.math.su.se/hoehle/blog/2018/07/31/circle.html). A Shiny App is provided to easily score pictures of freehand circles taking, e.g., with mobile cameras.

***
[[images/screenshot2.png]]
***

# Using the Shiny App

## Image:
Simply select a rectified .png or .jpg image of your circle using the file selector in the shiny app. Your image should be rectified - that means parallel lines should appear as parallel lines and 90 degree angles should really be visible as 90 degree angles in the image. Such a picture can for example be obtained by placing the camera on a pod a few meters away from the center of your drawing canvas and ensure a constant lighting without reflections. Best results are obtained if there is a large contrast between circle and background (e.g. white chalk on a clean blackboard). The more pixels the uploaded contains the longer the computations take. It can thus be a good idea to use only medium-resolution images, either by downscaling the original images or by taking the photos with a medium resolution in the first place.

## Seed Points:
For the image the coordinates of at least two background and two foreground points have to be specified in a .csv file with columns x, y and type (where type is either: foreground or background). These coordinates can be found with any simple image program, e.g. MS Paint or GIMP. For example:

    x,y,type 
    1304,1368,background 
    232,416,background 
    304,1304,foreground 
    2384,1304,foreground

Note: UTF8 encoding is assumed for the CSV file.

Result:
Once you uploaded the two files the program will start automatically and compute the circularity score by comparing with the perfect circle. The reported score is the 

    (1-ratio_areadifference)*100% score 

described in the above mentioned blog post. Details of the fit can be found in the 'Details' pane. This can for example be used to see if more foreground or background seed points are needed to get better results.
