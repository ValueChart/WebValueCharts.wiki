# ValueChartDirective

## Description

The ValueChartDirective class is an angular directive that encapsulates all of the logic required to create and display a ValueChart in a HTML document.

It uses the LabelRenderer, SummaryChartRenderer, ObjectiveChartRenderer, ScoreFunctionRenderer, ContinuousScoreFunctionRenderer, and DiscreteScoreFunctionRenderer classes to create, position and style the SVG elements that compose a ValueChart. Settings for these renderers are stored by the ValueChartDirective in an instance of the RenderConfigService class.

It has change detection for its inputs (which supported by the ChangeDetectionService class), and handling, and undo-redo functionality is provided via an instance of the ChartUndoRedoService class. 

The classes SetColorsInteraction, ResizeWeightsInteraction, SortAlternativesInteraction, ReorderObjectivesInteraction, and ExpandScoreFunctionInteraction are used by ValueChartDirective to provide functionality for user interactions with a ValueChart. 

The ValueChartDirective uses instances of the ValueChartService and ValueChartViewerService classes to expose its input data to all of the classes above when needed. 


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


## Method List

#### constructor(): void

Parameters: None

Returns: void

Description: Used for Angular's dependency injection ONLY. It should not be used to do any initialization of the class. Any initialization that needs to be done should be placed in the ngOnInit method. This constructor should NOT be called manually. Angular will automatically handle the construction of this directive when it is used.

#### ngOnInit(): void

Parameters: None

Returns: void

Description: Initializes the ValueChartDirective. ngOnInit is called by Angular AFTER the first change detection cycle (i.e. ngDoCheck is called once) and after the input variables are initialized. ngOnInit is only called ONCE by Angular. This function is thus used for one-time initialized only. Calling ngOnInit should be left to Angular. Do not call it manually.

#### calculateDefaultComponentSize(): void

Parameters: None

Returns: void

Description: Calculates the default size of ValueChart components (labels, summary chart, objective chart) depending on the input width and height of the ValueChart.
 
#### configureChartData(): void

Parameters: None

Returns: void

Description: Configures ValueChartViewerService and RenderConfigService using the directive's input data. This must be done before constructing and/or rendering a ValueChart for the first time as these services are what provide data to the renderer classes.

#### createValueChart(): void

Parameters: None

Returns: void

Description: Creates the ValueChart for the first time. It creates the SVG element that will contain the ValueChart, and then uses the renderer classes to create and render each component of the ValueChart.

#### createLabels(): void

Parameters: None

Returns: void

Description: Creates and renders the labels using the LabelRenderer. This is used more frequently than the other component create + render calls so it is encapsulated in its own method. 

#### initChangeDetection(): void

Returns: void

Parameters: None

Description: Initializes change detection for the directive using ChangeDetectionService. 

#### ngDoCheck(): void

Parameters: None

Returns: void

Description: Detects and handles any changes to the directive's inputs (data, and view + interactions). This method is called by Angular whenever it detects that a change to this directive's inputs MAY have occurred. The method body is an implementation of change detection for the directive's various inputs. We are implementing our own change detection because Angular's change detection (provided by the ngOnChanges method) is by reference. Note that when a a class implements DoCheck, ngOnChanges is never called, even if the class also implements OnChanges. This means that changes must be both detected, and handled in ngDoCheck.

#### detectDataModelChanges(): void

Parameters: None

Returns: void

Description: Check for and handle changes to the ValueChart input to the directive.

#### detectDataOrderChanges(): void

Parameters: None

Returns: void

Description: Check for and handle changes to the Alternative and Objective orderings.

#### detectViewConfigChanges(): void

Parameters: None

Returns: void

Description: Check for and handle changes to the ValueChart's orientation, size, and display options.

#### detectInteractionConfigChanges(): void

Parameters: None

Returns: void

Description: Check for and handle changes to the interaction options.

#### updateValueChart(): void

Parameters: None

Returns: void

Description: Update the entire ValueChart. This method should be used when the ValueChart input the directive changes to a different reference. Re-renders the ValueChart.

#### updateUsers(): void

Parameters: None

Returns: void

Description: Update the ValueChart's user columns in response to a new user, or a deleted user. Re-renders the ValueChart.

#### updateUserPreferenceColumns(): void

Parameters: None

Returns: void

Description: Create and delete user preference columns in response to new or deleted users. Does NOT re-render the ValueChart.

#### updateObjectiveOrder(): void

Parameters: None

Returns: void

Description: Update ValueChart's objective order. Does NOT re-render the ValueChart.

#### updateAlternativeOrder(): void

Parameters: None

Returns: void

Description: Update the ValueChart's alternative order. Does NOT re-render the ValueChart.

#### updateViewOrientation(): void

Parameters: None

Returns: void

Description: Update the orientation of the ValueChart. Re-renders the ValueChart.

#### updateScoreFunctionDisplay(): void

Parameters: None

Returns: void

Description: Remove or display the ScoreFunction plots depending on the value of the displayScoreFunctions attribute.

#### updateValueChartDisplay(): void

Parameters: None

Returns: void

Description: Update the ValueChart's visual appearance. Does not do anything structural, like update objective/alternative ordering, add/delete new user columns, etc. It will update existing features like user column heights, objective widths, etc. This should be used as the last stage of handling change to update the visual appearance of the ValueChart by re-rendering its components.
