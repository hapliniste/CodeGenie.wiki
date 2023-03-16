# CodeGenie Backend Development Steps

This document outlines the steps to develop the backend functionalities for the CodeGenie project, including the necessary API routes and interactions with Supabase and ChatGPT API.

## 1. Project Setup

1. Project is already setup. A file tree of the project can be requested at any time using [run]{function : "projectTree"}.

## 2. Authentication and Authorization

1. Ensure that API routes require authentication by checking the user's authentication status.

## 3. Backend Routes

1. Create or update the following API routes for CRUD operations:
   1. `UserStories`
   2. `Tests`
   3. `Code`
   4. `RecommendedAppComponents`
   5. `Tree`
   6. `UpdateComponent`
   7. `SearchEmbeddings`

### 3.1 UserStories

1. Implement the `UserStories` API route.
   1. GET: Retrieve the user stories for the given appComponent.
   2. POST: Create a new user story for the appComponent.
      1. Accept the appComponent description and additional context as input.
      2. Prepare the context for ChatGPT API request.
      3. Make a request to ChatGPT API.
      4. Verify and insert the generated user story into Supabase.
   3. PUT: Update an existing user story for the appComponent.
   4. DELETE: Delete a user story for the appComponent.

... (repeat steps for other API routes)

## 4. Error Handling and Validation

1. Implement error handling and validation for API requests and responses.
   1. Add input validation for API routes.
   2. Implement error handling for Supabase and ChatGPT API interactions.
   3. Return meaningful error messages and status codes in API responses.

## 5. Optimization and Monitoring

1. Optimize API performance and monitor for issues.

## Example Pseudocode for POST UserStories API Endpoint

```javascript
import { supabase } from '../../utils/initSupabase';
import { chatGPT } from '../../utils/initChatGPT';

async function handler(req, res) {
  // Check if user is authenticated
  if (!req.user) {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  // Get appComponent data from Supabase
  const appComponent = await supabase
    .from('appComponents')
    .select('*')
    .eq('id', req.query.id)
    .single();

  // Check if appComponent exists
  if (!appComponent) {
    return res.status(404).json({ error: 'AppComponent not found' });
  }

  // Prepare context and prompt for ChatGPT API request
  const context = createGPTContext(appComponent);
  const prompt = createGPTPrompt(appComponent);

  // Manage context length
  const { truncatedContext, prompt } = truncateContextIfNeeded(context, prompt);

  // Call ChatGPT API
  const gptResponse = await chatGPT.generateCompletion(truncatedContext, prompt);

  // Verify generated user story
  const userStory = verifyGeneratedUserStory(gptResponse);

    // Insert generated user story into Supabase
  const newUserStory = {
    app_component_id: appComponent.id,
    content: userStory,
    created_at: new Date(),
  };

  const { data, error } = await supabase
    .from('userStories')
    .insert(newUserStory);

  // Check for errors while inserting the user story
  if (error) {
    return res.status(500).json({ error: 'Error inserting user story' });
  }

  // Return the newly created user story
  res.status(201).json(data);
}

export default handler;
