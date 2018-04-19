# Setup and preferences
Importing .frt files requires some string dictionaries in order to unhash data. You can configure Route Builder's preferences by clicking FoxKit > Preferences > Route Builder.

In the Route Builder preferences, you can customize how routes are displayed in FoxKit. You can also assign string dictionaries.

Make sure that you have dictionaries assigned in the Route ID, Event Name, and Message fields. You can assign a dictionary by clicking on the small open circle to the right of the field, which will bring up a list of all TextAssets in the project.

# Overview of routesets
A routeset is a collection of routes, used to direct AI agents. When an AI agent is assigned to a route, it will navigate to the first node in the route and travel from one node to the next, looping back to the first after arriving at the final one.

Each route node has an _edge event_, which is an action that agents will perform while traveling to that node. Route nodes may also have one or more _node events_, which agents will perform after arriving at that node.

There are many types of events, each of which takes its own parameters. Little is currently known about most event types, so please feel free to share any discoveries you make while working with them.

# Importing a .frt file
.frt files are MGSV's binary routeset format, which can be easily imported and exported with FoxKit.

1. Drag and drop a .frt file into Unity. You've now imported the .frt as a routeset asset into your project.
2. To visualize the routeset , drag and drop the asset from the Project tab into either the Scene or the Hierarchy.
3. The routeset will initially appear as collapsed. Uncollapse it to see the routes contained within.
4. Uncollapse a route to see the nodes contained within the route.
5. To move the camera to a route node, double click on the node in the Hierarchy.

# Creating a new routeset
There are a few ways to create a new RouteSet. The easiest is to press Ctrl+Shift+R. You can also create one by navigating to the menu: GameObject > FoxKit > RouteSet.

When a new RouteSet is created, it will be selected in the Hierarchy. You should start by naming your RouteSet, which you can do by changing the text 'RouteSet' at the top of the Inspector tab.

# Creating a new route
Once you have a routeset in the Scene, you can easily add a new route to it.

1. Select the routeset and navigate to the RouteSet component in the Inspector.
2. Click the Add Route button in the tool shelf.
3. (Optional) Rename the newly-created route.

Once you've created a new route, a node will be created within it, which will be automatically selected.

# Creating a new route node
Adding a node to a route is as easy as adding a route to a routeset.

1. Select the route and navigate to the Route component in the Inspector.
2. Click the Add Node button in the tool shelf.
3. The new node will be automatically selected, allowing you to place it where you like.
4. An edge event will be automatically attached to the new node. Choose an event type by clicking on the Type dropdown menu.
5. Fill out the event parameters.

# Creating a node event
Adding events to a node is almost the same as adding nodes.

1. Select the node in the Hierarchy if it's not already selected.
2. Click the Add Event button in the tool shelf.
3. Choose an event type by clicking on the Type dropdown menu.
4. Fill out the event parameters.

# Saving a routeset as a prefab
Routes can be complex to make, so it's useful to be able to save your work. You can save your new route as a prefab by dragging and dropping the routeset object from the Hierarchy into a folder in the Project tab. It might be useful to create a Routes tab to contain them.

If successful, the routeset's name will be written in blue in the Hierarchy.

# Exporting a routeset to a .frt file
Once you're finished with your routeset, the next step is to get it in the game!

1. Click on the routeset object in the Hierarchy.
2. Click on the Export button in the tool shelf.

Hopefully, there will be no errors. Once that's done, you have your own .frt file!

# Gotchas
There are a few quality-of-life features still to come to Route Builder. Specifically, adding, removing, or reordering routes, nodes, and events through Unity's interface can have unexpected side effects.

The "true" representation of the routes contained in a routeset is the Routes field in a RouteSet component. This list can get out of sync if you delete, duplicate, or add routes without going through Route Builder's interface.

You can manually update this list by removing deleted entries (which might read 'Missing') and by adding new entries.

The same is true for the Nodes list within a given route, and the Events list in a given node.

In future versions of Route Builder, this should be automatic and invisible to the user.