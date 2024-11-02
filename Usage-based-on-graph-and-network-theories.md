A few functionalities have been provided so far taking advantage of those provided by Cytoscape.js.

# Filtering with filter expression

A field is provided to provide an expression from which some nodes and edges will be selected. Several filters can be applied successively, without deselecting the result of the previous research.


The filtering expressions are the same as those defined by Cytoscape.js.
It can concern nodes or edges, and some condition on data properties. “node” or “edge” are to be indicated if the nature of the graph element is a filter. * is used for both nodes and edges.

Properties are indicated encapsulated by [].

The property name is given, with the comparison expression (=; >, <, >=, <=, and the considered value between quotes.

E.g. node[name = "Jerry"]

#id matches elements with the same matching Id.

Concerning data properties, the following can be used:
* [name] Matches elements if they have the specified data attribute defined, i.e. not undefined (e.g. [foo] for an attribute named “foo”). Here, null is considered a defined value.
* [^name] Matches elements if the specified data attribute is not defined, i.e. undefined (e.g [^foo]). Here, null is considered a defined value.
* [?name] Matches elements if the specified data attribute is a truthy value (e.g. [?foo]).
* [!name] Matches elements if the specified data attribute is a falsy value (e.g. [!foo]).
* [name = value] Matches elements if their data attribute matches a specified value (e.g. [foo = 'bar'] or [num = 2]).
* [name != value] Matches elements if their data attribute doesn’t match a specified value (e.g. [foo != 'bar'] or [num != 2]).
* [name > value] Matches elements if their data attribute is greater than a specified value (e.g. [foo > 'bar'] or [num > 2]).
* [name >= value] Matches elements if their data attribute is greater than or equal to a specified value (e.g. [foo >= 'bar'] or [num >= 2]).
* [name < value] Matches elements if their data attribute is less than a specified value (e.g. [foo < 'bar'] or [num < 2]).
* [name <= value] Matches elements if their data attribute is less than or equal to a specified value (e.g. [foo <= 'bar'] or [num <= 2]).
* [name *= value] Matches elements if their data attribute contains the specified value as a substring (e.g. [foo *= 'bar']).
* [name ^= value] Matches elements if their data attribute starts with the specified value (e.g. [foo ^= 'bar']).
* [name $= value] Matches elements if their data attribute ends with the specified value (e.g. [foo $= 'bar']).
* [name.0 = value] Matches elements if their data attribute is an array and the element at the defined index matches a specified value (e.g. [foo.0 = 'bar']).
* [name.property = value] Matches elements if their data attribute is an object and the property with the defined name matches a specified value (e.g. [foo.bar = 'baz']).
* @ (data attribute operator modifier) Prepended to an operator so that is case insensitive (e.g. [foo @$= 'ar'], [foo @>= 'a'], [foo @= 'bar'])
* ! (data attribute operator modifier) Prepended to an operator so that it is negated (e.g. [foo !$= 'ar'], [foo !>= 'a'])

Concerning compound nodes:

* “>”(child selector) Matches direct children of the parent node (e.g. node > node).
* $ (subject selector) Sets the subject of the selector (e.g. $node > node to select the parent nodes instead of the children). 
* :parent : Matches parent nodes (they have one or more child nodes). 
* :childless : Matches childless nodes (they have zero child nodes). 
* :child or :nonorphan: Matches child nodes (they each have a parent). 
* :orphan : Matches orphan nodes (they each have no parent). 
* :compound : Matches parent nodes. Also matches edges connected to parent nodes (they each have at least one parent node among source and target).

Edges:

* :loop : Matches loop edges (same source as target). 
* :simple : Matches simple edges (i.e. as would be in a simple graph, different source as target).

Note 1: when there is an error in the expression, all the visible nodes are selected. Deselect by clicking on the graph zone with node graph element.

Note 2: successive filtering are cumulative in terms of selection

Note 3: selection by filtering can be combined with graph operations for removing, locking, hiding, grouping with a compound node or tagging.

Some examples:

* Childless nodes

![image](https://github.com/user-attachments/assets/a5a51604-5197-46b0-b4c7-738d428bc4ae)

* Compound

![image](https://github.com/user-attachments/assets/c503cefc-c1da-4339-9970-bcd7f1cf17cb)

