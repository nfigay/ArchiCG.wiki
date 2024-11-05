# About ArchiCG

<img width="109" alt="image" src="https://github.com/user-attachments/assets/b9b3ecba-8bd8-4d51-b4f7-698db290122d">


Clicking on this menu display a short presentation of ArchiCG.

<img width="798" alt="image" src="https://github.com/user-attachments/assets/3920c976-19fe-4e92-b365-58e4b66f68d5">


# File

This menu allows to load or save ArchiCG Compound graphs, to import or export graphs on various format or to save graphs as images.

<img width="118" alt="image" src="https://github.com/user-attachments/assets/914d8c3d-e306-4762-b085-4fff3c8d96a0">


##  Load

This command opens a file selector, where you can open an ArchiCG file (extension .archicg).

<img width="742" alt="image" src="https://github.com/user-attachments/assets/8d3657f1-0772-4d50-bd3f-87d3c784be66">

When a valid file is selected, a popup asks for confirmation of replacing the current graph, or to merge it with the loaded one.

<img width="398" alt="image" src="https://github.com/user-attachments/assets/b55472e1-8b0d-439b-8dc0-04b7bfcae8c0">

While opened, the graph is displayed.

<img width="752" alt="image" src="https://github.com/user-attachments/assets/7326f2fc-5643-412c-9061-fe0bc200b6b6">

##  Save

Clicking on this menu opens a popup window proposing the name “myGraph” with extension “.archicg”. The name can be changed. Then the file is downloaded on the download folder of the navigator. Note that as the application, which is run on a Web navigator, doesn't access the file management system of the hosting machine, it is not possible to select a targeted folder. Files are consequently to be put on dedicated directories manually.

##  Import

<img width="121" alt="image" src="https://github.com/user-attachments/assets/a215368f-3bca-4888-b9bc-399c9ad55953">

Import allows importing files with various provenances.

### jArchi

These are files with the JSON format defined by Cytoscape for graph data, adapted for proposing ArchiMate/ArchiCG types for nodes or edges, and eventually object properties for compound and composite nodes. It corresponds to what is produced with a dedicated jArchi scripts to be used with Archi, for exporting various contents from it which are dedicated to ArchiCG. The content includes some data specific to Archi, such as folders, drawings, (name, value) properties without types and extensions.

The list of encountered errors are displayed after the logging. When related to missing source or target node, a blank node is created, i.e. a node with type=”blank-node” and with the id indicated for the source or for the target. If importing a new file which will be added to the current graph, the blank node is changed with addition of the node data. Let’s note that trying to import a graph with already existing elements which are not “blank-nodes” in the current graph will let them unchanged.

### Open Format

These are XML files structured according to the schemas defined by the Open Group Open Exchange File format for ArchiMate, supported for import and import by many products.

## Export

<img width="125" alt="image" src="https://github.com/user-attachments/assets/98454753-2d9d-4367-b2b4-aa68ad719406">

Export to various format and exchange protocols.

### CSV

Clicking on this menu allows to export the content of the current selection, as 3 zipped files, one for the nodes, one for the relations and one for the properties. Ids are used for links between these objects, those initially imported, or those created with ArchiCG (based on UUIDs).

### OWL

Clicking on this menu allows to export the content of the current selection as an OWL file with the JSON LD syntax. It indicated the import of an OWL file derived from the ArchiMate Language extended with ArchiCG concepts and eventually used specialization and data/object properties if willing to use them with reasoners. All properties not defined as properties in this file are included as annotations. More details on intended usage with Protégé are providing latter in a dedicated section.

## Save as Image

<img width="122" alt="image" src="https://github.com/user-attachments/assets/0f1a0d2e-aef2-43e9-8881-14ae3ded6ce5">

Through this menu, it is possible to save the current graph as an image, what is on the pane (view) or the whole graph (full) if the pane shows only a part of the graph. PNG, JPG and SVG formats are supported. The image is downloaded in the download folder of the navigator.

# Compound Graphs

<img width="153" alt="image" src="https://github.com/user-attachments/assets/5fd26df5-2043-4e80-96a7-b7d2a77bef89">

This menu gives access to operations related to manipulation of compound graphs, with ability to collapse or expand nodes and graphs, and eventually to create compound nodes around a set of selected nodes.

## Collapse all nodes

<img width="211" alt="image" src="https://github.com/user-attachments/assets/93dad598-ff85-4213-a9fe-987060d29a84">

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

It allows you to launch node creation through a popping window and propose, unlike the “Create Node” button of the ArchiCG toolbar, entering some properties for the node creation and creating node, with the ability to reuse value of the properties of the created node for a next creation. The idea is to propose an alternative way for node creation when willing also to create properties.

<img width="711" alt="image" src="https://github.com/user-attachments/assets/ba63b2f6-c912-428b-8126-dd5ce3a2532c">

The nodes are created all to the same fixed position, and it is needed to relaunch a layout after the creation of the nodes for having them positioned accurately.

# Edges

<img width="212" alt="image" src="https://github.com/user-attachments/assets/644bb25c-9dbe-4a8e-9105-fc703e996f76">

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
<img width="190" alt="image" src="https://github.com/user-attachments/assets/25b9bc4b-864f-4375-84e3-257791b59fe6">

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
<img width="150" alt="image" src="https://github.com/user-attachments/assets/c1ef766f-73ca-4332-aa36-aa7ddfcf9dc8">

This menu gives access to operations concerning the ability or not to see, grab or change node positions for what is selected or what is not selected. It also allows removing graph elements, and eventually to restore what was removed during a working session.
<img width="152" alt="image" src="https://github.com/user-attachments/assets/adfc72ce-5f80-4633-a272-c241865e9228">

To grab consists in moving nodes using the mouse (click on a node and with mouse down, move the node with your mouse).

<img width="177" alt="image" src="https://github.com/user-attachments/assets/cfdd3693-3eac-4ea3-a61a-399bce0910aa">

Lock nodes can’t be graphs or move programmatically (so they are not affected by the automated layout).

<img width="183" alt="image" src="https://github.com/user-attachments/assets/1562f86e-e4ff-4e51-860c-31b1c5522a36">

Collapsed nodes or nodes without parent are prior to considering the positioning and compared to compound expanded nodes, so moving them will affect positioning of expanded parent nodes containing them.

Restore and show all will concern all what was hidden or removed during the session, except removed compound nodes (menu Compound Graph>> Remove Selected compound).

<img width="177" alt="image" src="https://github.com/user-attachments/assets/350bff8a-e021-40ed-9140-73798b2ffdf3">

Remove actions are not undoable!

# Parameters

<img width="212" alt="image" src="https://github.com/user-attachments/assets/935f0862-4387-4435-99ef-cbd614605a55">

It provides for parameterizing tooltips, Log, Visual Mode, Undo/Redo ...

## Log

<img width="205" alt="image" src="https://github.com/user-attachments/assets/0a1aeb18-7d30-4e3d-98b1-bfbcd435993e">

This menu allows to show or to clear logs of ArchiCG, which was created programmatically as Web navigators in enterprises may be subject to log deactivation. So this basic window, below the Properties pane, provides a solution for being able to inform the user that something went wrong. When launched, ArchiCG sends a welcome message on the log (cf. Figure 6 ). So log can be shown (Show log) and cleared (Clear log).

<img width="1421" alt="image" src="https://github.com/user-attachments/assets/684c0eeb-31fa-4a8e-9547-c9fe8334d7e9">

Note 1: This relies on log4j which comes with some issues due to deprecated features for Web browsers. So it will be replaced when possible.
Note 2: One of the motivation of using such a feature is the existing restriction in some enterprises for accessing to browser logs for debugging the code.

## Tooltips

<img width="201" alt="image" src="https://github.com/user-attachments/assets/3deccf7b-072e-4576-a258-2347cf4f00a7">

This menus allows to activate or to deactivate tooltips on various interface objects. For the current version, only the palette is supported. User Interface and graph will follow.

When clicking on “Palette tooltips on”, the definition of the concept represented by an icon is shown when mouse is over the icon, and hidden when mouse is not over anymore. The provided definition is the one given by ArchiMate specifications when it is an ArchiMate language concept.

<img width="568" alt="image" src="https://github.com/user-attachments/assets/c3728a90-01fe-40b5-beb9-7e7c213327f6">

When clicking no “Palette tooltips off”, only the name appears.

<img width="176" alt="image" src="https://github.com/user-attachments/assets/7ece8b7f-1a9f-4120-81c0-35c55490d224">

## Visual Element Display Mode

<img width="178" alt="image" src="https://github.com/user-attachments/assets/5a3aa000-b847-493d-89fd-d112030d02ba">

This menu allows to select between Edges and Nodes. When Edges (default), all ArchiMate relationships are defined as an edge, with the proper rendered symbol defined by ArchiMate. 

<img width="730" alt="image" src="https://github.com/user-attachments/assets/f54d7c43-9aa4-434b-98d1-a32e3d0a7b71">
<img width="627" alt="image" src="https://github.com/user-attachments/assets/3ff88b59-0024-4ed1-877c-750fb861bc13">


When Nodes is selected, the edge is hidden and a node is created with the relationship symbol, plus two edges from this not and linking the source and the target of the relationship. This alternative representation is not specified by ArchiMate. It aims at making more explicit the underlying data model and to show that an ArchiMate relationship, as well as an ArchiCG edge, is in fact a typed object which can have data properties, and referencing two nodes, one being the source and the other being the target. Such a mode is proposed in order to prepare a future functionality concerning the ability to create and visualize object properties, i.e. typed references between ArchiMate model elements or relationships. Displaying object properties as arcs from the property owner to the reference object will be possible when activating the “Nodes” visual relation display mode.

Note: this functionality is available at this stage for experimentation and not yet that mature. It aims at showing what is "under the hood", i.e. the fact that relationships are data objects, unlike object properties supported by data schemas or RDF/OWL. In a near future, this functionality should be removed, while supporting display of object properties, binary relationships and n-ary relationships will be supported.


## Visual relation display mode

<img width="182" alt="image" src="https://github.com/user-attachments/assets/2dae96e0-0a78-40ec-8daa-228e38d89138">

This menu proposes “Nodes” visual mode or “Boxes” visual model. With “Nodes” mode, each node is associated an icon and a label displayed under the icon. With “Boxes” mode, each node is associated a box containing the label and the icon at the top left side of the box, as displayed on diagrams proposed by several modelling tools such as Archi. The “Boxes” mode is related to the export of a current graph as view, as the size of the boxes will be preserved for produced diagrams for Archi or ArchiCG.

At this stage, an issue exists when words in the label or when the label are too long. Then the label is going out of the box. This is due to the currently considered features of the used libraries. Usually, a label should not be too long for readability. Consequently, solving the issue is not currently considered as a priority. Also, addressing it automatically for each model element could be quite resource consuming at it should be addressed each time rendering a node. Let’s note that when exporting the view as diagram, the label remains usually in the box for ArchiCG, and in Enterprise Architect.

Visual Edge Display Mode: this mode allows to represent relationships as edges or as nodes (with two edges, “from” and “to”). Representing relationships as nodes is a way to highlight that a relationships is in fact an object with an identifier and properties, just as the model elements, and with two object properties, source and target.

We can imagine in future versions of ArchiCG to also include object properties and to visualize them, just as “source” and “target”, or to include not only binary relationships, but also n-aries relationships with edges from the relationship to the other model elements with indication of their roles in the relationship.

## Undo/Redo

<img width="180" alt="image" src="https://github.com/user-attachments/assets/a9d8ca9d-9428-40a1-a584-3f84fa51f69e">

This menu proposes to set ability to Undo/Redo to “On” or to “Off”. When “On”, it is possible to undo (Ctrl X) or redo (Ctrl Y) many (but not all) actions performed on the graph: moving, creating, deleting, hiding a graph element, changing a label (with Tag buttons), and rearranging a graph (collapse, expand). The menu also propose “Clear”, which consists in deleting the do/undo stack (so no more redo/undo done before clearing is available anymore).

The functionality is particularly helpful if willing to correct a mistake when tagging or deleting nodes
Let’s note that undo/redo for graph rearrangement is not working very well, and that creation of several nodes in one time (with Do button of the ArchiCGEditor tool) is split in several operations for the do/undo, and not in the single operation. So the functionality is subject to improvement and extension of the considered actions which are subject to do/undo.

## ArchiMate relationships rules

<img width="179" alt="image" src="https://github.com/user-attachments/assets/a8a9026d-eb47-49e3-adfe-1b56dcc9b327">

ArchiMate AllowedRelationship: clicking on this button creates when not existing and set the AllowedRelationship value to true or false. In addition, the color of allowed relationships is changed to green, the color of not allowed relationship is changed to red. Non ArchiMate relationships color is unchanged. This applies only to visible relationships.

E.g. applying the checker to the initially loaded graph, we can see that some of the relationships it contains are not allowed by ArchiMate.

## URL Navigation

<img width="181" alt="image" src="https://github.com/user-attachments/assets/74df09b4-5e32-4262-8a02-b7872ae525ba">

This allows to change mode related to being able by double clicking on a node to open the URL contains in the property “url” of the node. If the property doesn’t exist, nothing happens.

By default, it is not activated. Clicking on “Change mode” change the mode from “deactivated” to “activated” and from “activated” to “deactivated”. It is possible to change the name of the property containing the URL using the Navigation tool.

# Tools

<img width="125" alt="image" src="https://github.com/user-attachments/assets/8a4d00d3-de31-4819-9c9a-d75477396130">

Tools is a feature supports a modular approach and extensibility for ArchiCG.

It comes with a specific toolbar which appears on the Left Panel and provides access to particular functionalities. The initial panel is also the first tool proposed in the tool list, ArchiCGEditor.

## archicgEditor

The ArchiCGEditor default tool panel provides access to many command allowing to quickly manipulate the graph, being for filtering or for edition, as reflected in the next figure.

<img width="311" alt="image" src="https://github.com/user-attachments/assets/ca5a8e56-f588-4be7-9323-50c39367f44f">

The **“Create Node” button** creates a new node with Label and Node Type as defined in the panel. 

If no graph node selected or if several nodes are selected, the new created node is a top node. 

If one node is selected, the created node is a contained node of the selected node.

**With the “Do” button**, several nodes are created with the Node type indicated on the tool pan. 

The number of created nodes correspond to “Number of iterations”.

The label is constituted of the type name, followed with “-“and with a string having the length indicated in the pan, and a number created from the start, field and number of iterations field. 

For each iteration, the number is start+step*currentIteration, prefixed with as many “0” as needed for reaching length.

E.g. with start =1, step=2, length=3, number of iterations=3 and Node Type =”grouping”, 3 nodes will be created having for type “grouping” and with labels “groupin-001”, “grouping-003” and “grouping-005”. This functionality is useful when willing to create several nodes from ArchiCG, completing a legacy graph or creating it from scratch.

Note: other ways to quickly generate a graph including both nodes and edges are under study, being from legacy data (e.g. using CVS data) or from graph generators (e.g. for data generator for testing).
“Randomize” button allows to indicate if collapse or expand actions are to rearrange randomly the graph when performing changes on the graph or not.

**Hide and Delete **can be performed on what is selected, on what is unselected or on the whole (visible) graph (same commands than then on the menu “graph manipulation”).

**Label, Node type and Edge type **are fields linked to global variables, which are used by Tag buttons (applied on current selection) and “Create Nodes”.

Property Type and Property Value fields can be used together for creating a property with the indicated type and value on the selected nodes, or to remove a given property on the selected, unselected of all nodes having the same property name than the one indicated on the field “Property Type”. (This operation is currently no subject to Undo/Redo).

The **“Filter Expression” field ** allows to give an expression that will be used for selecting graph elements corresponding to this expression when clicking the associated “Select” button. The used language is the one coming Cytoscape.js, and is reflected on the section “Filtering with filter expression”.

The syntax of expressions is the one given by cytoscape.js. So let's refer to cytoscape.js (an hyperling is provided on the button of the toolbar) in order to see how to express the filters.

The buttons 'nodes', 'edges' and 'eles' are impacting the expression, by applying the filter described in expression to nodes, edges or elements. When 'non' is selected, the filter is applied to the whole graph.

Note: it is planned to assess introduction of other ways to filter, relying on graph query languages. If possible, it will be based on the emerging ISO standardized GQL. However, the idea is to wait for some on the shelves javascript components dealing with such languages in order to easily integrate them without too much development work.

## ACGTraversal

<img width="377" alt="image" src="https://github.com/user-attachments/assets/f90bc2f0-96a5-4dd9-b1d4-37f684b9ac45">

This is a search toolbar, based on graph specific algorithms, allowing to search and select neighbourhood and shortest path (cf. “Searching with graph analytics” for detailed usage description).

## ACGDegrees

This is a tool allowing to calculate the degrees (as defined by graph theory) of a node or of a set of nodes. This also shows the built in functionalities that Cytoscape.js provides to ArchiCG. Degrees calculation is a feature which can be used for more sophisticated analysis.
The toolbar allows to calculate degrees for:
* A single node. It provides degree, in degree out degree, including (IL) or not loops.
Let’s select a node and click on << Calculate from selected node.
* For a selection, all the visible graph or the full graph, the calculated degrees, including loops (IL) or not, are total, min and max degrees, plus min and max in and out degrees.

## PropertyColoredMap

Cf. Colorizing a graph according to the values of a given data property.

## Coloring
This tool provides a very simple feature: ability to choose a color to be applied to the background of the selected nodes.

<img width="913" alt="image" src="https://github.com/user-attachments/assets/451f159b-82f0-43df-94de-73a2c65c78ae">

<img width="905" alt="image" src="https://github.com/user-attachments/assets/a9b763b0-4cc9-45ff-b147-c104c0acfe3b">

It is planned to extend it in order to provide more features for changing the colours of graph elements, driven by the value it brings.
In the following figure, you can see the button for choosing the colour to be applied to a selection. Or this, click on the button for “Color for selected”, and it will make a colour chooser appear. Then select elements of the graph and click on the Tag button. It will change the background colour of expanded compound nodes.

## GraphAsMatrix
In graph theory and computer science, an adjacency matrix is a square matrix used to represent a finite graph. The elements of the matrix indicate whether pairs of vertices are adjacent or not in the graph. This is an alternative way to visualize a graph, preventing the “hairball” views, i.e. too many arcs on a graph making it difficult to visualize a graph. It not accurate for identifying paths between nodes, a matrix makes it easier to make visible other kinds of complex information, in particular when coupled with advanced interactive dynamic visualization.

<img width="932" alt="image" src="https://github.com/user-attachments/assets/eb5e6eb8-4a8a-4000-9de2-d3771d6acf7f">

The rational and approach are explained in the chapter “The Matrixes in ArchiCG”.
This is an alpha tool aiming at exploring how to make an accurate usage of such technics for supporting enterprise architects (and other stakeholders) activities.

When selecting it, the dedicated toolbar appears on the left pan, allowing to select the order which be used for the elements of the scales (mainly name at this stage). After selecting elements on the graph, it is then possible to click on the “Apply” button. A matrix will then be displayed on the central pan, replacing the graph. Clicking “Switch” allows to switch between graph and matrix representations.

The button “Matrix Kind” aims at selecting the kind of matrix to be created. At this stage, only one is proposed, “BOR” (Binary Oriented Relations matrix). Others will be proposed in the next versions.
The button “Include leaves” when selected indicates that lines are created even for nodes without outgoing relations (could be of use for analysis, and for future functionalities related to create relations directly by interacting with the matrix).

The button “Include roots” when selected indicates that column are created even for nodes without incoming relations (could be of use for analysis, and for future functionalities related to create relations directly by interacting with the matrix).

The buttons “Column order” and “Lines order” allow to select what defines the order of lines and columns: name, count or group.
*  “Name” corresponds to the label of the node.
* “Count” corresponds to the number of outgoing relations for the source nodes (lines), to the number of incoming relations for the target nodes (columns)
* “Group” is using a property named “” for the nodes

The following figure shows the resulting matrix, each colored square indicating that a relation or severall exist between the model element at the row level (source) and the model element at the column level (target), and the reverse.

For the current version:
* The matrix considers displayed model elements (nodes) and oriented relationships(edges), with source nodes at left side and target at the top side.
* Different colors reflects different numbers of relation, but the legend is not provided. When the mouse is over a cell, the number of relationships is displayed, and the source and target labels are highlighted (headers of line and columm
* On the top left side of the pane of the matrix, the kind of displayed matrix plus information about the displayed matrix are displayed. The intention is that it will be be part of futur exports as images or SVG, when the functionality will be provided, in order preventing producing matrixes without explicit description of what it contains. It indicates
* the kind of elements provided as source (lines) and target (columns), plus the considered type of relationships (all the visible ones per default, but it is possible to constraints the ones which are displayed)
* Value for cell colors indicate what was used in order to define the colors, by default the Number of relations, which is the only available for this version. Several others will be proposed in the next versions, such as value which allows to calculate the shortest path or any other relevant typed property for coloring the cells.
* display of roots or nodes

When clicking a cell, the number and the list of relationships is displayed.

Limitations

Currently, all the visible edges are considered, including those which are 1) collapsed edges, which are representing a set of edges between a source and a target in a more “condensed” way. 2) Edges between upper visible collapsed parents of contained elements. This makes the produced matrixes not always accurate. So when clicking a node, the list doesn’t consider the collapsed edges or edges created between upper visible collapsed parents of related nodes. 

This opens the question of distinguishing the actual relations and the edges which are not actual relations, created for simplified visualisations of the compound graphs representing the model.

When some nodes don’t have labels, no label is provided as line or column header. It should be managed for more visibility.

There is no way to distinguish in the production of the matrix between compound nodes and simple nodes on the matrix. There is also no way to distinguish between containments representing nested model elements (e.g. a model element within a package) or a composition relationship. This should be considered when building the matrix.

So at this stage, the matrix tool is mainly useable when having no collapsed edges and no edges derived from relationships between nested nodes within collapsed parents.

For responding to precise questions of an architect, it should be considered some types of model elements as sources and some types of model elements as target, and eventually some type(s) of relations or nesting. It is not possible to parameterize them from the matrix tool, the filtering is to be made before on the graph, showing only what we want to be considered.

Planned extensions
* Considerations of edges representing relationships and those resulting from graphs with some collapsing (cf. limitations)
* Ability to filter and address separately the edges resulting from collapsing
* Extended Dynamic filtering of the matrix content
* More choices for Rows/columns sorting
* Matrix for compound graphs with collapse and expand capabilities, similar to the graph one.
* More properties considered for values calculation or display at the intersection of the lines and columns.
* Parameterizing from the toolbar or from the palette which types of elements are in the matrix
* Integration of legends, which should be Property Coloring Tool similar…

## Fcose

Fcose is the main ArchiCG used layout among those proposed for Cytoscape.js.

<img width="998" alt="image" src="https://github.com/user-attachments/assets/b27b8721-84e1-49b0-a18a-198ac762788a">

“fCoSE (pron. "f-cosay", fast Compound Spring Embedder), is a faster version of our earlier compound spring embedder algorithm named CoSE, implemented as a Cytoscape.js extension by i-Vis Lab in Bilkent University… fCoSE layout algorithm combines the speed of spectral layout with the aesthetics of force-directed layout. fCoSE runs up to 2 times as fast as CoSE while achieving similar aesthetics.” (fCose GitHub project)
This Cytoscape.js layout extension comes with many options, which are not always easy to understand when willing to parameter it properly for usage with ArchiCG, despite some online demonstrators. Default options are:
* Qu* ality: "default"- Use random node positions at beginning of layout if this is set to false, then quality option must be "proof". Possible values are 1)'draft' which only applies spectral layout 2)'default' which improves the quality with incremental layout (fast cooling rate) 3) 'proof' which improves the quality with incremental layout (slow cooling rate)
* Randomize: true - Whether or not to animate the layout
* Animate: true - Duration of animation in ms, if enabled animationDuration: 1000
* Easing of animation, if enabled animationEasing: undefined
* Fit: true - Fit the viewport to the repositioned nodes
* Padding: 30- Padding around layout
* NodeDimensionsIncludeLabels: false - Whether to include labels in node dimensions. Valid in "proof" quality
* UniformNodeDimensions: false - Whether or not simple nodes (non-compound nodes) are of uniform dimensions
* PackComponents: true - Whether to pack disconnected components - Cytoscape-layout-utilities extension should be registered and initialized
* step: "all"- Layout step - all, transformed, enforced, cose - for debug purpose only
/* spectral layout options */
* samplingType: true -False for random, true for greedy sampling
* sampleSize: 25 - Sample size to construct distance matrix
* nodeSeparation: 75 - Separation amount between nodes
* piTol: 0.0000001- Power iteration tolerance
/* incremental layout options */
* nodeRepulsion: node => 4500 - Node repulsion (non overlapping) multiplier
* idealEdgeLength: edge => 50 - Ideal edge (non nested) length
* edgeElasticity: edge => 0.45 - Divisor to compute edge forces
* nestingFactor: 0.1 - Nesting factor (multiplier) to compute ideal edge length for nested edges
* numIter: 2500 -Maximum number of iterations to perform - this is a suggested value and might be adjusted by the algorithm as required
* tile: true – for enabling tiling
* tilingPaddingVertical: 10 - Represents the amount of the vertical space to put between the zero degree members during the tiling operation(can also be a function)
* tilingPaddingHorizontal: 10 - Represents the amount of the horizontal space to put between the zero degree members during the tiling operation(can also be a function)
* gravity: 0.25 - Gravity force (constant)
* gravityRangeCompound: 1.5 - // Gravity range (constant) for compounds
* gravityCompound: 1.0 - Gravity force (constant) for compounds
* gravityRange: 3.8 -Gravity range (constant)
* initialEnergyOnIncremental: 0.3 - Initial cooling factor for incremental layout
/* constraint options */
* fixedNodeConstraint: undefined - Fix desired nodes to predefined positions
* [{nodeId: 'n1', position: {x: 100, y: 200}}, {...}]
* alignmentConstraint: undefined - Align desired nodes in vertical/horizontal direction
* {vertical: [['n1', 'n2'], [...]], horizontal: [['n2', 'n4'], [...]]}
* relativePlacementConstraint: undefined - // Place two nodes relatively in vertical/horizontal direction
* [{top: 'n1', bottom: 'n2', gap: 100}, {left: 'n3', right: 'n4', gap: 75}, {...}]

Note: fixed node constraints are widely used for producing ArchiCG animations.

The goal of this tool is to be able to modify and to apply Fcose parameters, in order to experiment the effect. It is targeted to be able to save and to load the defined options in order the users to parameter Fcose layout as they wish, without having to program. It will also be possible sharing the parameterization files between users.

Note: as this time, “Import” and “Export” are not yet implemented, it will in a future version.
All the parameters are those provided in the options which can be defined for Fcose. The initial value are the default values for these parameters.

When modified, it is possible them to “save” them: they will replace the current parameters for Fcose for the current running ArchiCG session (i.e. till it will be closed or reloaded with the Web navigator).

The initial default values can be restored using the button “Restore default”.

“Run” will apply the layout on the current graph. It allows to see the differences coming from the change made on the parameters.
Those parameters are documented on the Fcose GitHub project, but is not so easy to clearly understand what their effect are. Making it possible to experiment before to keep the proper configuration is the intent of the Fcose tool.

This tool is more a utility for helping assessing and parameterizing the layout algorithm used for compound graphs.

## URLNavigation

This tools aims at activating URL navigation and at indicating which property of nodes or edges is to be used for navigation.

<img width="345" alt="image" src="https://github.com/user-attachments/assets/f055cd7f-53b8-4e13-be00-ff6fcba9bc12">

By default, the navigation is not activated. This is due in particular to the potential security constraints making navigation to external resources forbidden. It can be activated (and deactivated) using the top menu Parameters>>URL Navigation.

The button “Activate Navigation” is an alternative way to activate the navigation, the other being the parameters>>URL menu.

The field “URL property” allows to change the name of the property used in order to find the URL which will be open by double clicking. Let’s click on >> in order to register the change.

## Timeline

This tool aims at exploring time aspect with Enterprise Architecture and ArchiCG.

<img width="310" alt="image" src="https://github.com/user-attachments/assets/3ab17f0f-817b-4dc1-8cd4-4c480594b506">

This first alpha version proposes a pane with a selector for each time related properties: planned start and end data, and actual start and end data, with a proposed default and only proposed names “plan_start_date”, “plan_end_date”, “actual_start_date” and “actual_end_date”.
When pushing “Apply” button, it creates the timeline with as content all the model elements which have these two values fulfilled. The format must be aaaa-mm-dd (aaaa for year, mm for month and dd for day). In order to display or to hide it, the “Show” button is to be used.

<img width="773" alt="image" src="https://github.com/user-attachments/assets/5678daea-875c-4a21-9901-d900d23cd173">

The timeline is the integration of the timeline of vis.js. When having the mouse over the timeline and rolling down or up, it changes the time scale. When clicking on the timeline having the click button down, it is possible to make the timescale moving back in the past of forward in the future.

The size of the timeline feature is 25% of the height. When many elements, it is possible to make the timescale move up or down when overflow.

The current version is alpha.

New features will be added driven by value creation, relying on the visualisation component integrated so far and being a basis for capturing needs.

## Complexity

<img width="514" alt="image" src="https://github.com/user-attachments/assets/60f06a45-731b-4f52-917f-63e32800e5ac">

This tools aims at introducing a set of icons with a dedicated palette in order to illustrate the complexity of the current digital world and of the current products which are connected all along their lifecycle, being physically or virtually.

It allow to illustrate automotive industry, space industry, civilian aeronautic industry, town surveillance ... but also the main software product and industrial approach related to product data.

The current version if alpha.

Introduction of such a tool aims at studying the extension of Architectural Description Language for the description of complex digital emerging landscapes, both for semantic cartography and story telling.
On the current version, a timeline is created indicating nested programs, projects and work packages, those available on the models which have the appropriate time properties indicated just before.

We can interact with the proposed objects, and it should be possible to couple the graph elements and the timeline elements. It is also plan to study different coupling models providing relevant and innovative analysis capabilities to architects or analysts.

## PivotTable

<img width="773" alt="image" src="https://github.com/user-attachments/assets/71fd55d3-2c17-463f-a292-f693745d3a49">

PivotTable tool is about taking advantage of a javascript library dedicated to pivot table, for displaying matrixes or pivot table from the compound graph.

The current version is alpha.

The potential usage for graph representation as matrix will be explored but also as way to perform some analytics relying on pivot table, similar to what worksheet office solutions provide.

At this stage the associated toolbar associated is minimalistic.

<img width="315" alt="image" src="https://github.com/user-attachments/assets/e83e3322-b450-4bb6-863f-d3e5cde166fe">

The "Apply" button calculate a pivot table calculating the number of relationships between nodes, while the "Show" button is used to show on and show off the resulting pivot table, displayed below the graph.

