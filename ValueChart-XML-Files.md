Web ValueCharts (WVC) allows users to export their (Group) ValueCharts as XML files for offline storage. This is an important feature; it gives users control over their data and the ability to save ValueCharts outside of our web application. XML is a markup language with features that make it very suitable for storing and communicating information. A XML document is composed of nested tags in the same manner as a HTML document. HTML and XML are strongly related. The differences lie in their respective purposes: HTML is for _displaying_ data while XML is for _describing_ data. XML is also extensible and does not come with predefined tags. Instead, tags are defined as required. 

### Different ValueChart XML Representations

There are two different XML representations for a ValueChart:
- The ValueChart Plus XML format. This is deprecated and a holdover from an earlier implementation of the ValueChart visualization.
- The Web ValueCharts XML format. This is the up-to-date XML format used by WVC. A so-called XML ValueChart is almost always in this format. 

WVC is capable of parsing both formats. The `XmlLegacyValueChartParser` parses ValueChart Plus XML documents while the `XMLValueChartParser` parses WVC XML documents. An easy well to tell the difference between the two formats is by the version attribute of the `ValueCharts`. A WVC XML ValueChart will always have `attribute="2.0"`. This document will focus on the WVC XML format.


### WVC XML Format

The WVC XML Format replicates the structure of the ValueChart model classes as closely as possible. It consists of a single top level tag called `ValueCharts`. This tag always has three child tags: `Description`, `ChartStructure`, and `Users`. `Description is simply the ValueChart's description. `ChartStructure` contains all of the ValueChart's non-preferential information (eg. alternatives and objectives). 'Users' contains all of the ValueChart's preference information. The following is an annotated sample of an XML ValueChart that demonstrates all of the tags and attributes used in the format.

#### Sample ValueChart (Choosing a Graduate School)

    <?xml version="1.0" encoding="UTF-8"?>                                                                           // The XML declaration tag specifying the XML version and encoding.
    <ValueCharts name="Graduate School" creator="amishkin" version="2.0" type="group" password="cucsc">              // The base tag of the ValueChart; "version" should always be 2.0 for the WVC XMl format.
       <Description>Example ValueChart for  Choosing a Graduate School</Description>                                 // The ValueChart's description; should always be a direct child of "ValueCharts".
       <ChartStructure>                                                                                              // A tag holding all "structural" information about the ValueChart.
          <Objectives>                                                                                               // The parent tag for the objective hierarchy.
             <Objective name="Graduate School" type="abstract">                                                      // The root objective. A ValueChart should always have exactly one root objective.
                <Description>Example ValueChart for Choosing a Graduate School.</Description>                        // Description for the root objective. 
                <Objective name="Cost" type="primitive" color="#e3c000">                                             // A primitive objective.
                   <Description>Total cost of attending the university, tuition and living expenses.</Description>
                   <Domain type="continuous" unit="Thousands of CAD " min="0" max="80" />                            // The domain tag defines the objective's type. Continuous domain tags have no children.
                   <DefaultScoreFunction type="continuous">                                                          // Default score function for the objective. This shares the same format as user defined score functions.
                      <Score value="0.5" domain-element="0" />                                                       // A "score" tag defines one sample in the broken line interpolant. 
                      <Score value="0.5" domain-element="20" />                                                      //    "value" is the score assigned (y) to the domain-element (x)
                      <Score value="0.5" domain-element="40" />
                      <Score value="0.5" domain-element="60" />
                      <Score value="0.5" domain-element="80" />
                   </DefaultScoreFunction>
                </Objective>
                <Objective name="Location" type="primitive" color="#27ae60">
                   <Description>Location of the university.</Description> 
                   <Domain type="categorical" ordered="true">                                                        // The "domain" tag makes this objective discrete. Discrete domains must have category tags for children.
                      <Category>Toronto</Category>                                                                   // The "category" tag defines the elements of the objective's domain.
                      <Category>Vancouver</Category>
                   </Domain>
                </Objective>
             </Objective>
          </Objectives>
          <Alternatives>                                                                                             // The tag that holds the list of alternatives as children.
             <Alternative name="U of T">                                                                             // A single alternative. An alternative must have an "AlternativeValue" tag
                <AlternativeValue objective="Cost" value="36" />                                                     //    for each primitive objective in the ValueChart.
                <AlternativeValue objective="Location" value="Toronto" />                                            // "AlternativeValue" tags describe the Alternative's objective outcomes.
                <Description>The University of Toronto</Description>                                                 // A description for the Alternative.
             </Alternative>
             <Alternative name="SFU">
                <AlternativeValue objective="Location" value="Vancouver" />
                <AlternativeValue objective="Cost" value="10" />
                <Description>Simon Fraser University</Description>
             </Alternative>
          </Alternatives>
       </ChartStructure>
       <Users>                                                                                                       // The parent tag for the list of users. Contains all preference information.
          <User name="amishkin" color="#F3C300">                                                                     // A "user" tag defines a ValueChart user and encapsulates all their preferences.
             <Weights>                                                                                               // The parent tag for the list of weights.
                <Weight objective="Location" value="0.75" />                                                         //    There must be one weight for each Primitive Objective.
                <Weight objective="Cost" value="0.25" />                                                             //    The "value" attribute specifies the weight itself. 
             </Weights>
             <ScoreFunctions>                                                                                        // The parent tag for the list of score functions.
                <ScoreFunction objective="Location" type="discrete">                                                 // A user score function shares exactly the same form as a default score function.
                   <Score value="0.25" domain-element="Toronto" />
                   <Score value="0.75" domain-element="Vancouver" />
                </ScoreFunction>
                <ScoreFunction objective="Cost" type="continuous">
                   <Score value="1" domain-element="0" />
                   <Score value="0.75" domain-element="20" />
                   <Score value="0.5" domain-element="40" />
                   <Score value="0.2499999999999999" domain-element="60" />
                   <Score value="0" domain-element="80" />
                </ScoreFunction>
             </ScoreFunctions>
       </Users>
    </ValueCharts>

#### List of Tags and their Attributes:

- `<ValueCharts>`: corresponds to the [ValueChart](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#valuechart) class.
  - `name`: The name of the ValueChart.
  - `creator`: The username of the user that created the ValueChart. Should correspond to an actual user since this determines administration privileges.
  - `version`: The XML format version. Should always be "2.0" for WVC XML format.
  - `type`: specifies the type of the ValueChart: "group" or "individual". 
  - `password`: the password used to join the ValueChart.
- `<Description>`
  - No attributes. Not that the description tag must **always** be a direct child of the element it provides a description for.
- `<ChartStructure>`
  - No attributes.
- `<Objectives>`
  - No attributes.
- `<Objective>`: corresponds to the [Objective](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#objective-interface) interface.
  - `name`: the objective's name.
  - `type`: the objective type: "abstract" or "primitive". Only an abstract objective may have additional objectives as children. A primitive objective must have a domain tag as a direct child.
  - `color`: the objective's color. For primitive objectives only.
- `<Domain>`: corresponds to the [Domain](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#domain-interface) interface.
  - `type`: the type of the domain. Must be "continuous", "categorical", or "interval".
  - `ordered`: for categorical domains only; indicates whether or not the categories have an ordering.
  - `unit`: the unit attributed to domain elements. Only for continuous domains.
  - `min`: the minimum domain value. Only for continuous domains.
  - `max`: the maximum domain value. Only for discrete domains.
- `<Category>`
  - No attributes. A categorical domain must have at least one category tag as a direct child. Category tags define the elements of a categorical objective's domain.
- `<DefaultScoreFunction>`
  - Defines the default score function for an objective. See ScoreFunction, which is functionally the same.
- `<Alternatives>`
  - No tags. 
- `<Alternative>`: corresponds to the [Alternative](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#alternative) class.
  - `name`: the name of the alternative.
- `<AlternativeValue>`
  - `objective`: the objective associated with this AlternativeValue. Must match the name attribute of a primitive objective.
  - `value`: the value from the objective's domain that this realized by the alternative.
- `<Users>`
  - No attributes.
- `<User>`:: corresponds to the [User](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#user) class.
  - `name`: the user's username. Should match an application level username.
  - `color`: the color assigned to the user. This is used to color the user's bars in the ValueChart visualization.
- `<Weights>`: corresponds to the [WeightMap](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#weightmap) class.
  - No attributes. Should have exactly as many children tags as there are primitive objectives.
- `<Weight>`
  - `objective`: the objective this weight is for. Must match the name attribute of a primitive objective.
  - `value`: the weight assigned to the associated objective.
- `<ScoreFunctions>`: corresponds to the [ScoreFunctionMap](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#scorefunctionmap) class.
  - No attributes. Should have exactly as many children tags as there are primitive objectives.
- `<ScoreFunction>`: corresponds to the [ScoreFunction](https://github.com/ValueChart/WebValueCharts/wiki/Model-Classes#scorefunction-abstract) class.
  - `objective`: the objective this score function is for.
  - `type`: the type of the score function. Must be "discrete" if the associate objective has a categorical or interval domain; "continuous" otherwise.
- `<Score>`
  - `domain-element`: an element of the corresponding (to the score function that is) objective's domain.
  - `value`: the score assigned to the domain element.

 
