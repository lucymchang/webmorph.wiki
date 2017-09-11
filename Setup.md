## Instructions for setting up a *webmorph* project

### Download *webmorph*

Download compressed *webmorph* files [here](https://www.ocf.berkeley.edu/~luchang/webmorph/generator/webapplet0.9-20161017.zip) (version 0.9, 1 MB, 10/17/2016).

### Create a Google Form

Create a [Google Form](https://www.google.com/forms/), where each entry represents one column in your resulting data table.  All entries need to be in **short answer** format.

Each entry in the Google Form will collect one measurement.  In addition to the user-generated data, there must be two entries required by *webmorph* to collect metadata: **image**, which collects the file name being viewed, and **scale**, which records how much the image has been resized to fit in the applet viewing area.

Types of data that can currently be collected:
* Line: collects the distance of the line drawn
* Point: you will be able to choose whether this collects the position of the point on the image (x,y) or a distance relative to a reference point (either the endpoint of a line or another point)
* Count: collects the number of points placed

### Customize steps using the *webmorph* Generator

Submit the source code of the form to: https://www.ocf.berkeley.edu/~luchang/webmorph/generator.  This page automatically detects the Google Form input fields and provides an interface to designate data type, viewing order, and more.


### Host online

Upload the entire directory to a server that supports PHP (if you are unsure, please contact your hosting server).

## Instructions on including diagrams

If any step requires a diagram, name the file diagram{STEPNUMBER}.png and place in the root directory. This may be done at any point. If you are unsure of the step number, complete this item later. Diagrams will populate under the text instructions (see example site).