# Importing a .frt file
.frt files are MGSV's binary routeset format, which can be easily imported and exported with FoxKit.

1. Drag and drop a .frt file into Unity. You've now imported the .frt as a routeset asset into your project.
2. To visualize the routeset , drag and drop the asset from the Project tab into either the Scene or the Hierarchy.
3. The routeset will initially appear as collapsed. Uncollapse it to see the routes contained within.
4. Uncollapse a route to see the nodes contained within the route. AI agents, when assigned to the route, will navigate from the first node to the second, and then return to the first node after arriving at the last node.
5. To move the camera to a route node, double click on the node in the Hierarchy.