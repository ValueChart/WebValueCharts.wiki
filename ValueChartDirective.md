# ValueChartDirective

## Description

The ValueChartDirective class is an angular directive that encapsulates all of the logic required to create and display a ValueChart in a HTML document.

It uses the LabelRenderer, SummaryChartRenderer, ObjectiveChartRenderer, ScoreFunctionRenderer, ContinuousScoreFunctionRenderer, and DiscreteScoreFunctionRenderer classes to create, position and style the SVG elements that compose a ValueChart. Settings and configuration functions for these renderers are stored by the ValueChartDirective in an instance of the RenderConfigService class.

ValueChartDirective has change detection for its attributes (which is supported by the ChangeDetectionService class), and handling. Undo-redo functionality is provided via an instance of the ChartUndoRedoService class. 

The classes SetColorsInteraction, ResizeWeightsInteraction, SortAlternativesInteraction, ReorderObjectivesInteraction, and ExpandScoreFunctionInteraction are used by ValueChartDirective to provide implementations of user interactions with a ValueChart. 

The ValueChartDirective uses instances of the ValueChartService and ValueChartViewerService classes to expose its input data to all of the classes above when needed. It is an important development consideration that the data in these classes remain synchronized with the data input to the ValueChartDirective. This is the main goal of the ValueChartDirective's change detection and handling functions. 



The ValueChartDirective is the central hub of a ValueChart. While it contains no display functionality in itself, the ValueChartDirective is where all the renderers required to construct and display a ValueChart are instantiated and called. Similarly, it contains no functionality for user interactions with a ValueChart, but the ValueChart directive is responsible for managing all user interactions via the interaction classes. Finally, as the center of change detection and handling for a ValueChart, the ValueChartDirective fulfills the key role of recognizing changes to data, and modifying the ValueChart in response. Future development of ValueChartDirective should maintain this role as the central hub of a ValueChart, and always avoid adding implementations of ValueChart functionality to the directive itself.

## Usage

Similar to other Angular directives, the ValueChartDirective's selector, "ValueChart", is embedded as an element in an HTML document to create a ValueChart. As usual, the component that controls the template ValueChartDirective is embedded in must list the class in its directives providers. The element has the follow attributes, which are used as inputs to the directive.

### Directive Attributes

#### Data
- 'data': The data to be rendered. Must be an instance of the ValueChart class.

#### View Settings
- 'orientation': The orientation of the rendered ValueChart. Must be one of the strings "vertical" or "horizontal".
- 'width': The width of the area in which to render the ValueChart. Must be a number.
- 'height': The height of the area in which to render the ValueChart. Must be a number.
- 'displayScoreFunctions': Toggle for score function plots. Must be a boolean.
- 'displayDomainValues': Toggle for domain value labels in the objective chart. Must be a boolean.
- 'displayScales': Toggle for the utility scale next to the summary chart. Must be a boolean.
- 'displayTotalScores': Toggle for the total score labels in the summary chart. Must be a boolean. 
- 'displayScoreFunctionValueLabels': Toggle for the score labels next to points/bars in the score function plots. Must be a boolean.

#### Interaction Settings
- 'weightResizeType': The type of objective weight resizing that is accomplished by dragging label dividers. Must be one of the strings: 'neighbor' or 'siblings', or 'none'. 'neighbor' sets dragging label dividers to change the weights of only objectives adjacent to the divider. 'siblings' sets dragging label dividers to change the weights of all the objectives at that level with the same parent (i.e. siblings). 'none' disables dragging to change objective weights.
- 'reorderObjectives': Toggle for dragging to reorder objectives. True enables objectives to be reordered by clicking and dragging. Must be a boolean.
- 'sortAlternatives': Type of sorting for alternatives. Must be one of the strings: 'manual', 'objective', 'alphabet', 'reset', or 'none'. 'manual' sets alternative sorting to be accomplished manually by clicking and dragging alternatives. 'objective' sets alternative sorting to be by objective score, which is accomplished by clicking on the objective to sort by. Note that clicking on the root objective sorts by total score. 'reset' resets the alternative order to be the original order, and can be used to undo user driven changes to the ordering.'none' turns off alternative sorting. 
- 'pumpWeights': Toggle for the pump tool. Must be one of the strings: 'increase', 'decrease', or 'none'. 'increase' sets clicking on objectives to increase their weights, 'decrease' to 'decrease' their weights, and 'none' to do nothing.
- 'setObjectiveColors': Toggle clicking on objectives to open a color picker for changing their colors. Must be a boolean.


## Development
Adding new Attributes:

Adding new inputs to the ValueChartDirective can be done by creating additional attributes. This has mostly been used to add new view or interaction options to ValueCharts, but can be used for any kind of input. Note that the ValueChartDirective should NEVER change its own attribute values, or provide user driven functionality for changing them. Instead, the ValueChartViewer is currently being used to allow for user driven changes to the values of the attributes. This is to insure that the ValueChartDirective can be used with static settings if desired.

It is important that the built-in change detection be expanded to include new attributes when they are added to the ValueChartDirective. For simple attributes, this can be done by adding a field to changeDetectionService that contains the current value of the attribute for comparison to the value in ValueChartDirective. For more complicated attributes, this can be done using Angular's Differ classes. Expanding the change detection is necessary to insure that user driven changes in ValueChart attributes are correctly handled and not ignored.

## Method List

See inline comments for methods and method descriptions.