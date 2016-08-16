## Description

The DiscreteScoreFunctionRenderer class contains the logic for creating and rendering multiple users' DiscreteScoreFunctions for a single objective with a discrete (either categorical or interval) domain. The score functions are rendered as bar charts. Each user has one bar indicating score per domain element in the objective. 

DiscreteScoreFunctionRenderer extends ScoreFunctionRenderer and uses functionality from that class as a starting point. It adds methods for creating and rendering SVG elements specific to discrete score function plots. These elements include bars (for the bar charts), bar tops (filled rectangles used to implement dragging to change a user's score function), and score labels for the bars.


## Usage

The methods in this class should rarely be called manually. They are used to create and render elements of the discrete score function plot, rather than the entire plot itself. Instead, the **createScoreFunction** and **renderScoreFunction** methods DiscreteScoreFunctionRenderer inherits from ScoreFunctionRenderer should be used. These methods follow the familiar creation and rendering paradigm from the other renderer classes. 


### Creation Methods

The **createScoreFunction** method that DiscreteScoreFunctionRenderer inherits from ScoreFunctionRenderer creates the element structure of a discrete score function plot. It calls **createPlot**, which is overwritten by this class to add creation logic for discrete score function plot elements. This is how the DiscreteScoreFunctionRenderer class extends the creation functionality of its parent class. **createPlot** should NOT be called manually because it will not create the base containers and elements required for a score function plot. Always use **createScoreFunction**.

The DiscreteScoreFunctionRenderer class does NOT currently support adding/removing bars from an existing score function. Its creation methods do NOT double as update methods for the SVG element structure unlike other renderer classes. This means that changes to objective domains cannot be handled well by the class. Refactoring DiscreteScoreFunctionRenderer to support updates to the SVG element structure similar to ObjectiveChartRenderer and SummaryChartRenderer is an important area of future work. 


### Renderer Methods

The **renderScoreFunction** method that DiscreteScoreFunctionRenderer inherits from ScoreFunctionRenderer renders the element structure of a discrete score function plot. It calls **renderPlot**, which is overwritten by this class to add rendering logic for discrete score function plot elements. This is how the DiscreteScoreFunctionRenderer class extends the rendering functionality of its parent class. Note that this is exactly the same way that it extends the creation functionality of the parent class. **renderPlot** should NOT be called manually because it will not position the base containers and elements required for a score function plot. Always use **renderScoreFunction** to render the discrete score function plot. 

Also unlike other renderer classes, **renderScoreFunction** acts as the data update method for discrete score function plot elements. However, it does not actually update the data behind the elements. This is not required. The ScoreFunction objects that are used as the data behind the score function plot are references and therefore do not need to be updated.

## Methods

See inline comments for methods and method descriptions.