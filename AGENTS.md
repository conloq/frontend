# AGENTS.md

## Project shape

- Frontend-only repository of the Sistema MASH (Projeto Integrador III, DSM3, FATEC Registro, GitHub org `conloq`): Next.js 16 (Pages Router), React 18, Tailwind CSS v4 and `axios`. The structure follows the course reference project `front-end-react`: `src/pages/` (one file per route) and `src/components/XContent/index.js` (one folder per screen).
- Two repositories, one role each. This one owns the screens; the Back-End (`conloq/Back-End`, REST on port 8080) owns business rules, application data and JWT issuance. This repository does not connect to MySQL (the old `sessions` table was dropped by the Back-End migration `20261028120000-remover-tabela-sessions`).
- The browser calls the Back-End directly through `src/services/api.js` (`axios.create` with `NEXT_PUBLIC_API_URL`). The JWT from `POST /login` is stored in `localStorage` as `mash_token`; every call passes `getAxiosConfig()` from `src/services/auth.js` (the course reference pattern), which sends `Authorization: Bearer`. The Back-End CORS must allow this origin (`FRONTEND_URL`, default `http://localhost:4000`).
- Contexto global portátil: [conloq/.github/PROJECT_CONTEXT.md](https://github.com/conloq/.github/blob/main/PROJECT_CONTEXT.md). Leia antes de tarefas não triviais; consulte o estado operacional ao vivo no GitHub.

## Commands and prerequisites

- Install: `npm install`
- Dev: `npm run dev` (`next dev -p 4000`). The API must be running at `NEXT_PUBLIC_API_URL` (default `http://localhost:8080`).
- Production: `npm run build` (`build:css` + `next build`), then `npm start` (`next start -p 4000`). `NEXT_PUBLIC_*` is inlined at build time.
- Build CSS: `npm run build:css` (`tailwindcss -i public/css/tailwind.css -o public/css/style.css`); watch with `npm run watch:css`.
- Check: `npm test` runs `node --test scripts/verify-frontend.mjs` (API layer contract, auth routes, ramp validation, no `dangerouslySetInnerHTML` in screens). It needs no API or database.
- Lint: `npm run lint` (`eslint .`, flat config in `eslint.config.mjs` extending `eslint-config-next/core-web-vitals`; `react-hooks/set-state-in-effect` is off because fetching in `useEffect` is the project pattern).
- Format: `npm run format` (Prettier on `**/*.{js,mjs,css,json,html}`); `npm run format:check` only checks. Config in `.prettierrc.json` (4 spaces, single quotes; JSON and CSS 2 spaces, double quotes) and `.prettierignore` (generated CSS, `package-lock.json`, `docs/`).
- Pre-commit: `npm install` installs a husky hook (`prepare`). On `git commit`, lint-staged runs `prettier --write` on the staged JS, CSS, JSON and HTML files and adds the result to the commit. Markdown is not formatted. Use `git commit --no-verify` only to keep a commit free of unrelated formatting.
- CI: the Super-Linter (`.github/workflows/super-linter.yml`) checks ESLint, Prettier and HTMLHint on changed files in PRs and on `main`; it never commits. Its ESLint config is `.github/linters/eslint.config.mjs`, with only the plugins bundled in the container (`react`, `react-hooks`, `jsx-a11y`), because `eslint-config-next` is not installed there; check it locally with `npx eslint -c .github/linters/eslint.config.mjs .`. CodeQL runs through GitHub default setup. A second workflow (`.github/workflows/test-and-build.yml`, job `Test and Build`) runs `npm ci`, `npm test` and `npm run build` on Node 22 in PRs to `main` and on pushes to `main`; both jobs are required checks.

## Runtime constraints

- `.env` is optional; `.env.example` documents only `NEXT_PUBLIC_API_URL`. Everything under `NEXT_PUBLIC_` reaches the browser: never put secrets there.
- Icons come from `@phosphor-icons/web` imported in `src/pages/_app.js` (`/regular` and `/fill`). Do not add a second icon delivery mechanism.
- `src/pages/_document.js` loads Google Fonts, `/css/style.css` and an inline script that applies `body.sidebar-collapsed` before first paint.
- `public/css/style.css` is committed and must be regenerated whenever Tailwind classes change.
- Node version is not pinned (no `engines`, no `.nvmrc`). Next 16 still accepts React 18 but warns that support ends in Next 17.

## Client contract

- All API access goes through `src/services/api.js` and `src/services/auth.js`. Do not create a second `axios` instance or call `fetch` to the API from components.
- On API `401` (except `POST /login`), the response interceptor removes the token and sends the user to `/login`. `AppShell` redirects to `/login` without a token and calls `GET /user` before rendering a logged-in screen; the user is available through `useUser()`.
- The Back-End has no logout route: "Sair" (`a[href="/logout"]`) only removes the token.
- API messages are shown as returned, in pt-BR, through `mensagemErro(error, fallback)` (`data.error ?? data.message ?? fallback`). The login `400` responds in `message`; other errors use `error`.
- Messages render in `#messages` through `flash(tipo, texto)` (`src/components/Feedback`), which also survives one `router.push` via `sessionStorage`. Passwords are never flashed or stored.
- React escapes rendered values; never use `dangerouslySetInnerHTML` with API data (the only use is the static sidebar script in `_document.js`).
- Destructive actions use `ConfirmDialog` (`#confirmDialog`), never `window.confirm()`. Field errors use `Field` with `error` (`.field-error`, `[data-field]`, `[data-error]`).

## UI changes

- Bootstrap has been removed. Use Tailwind utilities; do not reintroduce Bootstrap CDNs, `data-bs-*` attributes or Bootstrap classes.
- Preserve the route URLs. Class names, ids and `data-*` attributes are in English (renamed from Portuguese on 30/10/2026); keep these: `#loginForm`, `#signupForm`, `#profileForm`, `#photoForm`, `#recipeForm`, `#editRecipeForm`, `#temperatureForm`, `#recipeList`, `#accessList`, `#lotForm`, `#lotRecipe`, `#rampDetails`, `#messages`, `#confirmDialog`, `#btnDelete`, `#btnSave`, `#btnDiscard`, `#photoInput`, `#photoPreview`, `#password`, `data-field`, `data-error`, `data-toggle-password`, `a[href="/logout"]`.
- The shell is `src/components/AppShell`: `#appSidebar`, `#sidebarOverlay`, `.sidebar-open`, `.sidebar-close`, `.sidebar-collapse`, `.menu-link`, `.menu-link-active`. Desktop collapses the sidebar (18rem/5rem); the choice is written to `localStorage` as `mash-sidebar-collapsed` only when the user toggles it, so it survives navigation and reload. Mobile uses the top-bar drawer plus overlay. Keep touch targets at 44px minimum.
- Use only honest visual states. Do not invent successful API calls or persistence to make a screen look finished. The client calls only routes that exist in the Back-End `main`. Screens without working functionality were removed on 29/10/2026: dashboard, password recovery, Configuração, recipe iodine test and analysis detail (`/dashboard`, `/forgot-password*`, `/settings*`, `/recipes/:id/iodine`, `/analyses/:id`); `/` and login go to `/recipes`. Do not bring them back without a working API. `/analyses/new` (`IodineDemoContent`, menu "Teste de iodo") is a frontend simulation with fake data that follows the Figma screens "v2 · Iodo · Preparar sessão" and "v2 · Iodo · Leitura automática"; the iodine-test scene is mandatory in the pitch (`#25`, `#28`) and has no simulation label. Real image upload, OpenCV analysis and history stay in Backlog (`conloq/mash#34`). Lots use `GET`/`POST /lots` and `GET`/`PUT`/`DELETE /lots/:id` (`conloq/mash#31`); ramps are edited and deleted through `PUT`/`DELETE /temperatures/:id` (`conloq/mash#97`). Lot readings, monitoring and the iodine session (`/lots/:id/monitoring`, `/lots/:id/iodine*`) have no API route yet and show honest empty states (`EmptyState`, never sample data) (`conloq/mash#1`, `#3`). The one exception to "existing routes only" is `GET /user/login-history` (`conloq/mash#102`), called ahead of the Back-End by the Perfil card "Últimos acessos": a `404` is treated as an empty list ("Nenhum acesso registrado"), never sample rows. Screens never tell the user that the API, a route or a feature is missing or in development.
- Visual source: `docs/design/mash.pen` (redesign v2 and design system) and the Figma export of its screens. Tokens are in `public/css/tailwind.css` (`@theme`); reuse the component classes (`btn-primary`, `btn-secondary`, `btn-danger`, `btn-ghost`, `btn-back` (back links only), `actions`, `btn-icon`, `field*`, `card`, `badge-*`, `list-*`, `skeleton`, `switch`, `segmented`, `slider`) and the shared components in `src/components/Feedback` instead of new one-off styles.

## Verification

- Before claiming a change works, run `npm test`, `npm run lint`, `npm run format:check`, `npm run build:css` when classes changed, and `npm run build`.
- Run `next build` from the repository root; run from `src/` it creates a stray `src/.next`.
- For behaviour, run MySQL, the Back-End (`npm start` in `conloq/Back-End`, which applies the migrations) on 8080 and this app on 4000, and exercise the flow in a browser at desktop and mobile widths.
- Stop any server started for verification.
- Do not run destructive Git commands, edit `node_modules/`, or commit generated artifacts other than `public/css/style.css` when its source changed.

## Implementing an issue

Follow these before writing code. They are enough to do the work. [EXECUCAO-AGENTE.md](https://github.com/conloq/.github/blob/main/EXECUCAO-AGENTE.md) has the details and the PR template explanation; if you cannot open it, keep going with the rules below.

1. Read the issue and its comments, then [`conloq/documentation#56`](https://github.com/conloq/documentation/issues/56) (roadmap and durable decisions, old `conloq/mash#66`). Both are required, not optional.
   If `gh` is missing or not signed in, read the issue and its comments through the public REST API: `curl -s https://api.github.com/repos/conloq/<repo>/issues/<N>` and `.../issues/<N>/comments?per_page=100` (use the issue's own repo; follow the `Link` header until every comment page is read).
2. Stop and ask before coding if any of these is true:
    - the issue is not `Ready` in Project #2, or has a `scope:wont-have` label, or says it needs refinement, or is already marked `DIVERGENT`;
    - the issue body has no line `Validada em <sha> (<data>)` (the Team Lead's check stamp). Nobody takes an issue without it, in any status;
    - code the issue cites changed since that SHA (`git log --oneline <sha>..origin/main -- <cited files>`), or the issue body, criteria or blockers were edited after that date, and an instruction no longer matches. Report the file or section, the commit or edit, and the affected instruction;
    - the issue conflicts with a decision in `conloq/documentation#56` or with code at `origin/main`. Write `DIVERGENT`, cite both sides, and wait.
      A user asking you to "implement" it is not a decision on the conflict.
3. Do only what the issue's Contrato, Regras and Critérios ask. Anything else goes to "Fora do escopo" in the PR.
4. Update affected docs in the same branch: `README.md` for new commands or env, the client contract section of this file if an API call changes. If the Back-End contract must change, stop: that is another issue in `conloq/Back-End`. If nothing is affected, write `Docs: sem impacto` and why.
5. Essential test for new code (decided 10/12/2026): new or changed pure logic in `src/services/` gets one valid and one invalid case added to `scripts/verify-frontend.mjs` with `node:test` (`npm test` runs only that file; a new file in `scripts/` would never run). Screens get no new automated test (CI runs `npm run build`; evidence is a screenshot). No new test library, no coverage target, no tests for untouched code.
6. Run `npm test`, `npm run lint`, `npm run format:check`, `npm run build:css` when classes changed, and `npm run build`. Paste the real output. Anything you did not run is "não verificado".
7. Open the PR with the org template. If you cannot load it, the PR body must still have: issue link, what changed, docs updated (or `Docs: sem impacto` and why), checks run with real output, "não verificado" list, and out of scope. Put route evidence in the PR, not in another issue. Never merge, never move the card to Done.

## Pull requests

- Before `gh pr create` or editing a PR body, read the effective PR template from the base branch: the repository's own `.github/pull_request_template.md` first; only when it does not exist, the organization one in `conloq/.github` (`gh api repos/conloq/.github/contents/.github/pull_request_template.md -q .content | base64 -d`). Never open a PR with a free-form `--body`. Only if the template cannot be loaded at all, use the minimum body of step 7 in "Implementing an issue".
- Branch `<type>/<N>-<short-description>` from `origin/main`. `main` requires a PR, the checks `Lint and Format`, `Test and Build` and `CodeRabbit`, and every review conversation resolved; no approval is required (0 approvals since 13/12/2026, Haimon's decision). Optional review by another person follows the lesson 08 verdict map in [FLUXO.md](https://github.com/conloq/.github/blob/main/FLUXO.md), phase C.
- Keep every section and DoD item verbatim, written in pt-BR. Tick only the items that apply; leave N/A items unticked with a short note. Use `Closes #N` (or `Fixes` for a bug, `Resolves`); an issue in another repo is `Closes conloq/<repo>#N`; "Relacionada a" for a partial delivery.
- No `Co-Authored-By` and no "Generated with" line in commits or PR bodies. `gh pr edit` fails on this account (Projects classic GraphQL error): edit the body with `gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -F body=@file`.
- Full procedure (Team Lead only, private coordination repo): skill `coordenacao-commit-seguro`. You do not need it: the rules above and [EXECUCAO-AGENTE.md](https://github.com/conloq/.github/blob/main/EXECUCAO-AGENTE.md) are enough.

## Source of truth

- Treat `package.json` scripts, `src/services/`, `src/components/` and `src/pages/` as authoritative over stale documentation.
- `codemap.md` is the repository atlas; read it before non-trivial work. The seven files in `docs/codebase/` describe this repository.
- Keep them current: when a change adds, removes or renames files, routes, components, tokens, scripts or tooling, update the matching `codemap.md` (root and that folder's) and the affected `docs/codebase/` file in the same PR. A codemap that lists files that no longer exist is a bug.
- Ignore documents that describe the legacy monolith `conloq/mash` or the EJS version of this frontend (`index.js`, `controllers/pageController.js`, `views/`, `public/js/`) as current; `docs/evidence/` and `docs/superpowers/` are historical records of that version.

## Repository Map

A full codemap is available at `codemap.md` in the project root.

Before working on any task, read `codemap.md` to understand:

- Project architecture and entry points
- Directory responsibilities and design patterns
- Data flow and integration points between modules

For deep work on a specific folder, also read that folder's `codemap.md`.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
