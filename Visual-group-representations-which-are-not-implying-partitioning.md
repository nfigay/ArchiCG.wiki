Compound graphs are quite relevant when willing to represent hierarchies, each node having at the maximum one parent node.

It is suited for representing containments and composition relationships. 

But how to deal for representing multiple categorizations simultaneously or aggregation? Compound nodes as implemented by the used graph libraries is not suited for such a purpose.

A Cytoscape plugin exists, called “bubblesets”, which allows to define and visually represents sets which are grouping several nodes and can intersect with other sets. 

The usage and integration is being studied and assessed in order to be integrated with ArchiCG. 

At this stage, several issues have been identified and are being addressed, in order to be able to make some proposal which will then will have to be assessed in terms of value creation for the ArchiMateCG users, in particular the architects.

The two following figures (gif files you can save on your disk to see the animation) are showing how it allows drawing sets 1) with the ability to aggregate them using drag and drop 2) combining compound nodes and bubble sets 3) with two sets having an intersection.

<img width="864" alt="image" src="https://github.com/user-attachments/assets/356abbe7-cbd8-4e7e-9afe-bcf5c974ad60">

Note: In parallel, there is assessment of other open source and free libraries proposing similar feature. On library in Python, NetworkX, with a port on JavaScript which is unfortunately partial and without the expected feature. What can also investigated is Venn diagrams drawing solutions such as Interactivenn. The following figure shows what can be represented with those tools.

<img width="871" alt="image" src="https://github.com/user-attachments/assets/020b9a81-54b9-4b77-bab5-7d752a8db0b1">

Note: it should be consider that others ways could be envisaged for aggregation visualisation.


