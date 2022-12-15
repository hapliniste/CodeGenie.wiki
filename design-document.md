Design document for the app "CodeGenie".

Introduction:
It is an app that allow users to design full apps using GPT. The process still involve the user; it's more of a tool that help devs go on the right path while still generating and improving code.

Workflow:
The user can create a new project and enter a name, choose a tech stack. He then is asked what the app is about.
CodeGenie generate a detailed explanation of the project and suggest some more things that could be interesting given the app goal.
The user can then validate the initial concept for the app and CodeGenie will generate a design document and save it at the rootof the project as *PROJECTNAME*.md.

At any time, the user can go back to a file (like *PROJECTNAME*.md), select part of the file and ask CodeGenie to modify it (following a prompt).