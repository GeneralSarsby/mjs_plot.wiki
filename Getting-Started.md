# Getting Started - A users perspective

If you have been given access to a page containing a graph drawn with MJSPlot it can be initially
a little daunting with all of the available options. 
However with a little knowledge you should be able to see and explore many aspects of you data.
This users guide will cover the basics of zooming and panning around the view of the data, adding annotations and markers, transforming data including using the non-destructive live data transforms, and exporting data and images for use in other programs. 
The graphs and all features are accessible using a tradition keyboard and mouse as well as a touch screen interface.

# Introduction

## Zooming and Panning

### For Touch Screens
If you are on a mobile device then the default "mouse mode" will be the drag mode. In this mode you can use a single touch to view an indicator of current position on the graph. This is useful for reading-off data. 
However, when using two touches, the graph will zoom and pan just like scaling an image, or zooming on a map.
When any of the two touches are released MJSPlot will find the nearest valid axies and show the zoomed/panned data.
During the multitouch zoom and pan an image of the data provides feedback, this is usually hardware accelerated and is very responsive.

The zooming of a graph is similar but unlike scaling of an image or a map. When scaling a map or image the x-axis and y-axis 'zoom' is usually equal, so that the image isn't squashed or stretched, and a km north-south is shown as the same number of pixels as a km east-west. However this isn't the case for graphs, as we may want to only scale one or the other axis. As such this constraint isn't applied. The multitouch zooming of a graph created by MJSPlot can be used to scale ether axis or both simultaneously and separately in a single gesture. Also unlike maps or image like scaling is the additional constraint of zero rotation. Up must always be up. Adding this constraint is required if the equal scale requirement is eased.

You can change mouse mode to be the "zoom" mode using the zoom mode button on the top of a graph.
In this mode, two touches over the graph draw a rectangle over the view to indicate where the view will be zoomed to. Two buttons appear over the graph in the lower left corner while touching to enable zooming out and resetting the view to automatically scale to view all the data.

### Keyboard and Mouse

## Adding Markers

## Running Fits

## Exporting Data
You can export data in a variety of formats (code, CSV, tabbed, Matlab) for use in other applications using the export menu in the lower right corner. More detail on the [[Export Data]] page
## Creating Images

## Applying Data Transformations

## Changing The Graph Style

## Modifying Line Types