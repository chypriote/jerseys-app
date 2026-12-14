# Jerseys

A football jersey Collection and Wishlist, shown as a wall of Kits. The Owner adds and edits the Jerseys. Visitors only look.

Stack: SvelteKit (Svelte 5) on Cloudflare Workers, Drizzle ORM on D1, Pictures in R2, shadcn-svelte and Tailwind CSS v4.

This repository holds one app, `apps/jerseys`, and the three shared packages it uses (`packages/showcase`, `packages/owner`, `packages/universe`). Everything runs on the free Cloudflare tier.

## Before you start

- Node.js 22 or newer, and npm.
- A Cloudflare account (free plan). Sign in with `npx wrangler login` from `apps/jerseys`.
- A TheSportsDB API key, for the Kit picture lookup. The free test key `123` works but returns few rows.

## Install

From the repository root, once:

```
npm install
```

Run every command below from the repository root with `-w apps/jerseys`, except the `wrangler` commands, which run from `apps/jerseys`.

## Deploy to your Cloudflare account

1. Create the database and copy its id:

   ```
   cd apps/jerseys
   npx wrangler d1 create jerseys
   ```

   Put the `database_id` it prints into `apps/jerseys/wrangler.jsonc`, in place of `REPLACE_WITH_YOUR_D1_DATABASE_ID`.

2. Enable R2 in the Cloudflare dashboard, then create the bucket for the Pictures:

   ```
   npx wrangler r2 bucket create jerseys-covers
   ```

3. Keep `OWNER_COOKIE_DOMAIN` as `""` in `wrangler.jsonc`. The Owner login then works on your `*.workers.dev` address only.

4. Set the three secrets. Each command asks for the value:

   ```
   npx wrangler secret put OWNER_PASSWORD
   npx wrangler secret put JWT_SECRET
   npx wrangler secret put THESPORTSDB_KEY
   ```

   - `OWNER_PASSWORD`: the password the Owner types on `/login`.
   - `JWT_SECRET`: a long random value that signs the login token. Make one with `openssl rand -hex 32`.
   - `THESPORTSDB_KEY`: your TheSportsDB key.

5. Create the tables. From the repository root:

   ```
   npm run db:migrate:remote -w apps/jerseys
   ```

6. Build and deploy. From the repository root:

   ```
   npm run deploy -w apps/jerseys
   ```

   Wrangler prints the URL of the app. Open `/login` and sign in with `OWNER_PASSWORD`.

When you update the code later, run step 5 again if the new version adds a migration (a new file in `apps/jerseys/drizzle/`), then step 6.

## Run locally

Put the secrets in `apps/jerseys/.dev.vars`. This file is git-ignored:

```
OWNER_PASSWORD=change-me
JWT_SECRET=change-me-too
THESPORTSDB_KEY=123
```

Then, from the repository root:

```
npm run db:migrate:local -w apps/jerseys
npm run dev -w apps/jerseys
```

## Checks

```
npm run ci -w apps/jerseys
```

This runs format, lint and type checks, the tests (in the Workers runtime, with a real D1 and R2), and the build.

## Commands

| Command                                     | What it does                                                             |
| ------------------------------------------- | ------------------------------------------------------------------------ |
| `npm run dev -w apps/jerseys`               | Dev server                                                               |
| `npm run build -w apps/jerseys`             | Build for Cloudflare                                                     |
| `npm run deploy -w apps/jerseys`            | Build and `wrangler deploy`                                              |
| `npm run ci -w apps/jerseys`                | Format, lint, type checks, tests and build                               |
| `npm run types -w apps/jerseys`             | Regenerate `worker-configuration.d.ts` after editing `wrangler.jsonc`    |
| `npm run db:generate -w apps/jerseys`       | New Drizzle migration from `src/lib/server/db/schema.ts` into `drizzle/` |
| `npm run db:migrate:local -w apps/jerseys`  | Apply migrations to the local D1                                         |
| `npm run db:migrate:remote -w apps/jerseys` | Apply migrations to your D1                                              |

## Layout

- `apps/jerseys/src/lib/server/db/schema.ts`: Drizzle schema. `apps/jerseys/drizzle/`: migrations.
- `apps/jerseys/src/lib/server/catalog/`: the domain rules and the TheSportsDB lookup.
- `apps/jerseys/test/`: test setup. Tests run against the migrations in `drizzle/`.
- `apps/jerseys/GLOSSARY.md`: the domain terms. `DESIGN.md`, `TOKENS.md` and `COMPONENTS.md`: the look and the components.
