## Description

The LabelRenderer class renders a ValueChart's hierarchical objective structure into labels for an objective chart. Each objective is rendered into a rectangle whose width (or height depending on the orientation) is proportional to its weight. The rectangles are positioned in such a way that they act as labels for the objectives in the objective chart. It uses the ScoreFunctionRenderer class and its subclasses to render a plot of each primitive objective's score function with the label area.

The LabelRenderer class has a different structure than the other renderer classes because of the hierarchical nature of objectives. It cannot simply assign all of the objective data to SVG elements and then position/style them like the other renderers. Instead, it uses a recursive strategy to create the label area; first it creates a label for the root objective, and then the root objectives children, then their children, and so on. This way the arbitrary depth of the objective hierarchy can be converted into a set of adjacent rectangles that further subdivide the label space without messy loops.


## Usage

Its methods are split into three categories: creation methods, and rendering methods, and toggle methods. Both the creation and rendering methods utilize the same recursive strategy to build/render the label area.


### Creation Methods



### Rendering Methods



### Toggle Methods


### Notes


## Methods

See inline comments for methods and method descriptions.