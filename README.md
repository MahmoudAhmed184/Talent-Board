# Talent Board

A role-based job board and recruitment platform built with a **Laravel 13** REST API and a **Vue 3** single-page application. Employers publish and manage openings, admins moderate listings before publication, and candidates search, apply with resumes, and receive live application-status updates over WebSockets.

## Implemented Features

### Roles & Access Control
- **Guest**: Browse approved active listings, filter jobs, view listing details, and register or log in.
- **Candidate**: Manage profile, skills, and resumes; search and filter jobs; submit applications; track status updates in real time; cancel eligible applications.
- **Employer**: Create, edit, and manage company job listings; upload company branding; review applicants; accept or reject applications.
- **Admin**: Review the pending-jobs moderation queue, approve or reject listings, and monitor platform activity metrics.

### Core Capabilities
- **Authentication & Authorization**: Token-based authentication and role policies via Laravel Sanctum.
- **Job Search & Filtering**: Filter by keyword, location, category, experience level, salary range, work mode (`remote`, `on-site`, `hybrid`), and recency with pagination.
- **Real-Time Status Updates**: Laravel Reverb WebSocket server paired with Laravel Echo in the Vue client for instant application status broadcasts.
- **Design System**: Token-based UI built with Vue 3.5, Tailwind CSS v4, Reka UI primitives, and `motion-v`.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** (`client/`) | Vue 3.5, TypeScript, Vite 8, Pinia 3, Vue Router 5, Tailwind CSS v4, Reka UI, `motion-v`, Laravel Echo, Vitest, Playwright |
| **Backend** (`server/`) | PHP 8.3+, Laravel 13, Laravel Sanctum, Laravel Reverb, Queues, Pest 4 |

## Local Development

### Backend (`server/`)

```bash
cd server
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
php artisan reverb:start
```

### Frontend (`client/`)

```bash
cd client
npm install
cp .env.example .env
npm run dev
```

## Repository Structure

- `client/` — Vue 3 SPA, Pinia stores, design-system components, Vitest and Playwright tests.
- `server/` — Laravel 13 REST API (`/api/v1`), policies, Reverb events, migrations, seeders, and Pest tests.
- `docs/` — SRS, route contracts, design system tokens, and information architecture specs.
