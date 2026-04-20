# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Attendance Management System

**Product**: AttendTrack — University Attendance Management System  
**Artifact**: `artifacts/attendance-system` (Vite + React, path `/`)  
**API**: `artifacts/api-server` (Express 5, port 8080)

### Pages
- `/` — Landing page with role selector (Admin / Faculty / Student)
- `/dashboard` — Admin dashboard: stats, trend chart, at-risk students, course overview, recent activity
- `/students` — Admin student management (list, search, add, delete)
- `/faculty` — Admin faculty management (list, add, delete)
- `/courses` — Admin course management (list, add, delete, enrolled count)
- `/attendance` — Admin attendance log (filter by course/status, update individual records)
- `/student/:id` — Student view: subject-wise attendance breakdown with progress bars
- `/faculty/:id` — Faculty view: courses list with "Mark" button per course
- `/mark-attendance/:courseId` — Attendance marking page (per-student status buttons, bulk submit)

### Database Schema (lib/db/src/schema/)
- `students` — id, name, email, rollNumber, department, semester
- `faculty` — id, name, email, employeeId, department
- `courses` — id, name, code, department, semester, facultyId
- `enrollments` — id, studentId, courseId
- `attendance` — id, studentId, courseId, date, status (present/absent/late/excused)

### API Routes (artifacts/api-server/src/routes/)
- CRUD: `/api/students`, `/api/faculty`, `/api/courses`, `/api/attendance`, `/api/enrollments`
- Bulk: `POST /api/attendance/bulk`
- Dashboard: `/api/dashboard/overview`, `/api/dashboard/at-risk`, `/api/dashboard/trend`, `/api/dashboard/recent-activity`, `/api/dashboard/course-stats`
- Student summary: `GET /api/students/:id/attendance-summary`
- Course students: `GET /api/courses/:id/students`

### Seed Data
- 4 faculty, 10 students, 5 courses, enrollments, 120 attendance records (April 2026)
