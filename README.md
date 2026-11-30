# Task Manager (frontend)

A Next.js frontend for the [Task Manager API](https://github.com/dimetrius-tech/task-manager-api): a Kanban board with drag and drop, task editing, dashboard stats and user accounts.

## Features

- Register and log in (JWT), with protected routes via Next.js middleware
- Kanban board with drag and drop between statuses (pending, in progress, completed)
- Create and edit tasks in a modal: priority, due date picker, assignee
- Dashboard with total, completed, due-today and overdue task counts
- Profile settings: update name and email, change password, upload an avatar
- Toast notifications with Sonner

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui (Radix UI) · Axios · @hello-pangea/dnd · date-fns

## Pages

`/login` · `/register` · `/dashboard` · `/tasks` · `/settings`

## Running locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

The API base URL is set in `lib/api.ts`. Point it at your own [Task Manager API](https://github.com/dimetrius-tech/task-manager-api) instance if needed.
