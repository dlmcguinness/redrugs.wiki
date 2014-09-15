# General:

This system was built based on the Turbo Gears 2 web framework for the front-end and SADI services for the back-end. 

SADI is a framework that bridges the JavaScript and the Python. The Python script (api.py) is what drives the data collection from the rdf databases into a structured object which the Javascript can refer to and use. 

api.py creates four SADI services (process, upstream, downstream, and search) where process() does most of the work to parse and create the initial structured piece of data based on the results of the SPARQL query. The functions mergeByInteraction and mergeByInteractionType are where probability of an edge is determined and help merge matching results given by different databases. 

The Turbo Gears 2 framework creates a structured file system where all HTML files must adhere to a master template. For general visualization, it uses the Bootstrap 2 framework to create a uniform style across different HTML components. 

-------------------------------------------------------------------------
## redrugs.html

The standard used is XHTML. Most of the page is wrapped by a controller due to the use of Angular.js in the JavaScript code. 

The first division [#starting-box] is used for the opening page where the user is immediately presented a search box. The search-box has the typeahead functionality and once submitted, calls the TextSearchService() function in the api.py which returns a SPARQL query.

The second division [#interface] is used to place the interface above the Cytoscape graph. 
	[#search-box] holds the components in the top left search-box that appears after the first user search. 
	[#button-box] holds the components that should only appear above a selected node
	[#edge-info] holds edge information that should only appear near a selected edge

The third division [#results] holds the Cytoscape graph once it is created.

The rest of divisions [#legend-box, #options-box, #help-box] are just hidden portions that show up when prompted by the user. [#legend-box, #help-box] are static while [#options-box] calls JavaScript functions to change the visualization.

- [#options-box] holds the following options:
	- A way to change the type of layout Cytoscape uses to render the nodes and edges by calling the Cytoscape object and changing the attribute directly. 
	- A way to hide or show the labels until hover via JavaScript
	- A way to display a lighter background
	- A way to filter edges by their interaction type via JavaScript

-------------------------------------------------------------------------
## style.css

Used for non-Cytoscape layout changes

-------------------------------------------------------------------------
## redrugs.js

$scope is the encasing variable used in the Angular module redrugsApp. 

$scope.layout defines the default layout that Cytoscape will render. Right now, it is by default a force-driven layout rendered by another JavaScript library called Arbor.

$scope.container.cytoscape() is the function that creates the Cytoscape graph

- The css stylesheet within this function illustrates the nodes and edges within the graph and allows one to create classes that can be added and removed to change node visualization.

- The ready function() is a series of functions called to change Cytoscape behaviors such as behavior on click, drag, and hover.
	
==================================================================

$scope.services is a dictionary mapping search, process, upstream, downstream to a SADI service linked to the api.py functions

==================================================================

The typeahead function requires at least 3 characters and returns matching items returned by the search SADI service. This was originally based on Bootstrap 2 Typeahead but was replaced by jQuery Autocomplete. 

   - When an user sees "No Matches Found," the search button is disabled to discourage searching terms not found in the database.

==================================================================

$scope.filter() is used by the filter option by hiding all edges and then unhiding edges whose value is selected in the filter options. It gets the elements based on colors of the edges.
The following objects and functions are used to decide the value of certain visualization aspects.

   - $scope.edgeTypes
   - $scope.edgeShapes
   - $scope.edgeColors
   - $scope.getShape()
   - $scope.getSize()
   - $scope.getColor()
   - $scope.getTextlineColor()

==================================================================

$scope.addToGraph() calls $scope.createResource() to create an entity of the given uri. It then finds the downstream of the input and appends those findings to the graph via $scope.appendToGraph(). If no edges are found in the downstream, upstream is called and those findings are added to the graph.

$scope.getUpstream() and $scope.getDownstream() are also used by [#buttons-box] to call the api.py upstream/downstream function on the selected node which then calls $scope.appendToGraph to add nodes and edges to the graph.

$scope.getNode is a function that takes a resource object and parses it into a node object that Cytoscape can read. It holds the following data:
   - id === name of node entity with special characters removed and spaces replaced
   - uri === resource uri
   - details === a working but altered resource uri
   - types === { dictionary object where type uris are keys and the value is true/false } 
   - resource === original resource object
   - label === name of node entity
   - shape === shape of node for Cytoscape
   - size === size of node for Cytoscape
   - color === color of node for Cytoscape
   - linecolor === color of node border for Cytoscape
   - textlinecolor === color of text outline for Cytoscape

$scope.getElements() is used to parse edge and node information returned by upstream or downstream into Cytoscape friendly format of [source, target, edge].
Each edge has the following attributes:

   - source & target nodes: all source and target nodes are created and put in the variable, elements
   - edgeTypes
   - edge: An object whose data includes id, source uri, target uri, shape (of arrow-head), color (of line), probability, z-score, data (array of interactions and their probabilities), prov (the database uri), and resource object

It then adds all elements to Cytoscape with no worry about creating duplicate nodes due to the id attribute and sets the layout.

$scope.diseaseToGraph() is an altered version of appendToGraph that finds the paths to diseases within an user-specified number of intermediary steps in the downstream of the selected node. 

$scope.getTwoStep() creates a jQuery UI warning dialog box for the user before it proceeds to call $scope.diseaseToGraph().