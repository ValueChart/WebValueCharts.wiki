

## Modules 

The architecture of the Web ValueCharts (WVC) client application is based on modules. Modules are made up of Angular components and directives and services, although only the components and directives are registered in the module declaration file. Modules can be arranged in a hierarchy where high-level modules import low-level modules to accomplish specific tasks. A module should accomplish a single goal and should only include files that contribute to this goal. WVC' client is organized into three modules: the App module, the Create module, and the Utilities module. 

### The App Module

The App module is WVC' top level module. The goal of the App module is to implement the WVC client application, which is why it is named the App (short for application) module. The App module implements all client-side routing, except for ValueChart creation routes, using the main application router defined in "app.routes.ts". This means that the App module manages URLs for most of the client application. It is also the App module that is bootstrapped (initially started) when the client application is delivered to a user's browser. The App module imports the both the Create and Utilities modules and delegates implementing some parts of the application to them (notably ValueChart creation).The following is a mapping of functionality provided by the App module to the implementing classes:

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

	Routing Utilities							Service Class

	authentication guard for client routes	- AuthGuardService
	joining ValueCharts using referral links- JoinGuardService
 
	HTTP Services								Service Class
	
	Create/Modify/Delete ValueCharts		- ValueChartHttpService
	Create/Modify/Delete users				- UserHttpService
	Login/logout users						- UserHttpService
	Host ValueCharts						- HostService
	Submit Preferences to ValueCharts		- HostService

### The Create Module

The Create module is responsible for ValueChart creation using what is called the creation workflow. The creation workflow is a series of stages that a user must go through to create a new ValueChart. The Create module uses a router to map these stages to URLs, allowing specific stages to be accessed by navigating to the corresponding route. The stages of ValueChart creation implemented by the Create module are as follows:

1. Basic Info - The user enters basic info for the ValueChart: Name, password, etc.
2. Objectives - The user creates the objective hierarchy that will be used to evaluate the ValueChart's alternatives.
3. Alternatives - The user creates the ValueChart's Alternatives. These are options for the decision problem the ValueChart represents.
4. ScoreFunctions - The user defines a ScoreFunction for each Primitive Objective in the ValueChart. Score Functions assign scores to each element in a Primitive Objectives' domain. 
5. Weights - The user assigns a weight to each Primitive Objective in the ValueChart. Weights indicate relative importance of the objective.

Each of the stages above has a component class associated with it. These components are embedded in a parent component that provides a UI overlay for the creation workflow. Note that the Create module's implementation is simpler than the App modules because it accomplishes a smaller goal; the App module is responsible for the entire application, while Create is only responsible for ValueChart creation. The following is a mapping of functionality provided by the Create module to the implementing classes:

	Application Functionality					Component Class

	creation workflow parent (UI overlay)	- CreateValueChartComponent
	basic info creation stage				- CreateBasicInfoComponent
	Objectives creation stage				- CreateObjectivesComponent
	Alternatives creation stage				- CreateAlternativesComponent
	ScoreFunctions creation stage			- CreateScoreFunctionsComponent
	Weight assignment stage 				- CreateWeightsComponent
	
	Utility Services							Service Class

	order creation stages properly 			- CreationStepsService
	update modified ValueCharts 			- UpdateObjectiveReferencesService

### The Utilities Module

Angular 2 does not allow the same Component or Directive class to be declared and used by more than one module. The best solution this restriction is to make a shared module that exports the shared classes. The Utilities module such a module, and it contains Angular components, Angular directives, and other utility classes that are shared between the App and Create components. Note that the above restriction does not apply to service classes; many services in the App module are shared between it and the Create module and without being moved to Utilities. The Utilities module is somewhat eclectic in its content because its only goal is to expose shared classes to other modules.  

## Client-side Routing

### Main Router

### Creation Router


## ValueChartDirective

### Data Services

### Change Detection

### Renderers

### Interactions

