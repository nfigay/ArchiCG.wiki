# Usage and limitations of compound graphs
* Experimentations and prototyping raised several questions concerning how to deal with compound graphs, such as:
* Distinction of edges representing actual ArchiMate relationships and edges created from collapsing actions on the graph (cf. Limitations)
* Creation of collapsible matrixes representing compound graphs
* Relevance of relations between nodes which are not at the same level of decomposition for an architectural representation of an enterprise. What should be allowed or not, and to enforce or check it for working on valid models?
* How to deal with objects associated to the boundary of an element, e.g. entry points, as supported by languages such as UML2 and SysML? It is relevant in particular when having to define a path implying to “enter in” and to “go out of” the considered compound element. E.g. entry points where a service can be accessed for an application.
# Semantic cartography
* Alignment between the structure of visualization means and underlying semantic and data structure.
* Enterprise landscape analytics and associated relevant dynamic interactive visualizations.
* What should be the invariant part of a landscape, where various information are projected?
* What should be the role of visual groups if used in addition to nesting?
* Can we apply the approach to something else than Enterprise Architecture and ArchiMate?
Enterprise Architecture
* What is the value creation for enterprise architecture practices and associated processes?
* Semantic Enterprise Cartography for people, teams or the whole organization? Process of data acquisition with the accurate quality, i.e. accuracy and veracity?
Interoperability
* How to model with ArchiMate the context where interoperability must occur, for end to end applications supporting end to end collaborations between collaborating enterprises with their own internal processes and applications realizations and infrastructures?
* How to ensure flows between ArchiMateCG and the different enterprise data repositories without loss of information?
* Interchange of a model represented by simple flat graphs (LPG), compound graphs (Cytoscape) and system modeling languages? E.g. it was identified that an ArchiMate relation between a model element and a relation can’t be represented by a node or an edge of a graph. It was also identified that unlike SysML or UML2, it is not possible to define model elements associated to a boundary. Can we elaborate on the practices for building interoperability and preventing silos from the analysis of the encountered problems, e.g. providing some patterns and ant-patterns