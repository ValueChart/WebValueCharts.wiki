## Description

The LabelRenderer class renders a ValueChart's hierarchical objective structure into labels for an objective chart. Each objective is rendered into a rectangle whose width (or height depending on the orientation) is proportional to its weight. The rectangles are positioned in such a way that they act as labels for the objectives in the objective chart. It uses the ScoreFunctionRenderer class and its subclasses to render a plot of each primitive objective's score function within the label space.

The LabelRenderer class has a different structure than the other renderer classes because of the hierarchical nature of objectives. It cannot simply assign all of the objective data to SVG elements and then position/style them like the other renderers. Instead, it uses a recursive strategy to create the label space; first it creates a label for the root objective, and then the root objectives children, then their children, and so on. This way the arbitrary depth of the objective hierarchy can be converted into a set of adjacent rectangles that further subdivide the label space without messy loops.

The class names for label space SVG elements are saved in the LabelDefinitions class.

## Usage

Its methods are split into three categories: creation methods, and rendering methods, and toggle methods. Both the creation and rendering methods utilize the same recursive strategy to build/render the label space.

A quirk of the LabelRenderer is that it cannot update the label space to accommodate changes in the number or order of objectives. The label space's recursive structure means that when objectives are added/deleted, or the order of objectives is changed, the label space must be destroyed, reconstructed, and then re-rendered. This is partly because assigning different data to a label may change the number of children it has, which requires a complete change in the structure of SVG elements. This is most easily done by deleting and then recreating the SVG element structure that makes up the label space. Destroying the label space can be accomplished by deleting the root container using the DOM web api. It can be rebuilt and re-rendered using the same methods in the LabelRenderer that did this previosly. It is important to remember to re-enable whatever interactions were set on the label space after completing this reconstruction process. Interactions will not be enabled if this is not done.


### Creation Methods

Creation methods create the SVG element structure that makes up the label space. Creation methods do NOT position any of these elements, or style them. Creation methods should only be called when first creating the label space, or when rebuilding it to accommodate changes in the order or number of objectives. See the inline comments for more details about these creation methods.

### Rendering Methods

Rendering methods are responsible for positioning and styling elements. These methods can be called whenever the display of the label area needs to updated, or rendered for the first time. Specifically, the **updateLabelSpace** method should be called whenever user assigned weights have been changed, and the width of objective labels need to be changed to reflect this. This method will reassign the data behind the label space, and then re-render it. The **renderLabelSpace** method should be called whenever the label space needs to be displayed for the first time, or when its orientation should be changed. This method will position the label space, and do important first time configuration. Both of these method utilize the same helper method called renderLabels that takes a parameter called isDataUpdate. This parameter configures whether the method updates data or not. However, this method should NOT be called directly; **updateLabelSpace** and  **renderLabelSpace** should always be used. See the inline comments for more details about these three methods.


### Toggle Methods

The LabelRenderer class has one toggle method called **toggleScoreFunctionValueLabels**. This method uses calls corresponding methods in the ScoreFunctionRenderer classes used to render score function plots for the label space in order to display or hide the utility labels on the plot's points/bars. 

Surprisingly, toggling score function plots is not achieved by calling a toggle function in labelRenderer. Instead, the label space is re-rendered using **renderLabelSpace**. The reason for this is that score function plots take up space in the label area, meaning that the size of the objective labels must be expanded or shrunk when showing or hiding score function plots. **renderLabelSpace** accomplishes this task.


## Methods

See inline comments for methods and method descriptions.