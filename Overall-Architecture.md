The frontend of the codebase is written using d3.js, and working on or understanding the code is going to be difficult if you aren't already familiar with the library. The frontend is not designed to be nicely compatible with any other frameworks, and we provide no guarantees that other libraries can be included without breaking the code. All rendering is done via the HTML SVG element. 

The backend is written in PHP and interfaces with a MySQL database in a way specific to the Stanford servers. We're working on a more general version, and we hope to have it completed some time Summer 2015. 

If you want to contribute to the simulator, there are a number of things you should be aware of that are consistent across the codebase or relevant to its overall structure.

First and foremost, the code makes use of globals. That may seem troubling at first glance, but in reality they're used either in a way similar to namespaces, or as singletons. There are still distinct downsides to this approach, most importantly that you have little idea of what other files could be modifying the state you're looking at, but we've made sure to keep editing of a global to be limited to the folder it was declared in. Edits to global data must be made through function calls, with the above exception. 

List of objects:
    gGraph - gGraph is the object that encapsulates the data present in the svg. Functions that should talk to a variety of automata related classes should go in here. Most frequently, gGraph is used for either initialization code or to interface with both gEdges and gNodes at the same time. 
    gNodes - gNodes is the object that stores all of the data on nodes. 
    gEdges - gEdges is the object that stores all of the data on edges.
    gBrush - gBrush stores the data from the d3.brush that is responsible for dragging to select.
    gBehaviors - gBehaviors is the event handler. It allows for the simple addition of multiple functions to a single handler, similar to C#. 
    gServer - gServer handles all of the communication with the server.
    menus - There are a variety of menus defined in /menus that handle user interaction with and the display of elements on the screen besides nodes and edges. In general, try to avoid doing much processing here besides checking error conditions and passing the data off to the correct place.