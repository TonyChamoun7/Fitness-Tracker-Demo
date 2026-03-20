# Fitness Tracker

![Next.js](https://img.shields.io/badge/Frontend-Next.js-black)
![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-green)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue)
![Clerk](https://img.shields.io/badge/Auth-Clerk-purple)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-black)
![Render](https://img.shields.io/badge/API-Render-purple)
![i18n](https://img.shields.io/badge/Support-English%20%2F%20French-orange)

A production-style full-stack fitness tracking application built with **Next.js, TypeScript, Tailwind CSS, FastAPI, SQLAlchemy, Neon PostgreSQL, and Clerk**.

Designed to feel like a real product rather than a basic CRUD demo, Fitness Tracker brings together **bodyweight tracking, macro logging, workout management, dashboard analytics, mobile-first gym logging, authentication, cloud deployment, and bilingual support** in one cohesive experience.

---

## Live Demo

- **Frontend:** https://fitness-tracker-nine-olive.vercel.app/en
- **Backend API:** https://fitness-tracker-awif.onrender.com
- **Demo Video:** https://youtu.be/ShTeD57N6Ck

---

## Overview

Most fitness apps focus on only one area, such as weight, nutrition, or workouts. This project was built to bring those workflows together into a single full-stack product with a clean interface, persistent user data, and a strong focus on usability across desktop and mobile.

A major goal was to build something that feels closer to a real SaaS product than a portfolio mockup, including:
- authenticated user flows
- cloud-hosted persistence
- responsive UI
- English/French localization
- frontend/backend API integration
- deployment and production debugging
- mobile-first workout logging

---

## Core Features

### Dashboard
A central overview page that gives users a quick read on current progress and daily status.

- daily summary for a selected day
- macro target comparisons
- workout summary
- weight overview
- streaks and adherence indicators
- recent activity
- quick actions
- current settings snapshot

Target comparison styling was intentionally tuned to reflect real user intent:
- **calories over target** = negative
- **protein, carbs, fat, and fiber over target** = positive

### Weight Tracking
A dedicated bodyweight section for tracking trends, pace, and goal progress.

- log entries by date
- recent entries view
- analytics cards
- trend and pace indicators
- target weight tracking
- phase and goal progress
- mobile-friendly entry flow

### Macros Tracking
A nutrition logging experience designed for quick day-to-day use.

- food entry logging
- daily macro totals
- manual totals option
- target comparison cards
- sugar and sodium tracking
- daily summaries
- weekly summaries
- French localization support
- mobile-optimized layout

### Workouts
The workout system is organized into three main modes.

#### In-Gym Mode
Built specifically for active workout logging on mobile.

- create a workout for a selected date
- workout name and notes
- body-part tabs:
  - chest
  - back
  - shoulders
  - arms
  - legs
  - abs
  - forearms
- add exercises by body part
- log sets with reps, weight, and notes
- session summary cards
- rest timer presets
- save workouts
- template-based actions

This mode received significant mobile polish to make logging practical during training on a phone.

#### Review Mode
A post-workout experience for reviewing and managing previous sessions.

- workout history
- repeat workout flow
- edit and delete workflow
- selected workout detail view
- body-part breakdown
- set-by-set review

#### Analytics
A progress-focused area for workout performance and exercise history.

- performance analytics
- exercise comparison views
- progress insights
- body-part frequency tracking
- tracked exercise summaries
- improving / stalled / newly logged sections
- comparison tables for selected exercises
- exercise history review

### Templates and Exercise Library
The workout system also includes:

- workout templates
- favorite exercises
- exercise library/history tracking

### Settings
A dedicated area for managing personal preferences and nutrition targets.

- units
- language
- timezone
- calorie target
- protein target
- carbs target
- fat target
- fiber target

### Internationalization
The application supports both **English** and **French** using route-based localization.

Examples:
- `/en/...`
- `/fr/...`

Translation support was implemented across:
- dashboard
- weight
- macros
- workouts
- settings

---

## Tech Stack

### Frontend
- Next.js
- TypeScript
- Tailwind CSS

### Backend
- FastAPI
- Python
- SQLAlchemy

### Database
- Neon PostgreSQL

### Authentication
- Clerk

### Deployment
- Vercel (frontend)
- Render (backend)

### Additional Focus Areas
- route-based internationalization
- responsive UI design
- REST API integration
- mobile-first workout logging
- cloud-hosted full-stack deployment

---

## Screenshots

### Home
![Home](home.png)

### Dashboard
![Dashboard](dashboard.png)

### Weight Tracking
![Weight](weight.png)

### Macros
![Macros](macros.png)

### Workouts - In-Gym Mode
![In Gym Mode](workouts-gym-mode.png)

### Workouts - Review Mode
![Review Mode](workouts-review-mode.png)

### Workouts - Analytics
![Workout Analytics](workouts-analytics.png)

### Settings
![Settings](settings.png)

### Workout History
![History](history.png)

### French Localization
![French Support](french-view.png)

---

## Architecture

The application uses a separated frontend/backend architecture designed around real authenticated flows and persistent cloud-hosted data.

### High-Level Design
- **Next.js frontend** handles routing, rendering, responsive UI, localization, and authenticated application pages
- **FastAPI backend** handles business logic, API endpoints, and data operations
- **Neon PostgreSQL** stores persistent user data
- **Clerk** manages authentication and identity
- **Vercel** hosts the frontend
- **Render** hosts the backend

### Data Flow
1. A user signs in through Clerk
2. The frontend loads protected routes
3. The frontend sends authenticated requests to the FastAPI backend
4. The backend validates access and interacts with PostgreSQL
5. Updated summaries, analytics, and user-specific data are rendered in the UI

### Data Managed by the Backend
- bodyweight entries
- nutrition and macro entries
- workout sessions
- workout templates
- favorite exercises
- exercise history
- user settings
- dashboard summary data

---

## Engineering Highlights

This project involved significantly more than building page-level UI. A major part of the work was stabilizing the full stack across authentication, deployment, backend routing, localization, and mobile usability.

Some of the issues solved during development included:
- Clerk token verification debugging
- `CLERK_ISSUER` and `CLERK_JWKS_URL` environment configuration
- cross-origin issues between Vercel and Render
- backend dependency fixes involving `PyJWT`, `psycopg2-binary`, and `cryptography`
- initial Render start path and deployment setup issues
- frontend/backend HTTP method mismatches
- FastAPI route ordering issues affecting workout templates
- translation consistency fixes across multiple pages
- mobile overflow and layout fixes, especially in workout logging flows

The backend root URL returning `404` is expected because no root API route is defined.

---

## Product Decisions

### Mobile-first workout logging
In-Gym Mode was treated as a primary product flow, not an afterthought. The layout was repeatedly refined to make workout logging practical on a phone during training.

### Unified fitness workflow
Instead of separating weight, nutrition, workouts, and settings into disconnected tools, the app combines them into one consistent product experience.

### Bilingual support
English/French support was implemented across the actual application through route-based localization, rather than as a superficial translation layer.

### Meaningful feedback
Target comparison colors were aligned with real fitness use cases, such as treating calorie overruns differently from macro overruns.

### Production-style deployment
The product was built and stabilized using a realistic multi-service setup:
- Vercel
- Render
- Neon
- Clerk

---

## Future Improvements

Planned improvements that would further strengthen the product include:
- richer workout charts and visual analytics
- recurring meals and saved food templates
- export/import support
- onboarding or demo mode
- automated testing
- CI/CD improvements
- stronger monitoring and error visibility
- smarter workout recommendations
