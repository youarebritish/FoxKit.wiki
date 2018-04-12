# Setup and preferences
Importing .frt files requires some string dictionaries in order to unhash data. You can configure Route Builder's preferences by clicking FoxKit > Preferences > Route Builder.

In the Route Builder preferences, you can customize how routes are displayed in FoxKit. You can also assign string dictionaries.

Make sure that you have dictionaries assigned in the Route ID, Event Name, and Message fields. You can assign a dictionary by clicking on the small open circle to the right of the field, which will bring up a list of all TextAssets in the project.

# Importing a .frt file
.frt files are MGSV's binary routeset format, which can be easily imported and exported with FoxKit.

1. Drag and drop a .frt file into Unity. You've now imported the .frt as a routeset asset into your project.
2. To visualize the routeset , drag and drop the asset from the Project tab into either the Scene or the Hierarchy.
3. The routeset will initially appear as collapsed. Uncollapse it to see the routes contained within.
4. Uncollapse a route to see the nodes contained within the route. AI agents, when assigned to the route, will navigate from the first node to the second, and then return to the first node after arriving at the last node.
5. To move the camera to a route node, double click on the node in the Hierarchy.

# RouteSet Overview
stuff

# Creating a new RouteSet
There are a few ways to create a new RouteSet. The easiest is to press Ctrl+Shift+R. You can also create one by navigating to the menu: GameObject > FoxKit > RouteSet.

When a new RouteSet is created, it will be selected in the Hierarchy. You should start by naming your RouteSet, which you can do by changing the text 'RouteSet' at the top of the Inspector tab.