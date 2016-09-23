Web ValueCharts' (WVC) has a special subset of classes that are called the model classes. These classes are used to "model" ValueCharts' and their associated data in a flexible way that allows for the main functions of WVC to be accomplished easily. There is a significant amount of data in a ValueChart that must be represented by the model classes; every ValueChart has an arbitrary hierarchy of objectives, a domain for each primitive objective in the hierarchy, a set of decision alternatives, and one or more users, each with one weight and one score function per primitive objective. The objective hierarchy and the set of alternative are **structural** elements of a ValueChart, while the set of users encompass the **preference** elements of a ValueChart. The distinction between structural and preference classes is very important given WVC' functionality.

![Class Diagram for the Model Classes](http://www.cs.ubc.ca/~amishkin/ValueChart.png)
Class Diagram for the Model Classes.

### Structural Classes

ValueCharts represent decision problems and user preferences for those problems. The structural model classes are classes that represent the decision elements of a ValueChart, not the user preferences. They are called **structural** because they form basic pieces of the problem: decision options, or alternatives), and evaluation criteria, or objectives. It is important to notice that the decision elements of a ValueChart are independent of the preference elements, but not vice versa. A WVC' user must know the alternatives and objectives for a ValueChart before it is possible for them to define their preferences. The structural model classes are:

#### ValueChart

This class is the representation of all of a ValueChart's internal data. It uses the Alternative class to represent the decision options in a ValueChart, a hierarchical structure of of Objectives to represent criteria for the decision, and an array of Users to represent user preferences. The ValueChart class is actually both a structural and preference class because of this array of users. A ValueChart with one user is referred to as a "individual" ValueChart, while a ValueChart with multiple users is referred to as a "group" ValueChart. These ValueCharts sub-types are rendered differently by the ValueChartDirective, but data-wise differ only in the number of users. A ValueChart with no users is a called a ValueChart structure and is used when new users join a ValueChart and require ONLY its structural elements. The following is a description of each structural model class:

#### Alternative 

This class is the data representation of a decision option in a ValueChart. It uses an internal map object to associate decision consequences with PrimitiveObjectives in the ValueChart. Each instance of the Alternative class must be a complete mapping of a consequence to each PrimitiveObjective in the ValueChart to be valid, and each consequence must be within the domain of the corresponding PrimitiveObjective. It is best to think about Alternatives as points in the consequence space defined by the ValueChart's set of PrimitiveObjectives.


#### Objective (Interface)

An Objective is a criteria that is being used to evaluate a decision problem in a ValueChart. Objectives are either abstract, meaning they can be broken down into more objectives, or primitive, meaning that they cannot be further subdivided. This interface defines the common methods and fields that the AbstractObjective and PrimitiveObjective classes must have. It is used to define a mutual type that can be used for both classes. This is very useful because Abstract and Primitive objectives often are used in collections together without explicitly delineating between the two types. 

#### AbstractObjective

A abstract objective is a criteria used to evaluate alternatives in a decision that can be broken down into further criteria. This is why it is called abstract. Abstract objectives are a key component of a ValueChart. They are used to create the arbitrary hierarchy of objectives that users use to evaluate Alternatives in a ValueChart. Note that Abstract Objectives do not have domains because are composed of more Abstract and Primitive Objectives. They also do not have colors.

#### PrimitiveObjective

A PrimitiveObjective is a criteria used to evaluate Alternatives in a decision that cannot, or should not, be broken down into further criteria. This is why it is called primitive. PrimitiveObjectives are a key component of a ValueChart. They are assigned weights by users to rank their importance relative to other PrimitiveObjectives, and given user defined score functions (see ScoreFunction below), which assign scores to every element in the PrimitiveObjective's domain. A PrimitiveObjective's domain is the range of values that an Alternative may assign to that objective.

#### Domain (Interface)

This interface is used as common type for the three kinds of domains - continuous, categorical, and interval.

#### Continuous Domain

This class represents a continuous domain for a PrimitiveObjective. An continuous domain is a domain that is densely includes every value between a minimum and maximum value. For example, a continuous domain [0,10] is a domain that includes 0, 10 and all possible values between them. Continuous domains are assigned scores by the ContinuousScoreFunction.

#### Categorical Domain

This class represents a categorical domain for a PrimitiveObjective. A categorical domain is a domain where each element is separately specified (ex. Categorical domain Animals = {Snake, Horse, Dog}). This class is a wrapper around an array of strings used to store domain elements. The wrapper provides useful functionality for determine domain type, whether the domain is ordered, and adding/removing elements in a controlled way. Categorical domains are assigned scores by the DiscreteScoreFunction.

#### Interval Domain

This class represents an interval-based domain for a Primitive Objective. An interval domain is a domain where each element is specified by a rule that increments a initial value until a maximum value is reached. For example, the start value of 0, increment value of 10, and maximum value of 100 define an interval domain that can be represented as {0,10,20,30,40,50,60,70,80,90,100}. Interval domains are assigned scores by the DiscreteScoreFunction.

### Preference Classes

The purpose of WVC is to help elicit preferences from users. Preferences come in two main forms: weights, and score functions. Weights are mapped to decision objectives (PrimitiveObjectives) and represent how important the objectives are to the user. Score functions are also mapped to decision objectives, but they assign scores to each element in the objectives' domain, rather than to the objectives themselves. The main purpose of the preference classes in WVC is to cleanly represent these two forms of user preferences. The following is a list of preference model classes:

#### User

This class is used to represent a single user's decision preferences for a ValueChart. It uses an instance of the WeightMap class to store a user's weight assignments to PrimitiveObjective class instances, and it uses an instance of the ScoreFunctionMap class to store users ScoreFunctions. This class does NOT represent a user of the entire application; it ONLY represents a user in the context of a ValueChart. An instance of the user class encompasses all of that user's preference information for a ValueChart. When this is considered in the context of the ValueChart class (see above), it is clear that the model classes facilitate combining multiple users' preferences together to form Group ValueCharts.

#### WeightMap

This class is the representation of user assigned weights in a ValueChart. A Map object that associates PrimitiveObjective names with their assigned weights serves as the core of this class and the storage place of user weights. The class provides method that expand the functionality of the built-in Map class to provide weight normalization, consistent tracking of the weight total, and retrieving all objective weights in a specific order. This class should be used whenever information about user assigned waits needs to be recorded or represented. 

#### ScoreFunctionMap

This class is used to map a User's ScoreFunctions to their corresponding objectives. It is wrapper around the Map class that provides additional functionality for retrieving ScoreFunctions.

#### ScoreFunction (Abstract)

A ScoreFunction is essentially a map of user assigned scores to elements of a PrimitiveObjective's domain, and is the representation of a user's preferences over that objective's domain. This class is the base class for ContinuousScoreFunction and DiscreteScoreFunction. It provides the base implementation of a user defined score function that these subclasses inherit and use as the basis for their more complicated logic. This is class is abstract and should NOT be instantiated for any reason. 

#### DiscreteScoreFunction

This class extends ScoreFunction to implement score functions for objectives with discrete (interval and categorical) domains. The class is wrapper around a Map object that is used to map user scores to specific domain elements.

#### ContinuousScoreFunction

This class extends ScoreFunction to implement score functions for PrimitiveObjectives with continuous domains. These score functions take a value from their associated objective's domain and convert it into a score based the score assignments the user has given to specific elements. For instance, if a user sets a score for element x, and for element y = x + i, then the ContinuousScoreFunction can use an interpolation strategy to determine scores for domain elements between x and y. Currently, only a linear interpolation strategy has been defined. 