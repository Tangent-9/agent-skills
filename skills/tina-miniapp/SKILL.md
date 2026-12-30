---
name: tina-miniapp
description: Build a TINA mini app end to end. Scaffold it, write its tina-miniapp.json manifest, wire the browser SDK and the app's own backend and MCP server, run it locally in the sandbox, deploy the page and backend to TINA's own hosting (Lambda or a container, either with its own Postgres database, and a container with a disk) or host them on the partner's own server, then check and submit it. Use this whenever someone wants to build, extend, debug, test, deploy, migrate or ship an app for the TINA workspace, or is working in a project that has a tina-miniapp.json, or mentions tina-miniapp.json, @tangent-9/miniapps-sdk, create-tina-miniapp, tina-miniapp login, apps create, link, deploy, env or url, tina-sandbox, a hosting block, embed_url, hosting.backend, hosting.database, DATABASE_URL, migrations, tina-miniapp db, tina.api.files or storing uploaded files, tina.knowledge or searching the app's own documents, super admins, launch_mode or a console view, app scopes, plans and seats, lifecycle hooks, approval previews or approval_defaults, Open in app links, an agent using the person's own Gmail, Google Calendar or Microsoft 365 (agents[].connectors, connectors.personal), a tina_identity MCP server, a mini app agent, or an app that gets framed by TINA. Reach for it even when the request says "an app for TINA", "put my app on TINA", "move my app off my own server", "host it ourselves" or names a template instead of saying "mini app".
---

# Build a TINA mini app

A mini app is three things: a page the TINA workspace frames in an iframe, a manifest
saying what the app may do, and usually a backend of your own. TINA can host both
(`tina-miniapp deploy`): the page as static files, the backend built from its Dockerfile.
Or the partner hosts them, and tells TINA the page's URL once it is live.
The division of labour is the thing to hold onto. TINA owns the subscription, the session and the consent. Your
service owns the records the app is actually about. That is true of the apps TINA
publishes itself, so a design that wants TINA to store the app's data is fighting the
platform. Uploaded files are the exception: TINA keeps the bytes for the app with
`tina.api.files`, and the app's own records point at them by key.

## Scaffold, do not hand-write

The CLI ships templates that already validate against the platform schema. Starting from
one is faster than assembling files and finding out at submit which fields were wrong.

```bash
npx @tangent-9/create-tina-miniapp <dir> --template <name>
```

Run by a person at a terminal, it asks whether the app has a screen and a server of its
own, recommends a template, asks who hosts the page, and offers to install. A flag answers
its own question and the rest are still asked. From an agent, pass every answer, because
nobody is there to give one:

```bash
npx @tangent-9/create-tina-miniapp <dir> --template fullstack --hosting tina --install
```

`--hosting tina` (the default) lets TINA host the page; `--hosting self` is the partner's
own server, covered below. Ask the person which they want if the request does not say.
`--yes` takes every default and installs nothing. `--ui` starts the app on the SDK's
optional UI kit (see "The app's design" below); leave it off unless the person asks for it.

The CLI installs with, and prints commands for, whichever package manager ran it: npm,
pnpm, yarn or bun. The project's README uses the same one. Where this skill writes
`npx tina-miniapp`, a pnpm project runs `pnpm exec tina-miniapp`, yarn `yarn tina-miniapp`
and bun `bunx tina-miniapp`. Use the one the project's lockfile names; mixing them leaves
two lockfiles.

| Template | Choose it when |
| ----------------- | ------------------------------------------------------ |
| `react-vite` (default) | the app has a screen and an agent |
| `fullstack` | the app also keeps records or gives its agent tools, so it needs a server. The agent's tools are an MCP server at `/api/mcp` |
| `agent-companion` | the app is an agent and nothing else |

`agent-companion` is a manifest and a README, nothing to install. That matters for one
thing only: with no `node_modules` there is no local `tina-miniapp` binary, so its commands
are `npx @tangent-9/create-tina-miniapp <cmd>`. The other two templates depend on the CLI,
so `npx tina-miniapp <cmd>` resolves locally. `agent-companion` has no `dev` scripts either,
so `dev --sandbox` does not apply to it. Run the sandbox on its own with
`npx -p @tangent-9/miniapps-sdk tina-sandbox`.

After `npm install`, read `node_modules/@tangent-9/miniapps-sdk/README.md`. It is the SDK's
own reference, it ships with the exact version installed, and it is more current than
anything restated here. Read it before writing page code.

## The loop

```bash
npx tina-miniapp dev --sandbox  # the page, its backend and a local stand-in for TINA
npx tina-miniapp validate       # the manifest against the platform's own schema
npx tina-miniapp login          # once per machine; the person approves it in the portal
npx tina-miniapp apps create    # once per app: the listing, linked to this project
npx tina-miniapp deploy         # hosted apps: build, upload, and publish on TINA
npx tina-miniapp env set K v    # a hosted backend's settings and secrets
npx tina-miniapp url https://…  # self-hosted apps: where the live page is (embed_url)
npx tina-miniapp doctor         # framing headers, the hook endpoint and DESIGN.md, against a running app
npx tina-miniapp submit         # send the version for review
```

**Every command after `login` works on a listing**, the app's entry in the partner portal.
They find it through `.tina/project.json` (ids only, safe to commit), else by the manifest's
`name`. Make it from the terminal with `apps create`, which creates the listing and writes
that file:

```bash
npx tina-miniapp apps create --category productivity   # --publisher "Acme" if not the partner's name
```

At a terminal it asks for the category, the publisher name (the partner's own by default)
and a one-line tagline. From an agent, pass `--category` so nothing is asked. The categories
are `shopping`, `finance`, `health`, `education`, `productivity`, `travel`, `lifestyle` and
`business`; ask the person which fits rather than picking one. `deploy`, `link` and `submit`
also offer to create the listing when none matches, and take `--create --category <name>`
where nobody can answer. The listing starts with those few fields only. Tell the person to
fill in its description, icon and support details on the portal's Listing tab before review.

For a listing that already exists, `npx tina-miniapp apps` lists the partner's listings with
their ids, and `npx tina-miniapp link --app <id>` records one.

**You cannot sign in for the person.** `login` prints a code and opens the partner portal,
where they check the code, confirm their password and approve. Ask them to run it, then
carry on. `npx tina-miniapp whoami` tells you whether they have. A machine that is already
signed in stays signed in: running `login` again says as whom and mints no new key, so it
is safe to run when unsure. `npx tina-miniapp login --force` signs in again, to switch to
another person or partner, and revokes the old key. `--no-browser` prints the link instead
of opening a browser, for SSH sessions. CI uses an API key from the portal's Developers page
as `TINA_PARTNER_KEY` instead; never ask the person to paste one into the conversation.

Run `validate` after every manifest edit rather than at the end. It carries the platform's
schema, so what it accepts is what upload accepts, and its messages name the field.

The listing's logo is `assets/icon.png` (or `.jpg`, `.jpeg`, `.webp`), up to 512 KB. Make it
square: nothing checks, but the catalogue draws it in a square. `submit` uploads it. SVG is refused, because the platform serves logos to anyone and an
SVG can carry script. Without one, the catalogue shows the app's initial.

`doctor` needs the app running. For a hosted app it skips the framing check, because TINA
sets those headers. Otherwise it checks framing against the workspace origin
(`--workspace` or `TINA_WORKSPACE_URL`, default `http://localhost:3911`). It fails on
`X-Frame-Options: DENY` or `SAMEORIGIN` and on a `frame-ancestors` that leaves the workspace
out, and warns when there is no `frame-ancestors` at all. Those surface as a blank frame in
front of a customer. With `TINA_PARTNER_KEY` set it also sends the registration challenge
to the hook endpoint, as it does when the person is signed in. Without either it only
checks that an unsigned hook is refused.

## Put it on TINA

TINA hosts the page, and the backend if there is one. The manifest says where each is,
and has no `embed_url`:

```json
{
  "hosting": {
    "frontend": { "dir": "dist" },
    "backend": { "dir": ".", "dockerfile": "Dockerfile", "port": 4181 }
  },
  "hooks": { "url": "/api/hooks/tina", "events": [] },
  "mcp_servers": [{ "key": "notes", "url": "/api/mcp", "auth": "tina_identity" }]
}
```

Keep the `ui.embed` scope. `hosting` and `embed_url` together are refused, because TINA
writes the URL.

**The backend lives under `/api/` on the page's own host.** TINA routes `/api/*` there, so
the page calls `/api/...` on its own origin: no backend URL to configure and no CORS. Serve
every backend route, hooks and MCP included, under `/api/`; nothing else reaches it. Written
that way, `hooks.url` and an own `mcp_servers[].url` may be paths, and the deploy writes the
full address into the version. A path is refused without `hosting.backend`. Locally, proxy
`/api` from the dev server to the backend (the `fullstack` template's `vite.config.ts` does),
so the page works the same way.

**Pick the runtime by what the server keeps.**

| `runtime` | Choose it when |
| --- | --- |
| `lambda` (default) | the server keeps its state in a database (TINA's, with `hosting.database`, or its own) or another service. It starts per request, may run as many copies as there are requests, and keeps nothing on disk or in memory |
| `container` | the server keeps state itself: a SQLite file, an in-memory cache it cannot lose, a websocket. One container runs all the time on a machine of the app's own |

A `container` may ask for a disk: `"volume": { "path": "/data" }` is mounted there and
survives restarts and every redeploy. Point the app's database file at it. Nothing backs
the volume up, so keep it to state like that and store uploads with `tina.api.files`
("Storing uploads", below), on either runtime. A container
must listen on `0.0.0.0` (TINA sets `HOST` to it), not `127.0.0.1`, or nothing outside
the container reaches it. Its first deploy takes a few minutes longer while the machine
starts. A `lambda` backend with a SQLite file loses it, and each copy has its own.

### A database of its own

A backend on either runtime can ask TINA for a Postgres database:

```json
{ "hosting": { "backend": {}, "database": { "migrations": "migrations" } } }
```

TINA creates two databases for the app, each with a login of its own, and hands the
backend its `DATABASE_URL`. `TINA_ENVIRONMENT` says which one it got:

| `TINA_ENVIRONMENT` | Who uses it |
| --- | --- |
| `draft` | every deploy, the Sandbox tab and the reviewer. Created on the first deploy |
| `live` | subscribers. Created when a reviewer approves the first version |

They sit on separate servers, and draft code cannot reach the live one. The servers are
private: only the app's backend reaches them. There is no command that prints the
connection string, so a person cannot point a local client or a migration tool at the
hosted database. `npx tina-miniapp db` shows which databases exist.

A `container` with a database runs on two machines: one for draft deploys and one for the
published version, so each reaches only its own database. That roughly doubles what the
app's compute costs while both run. A `container` without a database keeps one machine.

Connect with the SDK's database subpath and install `postgres` beside it:

```ts
import { connectDatabase } from "@tangent-9/miniapps-sdk/database";
import { drizzle } from "drizzle-orm/postgres-js";

const db = connectDatabase();             // reads DATABASE_URL
const rows = await db.sql`select * from invoices where tenant_id = ${tenantId}`;
await db.transaction(async (tx) => tx`update invoices set paid = true where id = ${id}`);
export const orm = drizzle(db.client);   // Drizzle takes the driver as it is
```

Create it once per process, outside the handler. It keeps one connection on Lambda and five
elsewhere, and each login is limited to 10, so do not open a pool per request. The servers
accept TLS only, and the URL already says so (`sslmode=require`). Another driver works too,
with `DATABASE_URL` as given, except that `pg` reads `sslmode=require` as "verify the
certificate" and fails: append `&uselibpqcompat=true` with `pg`.

**TINA runs the migrations, never the app.** They are `.sql` files in the folder
`hosting.database.migrations` names, applied in name order, each once, each in a
transaction. `deploy` uploads them, and TINA applies new ones to the draft database before
the new backend starts. A migration that fails fails the deploy with the file's name and
Postgres's error. Approving a version applies the files the live database lacks, then
publishes the version. If that fails, subscribers stay on the version they had, and the
review shows the error. The reviewer sees the SQL approval would run, with drops,
truncates, deletes, renames and type changes flagged.

```bash
npx tina-miniapp db new add invoices   # migrations/20261106093000_add_invoices.sql
npx tina-miniapp db migrate            # applies them to a local DATABASE_URL
npx tina-miniapp dev                   # applies them first when DATABASE_URL is set
```

`drizzle-kit generate` writes files TINA accepts too; point its `out` at the folder. Do not
run `drizzle-kit migrate` or `push` against TINA, and do not migrate from the backend at
startup. The local commands use the runner TINA uses, so test against a local Postgres
(`docker run -e POSTGRES_PASSWORD=x -p 5432:5432 postgres:16`).

Four rules come with that:

- **A file that has run never changes.** Editing it fails the next deploy. Fix it with a
  new file.
- **New files sort last.** A file that sorts before one already applied is refused, which
  is why `db new` puts a timestamp first.
- **The live version keeps running while the live database migrates.** Add columns and
  tables before the code that needs them, and drop old ones a version later. A rename or a
  `NOT NULL` column without a default breaks the version still serving subscribers.
- **Some statements cannot run in a transaction**, such as `CREATE INDEX CONCURRENTLY`. Put
  `-- tina:no-transaction` on the file's first line and keep that file to one statement.

The app's login owns its database and can do anything inside it, but it cannot create
roles or databases or reach any other app's. Partition rows by `tenant_id` from the
identity claims, as for any other store.

Without `hosting.database`, `DATABASE_URL` is the partner's to set with
`tina-miniapp env`, for a database the app keeps elsewhere. With it, TINA's value wins.
Values set with `tina-miniapp env` reach the draft and the live backend alike. When the two
need different keys, set both under different names and pick one by `TINA_ENVIRONMENT`.

`deploy` tars the backend's `dir` (leaving out `node_modules`, `.git`, `.env*` and whatever
`.dockerignore` names; 8 MB at most) and TINA builds the Dockerfile for arm64. A build that
fails, or a server that does not answer on `port`, fails the deploy with the end of its
log. Read that output before changing anything.

**Settings and secrets go in `tina-miniapp env`, never in the image or the repo.**

```bash
npx tina-miniapp env set STRIPE_SECRET_KEY sk_live_…
cat key.pem | base64 | npx tina-miniapp env set PRIVATE_KEY_B64   # values are one line
npx tina-miniapp env                                              # names only
```

Values are sealed and never shown again, and reach the backend on the next deploy. TINA
sets `TINA_APP_ID`, `TINA_ISSUER`, `TINA_API_URL`, `PORT` and `HOST` itself, which is
everything `createTina()` needs; `TINA_*`, `AWS_*`, `PORT` and `HOST` cannot be set.

`npx tina-miniapp deploy` runs the project's `build` script (skip it with `--skip-build`),
uploads the files TINA does not already have, builds the backend, and waits until the deploy
is live. It prints the app's address, which moves with every deploy, and this deploy's own.
The listing's **Deployments** tab in the partner portal shows the same deploy step by step
while it runs, and why it failed if it does, so the person can follow it there.
Each deploy also uploads a **draft version** pointing at that deploy's own address. That
draft is what the person runs from the listing's **Sandbox** tab in the partner portal, and
what `submit` sends for a hosted app. Deploying the same `version` again replaces the
draft; once it has been submitted, bump `version` first or the deploy fails with "Bump the
version".

`npx tina-miniapp deployments` lists recent deploys, with `*` beside the current one, and
`npx tina-miniapp rollback <id>` moves the app's address back without rebuilding. A
`lambda` backend moves back with the page. A `container` runs the older image again on the
same machine and disk.

Limits: 2,000 files, 8 MB each, 100 MB in all, and an `index.html` at the root of the build
output. A path with no file extension serves `index.html`, so client-side routing works.

A hosted page opened in a tab of its own shows a notice rather than the app: it runs inside
TINA only. Do not treat that as a bug.

### Moving an app that runs on its own host

An app already running elsewhere with `embed_url` moves in five edits, and the agent should
make all of them before the first deploy:

1. Replace `embed_url` with `hosting`: `frontend.dir` is the page's build output, and
   `backend` names the Dockerfile and the port the server listens on. A server that keeps a
   SQLite file or other local state is `runtime: "container"` with a `volume` at the
   directory the file lives in. A server on Postgres, on either runtime, can keep its own
   `DATABASE_URL`, or declare `hosting.database` and move its schema into migration files. A
   container that moves to `hosting.database` no longer needs the volume for its data. TINA starts it
   empty and nothing copies the old rows in. Uploads it kept on disk move to
   `tina.api.files`.
2. Move every backend route the manifest names under `/api/` (hooks, MCP), keeping the old
   paths too while the old host is still in use.
3. Write `hooks.url` and the app's own `mcp_servers[].url` as those paths.
4. Point the page at its own origin for the backend (`window.location.origin`), not a
   hard-coded host.
5. Move settings the old host held as environment variables into `tina-miniapp env`.
   Bump `version`.

A server that serves the page itself as well can keep doing so; on TINA only `/api/*`
reaches it. Frame headers it sets for its old host no longer matter: TINA sets them.

## Host it on your own server

Scaffolded with `--hosting self`, the manifest has neither `hosting` nor `embed_url`. That
is deliberate: the page has no address until the partner deploys it, and nothing needs one
before then. `validate` passes with a note, `dev --sandbox` frames the dev server, and
`doctor` checks the hooks through the dev server's `/api` proxy (`localhost:4180`, so
`dev` has to be running).

**Never invent the URL.** Do not write a placeholder, an example host or a localhost
address into `embed_url` to make a check pass. When the page is live, ask the person where,
then record it:

```bash
npx tina-miniapp url https://shop.example.com/   # writes embed_url, checks framing
```

`url` adds that one line to the manifest, checks the host's `frame-ancestors` header, and
prints where the manifest's paths now point. `submit` asks for the URL if it was never set,
and takes `--url <https://…>` where nobody can answer (CI, or an agent). `pack` refuses until
it is set. `deploy` does not apply: it is for pages TINA hosts.

**Keep `/api/...` paths in `hooks.url` and `mcp_servers[].url`.** The platform takes only
full URLs from a self-hosted app, and the CLI resolves each path against `embed_url`'s
origin before it uploads the manifest. The file keeps the paths, so it never names a
production host and the local sandbox resolves them against the dev server. Replacing them
with full URLs points local hooks at production.

What the host has to do, all on one https origin:

- Serve the built page (`dist/`) with `Content-Security-Policy: frame-ancestors` naming the
  workspace. The template's `vite.config.ts` sends it in development only.
- Send `/api/*` to the backend, so the page reaches it on its own origin with no CORS. The
  `fullstack` server reads `PORT` and listens on `127.0.0.1`; change `server.listen` if the
  proxy runs on another machine. Its `Dockerfile` builds the server.
- Set `TINA_APP_ID` (the listing's `app_…` id) and `TINA_ISSUER` (the TINA API origin) in
  the backend's environment. Hooks and identity assertions verify against that issuer.

To switch to TINA hosting later, remove `embed_url`, add the `hosting` block from "Put it
on TINA", and `deploy`.

## Run it before TINA knows about it

`dev --sandbox` also starts `tina-sandbox`, which ships in the SDK, and points the backend
at it for that run. Open `http://localhost:4100`. The sandbox frames the page the way the
workspace does and answers the bridge from fixtures, so the app runs with no account, no
partner key and nothing published. It plays TINA to the backend too. It publishes a key
set and signs identity assertions and hooks with a throwaway key, so `verifyHook` and
`verifyIdentity` run unchanged.

The sandbox frames the page named by `npx tina-sandbox --url <page>`, which `dev --sandbox`
passes as the dev server (`http://localhost:4180/`, the templates' port). It wins over
`embed_url`, so a self-hosted app is worked on locally, not against its live site. With no
`--url`, a hosted app frames `:4180` and any other app its `embed_url`.

Use it for what is hard to reach on a real workspace:

- Switch the person, their roles and what they granted, then relaunch. A declined scope
  should degrade, not break the screen.
- Kill or expire the session, and check the app shows its ended state.
- Send any hook, obligations included (they need a `hooks.url`), and watch the acknowledgement land:
  `npx tina-sandbox hook user.deletion_requested`.
- Run the check submit runs: `npx tina-sandbox challenge`.
- Make the person a super admin, or open the app as a console, from the Session tab
  ("Super admins and the console").

The sandbox refuses what TINA refuses, with the same error codes, so treat a refusal there
as a bug in the app. `tina-sandbox.json` beside the manifest overrides the fixtures: the
people, canned tool answers, starting storage and how `tina.api.files` behaves (its `files`
block, under "Storing uploads"). It keeps `tina.knowledge` documents in memory and ranks
them by matching words, so test the flow there and judge search quality on TINA.

It stands in for the workspace but is not it. Its key is not TINA's, and `doctor` against
the running app is still the check for framing headers.

## The manifest is the contract

`tina-miniapp.json` is what review reads and what the platform enforces. Everything
declarative lives there rather than being announced at runtime, which is what makes the
menu a person sees the same menu a reviewer approved.

The fields, what each one governs, and the full capability list are in
[references/manifest.md](references/manifest.md). Read it when writing or changing a
manifest.

Three rules worth knowing before you write one:

**Ask for the narrowest scopes the app can work with.** Every scope is shown to the person
at consent, and a new version that widens them makes every existing subscriber re-consent
before it reaches them. A scope added "in case we need it later" costs a re-consent from
the whole install base.

**What `connect()` grants can be narrower than what the manifest requests.** People revoke
individual capabilities. Check `tina.has("storage")` and degrade, rather than assuming the
manifest was honoured in full.

**Leave an agent's `model` out unless the app needs a particular one.** Left out, it is
`auto` and TINA picks. A pinned model is billed to every subscriber's credits and shown on
the listing, so pin one only for a reason the person gave, such as a task a smaller model
gets wrong. An id TINA cannot serve fails `submit`.

## How the page reaches TINA, and why it matters

The page runs cross-origin inside the workspace and does not `fetch` TINA. The SDK
`postMessage`s the workspace shell, which makes the call first-party on the app's behalf.

Two consequences, both deliberate, and both things a coding agent will otherwise get wrong:

- **The page never holds a credential.** Do not invent a token exchange, an API key in the
  page, or a login screen. A compromised page can ask for what the user granted, and
  nothing more.
- **CORS does not apply.** There is no cross-origin request to TINA to allow, so do not add
  CORS configuration for it. The app's own backend is a different matter: the page does
  call that directly, through `useBackend()`.

A page TINA hosts is already framable by the workspace; skip the rest of this section.
A page on the partner's own host must permit framing:

```
Content-Security-Policy: frame-ancestors https://app.tina.example https://<workspace origin>;
```

Without it the app works everywhere except inside TINA. `X-Frame-Options: DENY` breaks it
the same way, so remove it rather than adding the CSP beside it.

`embed_url` must be https, except on a loopback host (`localhost`, `127.0.0.1`, `*.localhost`)
so a dev server works before there is a certificate. Publishing a loopback `embed_url`
outside development is refused: it would frame whatever happens to run on that port.

## Writing the page

Use the React layer unless there is a reason not to. `TinaProvider` owns the session and
renders children only while it is live, so an app cannot forget to disable itself when the
session ends. Do not reimplement that with your own state.

```tsx
import "@tangent-9/miniapps-sdk/theme.css";
import { TinaProvider, AppShell, Module } from "@tangent-9/miniapps-sdk/react";
```

The menu above the frame comes from `ui.modules` in the manifest. `<AppShell>` renders
whichever module the header opened and `useNavigate()` moves between them. A page cannot
add to the menu, rename an item, or reorder the platform's entries. If a design calls for
that, the answer is a manifest change, not a runtime one.

### The app's design

The app's look is its own. A partner with their own design system keeps it: redefining
`--tina-*` on `:root` carries the SDK's kit along, and an app styled entirely its own way
passes review and runs fine. Whatever the app looks like, the workspace owns the header and
its menu, the permission and exit sheets, and confirmation of a consequential action.

The design an agent follows is the `DESIGN.md` at the app's root. Its YAML front matter, in
Google Stitch's DESIGN.md format, sets the colour, type, radius, spacing and component
tokens. Its Do's and Don'ts section sets the UI rules. Every scaffolded app has one.

1. Before building or changing a screen, read the root `DESIGN.md`. Use its token values
   and follow its Do's and Don'ts. Don't invent a colour, size or component it already
   names.
2. If the app imports `@tangent-9/miniapps-sdk/ui` or `@tangent-9/miniapps-sdk/ui.css`, it
   is on the SDK's optional UI kit. Use the kit's components for everything the kit covers:
   page headers, sections, forms, popups with `usePopupFlow`, `DateField`, lists and
   dashboards. `GUIDE`, exported from `/ui`, says when to use each one. Otherwise use the
   SDK's `./react` kit (`Button`, `Card`, `Dialog`, `Tabs`, `ListRow`, `Fields`,
   `FilterBar`, `ListState`, `Masked`, `ToastProvider`), styled by `theme.css`. On
   Tailwind v4, `@tangent-9/miniapps-sdk/tailwind.css` gives the same tokens as utilities.
   Never add the UI kit to an app on your own: that is the builder's choice. When someone
   starts a new app and asks about design, tell them `create-tina-miniapp --ui` starts it
   on the kit.
3. Run `npm run check` (or the project's package manager's equivalent) before saying a
   screen is done, and fix what it reports. On the kit it includes `tina-ui-check src`.
4. If there is no `DESIGN.md`, run `npx tina-miniapp design refresh`. It copies the SDK's
   file, or the kit's when `src` imports `ui.css`. If that is not possible, say the file is
   missing and use the SDK's `./react` kit. `doctor` warns when the file is missing or out
   of date, and prints the same command. A `DESIGN.md` the app wrote itself is its own:
   follow it and don't refresh over it.

One thing the stylesheet cannot do for you. It names the faces the workspace uses and
falls back to the system stack, but it loads neither, because a stylesheet that fetches
fonts leaves an app no way out. The templates carry the link in `index.html`, so a
scaffolded project is already right; a page you built another way needs it:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;700;800&family=Hanken+Grotesk:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" />
```

Without it the app renders in the system face inside chrome that does not, and the seam
shows. Self-hosting the files is the same change on one line; all three families are OFL.

## Writing the backend

The server half verifies what TINA sends. It needs no secret, because both message types
are Ed25519-signed and checked against a public key set.

```ts
import { createTina } from "@tangent-9/miniapps-sdk/server";
const tina = createTina({ appId: process.env.TINA_APP_ID!, issuer: process.env.TINA_ISSUER! });
```

Add `credential` only when the backend calls TINA back: `tina.api.notify()` under a declared
`notifications` category, `tina.api.subscribers()`, or `tina.api.files`. Verifying needs no
credential.

```ts
credential: process.env.APP_CREDENTIAL ?? process.env.TINA_APP_CREDENTIAL,
```

**Getting the app credential.** It is a `tinaak_…` that names one app. A Partner Admin asks
for it on the app's App credential tab in the partner portal and says where the backend runs.
A platform admin approves.

- **On TINA:** nobody copies a secret. The next `npx tina-miniapp deploy` after approval sets
  `APP_CREDENTIAL`, replacing one set with `tina-miniapp env set`. Until that deploy the
  backend does not have it.
- **On your own server:** collect it on the same tab once it is approved. It is shown once.
  Store it as `APP_CREDENTIAL` in your host's secrets.

`dev --sandbox` sets a sandbox credential. CLI versions before this flow set only
`TINA_APP_CREDENTIAL`, which is why the line above reads both. Never reuse another app's
credential. TINA takes the app from the credential, so notifications, files and subscriber
lists would be the other app's. TINA refuses the credential with `auth.forbidden` until the
app is published.

**Give the app's agent tools with an MCP server of its own.** Declare it with
`auth: "tina_identity"` and serve it with `createMcpHandler`. TINA signs the person the
agent acts for into every call, so nobody connects anything and the handler checks it:

```ts
import { createMcpHandler } from "@tangent-9/miniapps-sdk/server";

const mcp = createMcpHandler({
  tina,
  serverKey: "notes",                     // its key in mcp_servers
  tools: [{
    name: "read_note",
    description: "The person's note.",
    inputSchema: { type: "object", properties: {} },
    readOnly: true,
    run: (_args, { claims }) => ({ note: notes.get(claims.sub) ?? "" }),
  }],
});
// POST /api/mcp
const { status, body } = await mcp({ headers: req.headers, body: rawBody });
```

It is plain JSON-RPC over POST with no session, so it runs on Lambda. The identity is not
in `Authorization`: it is in `x-mcp-<key>-authorization`, the key lower-cased. A key with
other characters arrives twice, folded to `_` (`x-mcp-sales_desk-authorization`) and to `-`
(`x-mcp-sales-desk-authorization`). CloudFront, nginx and Caddy drop a header name with an
underscore, so behind TINA's hosting, or the partner's own proxy, only the dashed one
arrives. `createMcpHandler` reads either. On another MCP library, `await
tina.verifyMcpIdentity(headers, "sales-desk")` does the same and returns the claims; a
server that reads the header itself must read the dashed name. A key of letters and
digits has one name and avoids the question, and `validate` warns about any other.
`tina_identity` requires `user.context` and `tenant.identity`.

**A tool that is not `readOnly` asks the person first.** Two ways to shape that:

- Give it an `approvalPreview` naming a `readOnly` tool on the same server. Before asking,
  TINA calls that tool with the same arguments and draws what it returns, `{ summary?,
  parameters?, open_in_app? }`, on the approval card. It has five seconds and 32 KB; a
  failure leaves TINA's own summary on the card and the approval still happens. On another
  MCP library, put the name in the tool's `_meta` in `tools/list` under
  `app.tangent9/approval_preview`. `createMcpHandler` refuses to start with a preview that
  is not a `readOnly` tool on its server.
- List a tool in its server's `approval_defaults` in the manifest to run it without asking:
  one exact tool name, `policy: "allow"` (the only value) and a `reason`. Reviewers see the
  reason, and so does a tenant admin, whose own setting for the tool still wins. A tool the
  server marks `destructiveHint: true` keeps asking whatever the manifest says, and a tool
  `tools` marks `consequential` cannot be listed. Waive approval only on tools that spend,
  send and delete nothing.

**Give the person a way back into the app.** Return `withOpenInApp(output, { label, module?,
path })` from a tool's `run`, and an "Open in {app} › {label}" button appears under the
agent's reply. The model reads `output` as before and never sees the link. A click opens the
app on that module, and the page reads the path from `tina.initialPath`, or from
`useModule().params.path` under `<AppShell>`. `path` arrives as data, never as a URL TINA
loads, so check the record exists and that this person may see it. A preview tool can
return `open_in_app` with the same fields to put the button on the approval card.

**Use the person's own Gmail, Calendar or Microsoft 365 rather than bundling a server.**
An agent's `connectors` lists the accounts a person already connected in TINA, under the
`connectors.personal` scope:

```json
{ "id": "gmail", "tools": ["search_threads", "get_thread"] }
```

`id` is `gmail`, `gcal` or `m365`, and nothing else. `tools` narrows it to exact tool names;
leave it out for every tool. The agent reaches only the acting person's own connector, the
one they added for themselves, never another member's or one an admin added for the whole
workspace. Bundling an `oauth2` server for the same service makes people sign in twice, and
Microsoft 365 has no public MCP server to bundle at all. Bundle one only for a service not on
that list.

The consent screen lists each connector and tool. A later version that adds a connector or a
tool, or drops a `tools` list, makes subscribers consent again even when the scopes are the
same, and until they do the agent keeps what they agreed to. Removing one takes effect at
once. A person who has not connected a declared connector is told in the chat to connect it
in Settings, and the agent is told too. Tools that ask before running still ask.

**Do not build on another workspace's connectors.** Whoever manages a connector can tick
the app's agent under "Other agents" on its Scope & tools screen, and can likewise tick a
workspace agent on the app's own connector. That is the workspace's choice, made per
connector, and the manifest cannot ask for it. A tick and a declared `connectors` entry each
grant access on their own, and a tick reaches every tool enabled on that connector, past the
manifest's `tools` list. Once a person consents to `connectors.personal`, the app's agent
shows ticked and locked under "Other agents" on that person's connector; they revoke the
scope to take it back. Build the agent around the servers and connectors its manifest
declares, and treat anything more as absent.

**Answer the registration challenge first.** At submit and again at publish TINA sends a
challenge to `hooks.url`. A plain 200 fails. Echo the nonce before any of the app's logic:

```ts
const { event, deliveryId, challenge } = await tina.verifyHook({ headers: req.headers, rawBody: req.rawBody });
if (challenge) return reply.send({ challenge });
```

Three more things reliably go wrong here:

**Hook signatures cover raw bytes.** Verify against `req.rawBody`. A body that has been
through `JSON.parse` and back is a different string and will not verify, and most web
frameworks parse before your handler sees it. Configure the raw body first.

**Identity assertions live two minutes and describe that moment.** Verify per request and
do not cache the claims. Holding them past `exp` keeps a revoked scope alive, which is why
`exp` is enforced with no tolerance.

**Obligations arrive at any app with a `hooks.url`, whether or not `hooks.events` lists
them.** `user.deletion_requested`, `tenant.offboarding` and `data.export_requested` carry
data protection duties TINA cannot discharge, because TINA does not hold the app's records.
Each arrives with an `ack_token`. Act, then acknowledge within 30 days, even when the answer
is `not_applicable`. The ack token is the only credential this needs:

```ts
await tina.api.acknowledge(deliveryId, event.ack_token!, { outcome: "done" }); // or not_applicable, or refused with a note
```

One nobody answers is escalated to platform staff with the app named. An app that keeps
records about people needs a `hooks` block for this reason alone.

A hook gets eight attempts over about 21 hours on any non-2xx. A 4xx other than 408 or
429 stops at once, and a redirect is not followed and counts as a failure. Handlers must be
idempotent on `deliveryId`. `event.sequence` counts up per
app, and a gap means a delivery was missed and the app should reconcile.

Authorization is a backend decision against a verified token:

```ts
const claims = await tina.verifyIdentity(bearerToken);
if (!claims.roles.includes("hr-admin")) return reply.code(403).send();
```

`roles` holds the manifest's own role keys. From SDK 0.19.0 `verifyIdentity` always returns
it, as `[]` when the token carries none. On an older SDK the type does not declare it, so
read it with `Array.isArray(claims.roles)` first.

`useRoles()` and `<RequireRole>` in the page are for layout only. A page cannot authorize
itself, and treating those hooks as a permission check is the classic mistake.

The assertion's `tenant_type` says what kind of workspace the person is in, and not which
one. An app that keeps an organisation's own records, such as a staff directory, needs to
know which one to keep each organisation's data apart. It requests `tenant.identity` for a
`tenant_id` claim, and `tenant.roles` for `tenant_roles`, the person's built-in roles such
as `tenant_admin`. Both are sensitive and shown at consent. Request them only when the app
partitions by tenant or offers admin actions. Without the grant the claim is absent.

The assertion names the person by `sub`, never by address. An app that needs to email
people, or match them to accounts it already holds, requests `user.email` alongside
`user.context`. The address and `email_verified` then appear in `context().user` and as
claims in the assertion. It is sensitive. Match accounts on a verified address only, and
key your own records on `sub`, since a person can change their address. `subscribers()`
never returns addresses. The sandbox gives Sam a verified address and Alex an unverified
one, so test both.

**TINA does not enforce seats.** A plan's `pricing_model` decides what a workspace pays
(`flat`, `per_seat`, or `seat_bracket` with `seat_brackets`), and nothing more: a workspace
with 20 people assigned to 10 seats lets all 20 open the app. An app that sells seats
decides what happens past the limit. The page reads the plan, seats bought and number
assigned with `tina.subscription()`, and who is assigned with `tina.subscriptionUsers()`,
both under the `subscription.seats` scope. The backend reads the same with the app
credential, through `tina.api.subscriptions({ tenantId })` and `tina.api.tenantUsers(tenantId)`.
List `subscription.seats_changed` in `hooks.events` to hear when who is assigned changes, and
`subscription.plan_changed` to hear when the plan or the seats bought change.

**An app that keeps a person's documents may need `ai.personal_data`.** By default TINA
refuses any model call whose conversation holds an ID number, a passport number or contact
details. That stops an app whose job is reading scanned IDs or receipts. The scope skips
that one input check on the app's agent turns and its `ai.chat` calls. Output checks and
any guardrail the workspace or the platform sets still run. It is sensitive and flagged at consent, so
request it only when the app's purpose needs it.

## Super admins and the console

A Partner Admin can make people on the partner's own team super admins of the app, in the
partner portal. A role is per workspace: a tenant admin assigns it to people inside one. A
super admin is the vendor's own staff, such as its support team, and counts in every
workspace that subscribes. TINA says who they are. What they may do inside the app is the
app's decision, and an app that ignores the flag treats them like anyone else.

TINA tells the app in four places:

| Where | What it carries |
| --- | --- |
| `context()`, and `tina.isSuperAdmin` from the handshake | `super_admin: true \| false` for the person using the page |
| the identity assertion | the same `super_admin` claim, signed |
| `tina.api.superAdmins.list()` | every super admin who counts now: `user_id`, `partner_user_id`, `name`, `email`, `granted_at` |
| `app.super_admin.granted` / `app.super_admin.revoked` hooks | each change, with the person and a `reason` |

The flag is the same wherever the person opens the app. A super admin who is also a member
of a customer's workspace is a super admin there too. It counts only while their partner
membership is active: deactivating them sends `revoked`, reactivating them sends `granted`.

**Gate admin screens in the page, enforce them in the backend.** `useSuperAdmin()` and
`<RequireSuperAdmin>` are layout, like `useRoles()`:

```tsx
import { RequireSuperAdmin } from "@tangent-9/miniapps-sdk/react";

<RequireSuperAdmin fallback={null}>
  <SupportTools />
</RequireSuperAdmin>
```

The backend checks the claim on every request that does admin work:

```ts
const claims = await tina.verifyIdentity(bearerToken);
if (!claims.super_admin) return reply.code(403).send();
```

Do not cache the flag past the assertion's `exp`, for the same reason as `roles`: a revoked
super admin would keep their access.

**A super admin can also open the app as a console**, from "Open as super admin" on the
app's page in the partner portal. A console has no workspace behind it. It runs the newest
published version, and `launch_mode` is `"console"` instead of `"workspace"`:

- `context()` has `tenant: null`, empty `roles` and `agents`, and `super_admin: true`.
- The identity assertion has `tenant_type: null`, no `tenant_id` or `tenant_roles`, and
  `roles: []`.
- The session holds only `user.context` and `user.email`. `context()` and `identity()` are
  the only calls that work. Every other call fails with `session.console_unsupported`,
  because it reads or writes one workspace's data. TINA also refuses a console's identity
  assertion as `onBehalfOf` for `tina.api.ai.chat`.

So the console is a separate tree, and its data comes from the app's backend. Split the two
at the top with `<LaunchModeSwitch>`:

```tsx
import { LaunchModeSwitch } from "@tangent-9/miniapps-sdk/react";

<LaunchModeSwitch workspace={<Today />} console={<AllCustomers />} />
```

`<AllCustomers>` calls the app's own backend through `useBackend()`, which still attaches an
identity assertion. The backend checks `launch_mode === "console"` and `super_admin`, then
does the cross-workspace work with its app credential and its own records:
`tina.api.subscribers()`, `tina.api.files.forTenant(tenantId)`, its database. Never let a
console request reach a call made for a person (`forPerson`, `onBehalfOf`), since there is
no workspace to act in.

```ts
const claims = await tina.verifyIdentity(bearerToken);
if (claims.launch_mode !== "console" || !claims.super_admin) return reply.code(403).send();
const people = await tina.api.subscribers(); // every tenant, ids and roles only
```

`useLaunchMode()` and `tina.launchMode` give the mode outside the switch. Both values come
in the bridge handshake, so they are there on the first render, before `context()` resolves.

**`context()` is a union on `launch_mode` from SDK 0.19.0**, and this breaks TypeScript.
Code that reads `context.tenant.type` no longer compiles, because `tenant` is `null` in a
console. Check the mode first:

```ts
const ctx = await tina.context();
const workspace = ctx.launch_mode === "console" ? null : ctx.tenant.type;
```

`IdentityClaims.tenant_type` is `string | null` for the same reason. When moving an app to
0.19.0, run the type check and fix each place it flags rather than asserting the type away.

**Keep the backend's list in step with the two hooks.** List `app.super_admin.granted` and
`app.super_admin.revoked` in `hooks.events` when the app keeps its own admin accounts or
grants. Each carries `user_id` (the `sub` of that person's identity assertion),
`partner_user_id`, `name`, `email` and `reason`: `assigned` or `unassigned` for a change in
the portal, `membership_deactivated` or `membership_reactivated` when their partner
membership changed. There is no tenant, because a super admin covers every workspace.

```ts
const { event, challenge } = await tina.verifyHook<{ user_id: string }>({
  headers: req.headers,
  rawBody: req.rawBody,
});
if (challenge) return reply.send({ challenge });
if (event.type === "app.super_admin.revoked") await admins.remove(event.data.user_id);
```

Hooks can be missed, so reconcile against `tina.api.superAdmins.list()` after downtime. That
call needs the app credential. Its entries have names and addresses, unlike `subscribers()`,
because they are the partner's own staff.

**Try it in `tina-sandbox`.** Set `"super_admin": true` on a person in `tina-sandbox.json`,
or tick "Super admin of this app" in the Session tab. Then tick "Open as super admin, with
no workspace (console)" and relaunch. The sandbox opens a console only for a super admin,
refuses every call but `context()` and `identity()` with `session.console_unsupported`, and
answers `tina.api.superAdmins.list()` from the people marked super admin:

```json
{
  "people": [
    { "display_name": "Priya Admin", "roles": ["admin"], "tenant_roles": ["tenant_admin"], "super_admin": true },
    { "display_name": "Sam Member", "tenant_type": "family" }
  ]
}
```

Sandbox test users on a real TINA are never super admins, because they are not partner
users. Try the console from the partner portal after a publish, as a super admin.

## Storing uploads

Keep the files people upload (receipts, CVs, photos) in TINA with `tina.api.files`, not on
the backend's disk. A `lambda` keeps nothing on disk, and a container's `volume` has no
backup and is lost with its machine. A `volume` is still right for a SQLite file or other
state the server owns; uploads are not that. Files are kept per app and per tenant in a
private bucket. The backend holds no AWS key: TINA signs a short-lived URL and the bytes go
straight between the backend and the bucket. Read "Storing files" in the installed SDK's
README for the exact version's surface.

**Add `files` to the manifest's `scopes`.** Without it every call fails with
`files.scope_missing`. Like any new scope, the version that adds it sends every existing
subscriber of a live app through re-consent once, and does not reach them until they
accept. Add it in the version that first stores a file. TINA checks the scope against the
published manifest, not against each person's grant, because the files belong to the
workspace's use of the app and a job has no person to ask.

`tina.api.files` calls TINA back, so `createTina` needs the app credential. See "Getting
the app credential" under "Writing the backend".

**Say whose files they are before anything else.**

| Call | Use it | The tenant comes from |
| --- | --- | --- |
| `forPerson(identityToken)` | while handling a person's request | the identity token their page sent (what `useBackend()` attached) |
| `forTenant(tenantId)` | for work with no person behind it: hooks, imports, scheduled jobs | the id you pass, checked against the app's subscribers |

Prefer `forPerson` whenever there is a token. TINA can only check that a `forTenant` tenant
subscribes to the app, so it cannot tell a job from a bug, and it audits every such call. A
tenant with no subscriber answers `404`.

```ts
import { createTina, TinaApiError } from "@tangent-9/miniapps-sdk/server";

const claims = await tina.verifyIdentity(bearerToken);
const files = tina.api.files.forPerson(bearerToken); // or forTenant(event.data.tenant_id)
const mine = `people/${claims.sub}/`;

await files.put(`${mine}receipts/42.pdf`, bytes, "application/pdf");
const { body, file } = await files.get(`${mine}receipts/42.pdf`);

// Whoever holds this URL can use it until it expires, and it cannot be revoked.
const { url } = await files.signedUrl(`${mine}receipts/42.pdf`, { expiresIn: 300 });

await files.head(`${mine}receipts/42.pdf`); // metadata, including scan_status
await files.list({ prefix: `${mine}receipts/`, limit: 50 });
await files.delete(`${mine}receipts/42.pdf`);
await files.deletePrefix(mine);
await files.usage(); // bytes_used, file_count, quota_bytes, max_file_bytes
```

What that means for the app's code:

- **The key is the app's own name for the file**, already inside this app and this tenant,
  so do not put the tenant id in it. `put` on an existing key replaces the file.
- **TINA separates tenants, not people.** Any call for a tenant reaches every file of that
  tenant. When files belong to one person, give their keys that person's prefix and check
  `claims.sub` (or the person's role) before reading, signing or deleting one.
- **Check who may have a file before `signedUrl`.** `expiresIn` is 60 to 900 seconds,
  300 by default. Downloads save as attachments; `disposition: "inline"` is honoured only
  for PDF, plain text, GIF, JPEG, PNG and WebP.
- **Read the limits from `usage()`, do not hard-code them.** One file may be up to
  `max_file_bytes` and one tenant may hold `quota_bytes` for this app, both set by TINA
  and the plan.

**Every new file is scanned for malware where TINA has scanning on.** Until the scan ends,
reading the file throws `files.scan_pending`. Pass `{ waitForScan: true }` (or
`{ waitForScan: { timeoutMs } }`) to `put` when the request reads the file straight back,
or list `file.scan_completed` in `hooks.events` and act when it arrives. Its data carries
`tenant_id`, `file_id`, `key` and `scan_status`. Where scanning is off, files read as
`skipped` and are served.

Errors are `TinaApiError` with `code` and `status`. Handle each of these on purpose:

| `code` | Means | What the app does |
| --- | --- | --- |
| `files.scan_pending` | the scan has not finished, or `waitForScan` timed out | show "checking the file" and retry, or wait for the hook |
| `files.scan_rejected` | the scanner found a threat and TINA removed the file | tell the person it was refused. The key is free again and the bytes stop counting |
| `files.unscannable` | the scanner could not read it, such as a password-protected archive | ask for a version it can read |
| `files.too_large` | the file is over `max_file_bytes` | say the limit; check the size before uploading |
| `files.quota_exceeded` | the tenant's files for this app are at `quota_bytes` | say so, and offer to delete old files |
| `files.read_only` | the tenant's subscription has ended | read and delete only |

```ts
try {
  await files.put(key, bytes, mimeType, { waitForScan: true });
} catch (err) {
  if (err instanceof TinaApiError && err.code === "files.scan_rejected") {
    return reply.code(422).send({ error: "That file was refused by the virus scan." });
  }
  throw err;
}
```

**When a subscription ends, TINA keeps the tenant's files for 30 days**, read-only
(`files.read_only` on `put`), then deletes them. Resubscribing within that time cancels the
deletion. The `tenant.offboarding` and `subscription.ended` handlers do not have to delete
files, though they may. `user.deletion_requested` is different: TINA does not know which
of a tenant's files are that person's, so delete them yourself, which is one
`deletePrefix` when their keys share a prefix.

**The sandbox stands in for all of it**, with no AWS account. It keeps the bytes in
`.tina-sandbox/files`, and the `files` block of `tina-sandbox.json` sets how its pretend
scanner and limits behave:

```json
{
  "files": {
    "scan_result": "clean",
    "scan_delay_ms": 2000,
    "quota_bytes": 10485760,
    "max_file_bytes": 1048576
  }
}
```

| Field | Default | Use it to |
| --- | --- | --- |
| `scan_result` | `clean` | see the app handle `rejected` and `unscannable` |
| `scan_delay_ms` | `0` | hold files in `pending` for that long, to test `files.scan_pending` and `waitForScan` |
| `quota_bytes` | 5 GiB | reach `files.quota_exceeded` without uploading gigabytes |
| `max_file_bytes` | 100 MiB | reach `files.too_large` with a small file |

When a scan ends the sandbox sends `file.scan_completed` to the backend, as TINA does, and
only when `hooks.events` lists it.

## Keeping documents for search

When the app needs to find passages by meaning (a policy handbook, past answers, product
notes), keep them in TINA with `tina.knowledge` and the `ai.knowledge` scope. Do not run a
vector database in the backend, and do not call an embeddings API on the partner's own key:
TINA counts, caps and bills the workspace's AI spend only through these calls.

Each app has one store per workspace, named `app:<appId>`, shared by everyone there who
uses the app. The first document creates it, and a search before that returns no results.
The app's agent searches and adds to the same store in chat. Neither the app nor its agent
reaches the workspace's own documents or another app's, so do not promise "search your
company's files" from a mini app.

```ts
// From the page (check tina.supports("knowledge") first)
await tina.knowledge.addDocument({ title: "Leave policy", text: policyMarkdown });
const { results } = await tina.knowledge.search({ query: "annual leave", topK: 5 });
// results: [{ title, text, score, document_id }]

// From the backend, for the person whose identity token the page sent
await tina.api.knowledge.addDocument({
  onBehalfOf: bearerToken,
  title: "Handbook.pdf",
  contentBase64,
  contentType: "application/pdf",
});
```

A document is one of `text`, `contentBase64` with `contentType`, or a public `fileUrl`. TINA
reads text formats and PDFs with a text layer, up to 20 MB. `topK` is 1 to 20, default 5.
Add documents the backend vouches for from the backend, as with `tina.api.ai.chat`.

Every search and every document costs embeddings, billed to the person's workspace as the
app's AI usage. The workspace's AI switch for the app, its monthly cap and the per-person
rate apply, with the same errors as `ai.completions`. Two more:

| Code | Means | Do |
| --- | --- | --- |
| `knowledge.unavailable` | the workspace turned knowledge off, or its access list leaves this person out | say a workspace admin controls it, and keep the rest of the app working |
| `knowledge.rejected` | TINA could not read the document | say which document, and ask for a text or PDF version |

Like any new scope, adding `ai.knowledge` to a live app sends its subscribers through
re-consent once.

## Before saying it is done

- `npx tina-miniapp validate` passes with no warnings that matter.
- The app works in the sandbox with each scope declined in turn. If it has `hooks`, the
  challenge answers and every obligation hook gets acknowledged.
- `npx tina-miniapp doctor` passes against the running app.
- Every screen built or changed follows the root `DESIGN.md`, and `npm run check` passes.
- Opening the page directly shows the "has to run inside the TINA workspace" state, or, for
  a hosted app, TINA's "open this app in TINA" notice. Both are correct: there is no session
  until the workspace frames the app.
- For a hosted app: `npx tina-miniapp deploy` finishes and the person has run the draft from
  the partner portal's Sandbox tab. Say so if they have not signed in yet, rather than
  claiming it is deployed.
- For a self-hosted page: the person gave its URL, `npx tina-miniapp url` recorded it, and
  `doctor` passes against the live host. If the page is not live yet, say so and leave
  `embed_url` unset rather than filling it in.
- For a hosted backend: every route it needs is under `/api/`, it answers there after the
  deploy (a 401 without an identity is an answer), and a server that keeps a SQLite file or
  other local state is a `container` with a `volume`, not a `lambda`.
- Uploads go through `tina.api.files`, not onto a volume. The app handles `files.scan_pending`,
  and in the sandbox it was run with `scan_result` set to `rejected` and to `unscannable`.
- For a hosted database: the migrations apply to a local Postgres with `tina-miniapp db
  migrate`, the deploy output lists them as applied, and no file that already ran was
  edited. Say that the live database only migrates when a reviewer approves.
- Every scope in the manifest is one the code actually uses.
- Documents the app searches go through `tina.knowledge`, not a vector store or embeddings
  key of the partner's own.
- If the app gives super admins anything, the backend checks `super_admin` on the assertion,
  not the page. If it has a console, the sandbox opened it and no screen in it called
  anything but the backend, `context()` and `identity()`.
- If the app was meant to match the workspace, its type in the sandbox is the same face as
  the header above it. A different face means the font link is missing. An app with its own
  design is supposed to look different, so this one does not apply.
