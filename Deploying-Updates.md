
The production copy of Web ValueCharts (WVC) is hosted on a server whose web address is [valuecharts.cs.ubc.ca] (http://valuecharts.cs.ubc.ca/). This instance of WVC is publicly accessible to anyone who visits it, and is the only way to access and use the application outside of obtaining the source code and locally hosting it. This means that [valuecharts.cs.ubc.ca] (http://valuecharts.cs.ubc.ca/) is the only non-development version of WVC publicly avaiable for use. It also means that it is very important the production instance is always working, bug free, and up to date. The two main concerns relating to keeping the production copy working is that releases are properly versioned, and that the server is properly updated.

## Versioning

### Semantic Versioning

WVC uses semantic versioning. Semantic versioning is a simple numbering system that allows for coherent tracking and management of software versions. All semantic version numbers are as follows: 

 **MAJOR.MINOR.PATCH**, 

where the MAJOR is the version number incremented to record versions that complete important development milestones, MINOR is the version number incremented to versions that add functionality to the application but do not complete a milestone, and PATCH is the number incremented to record versions that fix issues or bugs in the application.   

Please see this [page] (http://semver.org/) for more information about semantic versioning and much more rigorous definitions of version numbers.

### Creating new Versions

A new version of WVC should be created according to the semantic version scheme laid out above every time WVC changes are pushed the production server. Additionally, the production server copy of WVC should always be updates to the most recent version of the project. This greatly facilitates recording what and when changes are made to the public face of the project and also allows for easy identification of what commit the production copy is running, since version numbers are matched to commits. Such information is very useful when trying to locate and solve bugs found by WVC users.

Creating a new version of WVC is easy to do using Github.

 1. Navigate to the releases page of the WVC project by following this [link] (https://github.com/ValueChart/WebValueCharts/releases) or by:
  - Navigating the WVC github page.
  - Clicking the releases button on the home page.
 2. Clicking the "Create a New Release" button.
 3. Entering the new version number in the "tag version" input. It should be correctly incremented from the most recent version using the scheme from above and should have the prefix "v".
 4. Entering a suitable title and description for the new version. 
 - The title should explain main differences from the last version.
 - The description 


## The Production Server
