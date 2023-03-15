# Database Schema Design for CodeGenie
This document outlines the tables and relationships used in the CodeGenie application.

## Tables
```
1. Users (auth.users)
Stores information about registered users.
Columns:
id (UUID, primary key): Unique identifier for the user.
email (text): Email address of the user.
password (text): Password hash of the user.
created_at (timestamp): Timestamp of when the user was created.
updated_at (timestamp): Timestamp of when the user was last updated.

2. Profiles
Stores additional profile information for users.
Columns:
id (UUID, primary key): Unique identifier for the profile, references auth.users on delete cascade.
updated_at (timestamp with time zone): Timestamp of when the profile was last updated.
username (text, unique): Username of the user.
full_name (text): Full name of the user.
avatar_url (text): URL of the user's avatar image.
website (text): Website URL of the user.

3. Projects
Stores information about projects created by users.
Columns:
id (UUID, primary key): Unique identifier for the project.
name (text): Name of the project.
tech_stack (text): The tech stack used for the project.
user_id (UUID, foreign key): The user who created the project.
created_at (timestamp): Timestamp of when the project was created.

4. App Components
Stores information about components within a project.
Columns:
id (UUID, primary key): Unique identifier for the app component.
name (text): Name of the app component.
description (text): Description of the app component.
project_id (UUID, foreign key): The project the app component belongs to.
parent_component_id (UUID, foreign key, nullable): The parent component, if any.
created_at (timestamp): Timestamp of when the app component was created.

5. User Stories
Stores information about user stories within an app component.
Columns:
id (UUID, primary key): Unique identifier for the user story.
app_component_id (UUID, foreign key): The app component the user story belongs to.
description (text): Description of the user story.
created_at (timestamp): Timestamp of when the user story was created.
updated_at (timestamp): Timestamp of when the user story was last updated.

6. Test Cases
Stores information about test cases within a user story.
Columns:
id (UUID, primary key): Unique identifier for the test case.
user_story_id (UUID, foreign key): The user story the test case belongs to.
description (text): Description of the test case.
created_at (timestamp): Timestamp of when the test case was created.
updated_at (timestamp): Timestamp of when the test case was last updated.

7. Code
Stores information about code associated with a test case.
Columns:
id (UUID, primary key): Unique identifier for the code.
test_case_id (UUID, foreign key): The test case the code belongs to.
language (text): Programming language of the code.
content (text): The actual code content.
created_at (timestamp): Timestamp of when the code was created.
updated_at (timestamp): Timestamp of when the code was last updated.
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