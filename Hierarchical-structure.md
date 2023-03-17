# Hierarchical structure of projects

Projects will be composed of [[Components]] that will include a description, user stories, tests and code.
Some components like the root can have no code I guess but even the root could have high level tests and code (maybe about KPI, global status,...).

## Hierarchical structure of code and why it's important for AI

GPT has a short context window. This will cause problems when writing code because it can't be aware of the code for the whole app, so when writing code for a deeply nested component, it will have no knowledge of other parts of the app that could be of importance.
To aleviate this problem I have these strategies:

### Limit context to the current branch
Make the context limited to the current branch where the component is. This means a React component will have no idea of the backend, but could have the root component in his context as well as the page it's in and so on. It would likely not work this way but could be a good metric to choose what we use in the context.

### Make a summary of each component
This is likely required if we want to build big apps and still have an extended context.
Some compression methods that could be used are:
- Make a text summary using GPT (likely used on the description of the component)
- Make a list of the methods of the component (for tests and code elements)
- list all public members of a code component

## Implementation

It is likely that we'll need to do a soft selection process to get the context for a component. 
We'll use more detailed elements for the current component branch and more compressed elements for element that are far away.

If we take the example of a UI element deeply nested (a comment response input -> in a comment -> in a comment section -> in a post -> in a post list -> in a page -> in a section of the app -> in the frontend -> in the app (root) ), the comment component would be available in full with source, tests and description. The post could be available as a summarized description and list of public members. The root would only be available as a summarized description. It would likely be needed to have the backend implementation of comments available as context, so  there could be some solutions for that:

- Use text similarity to match components together
- Use the references in the code (like types, methods?, URL)
- manually link them as suggest links with text similarity



This page need to be updated but serve as a reminder of the initial ideas on the subject 


## GPT4 implementation

The project is structured as a tree, and appComponents are possibly just folder where we store the description, user stories, tests and code. All these can be referenced by their path relative to the root. 

We make a GPT prompt that will, for a given code file, return what import are done (we need to use GPT because static rules will not work with all languages); it then give them as JSON and we just have to call Supabase to get the corresponding code files.

This way, it's also easier to work with the generateStructure.js output (a tree of the current file structure).

When generating content, we have multiple option to run our generation:
- GPT version to use
- radio : use context
- radio : use workspace (only in VScode plugin)
- radio : use tech stack - no, yes, with version
- edit / regenerate


The ideal time to get the reference would be at the creation of the appComponent, but we'll see if it's possible. If the imports are only available after the first code generation, it's not good enough. 

One way to infer the needed references would be to use [[semantic search]] to search based on the prompt we gave or was generated, or from the usage of this appComponent in it's parent (advanced).
