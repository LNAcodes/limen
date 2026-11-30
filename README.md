# Limen

*Limen* is Latin for threshold: the space between two rooms.

Limen is a platform where people from schools, daycare, youth welfare and education administration can talk to each other about the things they all deal with, but rarely solve together: transitions between school stages, inclusion, all-day schooling, who is responsible for what.

I built it as my solo capstone project at the end of the advanced course.

**Live:** [limen-gilt-xi.vercel.app](https://limen-gilt-xi.vercel.app) · **API docs:** [limen-api.onrender.com/api/docs](https://limen-api.onrender.com/api/docs)

> The live demo is offline: the free Render database expired in November 2026.

## Why I built this

I was a teacher for nine years and now work in child and youth protection. Teachers, youth welfare offices, school social workers and daycare staff work with the same children, but mostly side by side, not together. And the people who decide on structures rarely hear directly from the people who live with them every day.

Limen is my attempt to create a room where professionals from different fields, but under the same umbrella, can communicate and cooperate directly.

## One rule: structures, not cases

Limen is for talking about processes and experiences, never about specific children or families. No personal data of third parties ends up on the platform. The app says this clearly where people write.

## What it does

- Read threads and replies without an account
- Register, log in, and write threads and replies in topic categories
- Every post shows the author's professional field, so you know from which perspective someone speaks
- Only authors can edit their own posts. Admins can delete any post
- You can delete your own account. The posts stay, but show "former member" instead of the author's name
- Your email address is only visible to you

Right now anyone can register, and the professional field is not checked. Making Limen a closed space for verified professionals is the next big step. I wanted a stable core first.

## Accessibility

It was important to me to treat accessibility as a design decision from the start: semantic HTML, a skip link, visible focus outlines, enough contrast in light and dark mode, labels on every input, and category badges that never rely on color alone. Lighthouse gives the live site 100 for accessibility.

## Tech

NestJS, TypeScript, PostgreSQL, TypeORM, Passport and JWT in the backend. Next.js (App Router), Tailwind, shadcn/ui and NextAuth in the frontend. Tests with Vitest and Supertest, manual API tests with Bruno. Bun as package manager.

## How I worked

I planned the project on a Kanban board, one ticket per branch per pull request, no direct pushes to main.

I used AI a lot while building Limen, mostly as a tutor: to explain concepts, find bugs and talk through decisions. The idea, the scope and the decisions are mine, and I can explain every part of the code.

## Known limitations

- After someone deletes their account, their token stays valid for up to a day. The frontend logs them out right away, so this only matters for direct API calls.
- The database schema syncs automatically from the code, also in production. Migrations would be the cleaner way.
- The integration tests run against the development database, not a separate test database.

## What's next

- Admins verify new accounts, so only professionals can read and write
- Email verification
- Filter by category or professional field, e.g. "What does practice say about this?"
- Search and pagination
- Archiving and deactivating instead of deleting

## Open questions: privacy

Limen is built around one rule: structures, not cases. But a rule is not a guarantee. Two problems are not solved yet.

### 1. The data of the people who use Limen

- To post, you need an account with your real name, your email and your professional field.
- If this data leaked, anyone could see who criticized which structures. For teachers or people working at a youth welfare office, this could be risky at work.
- There is a conflict built into the idea: a closed platform needs verified identities, but people only speak openly if they feel protected. The more closed Limen becomes, the more real data it holds.
- This is not a theoretical risk. In August 2026, data from the Berlin state administration was stolen and published, including personal data of employees and possibly citizens ([Berlin Data Protection Commissioner](https://www.datenschutz-berlin.de/datenschutz/hinweise-zum-hackerangriff-auf-berlin/)).

Ideas I want to explore:
- display names instead of real names
- store as little data as possible

### 2. Conclusions about children

- Even a post about structures can point to real children. In a small daycare or the only special needs school in a district, one "structural" example can be enough to identify a child or a family.
- The professional field, the region and the content of a post together reveal more than each part alone.

Ideas I want to explore:
- still thinking about it ...

## Run it locally

You need Node.js 20.19+ or 22.12+, Bun and a local PostgreSQL database called `limen_dev`.

```bash
# backend, runs on http://localhost:3000
cd backend
cp .env.example .env    # set DATABASE_URL
bun install
bun run start:dev

# frontend, runs on http://localhost:3001
cd frontend
cp .env.example .env.local
bun install
bun run dev
```

Tests: `bun run test` (unit) and `bun run test:e2e` (integration, needs Postgres) in the backend folder.
