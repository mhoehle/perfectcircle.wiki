# Welcome to the perfectcircle wiki!

This package by wraps the algorithm described in [Judging Freehand Circle Drawing Competitions](http://staff.math.su.se/hoehle/blog/2018/07/31/circle.html). A Shiny App is provided to easily score pictures of freehand circles taking, e.g., with mobile cameras - an overview as well as two video tutorials about the app are covered in this [blog post](http://staff.math.su.se/hoehle/blog/2019/02/15/shinycircle.html).

***
[[images/screenshot2.png]]
***

# Using the Shiny App

The App
The R source code of The perfect circle shiny app is available as part of the R package [perfectcircle](https://github.com/hoehleatsu/perfectcircle) available from github under a GPLv3 license. Please posts comments and bugs as github [issues](https://github.com/hoehleatsu/perfectcircle/issues). More information about the algorithm as well as the manual of the app can be found as part of the R package, e.g., on the Wiki page. 

World Championship in Freehand Circle Drawing
Can you draw freehand circles like a World Champion? If yes, prove it by making a github pull request containing the files [Alias].jpg and [Alias].csv files to the [round-1](https://github.com/hoehleatsu/worldfreehandcirclechampionship/tree/master/round-1) folder of the [worldfreehandcirclechampionship](https://github.com/hoehleatsu/worldfreehandcirclechampionship/) github project.

# Using the Shiny App

## Image:

Select a rectified .jpg image of your circle using the file selector of the shiny app. Your image should be rectified - that means parallel lines should appear as parallel lines and 90 degree angles should display as 90 degree angles in the image. Such a picture can for example be obtained by placing the camera on a pod a few meters away from the center of your drawing canvas and on the line of an orthogonal vector from this center. Also ensure a constant lighting without reflections. Best results are obtained if there is a large contrast between circle and background, e.g., white chalk on a clean blackboard or black edding on a whiteboard. Note: The more pixels the uploaded contains the longer the computations take. It can thus be a good idea to use the scale factor slider to reduce the resolution in order to speed up the computations. Warning: Results for an image may vary slightly based on the selected scale factor. If one wants to compare the score of several different circles one should compare the scores at the same scaling.

## Seed Points:

For the image the coordinates of at least two background and two foreground points have to be specified in a .csv file with columns 'x', 'y' and 'type' (where type is either: foreground or background). These coordinates can be found with any simple image program, e.g. MS Paint or GIMP, or directly in R using the locator function. An example of the required .csv file is:

    x,y,type 
    1304,1368,background 
    232,416,background 
    304,1304,foreground 
    2384,1304,foreground

Note: UTF8 encoding is assumed for the CSV file.

## Result:

Once you uploaded the two files and selected the scale factor you have to hit the 'Go!' button to start the computation. This will compute the circularity score by comparing with the perfect circle. The reported score is the 

    (1-ratio_areadifference)*100% 

score described in Judging Freehand Circle Drawing Competitions . Details of the resulting fit are shown in the 'Details' panel. This shows for example how the extraction of the circle from the background worked and if, possibly, more foreground or background seed points are needed in the .csv file to get better results. It is possible to change just the .csv file, upload it again and hit 'Go!' to improve the detection sequentially.
