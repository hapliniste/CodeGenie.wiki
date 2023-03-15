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

All this generation of files is based on [[Prompts]].

## What it provides

CodeGenie will provide tools to conceptualise and code our apps.
It's separated in 2 user-facing products: The web frontend and the VSCode extension.

### [[Web frontend]]

It is used to create new projects and be guided in how to implement them. This is the main tool used by end users and everything can be done in it (project management, conceptualisation, code, refactor).
GPT is integrated in it in 3 ways:

App component definition : use GPT to expand on a short concept and give recommendations. It can summarize as well. It can also create user stories.

Code generation for a component: use Codex to create tests and code for the given component

Quick help: It is a chat available site-wide that rely on chatGPT (or prompted GPT3 if chatGPT is not available as API)

### VSCode extension

It is used as an easy and accessible way to work on our code. It uses as context the currently opened files and the project files tree.
It should be able to understand what files are relative to what "App component" so it can access their descriptions and such.

It will be used a bit like a Github Copilot, as an easy way to create, edit and improve the code, but would be better because it has the context of the currently opened files.

It will also be possible to ask question using the console output as context; it can then return console commands (formatted in a JSON maybe) and the user can one-clic run them in the console. This could also be run on the press of a button to correct errors easily.

It also has access to the "Quick help" chatbot.

It will likely be the entry point for many users that will want a no friction dev assistant. It will be important to try to convert them later so they give a try to the full web interface.

### API

The above sections use mostly the same APIs, they just manage the context differently and have a different UI.
The API available can be summarized as:

OLD : 
```
* textUnpack (expand and complete a component definition)
* textPack (summarize a component definition)
* textAsk (ask any question about a component definition)
* textMakeUserStories (directly prompted in the right way)
* codeMakeTests (use the user stories to create tests)
* codeMake (transform component definition to code using the tests as a reference)
* textChat (chat freely and ask anything)
```

LATEST : 
```
* USER STORIES GENERATION
* TESTS CASES GENERATION
* TESTS CODE GENERATION
* CODE GENERATION
* SEARCH EMBEDDINGS
```
All the generation endpoint will also have a "re-generation" / update mode when we give them the end content (like giving the code when generating code) and will update it with regard to the new US, test,...

These are just guidelines for now.


## Tech stack:

CodeGenie will be written with clean and modern best practices. It will follow TDD and an agile development.

### Frontend:

It will use React, Nextjs, Styled-components with a modern flat design and many animated transitions, Socket.IO and Supabase real-time updates for real-time updates across team projects.

### VSCode Extension:
CodeGenie will also have a VSCode extension to integrate it directly into the IDE. This will allow it to see and interact with the file structure, see opened files, open and add new files, and run console commands directly inside VSCode.

### Backend:

It will be a Nodejs, Express, Socket.IO and Supabase as a database

### Database:

It will be a PostGreSQL database via Supabase.

### Infrastructure:

The app will first be hosted on Vercel and Supabase, but once it hit production it will be moved to a custom docker container and a dedicated Supabase instance.