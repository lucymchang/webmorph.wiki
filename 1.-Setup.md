## Instructions for setting up a *webmorph*-based project

### 1. Download *webmorph*

Download compressed *webmorph* files [here](https://www.ocf.berkeley.edu/~luchang/webmorph/generator/webapplet0.9-20161017.zip) (version 0.9, 1 MB, 10/17/2016). Or clone the files from the [*webmorph* folder](https://github.com/lucymchang/webmorph/tree/master/webmorph) in the repository.

### 2. Create a Google Form

For a general overview on how to use Google Forms, click [here](https://gsuite.google.com/learning-center/products/forms/get-started/).

Create a [Google Form](https://www.google.com/forms/), where each entry represents one column in your resulting data table.  All entries need to be in **short answer** format.

<img src="https://github.com/lucymchang/webmorph/blob/master/wiki/img/forms.png" width="500">

Each entry in the Google Form will collect one measurement.  In addition to the user-generated data, there must be two entries required by *webmorph* to collect metadata: **image**, which collects the file name being viewed, and **scale**, which records how much the image has been resized to fit in the applet viewing area.

Types of data that can currently be collected:
* Line: collects the distance of the line drawn
* Point: you will be able to choose whether this collects the position of the point on the image (x,y) or a distance relative to a reference point (either the endpoint of a line or another point)
* Count: collects the number of points placed

### 3. Customize steps using the *webmorph* Generator

Submit the source code of the form to: https://www.ocf.berkeley.edu/~luchang/webmorph/generator.  This page automatically detects the Google Form input fields and provides an interface to designate data type, viewing order, and more.

### 4. Copy generator output and update files

Replace map.json in the root directory with your own.
Place all images you would like processed in the images/ folder.

### 5. Host online

Upload the entire directory to a web accessible server that supports PHP (if you are unsure, please contact your IT specialist).

## Instructions on including diagrams

If any step requires a diagram, name the file diagram{STEPNUMBER}.png and place in the root directory. This may be done at any point. If you are unsure of the step number, complete this item later. Diagrams will populate under the text instructions (see example site).