# About ArchiCG

Clicking on this menu display a short presentation of ArchiMateCG.

# File

This menu allows to load or save ArchiMateCG Compound graphs, to import or export graphs on various format or to save graphs as images.

##  Load

This command opens a file selector, where you can open an ArchiMateCG file (extension .archicg).

When a valid file is selected, a popup asks for confirmation of replacing the current graph, or to merge it with the loaded one.

While opened, the graph is displayed.

##  Save

Clicking on this menu opens a popup window proposing the name “myGraph” with extension “.archicg”. The name can be changed. Then the file is downloaded on the download folder of the navigator. Note that as the application, which is run on a Web navigator, doesn't access the file management system of the hosting machine, it is not possible to select a targeted folder. Files are consequently to be put on dedicated directories manually.

##  Import

Import allows importing files with various provenances.

### jArchi

These are files with the JSON format defined by Cytoscape for graph data, adapted for proposing ArchiMate/ArchiMateCG types for nodes or edges, and eventually object properties for compound and composite nodes. It corresponds to what is produced with a dedicated jArchi scripts to be used with Archi, for exporting various contents from it which are dedicated to ArchiMateCG. The content includes some data specific to Archi, such as folders, drawings, (name, value) properties without types and extensions.

Since version 1.0.13, most of the usual errors encountered when loading these files are captured and not blocking anymore. The list of encountered errors are displayed after the logging. When related to missing source or target node, a blank node is created, i.e. a node with type=”blank-node” and with the id indicated for the source or for the target. If importing a new file which will be added to the current graph, the blank node is changed with addition of the node data. Let’s note that trying to import a graph with already existing elements which are not “blank-nodes” in the current graph will let them unchanged.

### Open Format

These are XML files structured according to the schemas defined by the Open Group Open Exchange File format for ArchiMate, supported for import and import by many products.

## Export

Export to various format and exchange protocols.

### CSV

Clicking on this menu allows to export the content of the current selection, as 3 zipped files, one for the nodes, one for the relations and one for the properties. Ids are used for links between these objects, those initially imported, or those created with ArchiMateCG (based on UUIDs).

### OWL

Clicking on this menu allows to export the content of the current selection as an OWL file with the JSON LD syntax. It indicated the import of an OWL file derived from the ArchiMate Language extended with ArchiMateCG concepts and eventually used specialization and data/object properties if willing to use them with reasoners. All properties not defined as properties in this file are included as annotations. More details on intended usage with Protégé are providing latter in a dedicated section.

## Save as Image
Through this menu, it is possible to save the current graph as an image, what is on the pane (view) or the whole graph (full) if the pane shows only a part of the graph. PNG, JPG and SVG formats are supported. The image is downloaded in the download folder of the navigator.

# Compound Graphs
This menu gives access to operations related to manipulation of compound graphs, with ability to collapse or expand nodes and graphs, and eventually to create compound nodes around a set of selected nodes.

## Collapse all nodes

All the nodes are collapsed, and only the nodes without parents and their relationships, including those between their child nodes. The layout is reorganized.

## Collapse selected recursively

Selected nodes are collapsed. The layout is reorganised.

##  Expand all nodes

All the nodes of the graph are expanded. The layout is reorganised.

## Expand selected recursively

All the selected nodes are expanded recursively. The layout is reorganised.

## Add compound for selected

For a given selection of nodes, if they are at the same level, a new compound node is created which is the parent of all selected nodes.

## Remove selected compound

For a selected compound node, it is removed and the child nodes become child nodes of the parent of the parent, or nodes without parent if the selected node is a root node.

## Add nested for selected

For given selected nodes a containing node is created which becomes the parent of these nodes, and is a child of the parent of the selected nodes. It works only if the selected nodes are all siblings.

## Create nodes

It allows you to launch node creation through a popping window and propose, unlike the “Create Node” button of the ArchiMateCG toolbar, entering some properties for the node creation and creating node, with the ability to reuse value of the properties of the created node for a next creation. The idea is to propose an alternative way for node creation when willing also to create properties.

The nodes are created all to the same fixed position, and it is needed to relaunch a layout after the creation of the nodes for having them positioned accurately.

# Edges

## Collapse all edges

All the edges between two nodes are replaced by a single edge, with indication of the number of edges it replaces.

## Expand all edges

All the collapsed edges are expanded.

## Collapse selected edges

All the selected edges are collapsed when relevant, i.e. edges between the two same nodes in the group of selected edges.

## Collapse between selected

The collapsed edges between selected nodes are collapsed.

## Expand between selected

The edges between selected nodes are expanded.

# Composite Graphs

A composite graph is a graph containing nodes with composition relationships. It can be displayed as a graph, or a compound node. This menu provides operations allowing to switch from one visual representation to the other, showing or hiding edges for compound graphs. It is also possible to create a component for a given node, i.e. a child node with a composition relationship between the parent node and the child node.

## Selected compound to graph

Considering the selected graph, all the composition relationships displayed as compound nodes are displayed as graph

## Selected graph to compound

Considering the select graph, all the composition relationships displayed as graphs are displayed as compound nodes.

## Create Component

Considering a selected node, a new child node is created plus a composition relationship between the selected parent node and the child node.

## Show edges

Considering the selection, all the composition edges for which the composition source node is the parent of the composition target node are made visible.

## Hide edges

Considering the selection, all the composition edges for which the composition source node is the parent of the composition target node are hidden.

# Graph manipulation

This menu gives access to operations concerning the ability or not to see, grab or change node positions for what is selected or what is not selected. It also allows removing graph elements, and eventually to restore what was removed during a working session.

To grab consists in moving nodes using the mouse (click on a node and with mouse down, move the node with your mouse).

Lock nodes can’t be graphs or move programmatically (so they are not affected by the automated layout).

Collapsed nodes or nodes without parent are prior to considering the positioning and compared to compound expanded nodes, so moving them will affect positioning of expanded parent nodes containing them.

Restore and show all will concern all what was hidden or removed during the session, except removed compound nodes (menu Compound Graph>> Remove Selected compound).

Remove actions are not undoable!

# Parameters

It provides for parameterizing tooltips, Log, Visual Mode, Undo/Redo ...

## Log

This menu allows to show or to clear logs of ArchiMateCG, which was created programmatically as Web navigators in enterprises may be subject to log deactivation. So this basic window, below the Properties pane, provides a solution for being able to inform the user that something went wrong. When launched, ArchiMateCG sends a welcome message on the log (cf. Figure 6 ). So log can be shown (Show log) and cleared (Clear log).

## Tooltips

This menus allows to activate or to deactivate tooltips on various interface objects. For the current version, only the palette is supported. User Interface and graph will follow.

When clicking on “Palette tooltips on”, the definition of the concept represented by an icon is shown when mouse is over the icon, and hidden when mouse is not over anymore. The provided definition is the one given by ArchiMate specifications when it is an ArchiMate language concept.

When clicking no “Palette tooltips off”, only the name appears.

## Visual Element Display Mode

This menu allows to select between Edges and Nodes. When Edges (default), all ArchiMate relationships are defined as an edge, with the proper rendered symbol defined by ArchiMate. When Nodes is selected, the edge is hidden and a node is created with the relationship symbol, plus two edges from this not and linking the source and the target of the relationship. This alternative representation is not specified by ArchiMate. It aims at making more explicit the underlying data model and to show that an ArchiMate relationship, as well as an ArchiMateCG edge, is in fact a typed object which can have data properties, and referencing two nodes, one being the source and the other being the target. Such a mode is proposed in order to prepare a future functionality concerning the ability to create and visualize object properties, i.e. typed references between ArchiMate model elements or relationships. Displaying object properties as arcs from the property owner to the reference object will be possible when activating the “Nodes” visual relation display mode.


## Visual relation display mode

This menu proposes “Nodes” visual mode or “Boxes” visual model. With “Nodes” mode, each node is associated an icon and a label displayed under the icon. With “Boxes” mode, each node is associated a box containing the label and the icon at the top left side of the box, as displayed on diagrams proposed by several modelling tools such as Archi. The “Boxes” mode is related to the export of a current graph as view, as the size of the boxes will be preserved for produced diagrams for Archi or ArchiCG.

At this stage, an issue exists when words in the label or when the label are too long. Then the label is going out of the box. This is due to the currently considered features of the used libraries. Usually, a label should not be too long for readability. Consequently, solving the issue is not currently considered as a priority. Also, addressing it automatically for each model element could be quite resource consuming at it should be addressed each time rendering a node. Let’s note that when exporting the view as diagram, the label remains usually in the box for ArchiMateCG, and in Enterprise Architect.

Visual Edge Display Mode: this mode allows to represent relationships as edges or as nodes (with two edges, “from” and “to”). Representing relationships as nodes is a way to highlight that a relationships is in fact an object with an identifier and properties, just as the model elements, and with two object properties, source and target.

We can imagine in future versions of ArchiMateCG to also include object properties and to visualize them, just as “source” and “target”, or to include not only binary relationships, but also n-aries relationships with edges from the relationship to the other model elements with indication of their roles in the relationship.

## Undo/Redo

This menu proposes to set ability to Undo/Redo to “On” or to “Off”. When “On”, it is possible to undo (Ctrl X) or redo (Ctrl Y) many (but not all) actions performed on the graph: moving, creating, deleting, hiding a graph element, changing a label (with Tag buttons), and rearranging a graph (collapse, expand). The menu also propose “Clear”, which consists in deleting the do/undo stack (so no more redo/undo done before clearing is available anymore).

The functionality is particularly helpful if willing to correct a mistake when tagging or deleting nodes
Let’s note that undo/redo for graph rearrangement is not working very well, and that creation of several nodes in one time (with Do button of the ArchiMateCGEditor tool) is split in several operations for the do/undo, and not in the single operation. So the functionality is subject to improvement and extension of the considered actions which are subject to do/undo.


## ArchiMate relationships rules

ArchiMate AllowedRelationship: clicking on this button creates when not existing and set the AllowedRelationship value to true or false. In addition, the color of allowed relationships is changed to green, the color of not allowed relationship is changed to red. Non ArchiMate relationships color is unchanged. This applies only to visible relationships.

E.g. applying the checker to the initially loaded graph, we can see that some of the relationships it contains are not allowed by ArchiMate.


## URL Navigation

This allows to change mode related to being able by double clicking on a node to open the URL contains in the property “url” of the node. If the property doesn’t exist, nothing happens.

By default, it is not activated. Clicking on “Change mode” change the mode from “deactivated” to “activated” and from “activated” to “deactivated”. It is possible to change the name of the property containing the URL using the Navigation tool.

# Tools

Tools is a feature supports a modular approach and extensibility for ArchiCG.

It comes with a specific toolbar which appears on the Left Panel and provides access to particular functionalities. The initial panel is also the first tool proposed in the tool list, ArchiCGEditor.

## archicgEditor

The ArchiCGEditor default tool panel provides access to many command allowing to quickly manipulate the graph, being for filtering or for edition, as reflected in the next figure.

The “Create Node” button creates a new node with Label and Node Type as defined in the panel. 

If no graph node selected or if several nodes are selected, the new created node is a top node. 

If one node is selected, the created node is a contained node of the selected node.

With the “Do” button, several nodes are created with the Node type indicated on the tool pan. 

The number of created nodes correspond to “Number of iterations”.

The label is constituted of the type name, followed with “-“and with a string having the length indicated in the pan, and a number created from the start, field and number of iterations field. 

For each iteration, the number is start+step*currentIteration, prefixed with as many “0” as needed for reaching length.

E.g. with start =1, step=2, length=3, number of iterations=3 and Node Type =”grouping”, 3 nodes will be created having for type “grouping” and with labels “groupin-001”, “grouping-003” and “grouping-005”. This functionality is useful when willing to create several nodes from ArchiMateCG, completing a legacy graph or creating it from scratch.

Note: other ways to quickly generate a graph including both nodes and edges are under study, being from legacy data (e.g. using CVS data) or from graph generators (e.g. for data generator for testing).
“Randomize” button allows to indicate if collapse or expand actions are to rearrange randomly the graph when performing changes on the graph or not.

Hide and Delete can be performed on what is selected, on what is unselected or on the whole (visible) graph (same commands than then on the menu “graph manipulation”).

Label, Node type and Edge type are fields linked to global variables, which are used by Tag buttons (applied on current selection) and “Create Nodes”.

Property Type and Property Value fields can be used together for creating a property with the indicated type and value on the selected nodes, or to remove a given property on the selected, unselected of all nodes having the same property name than the one indicated on the field “Property Type”. (This operation is currently no subject to Undo/Redo).

The “Filter Expression” field allows to give an expression that will be used for selecting graph elements corresponding to this expression when clicking the associated “Select” button. The used language is the one coming Cytoscape.js, and is reflected on the section “Filtering with filter expression”

New extensions have been added which are described in the next pages.

## ACGTraversal

This is a search toolbar, based on graph specific algorithm, allowing to search and select neighbourhood and shortest path (cf. “Searching with graph analytics” for detailed usage description).

## ACGDegrees

This is a tool allowing to calculate the degrees (as defined by graph theory) of a node or of a set of nodes. This also shows the built in functionalities that Cytoscape.js provides to ArchiMateCG. Degrees calculation is a feature which can be used for more sophisticated analysis.
The toolbar allows to calculate degrees for:
* A single node. It provides degree, in degree out degree, including (IL) or not loops.
Let’s select a node and click on << Calculate from selected node.
* For a selection, all the visible graph or the full graph, the calculated degrees, including loops (IL) or not, are total, min and max degrees, plus min and max in and out degrees.

## PropertyColoredMap

Cf. Colorizing a graph according to the values of a given data property.

## Coloring

## GraphAsMatrix

## Fcose

## URLNavigation

## Timeline

## Complexity

## PivotTable