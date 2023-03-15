# Database Schema Design for CodeGenie
This document outlines the tables and relationships used in the CodeGenie application.

## Tables
```
1. Users
Stores user information.
Columns:
id (UUID, primary key): Unique identifier for the user.
name (text): Name of the user.
email (text): Email address of the user.
created_at (timestamp): Timestamp of when the user account was created.
2. Projects
Stores information about projects created by users.
Columns:
id (UUID, primary key): Unique identifier for the project.
name (text): Name of the project.
tech_stack (text): The tech stack used for the project.
user_id (UUID, foreign key): The user who created the project.
created_at (timestamp): Timestamp of when the project was created.
3. App Components
Stores information about components within a project.
Columns:
id (UUID, primary key): Unique identifier for the app component.
name (text): Name of the app component.
description (text): Description of the app component.
project_id (UUID, foreign key): The project the app component belongs to.
parent_component_id (UUID, foreign key, nullable): The parent component, if any.
created_at (timestamp): Timestamp of when the app component was created.
4. User Stories
Stores user stories related to app components.
Columns:
id (UUID, primary key): Unique identifier for the user story.
title (text): Title of the user story.
description (text): Description of the user story.
app_component_id (UUID, foreign key): The app component the user story belongs to.
created_at (timestamp): Timestamp of when the user story was created.
5. Test Cases
Stores test cases associated with user stories.
Columns:
id (UUID, primary key): Unique identifier for the test case.
title (text): Title of the test case.
description (text): Description of the test case.
user_story_id (UUID, foreign key): The user story the test case belongs to.
created_at (timestamp): Timestamp of when the test case was created.
6. Code
Stores generated code snippets and their relationships to test cases.
Columns:
id (UUID, primary key): Unique identifier for the code snippet.
content (text): The code snippet content.
test_case_id (UUID, foreign key): The test case associated with the code snippet.
created_at (timestamp): Timestamp of when the code snippet was created.
```
