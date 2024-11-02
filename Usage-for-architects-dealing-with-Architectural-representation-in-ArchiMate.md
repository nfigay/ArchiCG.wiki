ArchiCG provides a way to represent an ArchiMate model as a compound interactive graph, with as underlying metamodel respectively nodes and edges which are respectively typed with ArchiMate element types and ArchiMate relationship types.

From a visual point of view, the rendering of nodes is made by using an icon with the symbols defined for model elements by ArchiMate. Concerning the edges, they are rendered as arcs with the same visual representation which is specified for the different kinds of relationships.

<img width="1234" alt="image" src="https://github.com/user-attachments/assets/b1dd9b3e-99e8-4421-bf37-384fc658a2de">

All ArchiMate constructs can be represented, except relationships between a model element and a relationship. The constraints related to ArchiMate relationships are not enforced by the ArchiMateCG for this version.

The model provided when opening ArchiMateCG provided an architectural representation of ArchiMateCG in ArchiMate, using ArchiMate visual symbols for model elements (nodes) and relationships (edges).

Nodes with a black square are compound nodes: they can be expanded in order to show model elements they contain, or reflecting composition relationship, or reflecting containment only (mainly for physical model containments).

E.g. the different figures show the “ArchiMateCG Features” compound node with all the menus, represented as ArchiMate Grouping, which will contain one ArchiMate application function per menu item.


So visual mining is possible combining nodes and edges collapsing and expanding, filtering, locking, grabbing and removing. It is also possible to add new model elements to the cartography, being nodes or edges, collapsed or expanded.
Let’s note that all the icons are SVG icons, and that they are hardcoded. It is due to the adopted design principles driven by security constraints.

The next figure shows a fully collapsed ArchimateCG model.

<img width="718" alt="image" src="https://github.com/user-attachments/assets/2e250ff7-122d-4043-a51f-449eaf4a66de">

The following figure shows the same graph after expanding the “ArchimateCG Features” compound node

<img width="740" alt="image" src="https://github.com/user-attachments/assets/36f77401-1aa2-40e9-952c-93eec58f6f2d">

Then we can see the same graph after expanding all the "ArchiMateCG Features" sub compound nodes

<img width="796" alt="image" src="https://github.com/user-attachments/assets/75fe79dd-0501-43f4-b58f-f82cfe607da7">

ArchiMateCG also provides some visual modelling constructs which are not part of the visual language. It provides meta-concepts and group of elements, such as viewpoints, not defined types, extensions supported by ArchiMateCG, Relation constructs, ArchiMateCG Metamodel, layer, models, folders or packages. They are represented in the same order in the next figure.

<img width="745" alt="image" src="https://github.com/user-attachments/assets/c9aae916-dab3-42bc-b245-a95815aa6b0e">

Some other visual elements available are proposed, as Archi notes, ArchiMate groups, ArchiMate views and Archi drawings. 

<img width="339" alt="image" src="https://github.com/user-attachments/assets/d1f6593f-4057-4e79-ab9e-42ff94610256">

Finally some extensions are proposed for ArchiMate stakeholders and other ArchiMate constructs with the Complexity Palette. Here is the exemple for stakeholders.

<img width="337" alt="image" src="https://github.com/user-attachments/assets/0b216594-9039-45f2-b7b2-6b7abbc76463">

So the produced models can also provide complementary information to architects, concerning the physical breakdown structure of models and the logical organisations of views by means of viewpoints.

The underlying implementation metamodel is an extension of the metamodel of Cytoscape.js, which is the software component used for Compound Graph Visualisation and Graph Processing:
* All nodes and edges come with a “Type” property, which is given an ArchiMate type or ArchiMateCG complementary type.
* Compound nodes are extended for Composite nodes, with a component node being the parent of a composite node, composite and component typing depending on an existing composition relationship represented by an edge, and reference with the object property “parentRelationId”.

<img width="825" alt="image" src="https://github.com/user-attachments/assets/aeedaf5f-3fb7-45bb-bd0d-a59a8f778c21">

The serialization formats used for data import/export and file saving are all based on this information model, which also indicate how ArchiCG extended Cytoscape.js.

ArchiCG has been iteratively developed in an agile way through several iterations with continuous extension and assessment of Interoperability and value creation.








