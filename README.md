---
title: AutoOMR
emoji: 📝
colorFrom: blue
colorTo: purple
sdk: docker
pinned: false
license: mit
app_port: 7860
---

# AutoOMR - Automated OMR Evaluation System

An automated Optical Mark Recognition (OMR) evaluation system built with React and TypeScript.

## Features

- Camera capture for OMR sheets
- File upload support
- Answer key management
- Student report generation
- Results dashboard
- Answer comparison tools

## Technology Stack

- **Frontend**: React 18, TypeScript, Vite
- **UI Components**: Radix UI, Tailwind CSS
- **Backend**: Hono (serverless functions)
- **Database**: Supabase
- **Deployment**: Docker, Hugging Face Spaces

## Local Development

```bash
npm install
npm run dev
```

## Building for Production

```bash
npm run build
```

## Docker

```bash
docker build -t autoomr .
docker run -p 7860:7860 autoomr
```

## Environment Variables

Make sure to set up your Supabase environment variables for full functionality.
