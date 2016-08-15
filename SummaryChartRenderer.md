# SummaryChartRenderer

## Description

This class renders a ValueChart's Alternatives into a stacked bar chart that summarizes the utilities users assign to each Alternative based on their objective weights, and the user determined scores assigned to the alternative' consequences. For each user, each Alternative's value for each PrimitiveObjective is rendered into a rectangle whose height (or width depending on the orientation) is proportional to its (weight * userScore). The rectangles for each Alternative are aligned vertically (or horizontally, depending on the ValueChart's orientation) so that they form a stacked bar chart. Different users' stacked bars for the same Alternatives are grouped together into columns (or rows).

The SummaryChartRenderer relies heavily on d3 for the creation, positioning, and styling of the SVG elements used to create the summary chart. It uses a coherent naming system for summary chart element classes so that they can be easily selected using d3. The class names for summary chart SVG elements are saved in the SummaryChartDefinitions class.

## Usage

Its methods are split into three categories: creation methods, and rendering methods, and toggle methods.

### Creation Methods

Creation methods create the SG element structure that makes up the summary chart. They also add and delete elements in order to keep the summary chart synched with the underlying ValueChart data. Creation methods do NOT position any of these elements, or style them. Creation methods should only be called when first creating a summary chart, or when updating its structure to accommodate changes in the number of users, objectives, or alternatives. See the inline comments for more details about these creation methods.

### Rendering Methods

Rendering methods are responsible for positioning and styling elements. These methods can be called whenever the display of the summary chart needs to updated, or rendered for the first time. Specifically, the **updateSummaryChart** method should be called whenever user assigned weights or scores have changed, and the summary chart needs to be updated to reflect this. This method will reassign the data behind the summary chart, and then re-render it. The **renderSummaryChart** method should be called whenever the summary chart needs to be displayed for the first time, or when its orientation should be changed. This method will position the summary chart, and do important first time configuration. See the inline comments for more details about these two methods.

### Toggle Methods

Toggle methods are used to show and hide parts of the summary chart depending on the values of the ValueChartDirective's attributes. The two toggle methods in the summaryChartRenderer are **toggleUtilityAxis**, and **toggleScoreTotals**. These methods are responsible for changing the visibility of the summary charts utility axis, and score total labels respectively. 


### Notes

The height of each component of each bar in the summary chart's stacked bar charts is determined by a linear function that maps weighted user scores to pixels. 

The SummaryChartRenderer relies on the offset attribute of the UserScoreData type to determine where each component of each bar in its stacked bar charts should be rendered. The offsets for each bar component depends is the sum of the weighted scores of the bar components that come before it in the stacked bar. These offsets must be updated manually when user scores or weights are changed before the summary chart is rendered. This can be done using the **updateStackedBarOffsets** method in ValueChartViewerService.

## Methods

See inline comments for methods and method descriptions.