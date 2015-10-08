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

## Module Element
TimeShift could create a re-usable "Module-Page" element, corresponding to a generic "page." Individual modules could, then, nest this element and use a public API for the Module-Page to add their own content, using DOM manipulation.