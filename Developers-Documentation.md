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

## W2ui.js

## Others
