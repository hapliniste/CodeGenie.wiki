# CodeGenie Backend Development Steps

This document outlines the steps to develop the backend functionalities for the CodeGenie project, including the necessary API routes and interactions with Supabase and ChatGPT API.

## 1. Project Setup

1. Project is already setup. A file tree of the project can be requested at any time using [run]{function : "projectTree"}.

## 2. Authentication and Authorization

1. Ensure that API routes require authentication by checking the user's authentication status.

## 3. Backend Routes

1. Create or update the following API routes:
   1. `GenerateUserStories`
   2. `GenerateTests`
   3. `GenerateCode`
   4. `GetRecommendedAppComponents`
   5. `GenerateTree`
   6. `SearchEmbeddings`

### 3.1 GenerateUserStories

1. Implement the `GenerateUserStories` API route.
   1. Accept the appComponent description and additional context as input.
   2. Prepare the context for ChatGPT API request.
   3. Make a request to ChatGPT API.
   4. Verify and return the generated user stories.

... (repeat steps for other API routes)

## 4. Error Handling and Validation

1. Implement error handling and validation for API requests and responses.
   1. Add input validation for API routes.
   2. Implement error handling for Supabase and ChatGPT API interactions.
   3. Return meaningful error messages and status codes in API responses.

## 5. Optimization and Monitoring

1. Optimize API performance and monitor for issues.

## Example Pseudocode for GenerateUserStories API Endpoint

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

  // Verify generated user stories
  const userStories = verifyGeneratedUserStories(gptResponse);

  // Insert generated user stories into Supabase
  const updatedAppComponent = await supabase
    .from('appComponents')
    .update({ user_stories: userStories })
    .eq('id', appComponent.id)
    .single();

  // Return updated appComponent
  res.status(200).json(updatedAppComponent);
}

export default handler;
