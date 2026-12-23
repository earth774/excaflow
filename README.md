# Excaflow

Excaflow is a whiteboard web app for specs and diagrams. Sketch architecture, flows, and UI on a shared canvas so a team can agree on one picture.

**Live site:** [https://excaflow.vercel.app](https://excaflow.vercel.app)

Draw what you mean. Build what you drew. Rooms are stored as canvas scenes, grouped into projects, and synced to PostgreSQL.

## Who it is for

- Developers and product people who need to map a flow, system, or screen before they write the spec.
- Small teams that want a shareable board: the owner edits, anyone with the link can view.
- People who want a first diagram from a short prompt, then refine it by hand on the canvas.

## Features

- **Drawing rooms** — Excalidraw canvas per room. Create a room, copy its link, and share it. Non-owners open the same URL in view-only mode.
- **Dashboard** — After sign-in, rooms live in a dashboard with search, tags, pagination, and projects (shown as folders). Drag a room into a project to group it.
- **Local drafts and server sync** — The browser keeps a local draft. Owners use **Save to Server**, **Check Status**, and **Pull from Server** to reconcile the draft with PostgreSQL.
- **Version history** — Owners can open saved versions of a room and restore an earlier scene.
- **Image attachments** — Images on the canvas upload to object storage (Cloudflare R2) so the same files open on another machine.
- **AI diagram generation** — A prompt produces Mermaid, which is converted onto the Excalidraw canvas. This needs an OpenAI API key. Monthly quotas apply (see plans below).
- **Accounts and billing** — Email/password auth via Supabase. Free and Pro plans; Pro checkout and the customer portal go through Stripe.

## Plans

Limits live in [`lib/planTier.ts`](lib/planTier.ts) and are enforced on the server.

| | Free | Pro |
| --- | --- | --- |
| Price | $0 / month | $5 / month |
| Projects | Up to 5 | Unlimited |
| Rooms per project | Up to 5 | Unlimited |
| AI diagram generations | 15 / calendar month (UTC) | 500 / calendar month (UTC) |
| Cloud sync | Yes | Yes |

## Stack

- Next.js (App Router), React, TypeScript, Tailwind CSS
- Excalidraw and Mermaid → Excalidraw
- PostgreSQL with Prisma
- Supabase Auth
- Stripe subscriptions
- Cloudflare R2 for room images (Supabase Storage remains for older files)
- OpenAI for diagram generation (`gpt-4o-mini` by default)
- Vitest for unit tests

## Run locally

You need Node.js, a PostgreSQL database, and a Supabase project for auth.

```bash
git clone https://github.com/earth774/excaflow.git
cd excaflow
npm install
```

Create a `.env` file in the project root. `.env*` is gitignored.

**Required for the app to start and sign in**

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key |

**Needed for specific features**

| Variable | Purpose |
| --- | --- |
| `R2_ENDPOINT`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_BASE_URL` | Upload canvas images to Cloudflare R2 |
| `OPENAI_API_KEY` | AI diagram generation |
| `OPENAI_MODEL_NAME` | Optional; defaults to `gpt-4o-mini` |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PRICE_ID` | Pro checkout, webhooks, and price |
| `NEXT_PUBLIC_BASE_URL` | Public site URL used in Stripe redirects |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Supabase Storage access for older room files |

Apply the schema, then start the dev server:

```bash
npm run db:migrate
npm run dev
```

`npm run db:push` also syncs the Prisma schema to the database if you want a quicker local setup.

Open [http://localhost:3000](http://localhost:3000).

Other useful scripts:

```bash
npm run build      # prisma generate && next build
npm run lint
npm test           # Vitest
npm run db:studio  # Prisma Studio
```

## Project layout

```
app/
  page.tsx              # Marketing landing page
  dashboard/            # Signed-in rooms and projects
  room/[roomId]/        # Canvas
  login/, signup/       # Auth
  api/                  # Rooms, projects, sync, uploads, AI, Stripe
lib/
  planTier.ts           # Free and Pro limits
  planLimits.ts         # Server-side Pro and quota checks
  storage.ts            # Local room drafts
prisma/
  schema.prisma         # Room, Project, User, history, AI usage
```

## Maintainer

Sutthipong Nuanma ([GitHub @earth774](https://github.com/earth774))
