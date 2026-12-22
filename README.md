# UNISA Nexus Hub

**Discipline:** Software Engineering

A role-based student resource portal for UNISA (University of South Africa) students and team administrators. It brings together shared file storage, study-group meeting scheduling, team role management, announcement management, and activity auditing in one web application.

Live demo: https://bongamanzini.github.io/unisa-nexus-hub/

## Features

- **Secure Vault:** Upload, encrypt/decrypt, and manage shared study files and resources.
- **Meetings:** Schedule, view, and manage team or study-group meetings.
- **Team Sharing:** Manage team members, assign roles, and coordinate shared workspaces.
- **Ad Manager:** Create, update, and delete promotional or announcement ads (available to `Owner/Admin` and `Marketing Manager` roles).
- **Audit Log:** Track user actions with timestamps, severity levels, and event details.
- **Hybrid Sync:** Queue and track large file transfers with auto-sync support.
- **Role-Based Access Control:** Conditionally render views and tabs for `Owner/Admin`, `Sync Manager`, `Marketing Manager`, and standard student users.
- **Authentication:** Login, sign-up, and logout flows with session state managed through React Context.

## Stack

- **Framework & Language:** React 18, TypeScript 5, Vite 5
- **UI & Styling:** Shadcn UI, Radix UI, Tailwind CSS 3, Lucide React, Sonner, next-themes
- **Routing & State:** React Router DOM v6, TanStack React Query v5, React Context
- **Forms & Validation:** React Hook Form, Zod
- **Charts:** Recharts

## Running locally

Requires Node.js v18+ and npm v9+ (or Bun).

```bash
git clone https://github.com/BongaManzini/unisa-nexus-hub.git
cd unisa-nexus-hub
npm install
npm run dev
```

Vite starts the local dev server at `http://localhost:8080` (or the next available port).

Available scripts from `package.json`:

- `npm run dev` — start the development server with HMR
- `npm run build` — build production assets to `dist/`
- `npm run build:dev` — build in development mode
- `npm run preview` — preview the production build locally
- `npm run lint` — run ESLint

## License

MIT
