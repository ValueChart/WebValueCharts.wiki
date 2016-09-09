

## Modules 

The architecture of the Web ValueCharts (WVC) client application is based on modules. Modules are made up of Angular components and directives and services, although only the components and directives are registered in the module declaration file. Modules can be arranged in a hierarchy where high-level modules import low-level modules to accomplish specific tasks. A module should accomplish a single goal and should only include files that contribute to this goal. WVC' client is organized into three modules: the App module, the Create module, and the Utilities module. 

### The App Module

The App module is WVC' top level module. The goal of the App module is to implement the WVC client application, which is why it is named the App (short for application) module. The App module implements all client-side routing, except for ValueChart creation routes, using the main application router defined in "app.routes.ts". This means that the App module manages URLs for most of the client application. It is also the App module that is bootstrapped (initially started) when the client application is delivered to a user's browser. 

The following is a mapping of functionality provided by the app module to the implementing classes:

	Application Functionality					Component Class

	application-wide navigation bar			- RootComponent
	registration/login page 				- RegisterComponent
	home page								- HomeComponent
	my ValueCharts page						- MyValueChartsComponent
	my account page							- AccountComponent
	ValueChart viewing page					- ValueChartViewerComponent
	ValueChart Visualization				- ValueChartDirective, and various renderers, interactions, services (see below)
	export ValueChart button				- ExportValueChartComponent
	score function plot page				- ScoreFunctionViewerComponent

	Application Data Containers					Service Class
	
	application level user					- CurrentUserService
	current ValueChart						- ValueChartService
	ValueChart formatted for renderers		- RendererDataService
	ScoreFunction formatted for renderers	- ScoreFunctionViewerService

	Visualization Renderers						Renderer Class
	
	ValueChart labels						- LabelRenderer
	ValueChart stacked bar chart			- SummaryChartRenderer
	ValueChart objective breakdown chart	- ObjectiveChartRenderer
	ScoreFunction plots						- ScoreFunctionRenderer, DiscreteScoreFunctionRenderer, ContinuousScoreFunctionRenderer
	ScoreFunction distribution chart		- ScoreDistributionRenderer
	
	Visualization Interactions					Interaction Class

	modifying Objective weights				- ResizeWeightsInteraction
	sorting Alternatives					- SortAlternativesInteraction
	sort/reorder Objectives					- ReorderObjectivesInteraction
	set Objective colors					- SetObjectiveColorsInteraction
	expand ScoreFunctions					- ExpandScoreFunctionInteraction
	
	Visualization Utilities						Service Class
	
	ValueChart change detection				- ChangeDetectionService
	ValueChart undo/redo 					- ChartUndoRedoService
	renderer utilities						- RendererConfigService

	Routing Utilities						Service Class

	authentication guard for client routes	- AuthGuardService
	joining ValueCharts using referral links- JoinGuardService
 

### The Create Module

### The Utilities Module


## Client-side Routing

### Main Router

### Creation Router


## ValueChartDirective

### Data Services

### Change Detection

### Renderers

### Interactions

