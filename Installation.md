# Installing or launching ArchiCG

ArchiCG download can be done:
1. Downloading the code on you machine
2. Downloading dedicated zip archives made available for specific versions or configuration (TBD)

The files are to be installed in a given target root repository. The application is launched by opening the “ArchiCG Graph Viewer and Analyzer.html” with Web browser (a recent version of Google Chrome is preferred, but should work as well with Safari, Internet Explorer, Microsoft Edge or Firefox as soon as supporting properly JavaScript and SVG – no compatibility matrix realized at this time but no major issues encountered so far)

An alternative way to launch the viewer without installation is to access it [Online](https://nfigay.github.io/ArchiCG/ArchiCG%20Viewer%20and%20Analyzer.html) or from the [Github Page Index.html](https://nfigay.github.io/ArchiCG/) which also provides an online pointer.

Let's consider that ArchiCG is a full static html application which can be easily served by Github Page, but could also be embedded in many modern content servers sur as Google Site, Confluence, etc. Several deployment strategies depending on security and infrastructure context, which will be detailed in dedicated sections of the documentation.

# First time you launch ArchiCG

When opened, the working environment interface appears with as default open graph the one representing the ArchiMateCG architecture as an interactive compound graph ready to be navigated.

![](https://github.com/nfigay/ArchiCG/blob/main/img/ArchiCGWorksheet/LaunchingArchiCG.png)

The working environment is divided into the following sections:
* The graph visualisation panel. By default, it is positioned on the centre and named “Cytoscape”.
* The Tool panel. It is positioned on the left. By default, it contains the ArchiCGEditor tool panel, which provides buttons and parameters in dedicated fields for acting on the graph for various editing actions such as creating, hiding or removing graph elements, tagging nodes or edges with labels or ArchiCG types, searching and selecting nodes by applying a filter expression. It also contains selection widgets for activating Randomization of automated compound graph layout, Drag and Drop (Button “DaD”) for grouping nodes for containments (compound nodes) and for drawing edges (Button Edge Draw). The Toolbar of the panel changes when selecting another tool in the Tools menu, such as ArchiCG Editor (default), Colored Map, Viewpoints, Coloring, Animated Demonstration and ACG Analytics. The functionalities made available through these toolbars are described later in the guideline.
* The palette panel. It is positioned on the right side, and proposes a set of icons grouped per ArchiMate layers for ArchiMate modeling constructs, enriched by some ArchiCG complementary modeling constructs icons specific to ArchiCG for reflecting structural representation of the physical (folders, packages) and logical (views, viewpoints) ArchiMate model structures. It also includes sets of specialization for some given ArchiMate modeling constructs, relying on ArchiMate specifications for extensibility based on specializations. The palette can be filtered by applying globally a viewpoint (cf. Tools). Using Shift DblClick, it allows to filter visibility of the different kind of nodes or edges.
* The properties panel. By default, it is positioned at the bottom. Different folders are proposed to group the displayed properties: label and Description, EA properties, CG Properties, Visual Properties.

The different panels can be rearranged by dragging their frontiers in order to change the sizes of the panels.

In addition, a menu is proposed on top of the screen allowing you to launch various commands.

![](https://github.com/nfigay/ArchiCG/blob/main/img/ArchiCGWorksheet/archiCGMenu.png)

The functionalities made available through this menu are described in the next chapter.
