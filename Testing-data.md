## How to import the testing data

3. **Import or Create Sample Data**
   1. Prepare sample data for each table in a CSV or JSON format.
      - For each table in your schema, create a CSV or JSON file containing sample data.
      - Ensure that the data adheres to the constraints and data types defined in your schema.
      - Include multiple records to test the functionality of your application.

   2. Import sample data into the tables using the Supabase dashboard.
      - Log in to your Supabase dashboard and navigate to your project.
      - Select the 'Table Editor' tab from the left sidebar.
      - For each table, click on the 'Import/Export' button located in the top-right corner.
      - Choose 'Import from .csv' or 'Import from .json' depending on your data format.
      - Select the corresponding data file from your computer and click 'Import Data'.
      - Repeat this process for each table in your schema.

   3. Verify that the data has been imported correctly.
      - After importing the sample data, browse each table using the 'Table Editor' in the Supabase dashboard.
      - Check if the records have been imported correctly and match the original data files.
      - Ensure that any relationships between tables have been maintained during the import process.
      - If any issues are encountered, fix the sample data files and re-import them as needed.

## Testing data

``` json
{
    "users": [
      {
        "id": "1",
        "email": "user1@example.com",
        "password": "password1"
      },
      {
        "id": "2",
        "email": "user2@example.com",
        "password": "password2"
      }
    ],
    "profiles": [
      {
        "id": "1",
        "username": "user1",
        "full_name": "User One",
        "avatar_url": "https://example.com/avatar1.jpg",
        "website": "https://user1.example.com"
      },
      {
        "id": "2",
        "username": "user2",
        "full_name": "User Two",
        "avatar_url": "https://example.com/avatar2.jpg",
        "website": "https://user2.example.com"
      }
    ],
    "projects": [
      {
        "id": "1",
        "user_id": "1",
        "name": "Project 1A",
        "tech_stack": "React, Node.js, PostgreSQL"
      },
      {
        "id": "2",
        "user_id": "1",
        "name": "Project 1B",
        "tech_stack": "Angular, Flask, MySQL"
      },
      {
        "id": "3",
        "user_id": "2",
        "name": "Project 2A",
        "tech_stack": "Vue, Express, MongoDB"
      },
      {
        "id": "4",
        "user_id": "2",
        "name": "Project 2B",
        "tech_stack": "Svelte, Django, PostgreSQL"
      }
    ],
    "app_components": [
      {
        "id": "1",
        "project_id": "1",
        "name": "Component 1A1",
        "description": "Description for Component 1A1"
      },
      {
        "id": "2",
        "project_id": "1",
        "name": "Component 1A2",
        "description": "Description for Component 1A2"
      },
      {
        "id": "3",
        "project_id": "2",
        "name": "Component 1B1",
        "description": "Description for Component 1B1"
      },
      {
        "id": "4",
        "project_id": "2",
        "name": "Component 1B2",
        "description": "Description for Component 1B2"
      },
      {
        "id": "5",
        "project_id": "3",
        "name": "Component 2A1",
        "description": "Description for Component 2A1"
      },
      {
        "id": "6",
        "project_id": "3",
        "name": "Component 2A2",
        "description": "Description for Component 2A2"
    },
    {
      "id": "7",
      "project_id": "4",
      "name": "Component 2B1",
      "description": "Description for Component 2B1"
    },
    {
      "id": "8",
      "project_id": "4",
      "name": "Component 2B2",
      "description": "Description for Component 2B2"
    }
  ],
  "user_stories": [
    {
      "id": "1",
      "app_component_id": "1",
      "description": "User Story 1A1-1"
    },
    {
      "id": "2",
      "app_component_id": "1",
      "description": "User Story 1A1-2"
    },
    {
      "id": "3",
      "app_component_id": "2",
      "description": "User Story 1A2-1"
    },
    {
      "id": "4",
      "app_component_id": "2",
      "description": "User Story 1A2-2"
    },
    {
      "id": "5",
      "app_component_id": "3",
      "description": "User Story 1B1-1"
    },
    {
      "id": "6",
      "app_component_id": "3",
      "description": "User Story 1B1-2"
    },
    {
      "id": "7",
      "app_component_id": "4",
      "description": "User Story 1B2-1"
    },
    {
      "id": "8",
      "app_component_id": "4",
      "description": "User Story 1B2-2"
    },
    {
      "id": "9",
      "app_component_id": "5",
      "description": "User Story 2A1-1"
    },
    {
      "id": "10",
      "app_component_id": "5",
      "description": "User Story 2A1-2"
    },
    {
      "id": "11",
      "app_component_id": "6",
      "description": "User Story 2A2-1"
    },
    {
      "id": "12",
      "app_component_id": "6",
      "description": "User Story 2A2-2"
    },
    {
      "id": "13",
      "app_component_id": "7",
      "description": "User Story 2B1-1"
    },
    {
      "id": "14",
      "app_component_id": "7",
      "description": "User Story 2B1-2"
    },
    {
      "id": "15",
      "app_component_id": "8",
      "description": "User Story 2B2-1"
    },
    {
      "id": "16",
      "app_component_id": "8",
      "description": "User Story 2B2-2"
    }
  ],
  "test_cases": [
    {
      "id": "1",
      "user_story_id": "1",
      "description": "Test Case 1A1-1-1"
    },
    {
      "id": "2",
      "user_story_id": "1",
      "description": "Test Case 1A1-1-2"
    },
    {
      "id": "3",
      "user_story_id": "2",
      "description": "Test Case 1A1-2-1"
    },
    {
      "id": "4",
      "user_story_id": "2",
      "description": "Test Case 1A1-2-2"
    },
    {
      "id": "5",
      "user_story_id": "3",
      "description": "Test Case 1A2-1-1"
    },
    {
      "id": "6",
      "user_story_id": "3",
      "description": "Test Case 1A2-1-2"
    },
    {
      "id": "7",
      "user_story_id": "4",
      "description": "Test Case 1A2-2-1"
    },
    {
      "id": "8",
      "user_story_id": "4",
      "description": "Test Case 1A2-2-2"
    },
    {
      "id": "9",
      "user_story_id": "5",
      "description": "Test Case 1B1-1-1"
    },
    {
      "id": "10",
      "user_story_id": "5",
      "description": "Test Case 1B1-1-2"
    },
    {
      "id": "11",
      "user_story_id": "6",
      "description": "Test Case 1B1-2-1"
    },
    {
      "id": "12",
      "user_story_id": "6",
      "description": "Test Case 1B1-2-2"
    },
    {
      "id": "13",
      "user_story_id": "7",
      "description": "Test Case 1B2-1-1"
    },
    {
      "id": "14",
      "user_story_id": "7",
      "description": "Test Case 1B2-1-2"
    },
    {
      "id": "15",
      "user_story_id": "8",
      "description": "Test Case 1B2-2-1"
    },
    {
      "id": "16",
      "user_story_id": "8",
      "description": "Test Case 1B2-2-2"
    },
    {
      "id": "17",
      "user_story_id": "9",
      "description": "Test Case 2A1-1-1"
    },
    {
      "id": "18",
      "user_story_id": "9",
      "description": "Test Case 2A1-1-2"
    },
    {
      "id": "19",
      "user_story_id": "10",
      "description": "Test Case 2A1-2-1"
    },
    {
      "id": "20",
      "user_story_id": "10",
      "description": "Test Case 2A1-2-2"
    },
    {
      "id": "21",
      "user_story_id": "11",
      "description": "Test Case 2A2-1-1"
    },
    {
      "id": "22",
      "user_story_id": "11",
      "description": "Test Case 2A2-1-2"
    },
    {
      "id": "23",
      "user_story_id": "12",
      "description": "Test Case 2A2-2-1"
    },
    {
      "id": "24",
      "user_story_id": "12",
      "description": "Test Case 2A2-2-2"
    },
    {
      "id": "25",
      "user_story_id": "13",
      "description": "Test Case 2B1-1-1"
    },
    {
      "id": "26",
      "user_story_id": "13",
      "description": "Test Case 2B1-1-2"
    },
    {
      "id": "27",
      "user_story_id": "14",
      "description": "Test Case 2B1-2-1"
    },
    {
      "id": "28",
      "user_story_id": "14",
      "description": "Test Case 2B1-2-2"
    },
    {
      "id": "29",
      "user_story_id": "15",
      "description": "Test Case 2B2-1-1"
    },
    {
      "id": "30",
      "user_story_id": "15",
      "description": "Test Case 2B2-1-2"
    },
    {
      "id": "31",
      "user_story_id": "16",
      "description": "Test Case 2B2-2-1"
    },
    {
      "id": "32",
      "user_story_id": "16",
      "description": "Test Case 2B2-2-2"
    }
  ],
  "code": [
    {
      "id": "1",
      "test_case_id": "1",
      "programming_language": "JavaScript",
      "content": "function test1A1_1_1() { /* test code */ }"
    },
    {
      "id": "2",
      "test_case_id": "2",
      "programming_language": "JavaScript",
      "content": "function test1A1_1_2() { /* test code */ }"
    },
    {
      "id": "3",
      "test_case_id": "3",
      "programming_language": "JavaScript",
      "content": "function test1A1_2_1() { /* test code */ }"
    },
    {
      "id": "4",
      "test_case_id": "4",
      "programming_language": "JavaScript",
      "content": "function test1A1_2_2() { /* test code */ }"
    },
    {
      "id": "5",
      "test_case_id": "5",
      "programming_language": "JavaScript",
      "content": "function test1A2_1_1() { /* test code */ }"
    },
    {
      "id": "6",
      "test_case_id": "6",
      "programming_language": "JavaScript",
      "content": "function test1A2_1_2() { /* test code */ }"
    },
    {
      "id": "7",
      "test_case_id": "7",
      "programming_language": "JavaScript",
      "content": "function test1A2_2_1() { /* test code */ }"
    },
    {
      "id": "8",
      "test_case_id": "8",
      "programming_language": "JavaScript",
      "content": "function test1A2_2_2() { /* test code */ }"
    },
    {
      "id": "9",
      "test_case_id": "9",
      "programming_language": "JavaScript",
      "content": "function test1B1_1_1() { /* test code */ }"
    },
    {
      "id": "10",
      "test_case_id": "10",
      "programming_language": "JavaScript",
      "content": "function test1B1_1_2() { /* test code */ }"
    },
    {
      "id": "11",
      "test_case_id": "11",
      "programming_language": "JavaScript",
      "content": "function test1B1_2_1() { /* test code */ }"
    },
    {
      "id": "12",
      "test_case_id": "12",
      "programming_language": "JavaScript",
      "content": "function test1B1_2_2() { /* test code */ }"
    },
    {
      "id": "13",
      "test_case_id": "13",
      "programming_language": "JavaScript",
      "content": "function test1B2_1_1() { /* test code */ }"
    },
    {
      "id": "14",
      "test_case_id": "14",
      "programming_language": "JavaScript",
      "content": "function test1B2_1_2() { /* test code */ }"
    },
    {
      "id": "15",
      "test_case_id": "15",
      "programming_language": "JavaScript",
      "content": "function test1B2_2_1() { /* test code */ }"
    },
    {
      "id": "16",
      "test_case_id": "16",
      "programming_language": "JavaScript",
      "content": "function test1B2_2_2() { /* test code */ }"
    },
    {
      "id": "17",
      "test_case_id": "17",
      "programming_language": "JavaScript",
      "content": "function test2A1_1_1() { /* test code */ }"
    },
    {
      "id": "18",
      "test_case_id": "18",
      "programming_language": "JavaScript",
      "content": "function test2A1_1_2() { /* test code */ }"
    },
    {
      "id": "19",
      "test_case_id": "19",
      "programming_language": "JavaScript",
      "content": "function test2A1_2_1() { /* test code */ }"
    },
    {
      "id": "20",
      "test_case_id": "20",
      "programming_language": "JavaScript",
      "content": "function test2A1_2_2() { /* test code */ }"
    },
    {
      "id": "21",
      "test_case_id": "21",
      "programming_language": "JavaScript",
      "content": "function test2A2_1_1() { /* test code */ }"
    },
    {
      "id": "22",
      "test_case_id": "22",
      "programming_language": "JavaScript",
      "content": "function test2A2_1_2() { /* test code */ }"
    },
    {
        "id": "23",
        "test_case_id": "23",
        "programming_language": "JavaScript",
        "content": "function test2A2_2_1() { /* test code */ }"
    },
    {
        "id": "24",
        "test_case_id": "24",
        "programming_language": "JavaScript",
        "content": "function test2A2_2_2() { /* test code */ }"
    },
    {
        "id": "25",
        "test_case_id": "25",
        "programming_language": "JavaScript",
        "content": "function test2B1_1_1() { /* test code */ }"
    },
    {
        "id": "26",
        "test_case_id": "26",
        "programming_language": "JavaScript",
        "content": "function test2B1_1_2() { /* test code */ }"
    },
    {
        "id": "27",
        "test_case_id": "27",
        "programming_language": "JavaScript",
        "content": "function test2B1_2_1() { /* test code */ }"
    },
    {
        "id": "28",
        "test_case_id": "28",
        "programming_language": "JavaScript",
        "content": "function test2B1_2_2() { /* test code */ }"
    },
    {
        "id": "29",
        "test_case_id": "29",
        "programming_language": "JavaScript",
        "content": "function test2B2_1_1() { /* test code */ }"
    },
    {
        "id": "30",
        "test_case_id": "30",
        "programming_language": "JavaScript",
        "content": "function test2B2_1_2() { /* test code */ }"
    },
    {
        "id": "31",
        "test_case_id": "31",
        "programming_language": "JavaScript",
        "content": "function test2B2_2_1() { /* test code */ }"
    },
    {
        "id": "32",
        "test_case_id": "32",
        "programming_language": "JavaScript",
        "content": "function test2B2_2_2() { /* test code */ }"
    }
  ]
}
```