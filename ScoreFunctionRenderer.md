## Description

The ScoreFunctionRenderer class is the base class for DiscreteScoreFuntionRenderer, and ContinuousScoreFunctionRenderer, and it contains the logic for creating and rendering the axis, labels, and base containers of a ScoreFunction. In short, provides functionality for creating and rendering parts of score function plots that are common to both discrete and continuous plots. It is an abstract class and should NOT be instantiated or used directly for any reason. 

This class is used by the labelRenderer (thus the ValueChartDirective) to render score function plots inside of the ValueChart labels. It is also used by the ValueChart creation workflow to help users visually define their objective score functions. Finally, it is used by the ScoreFunctionViewerComponent to create "expanded" score function plots. Unlike the other renderer classes, ScoreFunctionRenderer has been decoupled as much as possible from other services/classes in order to facilitate its uses outside of the directive's "environment". 

The decoupling of the ScoreFunctionRenderer class from other classes and services should be maintained as much as possible in future development of the project. Any service or class that it depends on should be available outside of the ValueChartDirective's service structure.

## Usage

The ScoreFunctionRenderer class should never be directly used. It subclasses ContinuousScoreFunctionRenderer, and DiscreteScoreFunctionRenderer should be used instead. However, it does provide methods that start construction and rendering of a score function plot.


### Creation Methods 

**createScoreFunction** is the main construction method in the ScoreFunctionRenderer class. It creates the base containers and elements required for a score function plot, which are the same for every kind of score function plot, and then calls the **createPlot** method. createScoreFunction should NOT be overwritten by subclasses of ScoreFunctionRenderer; instead **createPlot** should be used to implement whatever additional creation logic is required. 