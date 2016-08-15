# ObjectiveChartRenderer

## Description

This class renders a ValueChart's Alternatives into a series of bar charts, one for each primitive objective in the ValueChart. These bar charts display the utilities for each Alternative's consequences for each user in the ValueChart. This utility is based on the weights given to objectives, and the user determined scores assigned to points in the consequence space. Each Alternative's value for each PrimitiveObjective is rendered into a rectangle whose height (or width depending on the orientation) is proportional to its (weight * userScore). The rectangles for each Alternative are aligned vertically (or horizontally) so that when placed next to each other they form a of series bar charts, with one chart for each objective. The rectangles for different users utilities for the same alternatives are grouped together into columns if the ValueChart is a group ValueChart.

The ObjectiveChartRenderer relies heavily on d3 for the creation, positioning, and styling of the SVG elements used to create the objective chart. It uses a coherent naming system for objective  chart element classes so that they can be easily selected using d3. The class names for objective chart SVG elements are saved in the ObjectiveChartDefinitions class.

## Usage

Its methods are split into three categories: creation methods, and rendering methods, and toggle methods.

### Creation Methods

Creation methods create the SG element structure that makes up the objecive chart. They also add and delete elements in order to keep the objective chart synched with the underlying ValueChart data. Creation methods do NOT position any of these elements, or style them. Creation methods should only be called when first creating an objective chart, or when updating its structure to accommodate changes in the number of users, objectives, or alternatives. See the inline comments for more details about these creation methods.

### Rendering Methods

Rendering methods are responsible for positioning and styling elements. These methods can be called whenever the display of the objective chart needs to updated, or rendered for the first time. Specifically, the **updateObjectiveChart** method should be called whenever user assigned weights or scores have changed, and the objective chart needs to be updated to reflect this. This method will reassign the data behind the objective chart, and then re-render it. The **renderObjectiveChart** method should be called whenever the objective chart needs to be displayed for the first time, or when its orientation should be changed. This method will position the objective chart, and do important first time configuration. See the inline comments for more details about these two methods.

### Toggle Methods

Toggle methods are used to show and hide parts of the objective chart depending on the values of the ValueChartDirective's attributes. The two toggle methods in the objectiveChartRenderer are **toggleWeightColumns**, and **toggleDomainLabels**. These methods are responsible for changing the visibility of the user weight outlines, and domain labels labels respectively. 

### Notes

The height of each component of each bar in the objective chart's bar charts is determined by a linear function that maps weighted user scores to pixels. These bar in each bar chart area positioned absolutely because these bar charts not stacked (unlike the summary chart).


## Methods

See inline comments for methods and method descriptions.