# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/path/to/file.test.tsx

# Type check
npx tsc --noEmit

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Run new migrations
npx prisma migrate dev
```

## Environment

- `ANTHROPIC_API_KEY` — optional. Without it, a `MockLanguageModel` is used that returns static hardcoded components.
- `JWT_SECRET` — optional. Defaults to `"development-secret-key"`.

## Architecture

### Overview

UIGen is a Next.js 15 App Router application. Users describe React components in a chat; Claude generates them using tool calls; a live preview renders the result in-browser via Babel transpilation.

### Request / AI flow

1. The chat UI (`src/components/chat/ChatInterface.tsx`) uses the Vercel AI SDK `useChat` hook, backed by `src/lib/contexts/chat-context.tsx`.
2. Chat messages POST to `src/app/api/chat/route.ts`, which calls `streamText` with two tools:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/edit files via string replacement
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete files
3. The model used is `claude-haiku-4-5` (real) or `MockLanguageModel` (no API key). See `src/lib/provider.ts`.
4. On stream finish, if the user is authenticated and a `projectId` is present, the full message history and file system state are persisted to the database.

### Virtual File System

All generated files live in a **`VirtualFileSystem`** instance (`src/lib/file-system.ts`) — nothing is written to disk. The VFS is:
- Held in React context on the client (`src/lib/contexts/file-system-context.tsx`)
- Serialized as `Record<string, FileNode>` and sent with each chat request
- Deserialized on the server inside the API route per-request

### Preview

`src/components/preview/PreviewFrame.tsx` renders generated JSX/TSX in-browser. It transpiles files using `@babel/standalone` and renders them in an iframe or inline via a custom module resolution approach.

### Auth

- JWT-based, stored in an HTTP-only cookie (`auth-token`). 7-day expiry.
- `src/lib/auth.ts` — server-only: `createSession`, `getSession`, `deleteSession`, `verifySession`
- `src/middleware.ts` — protects `/api/projects` and `/api/filesystem` routes
- Anonymous users can use the app without signing in; their work is not persisted.

### Data persistence

- SQLite via Prisma. Schema at `prisma/schema.prisma`. Generated client at `src/generated/prisma/`.
- Two models: `User` (email + bcrypt password) and `Project` (stores serialized messages + VFS data as JSON strings).
- Server actions in `src/actions/` handle project CRUD.

### Key contexts

- `FileSystemProvider` — owns the `VirtualFileSystem` instance and exposes file CRUD to all client components
- `ChatProvider` — owns `useChat` state, streams to `/api/chat`, updates the file system from tool call results

### UI layout

`src/app/main-content.tsx` is the root client component. It renders a resizable two-panel layout:
- Left: `ChatInterface`
- Right: tabbed `PreviewFrame` or (`FileTree` + `CodeEditor`)

Route `/` redirects authenticated users to their most recent project (or creates one). Route `/[projectId]` requires auth and loads the project server-side before rendering `MainContent`.
