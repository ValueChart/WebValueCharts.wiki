## Description

The ScoreFunctionRenderer class is the base class for DiscreteScoreFuntionRenderer, and ContinuousScoreFunctionRenderer. It contains the logic for creating and rendering the axis, labels, and base containers of a ScoreFunction. It is an abstract class and should NOT be instantiated or used directly for any reason. 

This class has is used by the labelRenderer and thus the ValueChartDirective, to render score function plots inside of the ValueChart labels. It is also used by the ValueChart creation workflow to help users visually define their objective score functions. Finally, it is used by the ScoreFunctionViewerComponent. Unlike the other renderer classes, ScoreFunctionRenderer has been decoupled as much as possible from the services associated with the ValueChartDirective in order to facilitate usage outside of the directive's "environment". 

The decoupling of the ScoreFunctionRenderer class from other classes and services should be maintained as much as possible in future development of the project. Any service or class that it depends on should be available outside of the ValueChartDirective's service structure.

## Usage

The ScoreFunctionRenderer class should never be directly used. It subclasses ContinuousScoreFunctionRenderer, and DiscreteScoreFunctionRenderer should be used instead. 

