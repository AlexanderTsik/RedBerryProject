# RedClass: course learning platform

A course-browsing and enrollment platform built with React and TypeScript for the RedBerry internship assignment. It talks to the RedClass API at `https://api.redclass.redberryinternship.ge/api`.

## Features

- **Dashboard (`/`):** hero slider, featured courses, and "continue learning" cards with progress bars
- **Catalog (`/courses`):** course cards with a filter sidebar and pagination
- **Course page (`/courses/:id`):**
  - details, instructor and ratings
  - choose a schedule and enroll; there are dialogs for confirmation, schedule conflicts and course completion
  - rate the course
- **Enrolled-courses sidebar** that lists your current courses
- **Auth:** login and register modals (including an avatar upload), plus a profile modal to complete your profile
- Form validation with React Hook Form + Zod; server state cached with TanStack Query

## Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · TanStack Query · React Router · React Hook Form · Zod · Axios

## Project structure

```
src/
  api/          API calls: auth, courses, enrollments, filters, profile, reviews, schedule
  components/   catalog, dashboard, layout, modals, sidebar, ui
  hooks/        course fetching, enrollment logic and mutations, schedule selection, modal state
  pages/        DashboardPage, CatalogPage, CoursePage
  store/        AuthContext
  types/        shared TypeScript types
  utils/        formatting helpers (price, schedule, time slots, ratings, auth errors)
```

## Getting started

You need Node.js 18 or newer.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # type-check and build into dist/
npm run lint
```

## Branches

Each feature was built on its own branch and merged into `main`, mostly through pull requests: homepage, browsing page, course page, sidebar, auth, dashboard and navbar. Refactoring continues on the `refactor/*` branches. `deployment` has the import and config fixes made to prepare a deployment.
