# ssg-base: host on Workers static assets instead of Pages

## Goal

Move the template's hosting from Cloudflare Pages to Cloudflare Workers static
assets: an assets-only `wrangler.jsonc`, `wrangler dev` as the local preview,
`public/_headers` verified against it, a Playwright test of the 404 status and
headers, and a README Deployment section for Workers Builds. CI keeps checking
only. Requested 2026-12-09 (from the sharedcopper.com migration thread).

## Environment

- Worktree `C:\Users\camer\.t3\worktrees\ssg-base\feat-workers-static-assets`,
  branch `feat/workers-static-assets`, from local `master` (`07829af`).
  Separate from `feat/image-optimisation` so the two review and merge
  independently.
- wrangler 4.172.1 (latest), reference config: sharedcopper.com's
  `wrangler.jsonc` and `public/_headers` (read only).

## Decisions

- **Why Workers static assets, not Pages:** Cloudflare recommends Workers for
  new sites and puts new features there (Previews, Workers Builds,
  observability), while Pages gets maintenance. The ops repo already
  provisions sites as Workers (`worker: { name, external: true, provision:
  true }`, as sharedcopper.com and openslate.us do), and a site can grow a
  Worker script later (`main`) without changing products. `wrangler dev` runs
  the same asset rules and `_headers` locally.
- `html_handling: "drop-trailing-slash"`: React Router links and
  `pageMeta()` canonicals have no trailing slash (`/about`), so the page is
  served there and `/about/` redirects to it. (Pages' default behaves like
  `auto-trailing-slash`, which would redirect `/about` to `/about/`.)
- `workers_dev: false`, `preview_urls: true`, `previews: {}`: production only
  on the ops-managed custom domain; branch Previews on `workers.dev` (which
  adds `X-Robots-Tag: noindex`). `wrangler preview` needs the `previews` block.
- `compatibility_date` 2026-12-09 (today; wrangler accepts it).
- Preview port 4173 in `wrangler.jsonc` (`dev`), on `0.0.0.0`. Wrangler's
  default 8787 is often taken, and 4173 is the
  port the old `vite preview` used.
- `public/_headers` is new (the template had none): sharedcopper.com's
  security headers minus `form-action 'none'` (template sites may post forms to
  third parties) and minus HSTS `includeSubDomains` (a site's subdomains may
  not all be HTTPS). No `script-src`: React Router writes inline scripts
  into each page. No `immutable` caching for `/assets/*` (it was there at
  first; see Findings).
- Tests: a `hosting` Playwright project (`tests/hosting.spec.ts`, API requests
  only) against a second web server, `bun run build && bun run preview`. CI
  runs `--project=chromium --project=hosting`.
- The README keeps the account ID out (public repo): the dashboard link uses
  `<account-id>`.

## Plan / steps

1. [x] `wrangler.jsonc`, `wrangler` dev dependency, `preview`/`deploy` scripts.
2. [x] `public/_headers`; verified with `wrangler dev`.
3. [x] Playwright `hosting` project; CI runs it.
4. [x] README Deployment rewrite; Pages comments in `react-router.config.ts`
       and `scripts/check-build.ts`.
5. [x] Checks pass: fmt:check, typecheck, build, test (26/26), and
       `wrangler deploy --dry-run`. Committed.
6. [x] Landed on master on top of the image work (no PR, at the user's
       request); pushed.

## Findings / gotchas

- Verified with `wrangler dev` (port 4173): `/` 200 with every `_headers`
  header; `/nonexistent-page` and `/deep/nonexistent-page` 404 with the
  not-found page; `/index.html` 307 to `/`; `/404.html` 307 to `/404`;
  `/_headers` 404 (parsed, not served); `/assets/*.js`
  `Cache-Control: public, max-age=0, must-revalidate` with an ETag (304 on
  `If-None-Match`).
- 2026-12-10: removed the `/assets/*` `Cache-Control: public,
  max-age=31536000, immutable` rule. `_headers` rules apply to every
  response on the path, so `wrangler dev` sent it on the 404 for
  `/assets/does-not-exist-123.js` too. Reported from empyreangate.org's
  update thread: on its Preview, fresh HTML right after a Workers Builds
  deploy asked for `/assets/manifest-<hash>.js` and got a 404 while other
  requests already got 200 (twice on 2026-10-15). A reload fixes that today;
  with the rule, the browser could keep the 404 for a year and never
  hydrate. The `hosting` test now checks a missing asset's 404 isn't
  immutable. Checked under `wrangler dev` only, not on a real deploy.
- `/__spa-fallback` serves React Router's SPA fallback page with a 200, as it
  did on Pages. Harmless; left alone.
- `wrangler deploy --dry-run` reads the 24 build files and reports no
  bindings: the config is valid without credentials.

## Pages features without a Workers equivalent

- **Preview access policy toggle**: Pages can put preview deployments behind
  Cloudflare Access with one switch. Worker Previews need an Access
  application set up by hand (their `workers.dev` URLs are `noindex`, but
  public).
- **Worker Previews are an open beta** (2026-11), unlike Pages' branch
  previews. Known traps (from the `cloudflare-workers-builds` skill): a
  branch's Preview copies the Previews Base settings on its first build and
  keeps them, and the preview command must be `wrangler preview`, not
  `wrangler versions upload`.
- Pages Functions and `_routes.json` have no counterpart in an assets-only
  Worker; the template uses neither (a Worker script would replace them).

## Merging with feat/image-optimisation

Done: this commit was cherry-picked onto `feat/image-optimisation`. The
conflicts in `package.json`, `bun.lock` (rerun `bun install`), the header
comment of `scripts/check-build.ts`, and the README were all additive.

## Open questions

None.
