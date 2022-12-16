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