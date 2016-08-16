## Description

The ScoreFunctionRenderer class is the base class for DiscreteScoreFuntionRenderer, and ContinuousScoreFunctionRenderer, and it contains the logic for creating and rendering the axis, labels, and base containers of a ScoreFunction. In short, provides functionality for creating and rendering parts of score function plots that are common to both discrete and continuous plots. It is an abstract class and should NOT be instantiated or used directly for any reason. 

This class is used by the labelRenderer (thus the ValueChartDirective) to render score function plots inside of the ValueChart labels. It is also used by the ValueChart creation workflow to help users visually define their objective score functions. Finally, it is used by the ScoreFunctionViewerComponent to create "expanded" score function plots. Unlike the other renderer classes, ScoreFunctionRenderer has been decoupled as much as possible from other services/classes in order to facilitate its uses outside of the directive's "environment". 

The decoupling of the ScoreFunctionRenderer class from other classes and services should be maintained as much as possible in future development of the project. Any service or class that it depends on should be available outside of the ValueChartDirective's service structure.


## Usage

The ScoreFunctionRenderer class should never be directly used. It subclasses ContinuousScoreFunctionRenderer, and DiscreteScoreFunctionRenderer should be used instead. However, it does provide methods that start construction and rendering of a score function plot.


### Creation Methods 

**createScoreFunction** is the main construction method in the ScoreFunctionRenderer class. It creates the base containers and elements required for a score function plot, which are the same for every kind of score function plot, and then calls the **createPlot** method. **createScoreFunction** should NOT be overwritten by subclasses of ScoreFunctionRenderer; instead **createPlot** should be used to implement whatever additional creation logic is required. This is strategy that both DiscreteScoreFunctionRenderer and ContinuousScoreFunctionRenderer use to create their specific plot elements.

The ScoreFunctionRenderer class does NOT currently support adding/removing structural elements from an existing score function. Its creation methods do NOT double as update methods for the SVG element structure unlike other renderer classes.  This means that changes to objective domains cannot be handled well by the class. Refactoring DiscreteScoreFunctionRenderer to support updates to the SVG element structure similar to ObjectiveChartRenderer and SummaryChartRenderer is an important area of future work. 


### Rendering Methods

The **renderScoreFunction** method renders the basic structure of score function plot. It calls **renderPlot**, which is overwritten by subclasses of ScoreFunctionRenderer to add rendering logic for whatever specific score function plot elements those subclasses create. Note that this is exactly the same way that subclasses extend the creation functionality of the this class. **renderPlot** should NOT be called manually because it will not position the base containers and elements required for a score function plot. Always use **renderScoreFunction** to render score function plots. 

Also unlike other renderer classes, **renderScoreFunction** acts as the data update method for score function plot elements. However, it does not actually update the data behind the elements. This is not required. The ScoreFunction objects that are used as the data behind the score function plot are references and therefore do not need to be updated.

### Toggles

ScoreFunctionRenderer has not toggles that it directly implements. It has the abstract method **toggleValueLabels** which must be implemented by any of its subclasses. 


## Methods

See inline comments for methods and method descriptions.