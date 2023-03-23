#Tables

```
- auth.users: Supabase's built-in users table for authentication and user management.

- profiles: A table for public user profiles, containing user-specific information such as username, full_name, avatar_url, and website.

- projects: A table containing project-related information, including a user_id foreign key referencing the auth.users table, project name, and tech_stack.

- app_components: A table that holds app components with a foreign key reference to projects and parent_component_id to establish a hierarchical relationship between app components.

- descriptions: A table for storing descriptions of app components, containing a foreign key reference to the app_components table and the content of the description.

- user_stories: A table for storing user stories associated with app components, containing a foreign key reference to the app_components table and a description.

- test_cases: A table for test cases related to user stories, containing a foreign key reference to the user_stories table and a description of the test case.

- code: A table for storing code snippets associated with test cases, containing a foreign key reference to the test_cases table, the programming language, and the content of the code snippet.

```
