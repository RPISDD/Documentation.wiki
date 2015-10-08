# About Polymer
Polymer is a WebComponents library created by Google. The library consists of suites of ["Elements"](https://elements.polymer-project.org/). 

## Elements
The [Iron elements](https://elements.polymer-project.org/browse?package=iron-elements) are designed to make up the back-bone of a web application: headers, containers, menu's, and related. 

The [Paper elements](https://elements.polymer-project.org/browse?package=paper-elements) can be used to create content conforming to Google's [Material Design](https://www.google.com/design/spec/material-design/introduction.html) style.

Other suites of elements provide functionality such as offline content caching, Google services integrations, bluetooth API access, etc... The TimeShift project will primarily use Iron and Paper.

## Non-Polymer Components
WebComponents, themselves, extend beyond just the Polymer library. As such, non-Polymer elements exist on the web, are often freely available, and should work fine alongside Polymer (the exception being namespace collisions, which are unlikely to occur in anything the TimeShift project does).

Some websites to look at:
* <https://customelements.io/>
* <http://component.kitchen/components>

# TimeShift and Polymer
The goal for the TimeShift web front-end is to create a framework for "modules," extensions that exploit new or existing databases to provide useful information and/or interactions to the end-user. These modules should, as much as possible, provide a consistent experience. 

The [Polymer Starter Kit](https://github.com/polymerelements/polymer-starter-kit) provides a good starting-point for the project. 

TimeShift will create two types of elements: re-usable and custom. Re-usable elements will be instantiated repeatedly throughout the TimeShift app, whereas most custom elements will be instantiated at most once. 

Custom elements will be stored in the app/elements folder. A new custom element can be created using the [Yeoman Polymer Generator](https://github.com/yeoman/generator-polymer) with the command `yo polymer:element [name of new element]`. 

Re-usable elements will be published to individual GitHub repositories and imported through [Bower](http://bower.io/). Yeoman can scaffold a new re-usable elements; this process is involved and should not be done from within the main StaticWeb repository. 

## Module-Page Element
TimeShift could create a re-usable "Module-Page" element, corresponding to a generic "page." Individual modules could, then, nest this element and use a public API for the Module-Page to add their own content, using DOM manipulation. This re-usable element will get its own GitHub repository, and will be instantiated by each custom element created for each Module page. 

For example: The Friends Module page will instantiate a copy of the re-usable Module-Page element, then use the Module-Page element's methods to customize the page to be specific for the module.

## Module-Card Element
When the user first logs into the TimeShift application, she/he will be presented with a "Dashboard," listing the available modules, information about those modules. Each module will get its own paper-card on the dashboard. The Module-Card element will wrap around the paper-card Polymer element, and otherwise follow the same principles as the Module-Page element.

## Data Elements
Global application state, such as the user's RIN, will be stored in individual custom elements with getter and setter methods. These data elements can be accessed using the JavaScript `querySelector()` method, explained here: <http://www.sitepoint.com/access-member-functions-polymer-elements/>.