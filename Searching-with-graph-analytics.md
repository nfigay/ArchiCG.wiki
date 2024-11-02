# Introduction
This is made available through the tool ACGTraversal you can select on the Tools menu.

When selected, the following toolbar appears:

![image](https://github.com/user-attachments/assets/0ce0d9e1-dec5-4763-b991-11793b6292bb)

Clicking on “About” shows information about the tool.

The two next buttons allow to indicate if proposed operations will be done on the visible graph or on the full graph, i.e. considering hidden graph elements.

The two next buttons allow to parameter if we are considering Ongoing edges, Outgoing edges or both for the various operations performs with this tool.

Then the Neighbourhood selection operation is propose. This is perform on the current selection on the graph. It is needed to indicate the depth (1 to 9). Let’s note that it’s also possible to click several times on the “Selected neighbourhood” button for the same effect.
Then you have a set of buttons allowing to find on the selected nodes those which are connected nodes, connected edges, roots, out goers, successors, leaves, incomers or predecessors. For roots and leaves, all the nodes in the selections which are not roots or leaves are unselect. For all the other, the current selection is extended with complementary nodes or edges.

Finally, finding shortest path find, if it exists, the shortest path between the source node (to be selected on the graph then clicking on “Make selection the source” button) and the target node (to be select on the graph then clicking on “Make selection the target”.

For this version of the tool, the weight for search path is always “1”. Ability of using a property or a function will be provided in future versions. It will also be offered the complementary functionalities related to the management and processing of path objects bringing value to enterprise architects.

# Usage example of the shortest path research on the default ArchiMateCG graph

Selecting Ongoing and Outgoing Edges, an clicking when on node is selected (“ArchiMateCG Viewer and Analyser”), and clicking on the “Selected Neighbourhood” button with depth =1, the result is what is shown in the following figure.

![image](https://github.com/user-attachments/assets/01519d77-c91b-4299-ae28-3a99f143208d)

Clicking a second time, it extends the selection providing the neighbourhood of the neighbourhood. The result is the same than using depth =”2” (and so on if clicking n times with n in [1..9] or greater.

![image](https://github.com/user-attachments/assets/14dcd592-d86f-4471-8334-c15835cce8e5)

Let’s note that a neighbour is a node. In the resulting selection, neighbour nodes and edges relating the neighbours will be in the selection as well. If “Ongoing Edges” or “Outgoing Edges” is selected, the direction of the relation will be considered in order to select the neighbours.

![image](https://github.com/user-attachments/assets/338e4fe2-c654-4be2-b205-8c0eea940f07)

After selecting the “archimateCGVARequirements” a starting node and the “EA_OEF_Export” node as end, launching the search clicking on the “Find Shortest Path >>” button, the shortest path is first displayed as an ordered list of nodes and arc.

![image](https://github.com/user-attachments/assets/a522c7eb-b681-4403-b38b-4d941aeecd80)

Then after clicking on the button for closing the alert window (name depends on the default language of the desktop environment, here French with “Fermer’, the selected elements of the graph are those of the path.

![image](https://github.com/user-attachments/assets/53be33b5-0cb6-4703-a913-198f2bd8bcfc)

Concerning the operations related to Connected Nodes, Connected Edges, Roots, Outgoers, Successors, Leaves, Incomers and Predecessors, it is first required to make a selection. The following figure shows the selection of all the visible nodes and edges of the visible graph.

![image](https://github.com/user-attachments/assets/bc3825cf-d4e0-4766-bb43-12a22b435696)

On the current selection, and clicking on Roots, only the root nodes are then selected as illustrated in the following figure.

![image](https://github.com/user-attachments/assets/4951ba50-5c24-48de-9420-80a74555d74e)

Let’s note that applying such search on any kind of nodes and edges, i.e. ArchiMate constructs, is not always relevant. By hiding nodes and edges by types using the palette (Shift DbClick on types to be hidden), it allows to prepare the appropriate graph with the relevant constructs. 

However, if you want the search of shortest path to be made on only visible elements, the “On visible graph” button should be selected. If not, hidden part of the graph is considered, and hidden path elements are made visible and selected. 

Also, it is possible to apply all the operation on the visible nodes only or on all the nodes of the graph, even those not visible by clicking on the buttons “On visible” or “On full” which allow to switch the search mode.

From a practical way, all the operations made available only allows to create a selection of nodes the user will then be able to work on, and nothing more at this stage.

# Future features

The underlying Cytoscape library comes with many features related to graph and network based algorithm, such as:
* Finding shorter path or optimal paths between nodes using properties or algorithms
* Usage of traversal graph algorithms in order calculating weights for nodes and arcs, based on appropriate metrics, eventually relying on existence of paths, with some criteria on distances + efficient restitution means with appropriate visualization technics (coloured graphs, size of nodes and width of edges, symbols, etc. applied to interactive graphs or matrixes)
* Clustering for grouping similar nodes and make emerge a simple graph

This can be very valuable for change impact analysis, detection of anomalies, model analytics, etc.

So new “tools” will be created and made available through the tool pane, selectable in a dedicated menu, driven by users’ request.

Let’s note that one of the underlying drivers of ArchiMateCG is to make emerging innovative high added value features taking advantage of Composite Graph Visualisation and algorithms for supporting Architects and Enterprise Architecture Model managers.

An empty tool was made available for this version, called ACGAnalytics (for ArchiCG analytics).

