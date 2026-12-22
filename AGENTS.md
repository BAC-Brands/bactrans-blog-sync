# bactrans-blog-sync: context for AI agents

Syncs the GoHighLevel "BAC Blog" into the private site repo (`bactrans-site`) as JSON posts under `src/content/blog/`, so they render as the site's blog pages. An hourly GitHub Action (`sync.yml`, minute :17) checks out the site repo, runs `scripts/sync-ghl-blog.mjs` and pushes. This repo is PUBLIC on purpose. Details: `README.md`.

## Check a change
- `npm test` (offline, fetch stubbed, no token). CI (`ci.yml`) also runs `node --check scripts/sync-ghl-blog.mjs` on Node 20, 22 and 24.
- Preview: `node scripts/sync-ghl-blog.mjs --dry-run` with `GHL_PIT` in the environment and `BLOG_OUT_DIR` set to `src/content/blog` of a `bactrans-site` checkout. Without it, the script compares against an empty folder here and shows no replacement or prune. Never put a real token on a command line.

## Ship
- Push to `main`; the workflow picks it up. On demand: Actions, "Sync GHL blog", Run workflow. Its push into the site repo starts that repo's own deploy workflow, so a bad sync can reach the published site. Dry run first.

## Watch out
- Public repo: never commit a token, key, `.env`, customer data or a personal email address. `GHL_PIT` and `SITE_DEPLOY_KEY` (scoped to the site repo alone) are Actions secrets only.
- Pruning touches only files the sync wrote (`"source"` is `ghl` or `squarespace-fallback`, or a `ghlId` with no source). Posts with `"source": "site"` are never pruned. Do not loosen that rule.
- **They can be overwritten.** When GHL publishes a post with the same slug, GHL's copy replaces the site-authored file and the sync owns it from then on. Check slugs before publishing in GHL.
- GHL quirks: `GET /blogs/posts/all` returns nothing unless `status=PUBLISHED`, `limit` max is 50, and Cloudflare 1010-blocks default User-Agents (the script sends a browser-like one).
- `keepalive.yml` commits a monthly heartbeat so GitHub does not disable the schedule. Leave it.

## Routing
- BAC work: use the BAC seats. Production data stays read-only unless the task says otherwise.
- The provider that wrote a change never reviews it: `council.py review`, then `council.py check`, both with `--base origin/main`, must pass before
  a merge or deploy (global rules, "Model routing"). Use `--security`: it handles a CRM token and a deploy key.
