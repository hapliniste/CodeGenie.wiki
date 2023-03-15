# Database Schema Design for CodeGenie
This document outlines the tables and relationships used in the CodeGenie application.

## Tables
```
1. Users
Stores information about registered users and their profiles.
Columns:
- id (UUID, primary key): Unique identifier for the user.
- email (text, unique): The user's email address.
- password_hash (text): The hashed password for the user.
- created_at (timestamp): Timestamp of when the user account was created.
- updated_at (timestamp): Timestamp of the last update on the user account.

Profiles:
- id (UUID, primary key, references auth.users): Unique identifier for the profile, same as the user's id.
- updated_at (timestamp with time zone): Timestamp of the last update on the profile.
- username (text, unique): The user's chosen username.
- full_name (text): The user's full name.
- avatar_url (text): URL of the user's avatar image.
- website (text): The user's personal website or portfolio URL.

Constraints:
- username_length: Ensures that the username is at least 3 characters long.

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

## Relationships
```
Users to Projects: One-to-many
A user can have multiple projects, but each project is created by a single user.
Projects to App Components: One-to-many
A project can have multiple app components, but each app component belongs to a single project.
App Components to User Stories: One-to-many
An app component can have multiple user stories, but each user story belongs to a single app component.
User Stories to Test Cases: One-to-many
A user story can have multiple test cases, but each test case belongs to a single user story.
Test Cases to Code: One-to-one
A test case is associated with a single code snippet, and each code snippet belongs to a single test case.
App Components Hierarchy: Self-referencing
An app component can have one parent component and multiple child components. This allows for the creation of a hierarchical structure within the project.
```