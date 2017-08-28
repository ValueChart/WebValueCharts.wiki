
## Overview of Architecture

The general framework of the WVC client is straightforward. It is composed of Components, Services, which are either data containers or utilities, and Directives.

### Components

Component classes are used to implement the application's UI. Most component classes implement a single page, although some components do implement smaller UI elements. A good example of this type of component is the ExportValueChartComponent. Each Component has a template, which provides the HTML to make up their UI element, and an integral controller to handle all user interactions with the UI element. The controller is actually the body of the component class, while the template is HTML snippet or file to which the component is linked. Components form the **View** and **Contoller** roles of the application simultaneously. 

### Services

There are two important types of services used by the application. These are data services, and utility services.  

#### Data Services

Important application data is stored by the client in singleton classes called data services. Components can access these classes to retrieve or alter important application state as required. These scope of these services depends upon where they are declared in the application making it possible for them to be global or local state containers depending on what is required. There are two main global data services: ```CurrentUserDataService```, which stores and exposes information about the current application user; and ```ValueChartService```, which stores and exposes information about the current ValueChart. There are several local services of importance:
- ```ValueChartViewer```: stores and exposes the ValueChart that is displayed by the ```ValueChartViewer```, the list of users to display in the ```ValueChartViewer```, and the user's role with respect to the current ValueChart.
- ```CreationStepsService```: stores and exposes state information and several utility methods to the create workflow components.

#### Utility Services

Other services are used to provide utilities to the entire application. These services are referred to as utility services. Please note that this does not imply that they have the .utility suffix. Like data services, the scope of utility services depends on where they are declared. A good example of a utility service is ValueChartHttp, which provides HTTP methods for interacting with ValueChart resources on the server. The main purpose of utility services is to promote code reuse.   

### Directives

Directives are classes used to to generate UI elements programmatically. The only directives used by WVC are ValueChartDirective and ScoreFunctionDirective. ValueChartDirective creates the ValueChart visualization, and ScoreFunctionDirective creates score function plots. See below for more information about ValueChartDirective and how it works.


## Modules 

The architecture of the Web ValueCharts (WVC) client application is based on modules. Modules are groupings of components, directives and services, although only components and directives are actually registered in a module's declaration file. Modules can be arranged in a hierarchy where high-level modules import low-level modules to accomplish specific tasks. A module should accomplish a single goal and should only include files that contribute to this goal. WVC' client is organized into three modules: the ```app``` module, the ```ValueChartVis``` module. 

### The ```app``` Module

The ```app``` module is WVC' top level module. Its purpose module is to implement the WVC client application, which is why it is named the ```app``` (short for application) module. The ```app``` module implements all client-side routing using the application router defined in "app.routes.ts". This means that the ```app``` module manages URLs for most of the client application. It is also the ```app``` module that is bootstrapped (initially started) when the client application is delivered to a user's browser. It imports the both the ValueChartVis module, which implements the actual ValueChart and Group ValueChart visualizations. The following is a mapping of functionality provided by the App module to the implementing classes:

	Application Functionality					Component Class

	application-wide navigation bar			             - RootComponent
	registration/login page 				     - RegisterComponent
	home page					             - HomeComponent
	my ValueCharts page					     - MyValueChartsComponent
	my account page						     - AccountComponent
	ValueChart viewing page					     - ValueChartViewerComponent
	export ValueChart button				     - ExportValueChartComponent
    ValueChart View Configuration                                - ViewOptionsComponent
    ValuChart Interaction Configuration                          - InteractionOptionsComponent
    ValueChart detail box                                        - DetailBoxComponent
	score function plot page				     - ScoreFunctionViewerComponent

	Application Data Containers					Service Class
	
	application level user					     - CurrentUserService
	current ValueChart					     - ValueChartService
    valuechart shown by the ValueChartViewer,                    - ValueChartViewerService
    role of the current user, list of users to display            

	Routing Utilities					        Service Class

	authentication guard for client routes	                     - AuthGuard
	joining ValueCharts using referral links                     - JoinGuard
    preventing users from accidental navigation                  - CreationGuard
    in the Create workflow.        
    preventing users from accidental navigation                  - UserGuard
    in the ValueChartViewer.        

	HTTP Services							Service Class
	
	Create/Modify/Delete ValueCharts		             - ValueChartHttp
	Create/Modify/Delete users				     - UserHttp
	Login/logout users					     - UserHttp
	Host ValueCharts					     - HostService
	Submit Preferences to ValueCharts		             - HostService

#### ValueChart Creation

The ```app``` module is also responsible for ValueChart creation using what is called the creation/create workflow. The creation workflow is a series of stages that a user must go through to create a new ValueChart. The ```app``` module uses a router to map these stages to URLs, allowing specific stages to be accessed by navigating to the corresponding route. The stages of ValueChart creation implemented by the are as follows:

1. Basic Info - The user enters basic info for the ValueChart: Name, password, etc.
2. Objectives - The user creates the objective hierarchy that will be used to evaluate the ValueChart's alternatives.
3. Alternatives - The user creates the ValueChart's Alternatives. These are options for the decision problem the ValueChart represents.
4. ScoreFunctions - The user defines a ScoreFunction for each Primitive Objective in the ValueChart. Score Functions assign scores to each element in a Primitive Objectives' domain. 
5. Weights - The user assigns a weight to each Primitive Objective in the ValueChart. Weights indicate relative importance of the objective.

Each of the stages above has a component class associated with it. These components are embedded in a parent component that provides a UI overlay for the creation workflow. The following is a mapping of functionality provided by the creation workflow to the implementing classes:

	Application Functionality					Component Class

	creation workflow parent (UI overlay)	                - CreateValueChartComponent
	basic info creation stage				- CreateBasicInfoComponent
	Objectives creation stage				- CreateObjectivesComponent
	Alternatives creation stage				- CreateAlternativesComponent
	ScoreFunctions creation stage			        - CreateScoreFunctionsComponent
	Weight assignment stage 				- CreateWeightsComponent
	
	Utility Services						Service Class

	order creation stages properly 			        - CreationStepsService
	update modified ValueCharts 			        - UpdateObjectiveReferencesService


### The ```ValueChartVis``` Module

The ```ValueChartVis``` module implements the actual ValueChart and Group ValueChart visualizations. The ```ValueChartDirective``` is responsible for displaying both visualizations and can be embedded directly in HTML like any other Angular directive. It uses a set of Renderer classes to render the different areas of the visualizations, and a set of Interaction classes to make the visualization interactive. The ```ChangeDetectionService``` is used to detect changes to the ```ValueChartDirective's``` inputs; the visualizations are re-rendered when changes are found. See the [Renderer Pipeline](https://github.com/ValueChart/WebValueCharts/wiki/Renderer-Pipeline) for more details on how rendering works.

The ```ValueChartVis``` module also implements a standalone visualization for ScoreFunctions using the ```ScoreFunctionDirective```.

The following is a mapping of functionality provided by the ```ValueChartVis``` module to the implementing classes:
 
        Visualizations                                                  Directive CLass

        ValueChart and Group ValueChart                          - ValueChartDirective
        Standalone ScoreFunction                                 - ScoreFunctionDirective

        Data Formatters
	
        ValueChart formatted for renderers		             - RendererDataUtility
	    ScoreFunction formatted for renderers	             - RendererScoreFunctionUtility

        Visualization Config Generators
        
        ValueChart visualization config                          - RendererConfigUtility
        score function plot config                               - RendererScoreFunctionUtility

	    Visualization Renderers						Renderer Class
	
	    ValueChart labels					     - LabelRenderer
	    ValueChart stacked bar chart			     - SummaryChartRenderer
	    ValueChart objective breakdown chart	             - ObjectiveChartRenderer
	    ScoreFunction plots					     - ScoreFunctionRenderer, DiscreteScoreFunctionRenderer, ContinuousScoreFunctionRenderer
	    ScoreFunction distribution chart		             - ScoreDistributionRenderer
	
	    Visualization Interactions					Interaction Class

	    modifying Objective weights				     - ResizeWeightsInteraction
	    sorting Alternatives				     - SortAlternativesInteraction
	    sort/reorder Objectives				     - ReorderObjectivesInteraction
	    set Objective colors				     - SetObjectiveColorsInteraction
	    expand ScoreFunctions into new windows		     - ExpandScoreFunctionInteraction
	
	    Visualization Utilities					Service Class
	
	    ValueChart change detection				     - ChangeDetectionService
	    ValueChart undo/redo 				     - ChartUndoRedoService
	    renderer utilities				             - RendererService
            render events (render started, render finished, etc) - RenderEventsService

## Client-side Routing

Navigation in WVC is URL driven, and a WVC' URL contains all the information required by the application to display the correct page to a user. This is possible because WVC charts uses a practice called deep linking. Deep linking is a strategy in which every page of a website is assigned a unique URL that is an extension of the root URL. URLs then become containers of application state; the current URL always identifies what page should be displayed. Assigning these URLs allows users to directly navigate to a website's various pages, and provides a convenient method for handling application-driven navigation. 

WVC achieves deep linking using Angular 2's routing module. The routing module allows routers, which are objects that map URLs to Angular Components, to be created. A "router-outlet" element can then be placed in a root component and the router will automatically inject the proper component into the outlet element depending on the current URL. Once an application has a main router, internal navigation can be accomplished using special "a" elements called router-links, or programmatically driven using instances of the global "Router" object. WVC has a single router provided by the ```app``` module.

### The Router

The router is defined in "app.routes.ts" and registered in the App module's declaration file, "app.module.ts". It provides mappings of components to URL routes for every page-level component in the App module, including those components in the create workflow. The router is where the guard services are registered to URLs to control how users may navigate around the application. 
