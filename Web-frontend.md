## CodeGenie Frontend Structure

### 1. Landing Page
Introduces the app and its features to new users. Provides options to sign up or log in.

Components:
- Header
- Hero Section
- Features Overview
- Testimonials
- Call-to-Action (Sign Up or Log In)
- Footer

### 2. Sign Up / Log In Page
Allows users to create an account or log in to their existing account.

Components:
- Header
- Sign Up Form / Log In Form
- Social Log In Options (Optional)
- Footer

### 3. Dashboard
Main hub for users to manage their projects and navigate to different app components.

Components:
- Header
- Sidebar (Navigation)
- Project Cards
- Create New Project Button
- Search / Filter Projects

### 4. Project Page
Provides an overview of the selected project and allows users to manage app components directly.

Components:
- Header
- Sidebar (Navigation)
- Project Overview
- App Component Cards
- Create New App Component Button
- Search / Filter App Components

#### 4.1. App Component Popup
Displays details of the app component and provides options to modify its description, generate files, and manage its user stories, tests, and code.

Components:
- App Component Overview
- Description Editor
- User Stories Section
- Test Cases Section
- Code Generation Section

### 5. Settings Page (Optional)
Allows users to manage their account and app preferences.

Components:
- Header
- Sidebar (Navigation)
- Account Settings
- App Preferences


# CodeGenie UI Components

This wiki page provides an overview of the UI components in CodeGenie and their corresponding pseudocode.

## Main Components

### 1. `src/components/AppLayout.tsx`

AppLayout is the main layout component that wraps the entire application.

#### Pseudocode

- Define the AppLayout component
  - Render a container
    - Include the Navbar component
    - Include the main content area, passed as children
    - Include the Footer component (optional)

### 2. `src/components/Navbar.tsx`

Navbar is the header navigation component.

#### Pseudocode

- Define the Navbar component
  - Render a container
    - Display the logo and app title
    - Display the navigation links
    - Display the user account menu (Login, Signup, Logout, and Account Settings)

### 3. `src/components/Footer.tsx` (Optional)

Footer is the bottom navigation component.

#### Pseudocode

- Define the Footer component
  - Render a container
    - Display the copyright information
    - Display the footer navigation links (optional)

## Project Management Components

### 1. `src/components/ProjectsList.tsx`

ProjectsList displays a list of projects.

#### Pseudocode

- Define the ProjectsList component
  - Fetch the list of projects from the backend
  - Render a container
    - Map over the projects and display the ProjectCard component for each project

### 2. `src/components/ProjectCard.tsx`

ProjectCard represents an individual project.

#### Pseudocode

- Define the ProjectCard component
  - Render a container
    - Display the project name
    - Display the project description (optional)
    - Display the project options (Edit, Delete, Open)

### 3. `src/components/CreateProjectForm.tsx`

CreateProjectForm is the form for creating a new project.

#### Pseudocode

- Define the CreateProjectForm component
  - Render a container
    - Display a form with input fields for project name and tech stack
    - Add a submit button to create the project

## AppComponent Management Components

### 1. `src/components/AppComponentEditor.tsx`

AppComponentEditor allows editing app components.

#### Pseudocode

- Define the AppComponentEditor component
  - Render a container
    - Display the app component fields (name, description, etc.)
    - Include the UserStoriesSection component
    - Include the TestCasesSection component
    - Include the CodeGenerationSection component

### 2. `src/components/UserStoriesSection.tsx`

UserStoriesSection manages user stories.

#### Pseudocode

- Define the UserStoriesSection component
  - Fetch the user stories from the backend
  - Render a container
    - Display the user stories
    - Add a button to create a new user story
    - Add options for each user story (Edit, Delete)

### 3. `src/components/TestCasesSection.tsx`

TestCasesSection manages test cases.

#### Pseudocode

- Define the TestCasesSection component
  - Fetch the test cases from the backend
  - Render a container
    - Display the test cases
    - Add a button to create a new test case
    - Add options for each test case (Edit, Delete)

### 4. `src/components/CodeGenerationSection.tsx`

CodeGenerationSection displays the generated code.

#### Pseudocode

- Define the CodeGenerationSection component
  - Fetch the generated code from the backend
  - Render a container
    - Display the code in a code editor or another suitable format
    - Add a button to trigger code regeneration if needed

## Account and App Preferences Components

### 1. `src/components/LoginForm.tsx`

LoginForm is the form for user authentication.

#### Pseudocode

- Define the LoginForm component
  - Render a container
    - Display a form with input fields for email and password
    - Add a submit button to log in
    - Add a link to the signup form

### 2. `src/components/SignupForm.tsx`

SignupForm is the form for user registration.

#### Pseudocode

- Define the SignupForm component
  - Render a container
    - Display a form with input fields for email, password, and password confirmation
    - Add a submit button to sign up
    - Add a link to the login form

### 3. `src/components/AccountSettings.tsx`

AccountSettings is the form for updating user account settings.

#### Pseudocode

- Define the AccountSettings component
  - Render a container
    - Display a form with input fields for account details (email, password, etc.)
    - Add a submit button to save the changes

### 4. `src/components/AppPreferences.tsx`

AppPreferences is the form for updating app preferences.

#### Pseudocode

- Define the AppPreferences component
  - Render a container
    - Display a form with input fields for app preferences (theme, font size, etc.)
    - Add a submit button to save the changes

