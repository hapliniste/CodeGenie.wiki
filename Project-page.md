## /project Page

### Overview

The `/project` page displays project information and provides an interface for managing and navigating the [[appComponents]] hierarchy within a project.

The page will display the project information at the top and have a node hierarchy of appComponents in the content area. Each appComponent has a parent (either null or the id of the parent component), which is used to create fluid links between the appComponents placed in a tree structure.

### Features

1. **Collapsible Tree**: Displays the appComponents hierarchy in an expandable and collapsible tree view.
2. **Search and Filter**: Enables users to quickly find appComponents by name, description, or other properties and apply filters to display specific appComponents.
3. **Visual Indicators**: Uses icons, colors, or labels to show appComponent's status (incomplete, tests pass, tests fail)

### Layout

- Project info displayed at the top of the page
- Node hierarchy of appComponents presented in the content area
- Each appComponent node contains a parent (either null or the id of the parent component) to create fluid links between appComponents in a tree structure