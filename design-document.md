# Design document for the app "CodeGenie"

## Introduction:

It is an app that allow users to design full apps using GPT. The process still involve the user; it's more of a tool that help devs go on the right path while still generating and improving code.


## Workflow:

The user can create a new project and enter a name, choose a tech stack. He then is asked what the app is about.
CodeGenie generate a detailed explanation of the project and suggest some more things that could be interesting given the app goal.
The user can then validate the initial concept for the app and CodeGenie will generate a design document and save it at the rootof the project as *PROJECTNAME.md*.

At any time, the user can go back to a file (like *PROJECTNAME.md*), select part of the file and ask CodeGenie to modify it (following a prompt).

The user will then specify usecases that will be used to generate unit tests.
For each usecase, CodeGenie will generate a unit test.
The user can then modify the unit test and validate it.

For each unit test, CodeGenie will generate code and check that they pass the corresponding unit test.
The user can modify the code and validate it.

The app components (unit tests with the corresponding code) will be arranged hierarchically.
More on this will be pu in the [[Hierarchical structure]] page.
This will allow to optimize the context window for GPT; the children components will see have the parent as context when running code generation and inversely.


## Tech stack:

CodeGenie will be written with clean and modern best practices. It will follow TDD and an agile development.

### Frontend:

It will use React, Next, Tailwind with a modern flat design and many animated transitions, SignalR for real-time updated across team projects.

### VSCode Extension:
CodeGenie will also have a VSCode extension to integrate it directly into the IDE. This will allow it to see and interact with the file structure, see opened files, open and add new files, and run console commands directly inside VSCode.

### Backend:

It will follow the clean architecture principle, use .Net 7, Entity Framework and SignalR.

### Database:

It will be a PostGreSQL database hosted on a docker container.

### Infrastructure:

The app will be based on micro-services. Each micro-service will run in a separate docker container to be easily hosted and manager.