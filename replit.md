# AutoOMR - Automated OMR Evaluation System

## Overview
An automated Optical Mark Recognition (OMR) evaluation system built with React, TypeScript, and Vite. This application helps evaluate OMR answer sheets for educational assessments.

## Project Architecture
- **Frontend**: React 18 with TypeScript
- **Build Tool**: Vite 6.3.6
- **UI Framework**: Radix UI components with Tailwind CSS
- **Styling**: Custom CSS with Tailwind classes
- **Backend Integration**: Supabase for data storage and API
- **Package Manager**: npm

## Current Status
- ✅ Successfully set up for Replit environment
- ✅ Running on port 5000 with proper host configuration
- ✅ All dependencies resolved and working
- ✅ Development workflow configured
- ✅ Deployment configuration set up

## Key Features
- Camera capture for OMR sheets
- File upload support for answer sheets
- Answer key management system
- Student report generation
- Results dashboard with analytics
- Answer comparison tools

## Development Setup
- Frontend server runs on port 5000
- Uses ESM module system
- PostCSS with Tailwind CSS for styling
- TypeScript configuration optimized for React

## Recent Changes (Sep 23, 2025)
- Fixed versioned import statements to use standard npm package names
- Added proper TypeScript configuration files
- Configured Vite for Replit environment with correct host settings
- Set up Tailwind CSS with PostCSS
- Configured deployment for autoscale target
- Added module type specification to package.json
- Created GitHub Actions workflows for automated deployment to Hugging Face Spaces
- Set up CI/CD pipeline with build and test automation
- Configured Hugging Face token as secure environment variable

## User Preferences
- Uses modern React patterns with hooks
- Implements responsive design with Tailwind CSS
- Follows TypeScript best practices
- Uses component-based architecture with Radix UI

## Project Structure
```
src/
├── components/          # React components
│   ├── ui/             # Reusable UI components (Radix UI based)
│   ├── AnswerComparison.tsx
│   ├── AnswerKeyUpload.tsx
│   ├── CameraCapture.tsx
│   ├── FileUpload.tsx
│   ├── ResultsDashboard.tsx
│   └── StudentReports.tsx
├── styles/             # Global CSS styles
├── utils/              # Utility functions
│   └── supabase/       # Supabase client configuration
├── App.tsx             # Main application component
└── main.tsx            # Application entry point
```