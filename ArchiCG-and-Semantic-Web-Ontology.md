# Introduction: the motivation
Using the OWL export produces an OWL representation of the selection relying on the JSON LD syntax. It can then be used in many ways:
* As semantic annotations of an HTML document according to Linked Data practices
* As a set of individuals to be used commonly with an OWL representation derived from ArchiMate, which will allow to take advantage of logical validation, inferencing of links (typing, object properties, etc.) based on rules related to ArchiMate and/or considered extensions/complementary ontologies (with mapping rules, based on equivalence and subsumption).

The potential intended usages with value creation are:
* logical model validation,
* automated completion of models based on rules and inferences created by inference engine
* Semantic validation of various extensions based on sets of specialization, object/data properties and associated rules.
* Translation from ArchiMate to other languages based on semantic equivalences and subsumptions.
* Semantic aggregations of multiple domain languages, including those which specialize subset of the ArchiMate language (e.g. BPMN for business processes)

# Usage with Protégé standalone (i.e. without a predefined ontology derived from the ArchiMate language)

1. Loading
1. Navigating
1. Graph visualization and querying with Ontograph
1. Querying with DL queries

As illustration, the ArchiCG graph model opened when starting ArchiCG, which provides an ArchiCG architectural description of ArchiCG itself, was exported in OWL.

![image](https://github.com/user-attachments/assets/a5083137-b41c-4ade-8600-915329b181f5)

![image](https://github.com/user-attachments/assets/db2e14c4-2fc3-4170-ab4b-ccaa0dd2a6a6)

Once the file saved, you can open it with Protégé, which correspond to the loading.

![image](https://github.com/user-attachments/assets/22e8d926-c769-411e-b15f-e9f04e2eaf49)

![image](https://github.com/user-attachments/assets/ea1f565d-3a57-4ea9-83bf-bf1a0a0c74e7)

It is then possible to take advantage of Protégé functionalities, related to reasoning (by mean of reasoning engine plugins, e.g. the one based on Pellet) or visualisation of an ontology as a graph (by mean of Ontograph Protégé plugin). Descriptive Logic queries (or DL queries) as enabled by the usage of a reasoning engine or Visualisation with Ontograph. Next figures illustrate those usage.

![image](https://github.com/user-attachments/assets/38edac77-139c-4d34-b45d-3f92670dd32b)


![image](https://github.com/user-attachments/assets/43aefba9-5f2c-4567-a770-591fc806e134)

Here we just have the data corresponding to a given model, but don’t have all the description of the ArchiMate language consisting in an ontology, i.e. a set of OWL classes, Properties and rules describing the language constructs. Having such a description will leverage usage of the model as an ontology, by providing many rules allowing to validate the model, or to ensure complementary rule based inferences enabled by the reasoning engine.

# Usage with Protégé with a predefined ontology (i.e. with a predefined ontology derived from the ArchiMate language).

1. Loading
1. Launching the reasoner
1. Querying with DL Queries
1. Exporting inferenced in a new model
1. Loading the completed model
1. Navigating
1. Graph visualization and querying with Ontograph
1. Querying with DL queries or SparQL

The following figure illustrates what an ArchiMate definition in OWL could looks like.

![image](https://github.com/user-attachments/assets/eea77f19-472a-411c-83c3-e7e412b2fb60)

They can be more or less complete, including or not structural and semantic rules, including or not the definition of the language constructs, containing or not ArchiMate concepts which are not part of the visual language, or finally being formalized to such or such OWL profile, each profile proposed by OWL being dedicated to such or such family of technologies with different performances, but also with specific constraints on the OWL language constructs to be used. Let’s consider OWL specifications or tutorials for knowing more about it.

# The ArchiMate ontologies provided with ArchiCG

Several formalizations of ArchiMate in OWL have been produced over the time with various purpose. Let's contact Dr Nicolas Figay through Github.

# Perspectives of evolution for ArchiCG

* Usage taking advantage of inferencing (make some implicit links explicit based on rules and using reasoning, before to apply traversal of graphs for calculating weights, distances, etc. It implies that it should be possible to import OWL files containing ArchiMate constructs typed individuals in ArchiCG
* Decorating a compound graph with object properties defined by ontologies…

# Exploring time aspect with Enterprise Architecture and ArchiCG

The question arises concerning how to deal with time when working with ArchiMate, as it is all about support continuous transformation of the enterprise, relying on a set of strategic roadmaps and derived portfolio of projects for their realizations. 

The work-package ArchiMate modeling construct is the one allowing to capture elements which can be included in a planning, with start and end dates, planned or actual. 

Then the “Plateau” ArchiMate modeling construct is about the construction of a persistent boundary per project, stating what the starting situation for the considered working landscape elements is, and what the targeted situation is. 

Then some work can be elaborated having in mind what is expected and why. 

Because the plateaus are defined within the whole enterprise landscape, it allows to identify all the stakeholders and all the required contributors to the success of the project, and the complete environment where each plateau stands, with interfaces and containments. 

So information about roadmaps can also be reflected on timelines, which should encompasses all the related projects. Finally, we can capture time related information for any item composing the whole landscape of the enterprise, such as effectivity per date or applicability per date.

In ArchiMateCG, timeline tool is about the exploration of what can be done coupling the dynamic and interactive compound graph realizing ab Architectural Description using the ArchiMate visual modeling language, and a dynamic interactive timeline feature where we can represent all the time related elements of the model, in a way it allows to create value by better visualizing and analyzing the temporal aspect of enterprise transformations.

The questions which can be raised (visual mining) and analysis which can be performed (graph analytics) are various and numerous.
The Timeline tool aims at exploring the potential of associating these features in order to create value for the architects, supporting the needs for their activities, but also any other stakeholders which can take benefits of exploring the landscape where they stand, taking into consideration its continuous evolution and transformation for synchronizing activities.

# Future Features

If only few imports and exports were made available so far, it is planned to continuously extend them, relying on state of the art innovations in terms of data exchange and aggregation and value creation.
The current backlog contains:

* Import of OWL for decorating the ArchiMateCG compound graphs or enriching them with inferrenced relations.
* Export relying on Open Exchange Format for ArchiMate
* Import/Export in XMI considering the ArchiMate representation over UML2/SysML defined with the Polyglot hypermodel for Interoperability
* Import/Export for Vaticle considering the ArchiMate representation over hypergraph defined with the Polyglot hypermodel for Interoperability
* Import of schemas for adding properties sets to the graph
* Integration of object properties with alternative graph representation displaying typed links and not relationships.
* Import of ontologies for enrichment of the graph element properties and specializations relying on legacy taxonomies.
* Creating a visual mode allowing to display object properties as edges, while ArchiMate relationships will be represented as nodes with edges pointing source and target, and edge create from a node to its parent.
* A new tool for visual group representations which are not implying partitioning
* An animation tool for storytelling and demonstration scenarios
* Dedicated algorithms for shortest path responding to Architect specific questions

![image](https://github.com/user-attachments/assets/86ad461d-00dd-4a3d-b918-ac05a6b84c9e)

