HIT BLOGS

Project Architecture & Technical Documentation

Project Name: HIT BLOGS
Project Type: AI-Powered Blogging Platform
Frontend Technology: React, TypeScript, Vite, Tailwind CSS
Backend Technology: Python, FastAPI
Database: MongoDB Atlas
Frontend Responsibility: Sishika – Frontend Lead

Backend Responsibility: Thirupathi – Backend & AI Lead

---

1. Project Overview

HIT BLOGS is an AI-powered blogging platform designed to create, publish, manage, and discover technical blogs.

The platform provides a user-friendly interface with AI-assisted writing features, blog search, content summaries, SEO suggestions, and comment moderation.

2. Project Objectives

- Provide a simple and responsive blogging platform.
- Allow users to create, edit, and publish blogs.
- Integrate AI-powered writing assistance.
- Support blog searching and category filtering.
- Provide user authentication and profile management.
- Improve content quality through AI suggestions.

3. Technology Stack

Frontend

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- TipTap Editor
- Zustand
- TanStack React Query
- Axios

Backend

- Python 3.12
- FastAPI
- Pydantic
- Beanie ODM
- Uvicorn

Database and Services

- MongoDB Atlas
- MongoDB Atlas Vector Search
- Cloudinary
- AI API Provider
- Vercel – Frontend Deployment
- Render – Backend Deployment

4. System Architecture

The application follows a three-tier architecture.

Architecture Flow

             USER
               |
               v
       REACT FRONTEND
        (Presentation)
               |
               v
          AXIOS API
               |
               v
       FASTAPI BACKEND
        (Application)
          /    |    \
         /     |     \
        v      v      v
    MongoDB  AI API  Cloudinary
    Database  Service Image Storage

Architecture Description

Presentation Layer: React frontend handles user interaction, page navigation, blog creation, and content display.

Application Layer: FastAPI manages authentication, business logic, API requests, and AI integration.

Data Layer: MongoDB stores application data, Cloudinary manages uploaded images, and the AI provider handles AI-related operations.

5. Frontend Architecture

The frontend is developed using React and TypeScript.

Main Modules

1. Authentication Module
2. Home and Blog Feed Module
3. Blog Editor Module
4. Blog Details Module
5. User Profile Module
6. Search Module
7. AI Writing Assistant Module
8. Admin Dashboard Module

Frontend Folder Structure

frontend/
|
├── src/
│   ├── api/
│   ├── components/
│   │   └── ui/
│   ├── layouts/
│   ├── pages/
│   ├── hooks/
│   ├── store/
│   ├── types/
│   ├── lib/
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
|
├── public/
├── package.json
└── vite.config.ts

Frontend Responsibilities

- Develop responsive user interfaces.
- Implement reusable React components.
- Integrate backend APIs.
- Manage application state.
- Implement authentication screens.
- Develop blog editor and publishing interfaces.
- Display AI-generated suggestions.
- Handle loading, error, and empty states.

6. Backend Architecture

The backend uses FastAPI to process requests from the frontend.

Backend Modules

- Authentication and Authorization
- User Management
- Blog Management
- Comment Management
- Search Management
- AI Integration
- Image Upload Management
- Admin Management

Backend Request Flow

Frontend Request
       |
       v
FastAPI Router
       |
       v
Authentication
       |
       v
Business Logic
       |
       v
Database / AI Service
       |
       v
JSON Response
       |
       v
Frontend UI Update

7. Database Architecture

MongoDB Atlas is used as the primary database.

Proposed Collections

Collection| Purpose
Users| User account details
Posts| Blog content
Comments| User comments
Likes| Blog likes
Bookmarks| Saved blogs
Categories| Blog categories
Tags| Blog tags

8. AI Integration Architecture

The platform can integrate an AI service such as Google Gemini API through the FastAPI backend.

AI Features

- AI-assisted blog writing
- Blog outline generation
- Content improvement
- Blog summarization
- SEO suggestions
- Comment moderation

AI Integration Flow

User Input
    |
    v
React Frontend
    |
    v
FastAPI Backend
    |
    v
AI API Provider
    |
    v
AI Generated Response
    |
    v
Frontend Display

Security: AI API keys must be stored in backend environment variables. They must never be exposed in frontend source code or committed to GitHub.

9. API Integration

The frontend communicates with the backend through REST APIs.

Module| API Purpose
Authentication| Register and login
Users| Profile management
Posts| Create, update, delete and retrieve blogs
Comments| Add and retrieve comments
Search| Search blog content
AI| Generate writing suggestions
Admin| Manage platform activities

Note: API endpoint paths should be updated according to the actual backend implementation.

10. Authentication and Security

- User registration and login.
- JWT-based authentication.
- Protected routes for authenticated users.
- Role-based access for administrators.
- Secure API communication.
- Backend validation of user inputs.
- Environment variables for confidential credentials.

11. Blog Publishing Workflow

User Login
    |
    v
Open Blog Editor
    |
    v
Write Blog Content
    |
    v
AI Assistance (Optional)
    |
    v
Save Draft
    |
    v
Publish Blog
    |
    v
Display in Blog Feed

12. Testing

The following areas should be tested:

- User registration and login.
- Navigation and routing.
- Blog creation and editing.
- Blog publishing.
- API integration.
- AI response handling.
- Responsive UI.
- Form validation.
- Error handling.

13. Deployment Architecture

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas
- Image Storage: Cloudinary
- AI Integration: Configured AI API Provider

14. Conclusion

HIT BLOGS aims to provide a modern blogging experience by combining an interactive frontend, a scalable backend, cloud database services, and AI-powered writing assistance.

The architecture supports modular development, maintainability, security, and future scalability.

---

Document Prepared By:
Sishika – Frontend Lead
Thirupathi – Backend & AI Lead

Organization: HIT Foundation
