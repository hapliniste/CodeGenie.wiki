# Design Document for CodeGenie

## Introduction

CodeGenie is an app that assists developers in designing and creating full applications using GPT. The app streamlines the development process by providing a guided workflow that incorporates user input and code generation. CodeGenie aims to be a powerful tool that helps developers stay on the right path while generating and improving code.

## Workflow

1. Users log in and create a new app.
2. CodeGenie collects necessary information to build the app and requests clarifications if needed.
3. Apps are structured based on an AppComponent tree, with each AppComponent containing a description, user stories, tests, and code.
4. App components can be created manually or recommended by CodeGenie.
5. Users can generate or manually write descriptions for app components.
6. Based on the descriptions, user stories are generated, followed by tests based on user stories, and code based on tests.
7. Users can edit any file from an app component and request new generation for dependent files.
8. Tests are run, and if they do not pass, CodeGenie provides code corrections for the app components.

## Architecture

The app will be developed using TypeScript, Next.js, Supabase, Styled Components, and Jest. The backend will use Next.js API routes to handle requests such as document generation and enforce usage limits for free users.

### [[Frontend]]

The frontend will use Next.js, React, and Styled Components for a modern, responsive user interface. It will allow users to log in, create new apps, and manage their app components. The frontend will also integrate GPT in several ways, such as generating AppComponent definitions, generating tests and code for components, and providing a "Quick Help" chatbot powered by chatGPT or prompted GPT-3.

### [[Backend]]

The backend will use Next.js API routes to handle requests and manage user accounts, app creation, and document generation. It will also enforce usage limits for free users. The backend will be developed using Node.js, Express, Socket.IO, and Supabase as the database.

### [[Database]]

Supabase will be used as the backend database, with PostgreSQL as the underlying database technology. The database will store user accounts, app components, and other relevant data.

### [[Infrastructure]]

The app will initially be hosted on Vercel and Supabase. Once it reaches production, it will be moved to a custom Docker container and a dedicated Supabase instance.

## Features

### [[Authentication]]

Users will be able to log in and manage their apps using authentication features provided by Supabase.

### [[App Creation]]

CodeGenie will guide users through the process of creating a new app by collecting necessary information and providing recommendations based on the app's goal. Users can choose a tech stack and provide a brief description of the app, after which CodeGenie generates a detailed explanation and suggests additional features.

### [[AppComponent Tree]]

Apps will be structured based on an AppComponent tree, with each component containing a description, user stories, tests, and code. The hierarchical structure allows for optimized context windows for GPT, enabling better code generation and understanding of the project.

### [[Code Generation]]

CodeGenie will generate user stories, tests, and code based on the AppComponent descriptions. Users can edit any file from an app component and request new generation for dependent files.

### [[Test Execution and Correction]]

CodeGenie will run tests and provide code corrections for app components if the tests do not pass. This helps developers ensure that their code meets the requirements and is bug-free.

### [[VSCode Extension]]

A VSCode extension will be developed to integrate CodeGenie directly into the IDE, providing a seamless development experience for users. The extension will allow users to work with the file structure, see opened files, open and add new files, and run console commands directly inside VSCode. It will also have access to the "Quick Help" chatbot.

## Tech Stack

### Frontend:

- Next.js: A modern React framework for building performant web applications.
- React: A popular library for building user interfaces.
- Styled Components: A CSS-in-JS library for styling React components.
- Jest: A JavaScript testing framework.

### Backend:

- Next.js API Routes: Provides serverless functions for handling backend requests.
- Supabase: A backend-as-a-service platform that provides a real-time PostgreSQL database, authentication, and more.

### Database:

- PostgreSQL: A powerful, enterprise-class open-source database system.

### Infrastructure:

- Vercel: A platform for hosting frontend applications and serverless functions.
- Supabase: A backend-as-a-service platform that can host dedicated instances for production deployments.
- Docker: A containerization platform for deploying and managing applications.

## Summary

CodeGenie is a powerful app development assistant that utilizes GPT to streamline the development process. The app guides users through the creation of new projects, generates and improves code, and helps developers stay on track. With a strong tech stack featuring TypeScript, Next.js, Supabase, Styled Components, and Jest, CodeGenie aims to become an indispensable tool for developers.
