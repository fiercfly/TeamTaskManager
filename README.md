# Team Task Manager

A professional-grade, full-stack collaborative task management application built with the modern web stack.

## Tech Stack

- **Frontend**: Next.js 14 (App Router), Tailwind CSS v4, Lucide Icons
- **Backend**: Next.js Server Actions & API Routes
- **Database**: SQLite (Development) / PostgreSQL (Production) with Drizzle ORM
- **Authentication**: NextAuth.js (Auth.js) v5
- **Components**: Shadcn UI, Sonner Toasts

## Features

- **Project Workspaces**: Create projects and invite team members.
- **Kanban Task Board**: Manage tasks with priority and real-time status updates.
- **Analytics Dashboard**: Get insights into team productivity and task health.
- **Role-Based Access**: Admins can manage team membership and project settings.
- **Responsive Design**: Sleek dark-mode interface optimized for all devices.

## Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Set Up Environment
Create a `.env.local` file:
```env
DATABASE_URL="sqlite.db"
NEXTAUTH_SECRET="your-secret-here"
NEXTAUTH_URL="http://localhost:3000"
```

### 3. Initialize Database
```bash
npx drizzle-kit push
```

### 4. Run Development Server
```bash
npm run dev
```

## Deployment to Railway

1. Push this repository to GitHub.
2. In Railway, create a new Project from GitHub.
3. Add a PostgreSQL database.
4. Set the Environment Variables (`DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`).
5. Ensure the `drizzle.config.ts` dialect is set to `postgresql` and `src/db/index.ts` uses the `@neondatabase/serverless` or `postgres` adapter if you are moving from SQLite to Postgres for production.

## License
MIT
