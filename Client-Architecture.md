
## Overview of Architecture

The general framework of the WVC client is straightforward. It is composed of Components, Services, which are either data containers or utilities, and Directives.

### Components

Component classes are used to implement the application's UI. Most component classes implement a single page, although some components do implement smaller UI elements. A good example of this type of component is the ExportValueChartComponent. Each Component has a template, which provides the HTML to make up their UI element, and an integral controller to handle all user interactions with the UI element. The controller is actually the body of the component class, while the template is HTML snippet or file to which the component is linked. Components form the **View** and **Contoller** roles of the application simultaneously. 

### Services

There are two important types of services used by the application. These are data services, and utility services.  

#### Data Services

Important application data is stored by the client in singleton classes called data services. Components can access these classes to retrieve or alter important application state as required. These scope of these services depends upon where they are declared in the application making it possible for them to be global or local state containers depending on what is required. There are two main global data services: CurrentUserDataService, which stores and exposes information about the current application user; and ValueChartService, which stores and exposes information about the current ValueChart. A very important local data service is the RendererDataService, which formats and stores ValueChart data for renderer classes. 

#### Utility Services

Other services are used to provide utilities to the entire application. These services are referred to as utility services. Like data services, the scope of utility services depends on where they are declared. A good example of a utility service is ValueChartHttpService, which provides HTTP methods for interacting with ValueChart resources on the server. The main purpose of utility services is to promote code reuse.   

### Directives

Directives are classes used to to generate UI elements programmatically. The only directives used by WVC are ValueChartDirective and ScoreFunctionDirective. ValueChartDirective creates the ValueChart visualization, and ScoreFunctionDirective creates score function plots. See below for more information about ValueChartDirective and how it works.


## Modules 

The architecture of the Web ValueCharts (WVC) client application is based on modules. Modules are groupings of components, directives and services, although only components and directives are actually registered in a module's declaration file. Modules can be arranged in a hierarchy where high-level modules import low-level modules to accomplish specific tasks. A module should accomplish a single goal and should only include files that contribute to this goal. WVC' client is organized into three modules: the App module, the Create module, and the Utilities module. 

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

Navigation in WVC is URL driven, and a WVC' URL contains all the information required by the application to display the correct page to a user. This is possible because WVC charts uses a practice called deep linking. Deep linking is a strategy in which every page of a website is assigned a unique URL that is an extension of the root URL. URLs then become containers of application state; the current URL always identifies what page should be displayed. Assigning these URLs allows users to directly navigate to a website's various pages, and provides a convenient method for handling application-driven navigation. 

WVC achieves deep linking using Angular 2's routing module. The routing module allows routers, which are objects that map URLs to Angular Components, to be created. A "router-outlet" element can then be placed in a root component and the router will automatically inject the proper component into the outlet element depending on the current URL. Once an application has a main router, internal navigation can be accomplished using special "a" elements called router-links, or programmatically driven using instances of the global "Router" object. WVC has two different routers: the main router, and the creation router.

### Main Router

The Main router is actually the App module's router. It is defined in "app.routes.ts" and registered in the App module's declaration file, "app.module.ts". It provides mappings of components to URL routes for every page-level component in the App module. It does not provide mappings for any components in the Create module. The Main router is where the authentication guard is registered to every URL except that of the RegisterComponent. 

### Creation Router

The Create router is the router for the Create module. It is a component specific router rather than an application router, meaning that its main purpose is to define a route for a single component and then additional routes for children of that component. It is not intended to manage routes for an entire application; it only manages routes for a single component. With this in mind, the Create router is used to assign a route to the CreateValueChartComponent and sub-routes to each creation step component. The "router-outlet" element for the Create router is in the template for CreateValueChartComponent. This is what allows the CreateValueChartComponent to display the correct creation step component depending on the current URL. The Create router is defined in "create.routes.ts", and registered to the Create module in "Create.module.ts".


## ValueChartDirective

### Change Detection

### Renderers

### Interactions

