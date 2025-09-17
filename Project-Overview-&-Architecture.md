# KU-Hangout Project Overview

## �� Project Description
KU-Hangout is a web application designed for KU students to connect, plan activities, and hang out together. The platform facilitates social interaction and event planning within the university community.

## Architecture Overview
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Frontend │ │ Backend │ │ Database │
│ (React) │◄──►│ (Django) │◄──►│ (SQLite/ │
│ Port: 5173 │ │ Port: 8000 │ │ PostgreSQL) │
└─────────────────┘ └─────────────────┘ └─────────────────┘


## Tech Stack

### Frontend
- **Framework**: React 19.1.1
- **Build Tool**: Vite 7.1.2
- **UI Library**: React Bootstrap 2.x
- **Styling**: Bootstrap 5.x + Custom CSS
- **State Management**: React Context API
- **Routing**: React Router DOM 7.8.2
- **HTTP Client**: Axios 1.11.0
- **Form Handling**: React Hook Form 7.62.0
- **Validation**: Zod 4.1.5

### Backend
- **Framework**: Django 5.x
- **API**: Django REST Framework
- **Authentication**: JWT (Simple JWT)
- **Database**: SQLite (Development) / PostgreSQL (Production)
- **CORS**: django-cors-headers

## 📁 Project Structure
KU-Hangout/
├── frontend/ # React frontend
│ ├── src/
│ │ ├── components/ # Reusable components
│ │ ├── pages/ # Page components
│ │ ├── services/ # API services
│ │ ├── context/ # React contexts
│ │ ├── hooks/ # Custom hooks
│ │ └── utils/ # Utility functions
│ └── public/ # Static assets
├── backend/ # Django backend
│ ├── accounts/ # User authentication
│ ├── plans/ # Plan management
│ ├── participants/ # Plan participants
│ ├── reviews/ # User reviews
│ ├── tags/ # Plan tags
│ ├── chat/ # Chat functionality
│ └── users/ # User profiles
└── docs/ # Documentation


## Design System
- **Primary Color**: Green (#28a745)
- **Secondary Color**: Dark Gray (#2d2d2d)
- **Typography**: Segoe UI, Tahoma, Geneva, Verdana
- **Spacing**: Bootstrap spacing system
- **Components**: React Bootstrap components