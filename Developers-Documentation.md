# Introduction

### General Principles

ArchiCG is designed as an **open-source tool** following **web standards** (HTML, CSS, JavaScript, SVG, DOM). It enables **semantic mapping** in a **shared context**, focusing on a **user-centered interface** for semantic visualization and data aggregation. The goal is to act as a **proof of concept** and **proof of value** for semantic mapping, rather than as an industrial-scale product with extensive data volume handling.

### Technical Constraints

1. **No installation required**: ArchiCG operates directly in a web browser, with no need for software installation or network communication, ensuring that data remains local.
2. **No server dependency**: While the tool can be hosted, it does not require a server for its use.
3. **Fast development**: The tool reuses existing components for interactive graph display and UI creation, optimizing development time.

### Technical Choices

1. **HTML + JavaScript + CSS + SVG + DOM**: These standards enable ArchiCG to be an independent, executable application in any modern web browser.
2. **Vanilla JavaScript**: By avoiding dynamic modules, the code remains compatible with local execution without server dependency.
3. **Libraries**:
   - **Cytoscape.js** for interactive visualization of composite graphs.
   - **W2UI.js** for user interface management.
   - Other libraries can be added as specific functions are needed.

### Code Architecture

1. **No JavaScript modules**: All required files are statically imported in HTML.
2. **Tools**: Functional modules that allow ArchiCG to be extended by:
   - **Additional functionalities**,
   - **Specialized palettes** for certain languages or **complementary menus**,
   - "Tools" are independent and imported individually, minimizing dependencies.

### Re-engineering Opportunities

1. **Refactoring and code structure**:
   - As files increase in size, **better structuring** and **modularization** of the code could simplify maintenance.
2. **Improved documentation**:
   - **Automated documentation generation** will enhance the understanding of technical choices and features.
3. **Script optimization**:
   - Using **Webpack** to reduce script size and improve performance.
4. **Planning for version 2**:
   - Expanding the architecture to address new constraints, including:
     - Use of **CSS2 styles** for icons,
     - **Access to distributed resources** on the Web,
     - **Stream-based** data management in place of static files.

This documentation serves as a foundation for structuring, developing, and envisioning ArchiCG's re-engineering, ensuring maintainability and facilitating future expansion.

# Components

## Cytoscape.js
### Cytoscape.js Overview

**Cytoscape.js** is a powerful, open-source JavaScript library for graph and network visualization. Primarily designed for creating and rendering complex graphs, it supports a range of features including interactive graph visualization, layout algorithms, and customizable styling, making it widely useful in domains like bioinformatics, data science, and the semantic web.

#### Compound Graphs and `compound-collapse` Extension

For managing **compound graphs** (graphs with nested sub-graphs, or "parent-child" relationships), Cytoscape.js offers the `compound-collapse` extension, which allows users to collapse and expand compound nodes. This feature is useful for simplifying large, complex graphs by selectively hiding or showing details, improving readability and focus.

**This extension availability was the main motivation for starting the development of ArchiCG, as ability to deal with nodes containing other graphs and allowing to draw them with accurate layout was not found in any other solution developed for the Web only.**

#### Added Value

1. **Interactivity and Customization**: Cytoscape.js supports rich, interactive features, such as drag-and-drop, zoom, pan, and animated transitions. Custom styles can be applied to nodes and edges, allowing for highly personalized graph appearances.
  
2. **Graph Algorithms**: Cytoscape.js includes several essential graph algorithms (e.g., shortest path, spanning trees), which are valuable for tasks like data exploration, pattern recognition, and graph manipulation.

3. **Compound Graph Support**: With extensions like `compound-collapse`, Cytoscape.js effectively handles complex, hierarchical graph structures, allowing users to manipulate nested graphs efficiently.

4. **Querying and Filtering**: Through its API, Cytoscape.js enables graph querying and filtering, making it adaptable to use cases that require specific sub-graphs or data elements to be identified and displayed.

#### Potential Drawbacks

1. **Limited Extensibility**: While Cytoscape.js is flexible, its internal architecture can make it challenging to add or modify core features, particularly for advanced use cases or custom requirements.

2. **Dependency on Third-Party Extensions**: Some advanced features like querying and filtering may require dependencies, which could introduce additional maintenance concerns or compatibility issues.

3. **Performance on Large Graphs**: Although Cytoscape.js is more performant than typical diagramming libraries, it may struggle with very large graphs, resulting in sluggish interactions and longer load times.

4. **Learning Curve**: Due to its comprehensive functionality, Cytoscape.js may have a steeper learning curve for developers, especially when trying to optimize performance or integrate custom extensions.

In summary, Cytoscape.js is a highly capable tool for graph visualization and manipulation, with substantial built-in functionality and algorithm support. However, for extremely large datasets or specialized extensions, some performance and extensibility limitations may arise.


## W2ui.js

## Others
