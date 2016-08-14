# ValueChartDirective

## Purpose

The ValueChartDirective class is an angular directive that encapsulates all of the logic required to create and display a ValueChart. It uses the LabelRenderer, SummaryChartRenderer, ObjectiveChartRenderer, ScoreFunctionRenderer, ContinuousScoreFunctionRenderer, and DiscreteScoreFunctionRenderer classes to create, position and style the SVG elements that compose a ValueChart. It has change detection, and handling. Undo-redo functionality is provided via the ChartUndoRedo class.

Similar to other Angular directives, the ValueChartDirective's selector, "ValueChart", is embedded as an element in an HTML document to create a ValueChart. The element has the follow attributes, which are used as inputs to the directive:

- 'data': The data to be rendered. Must be an instance of the ValueChart class.
- 'orientation': The orientation of the rendered ValueChart. Must be one of the strings "vertical" or "horizontal".
- 'width': The width of the area in which to render the ValueChart. Must be a number.
- 'height': The height of the area in which to render the ValueChart. Must be a number.
- 'displayScoreFunctions': Toggle for score function plots. Must be a boolean.
- 'displayDomainValues': Toggle for domain value labels in the objective chart. Must be a boolean.
- 'displayScales': Toggle for the utility scale next to the summary chart. Must be a boolean.
- 'displayTotalScores': Toggle for the total score labels in the summary chart. Must be a boolean. 
- 'displayScoreFunctionValueLabels': Toggle for the score labels next to points/bars in the score function plots. Must be a boolean.
- 'weightResizeType': The type of objective weight resizing that is accomplished by dragging label dividers. Must be one of the strings: 'neighbor' or 'siblings', or 'none'. 'neighbor' sets dragging label dividers to change the weights of only objectives adjacent to the divider. 'siblings' sets dragging label dividers to change the weights of all the objectives at that level with the same parent (i.e. siblings). 'none' disables dragging to change objective weights.
- 'reorderObjectives': Toggle for dragging to reorder objectives. True enables objectives to be reordered by clicking and dragging. Must be a boolean.
- 'sortAlternatives': Type of sorting for alternatives. Must be one of the strings: 'manual', 'objective', 'alphabet', 'reset', or 'none'. 'manual' sets alternative sorting to be accomplished manually by clicking and dragging alternatives. 'objective' sets alternative sorting to be by objective score, which is accomplished by clicking on the objective to sort by. Note that clicking on the root objective sorts by total score. 'reset' resets the alternative order to be the original order, and can be used to undo user driven changes to the ordering.'none' turns off alternative sorting. 
- 'pumpWeights': 
- 'setObjectiveColors': 

## Usage

## Method List