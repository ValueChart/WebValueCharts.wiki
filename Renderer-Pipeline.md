## Overview of the Renderer Pipeline

The renderer pipeline is the series of actions that happen when the ValueChart visualization is rendered. The ValueChart Visualization is encapsulated in the ```ValueChartVis``` module. Accordingly, the renderer pipeline is also encapsulated in the ValueChartVis module and does **not** interact directly with any classes ```app``` module. Indirect interactions with the ```app``` module can be achieved through the ```ValueChartDirective's``` output event emitters. 

A ValueChart visualization is created and displayed when an instance of the ```ValueChartDirective``` class is instantiated. The most common way to do this is to place the <ValueChart></ValueChart> HTML element (really an Angular template directive) in a Component's template file. The ValueChart visualization created by the ```ValueChartDirective``` will then be displayed when a user navigates to the component. Many classes are involved in creating and displaying the visualization. The ValueChartDirective utilizes the Utility classes to process raw ValueChart data and generate configurations for the Renderer classes, the Renderer classes to actually create and display the visualization, and the Interaction classes to implement interactions with the visualization. The process the ```ValueChartDirective``` uses to control all theses classes is the Renderer Pipeline.

### Rendering via the Renderer Pipeline

Rendering refers to creating, styling, and positioning the SVG elements that make up a ValueChart visualization. A ValueChart must be rendered when it is created for the first time, when a user's preferences change, or when so-called [structural changes](https://github.com/ValueChart/WebValueCharts/wiki/Renderer-Pipeline#note-on-structural-changes) occur. 


The Renderer Pipeline has the basic form:

    The ValueChartDirective Determines that a Render is Required. The render is flagged as structural if the change
    that prompted it was structural.
                                                       |
                                                       V
    Basic Information Such as the Visualization bounds (height and width), ValueChart, usersToDisplay (see below)
    Visualization View Options, Visualization Interaction Options, and Visualization base SVG element is compiled
    into a RendererUpdate object.
                                                       |
                                                       V
    The RendererDataUtility processes the RendererUpdate object, transforming the ValueChart and usersToDisplay
    into formats (rowData, labelData, scoreFunctionData, etc) suitable for use with d3. The formatted data is attached
    to the RendererUpdate object.
                                                       |
                                                       V
    The RendererConfigUtility generates a separate RendererConfig object for each of the three main renderer classes:
    ObjectiveChartRenderer, SummaryChartRenderer, and LabelRenderer. These RendererConfig objects determine the size
    and position of the Objective Chart, Summary Chart, and Label area. Adjustments to the location and size of these
    "pieces" of the ValueChart Visualization should be done here. The RendererConfigs are each attached to a copy of 
    the RendererUpdate object to produce three RendererUpdate instances. 
                                                       |
                                                       V
    Each RendererUpdate object is sent to the corresponding Renderer class. Each Renderer class is designed to
    determine on its own all the required actions to render its aspect of the visualization.   
                                                       |
                                                       V
    The Renderer classes attach the RendererUpdate objects to the Interaction classes. This insures that the updated
    ValueChart/usersToDisplay/visualization dimensions are available to the user interactions.


### Implementation Details

The Renderer Pipeline is implemented using RxJS Subjects. RxJS Subjects provide a simple mechanism for emitting events,  passing those events through ```map``` functions, and registering observers functions to be called with the post-map events. The ```ValueChartDirective``` contains three Subjects: one for emitting ```RendererUpdates```, one for emitting updated View Configurations, and one for emitting update Interaction Configurations. The Renderer classes subscribe to these subjects in order to receive events that prompt new renders and update their view/interaction options. ```RendererDataUtility``` and ```RendererConfigUtility``` produce the renderer-formatted data and config objects for the Renderers via the RxJS ```map``` function. The configuration subjects are straightforward while the ```RendererUpdate``` subject is not. 

A fundamental implementation detail of RxJS subjects is that every observer receives its own copy of the emitted event. This is called multi-casting. Multi-casting is useful in functional style programming where the goal is avoid side effects. However, using the ```RendererDataUtility``` to to generate rowData and labelData is expensive. To prevent generating this data many times, attach the ```RendererDataUtility``` ```map``` functions to the ```RendererUpdates``` subject and then subscribe to it with another, intermediary subject. This intermediary subject then has ```RendererConfigUtility``` ```maps``` attached to it. It is also the subject that the Renderer classes subscribe to. This design pattern is called single-casting and insures that the ```RendererDataUtility``` ```map``` is only called once while the ```RendererConfigUtility``` ```map``` is called separately for each Renderer class.


### Asides

#### Note on Structural Changes
A structural change is one that requires creating or destroying SVG elements for the visualization to render correctly. The following is an incomplete list of structural changes:

- A user is added to the list of users to display;
- A user is removed from the list of users to display;
- An alternative is removed from or added to a ValueChart;
- An objective is removed from or added to a ValueChart;
- An objective's type is changed or its domain is modified.
- The order of objectives is changed;

#### Note on usersToDisplay v.s. valueChart.users

In order to implement hiding/showing a subset of the users in a ValueChart, the list of users that are displayed in a ValueChart's visualization is **not** the same as the list of users in the ValueChart unless the ValueChart is individual (i.e. it is only allowed to have one user). Care must be taken to insure that usersToDisplay and valueChart.users do not share the same memory reference.
