# Jerseys

A football jersey Collection and Wishlist, shown as a wall of Kits. The Owner adds and edits the Jerseys. Visitors only look.

SvelteKit on Cloudflare Workers, with a D1 database and an R2 bucket. The app is `apps/jerseys`. The `packages/` folders are shared code it needs. Everything runs on the free Cloudflare tier.

## Run it on your computer

You need Node.js 22 or newer.

```
npm install
```

Put the secrets in `apps/jerseys/.dev.vars` (git-ignored):

```
OWNER_PASSWORD=change-me
JWT_SECRET=change-me-too
THESPORTSDB_KEY=123
```

`123` is the free TheSportsDB test key. It works but returns few rows.

Then:

```
npm run db:migrate:local -w apps/jerseys
npm run dev
```

Open the URL it prints. Sign in on `/login` with `OWNER_PASSWORD`.

## Deploy to your Cloudflare account

You need a Cloudflare account (free plan) and a TheSportsDB API key.

**1. Sign in to Wrangler**

```
cd apps/jerseys
npx wrangler login
```

**2. Create the database and the bucket**

```
npx wrangler d1 create jerseys
npx wrangler r2 bucket create jerseys-covers
```

R2 must be turned on in the Cloudflare dashboard first.

**3. Link the database**

The first command prints a `database_id`. Put it in `apps/jerseys/wrangler.jsonc`, in place of `REPLACE_WITH_YOUR_D1_DATABASE_ID`.

Leave `OWNER_COOKIE_DOMAIN` as `""`.

**4. Set the three secrets**

Still in `apps/jerseys`. Each command asks for the value:

```
npx wrangler secret put OWNER_PASSWORD
npx wrangler secret put JWT_SECRET
npx wrangler secret put THESPORTSDB_KEY
```

- `OWNER_PASSWORD`: the password for `/login`.
- `JWT_SECRET`: any long random text. `openssl rand -hex 32` makes one.
- `THESPORTSDB_KEY`: your TheSportsDB key.

**5. Create the tables and deploy**

From the repository root:

```
npm run db:migrate:remote
npm run deploy
```

Wrangler prints the address of your app. Open `/login` on it.

After you update the code, run `npm run db:migrate:remote` again if there is a new file in `apps/jerseys/drizzle/`, then `npm run deploy`.

## Checks

```
npm run ci -w apps/jerseys
```

This runs format, lint and type checks, the tests (with a real D1 and R2 in the Workers runtime), and the build.

## Where things are

- `apps/jerseys/src/lib/server/db/schema.ts`: the database tables. `apps/jerseys/drizzle/`: the migrations.
- `apps/jerseys/src/lib/server/catalog/`: the rules and the TheSportsDB lookup.
- `apps/jerseys/GLOSSARY.md`: the domain terms. `DESIGN.md`, `TOKENS.md` and `COMPONENTS.md` in the same folder: the look.
