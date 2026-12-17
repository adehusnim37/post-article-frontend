# Post Article — Frontend

React + Vite + TypeScript web interface for managing and previewing articles.

## Requirements

- Node.js 18+
- Running backend API (default `http://localhost:8080`)

## Setup

1. Copy environment variables:

```bash
cp .env.example .env
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server (default `http://localhost:5173`):

```bash
npm run dev
```

## Build

```bash
npm run build
```

## Routes

- `/` — **All Posts**: `Published`, `Drafts`, and `Trashed` tabs with counts, edit and trash actions, inline undo when moving to trash, and confirmation before permanent deletion.
- `/new` — **Add New**: create an article with live minimum-length indicators and `Publish` / `Draft` actions.
- `/edit/:id` — **Edit Article**: edit an existing article and update its status.
- `/preview` — **Preview**: paginated list of published articles (3 per page).
