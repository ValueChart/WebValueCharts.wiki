# SummaryChartRenderer

## Description

This class renders a ValueChart's Alternatives into a stacked bar chart that summarizes the utility of each Alternative based on objective weights, and the user determined scores assigned to the alternative' consequences. Each Alternative's value for each PrimitiveObjective is rendered into a rectangle whose height (or width depending on the orientation) is proportional to its (weight * userScore). The rectangles for each Alternative are aligned vertically (or horizontally, depending on the ValueChart's orientation) so that they form a stacked bar chart.

The SummaryChartRenderer relies heavily on d3 for the creation, positioning, and styling of the SVG elements used to create the summary chart. It uses a coherent naming system for summary chart element classes so that they can be easily selected using d3. The class names for summary chart SVG elements are saved in the SummaryChartDefinitions class.

## Usage

Its methods are split into two categories: Creation methods, and rendering methods. 

Creation methods create the SG element structure that makes up the summary chart. They also add and delete elements in order to keep the summary chart synched with the underlying ValueChart data. Creation methods do NOT position any of these elements, or style them. Creation methods should only be called when first creating a summary chart, or when updating its structure to accommodate changes in the number of users, objectives, or alternatives. 

Rendering methods are responsible for positioning and styling elements. These methods can be called whenever the display of the summary chart needs to updated, or rendered for the first time. Specifically, the **updateSummaryChart** method should be called whenever user weights or scores have changed, and the summary chart needs to be updated to reflect this. This method will reassign the data behind the summary chart, and re-render it. The **renderSummaryChart** method should be called whenever the summary chart needs to be displayed for the first time, or when its orientation should be changed. See the inline comments for more details about these two methods.

## Methods

See inline comments for methods and method descriptions.