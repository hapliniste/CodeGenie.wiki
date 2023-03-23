# AppComponent

## Overview

`AppComponent` represents a single application component within a project. It serves as a building block for organizing and structuring the project's elements. Each `AppComponent` has a name, a set of associated files (description, user story, test case, and code), and a reference to its parent component.

## Features

1. **Name**: A short, descriptive name that identifies the app component and its purpose within the project.
2. **Associated Files**: Each app component contains four associated files: description, user story, test case, and code. These files provide context, requirements, and implementation details for the app component.
3. **Parent Reference**: App components reference their parent component, allowing for the creation of a tree structure that represents the project's organization.
4. **Context Files**: A horizontal list of icons representing files from other app components (mainly the parent component, but also others). These files are toggleable on click and offer a right-click menu with functions to manage their size (summarize, keep public methods, keep comments, etc.).
5. **File Preview**: Clicking on a file icon in the app component will open its content in a separate pane for easy viewing and editing.

## Layout

- The app component's name is displayed at the top
- Below the name, a horizontal list of "context files" serves as a reference for the generation of the app component files
- App component files are displayed as a horizontal grid with four icons (description, user story, test case, and code) on the left. Clicking an icon opens the corresponding file content in the right pane
- By default, the "description" file content is displayed in the right pane when the app component is first loaded

## ASCII Design
```
 _______________________________
|                               |
|          AppComponent         |
|_______________________________|
| Context Files: 📚 🧪 💻 📝      |
|                               |
| 📝 |                           |
|----|  Description:            |
| 📚 |  This is the description  |
|----|  of the appComponent. It  |
| 🧪 |  provides information on  |
|----|  its purpose and usage.   |
| 💻 |                           |
|----|___________________________|
```
