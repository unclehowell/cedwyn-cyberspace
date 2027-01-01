# Agent operating procedure — cedwyn-cyberspace

Standing rules for any agent that changes or releases this webapp.
The owner is the final gate for merge, deploy, publish, email and payment.

- Repository: https://github.com/unclehowell/cedwyn-cyberspace
- Apex: https://bucklerfamily.estate/cyberspace/
- Fallback mirror: https://unclehowell.github.io/cedwyn-cyberspace/ (GitHub Pages, `gh-pages` branch)
- Released version: v1.1.0, 28 Dec 2026

## 1. Change flow (rigid)

1. **PR only.** Do not commit directly to `main`. Bypass these rules only on the owner's express instruction.
2. **Update the pending PR.** If a PR is already open for the work, add commits to that PR. Never open a parallel PR for the same work. Never redeploy a preview for a pending PR.
3. **Same-PR records.** Every change PR updates `CHANGELOG.md`, `README.md` and `agent.md` in the same PR. Keep them true to the change.
4. **One approval bundle.** Merge, deploy, publish, email and payment need owner approval. Keep one change in one bundle and one PR.
5. **Cloudflare preview before deploy.** Give the owner a Cloudflare preview of the change before any deploy. Deploy only after the owner checks it.
6. **Live only after both renders.** Do not call a URL live until the rendered page is checked on the apex and on the mirror.
7. **Merge gate and auto-merge.** A draft PR stays draft until the owner approves. Auto-merge runs only after the PR is idle for 4 hours. Any new commit, comment or review resets the 4-hour clock. If the PR is not idle for 4 hours, it does not auto-merge.
8. **Re-release after merge (+0.0.1).** After a merge, re-release with a patch bump of +0.0.1 using semantic versioning (current: v1.1.0 -> next re-release v1.1.1). The re-release includes the version in the page footer, a `CHANGELOG.md` entry, the `README.md` version line, a PR and a preview.
9. **Rollback in PR.** Any rollback goes through a PR. See section 3.

## 2. Version records

- Semantic versioning `MAJOR.MINOR.PATCH`; dates in UTC.
- A re-release after a merge adds 1 to PATCH (+0.0.1).
- The footer in `index.html`, the `CHANGELOG.md` entry and the version line in `README.md` must agree.
- Add changes that are not released yet under `## [Unreleased]` in `CHANGELOG.md`.

## 3. Rollback plan (in PR)

Trigger: after a merge or deploy, the apex or the mirror shows a regression (page broken, game or quiz broken, wrong version, missing records, or a failed mirror check).

1. Keep the previous known-good commit (for this release, `1f42656`) as the rollback target.
2. Do not push a rollback directly to `main` or `gh-pages`. Do not force-push or rewrite history.
3. Open (or update, if one is already open for the rollback) one PR that reverts the offending commit or applies the minimal fix.
4. The rollback PR updates `CHANGELOG.md`, `README.md` and `agent.md` in the same PR. State the reason and the restored commit.
5. Get owner approval, then merge.
6. After the rollback merge, re-release with +0.0.1 and sync `gh-pages` (section 4) as the owner directs.
7. Check the rendered apex and mirror again before calling either live.

Express owner bypass is the only exception, and the instruction must be recorded in the PR.

## 4. gh-pages sync plan

- `gh-pages` serves the mirror and holds exactly the tree of `main` plus `.nojekyll`. Do not keep other differences.
- Nothing syncs `gh-pages` automatically. `.github/workflows/mirror.yml` is a source guard only.
- Sync is owner-gated. The owner names the sync owner through Muse. Only that owner runs the sync, after the owner approves the merge and the sync.
- Steps:
  1. Confirm the sync target: the `main` tip is the approved merge; no PR is open for the same change.
  2. Update `gh-pages` in one commit whose tree is `main` plus `.nojekyll` (add `.nojekyll` if missing).
  3. Check that the `index.html` and `data/slice.json` blobs match `main`, and that `gh-pages` differs only by `.nojekyll`.
  4. Load the mirror URL in a browser: HTTP 200, "Fallback copy" banner, matching footer version, five records from `data/slice.json`, quiz and one cabinet play.
  5. Report the result. Call the mirror live only after the check passes.
- Checked state (1 Jan 2027): `main` = `1f42656`, `gh-pages` = `61db162` (`main` + `.nojekyll`). PR #9 is not merged and `gh-pages` is not synced.

## 5. Mirror asset-fix scope (PR #9)

In scope and changed in `index.html`:
- favicon.ico, favicon-32.png, apple-touch-icon.png and site.webmanifest;
- Barlow 300/400/700 and Press Start 2P preload and `@font-face` URLs;
- ghf-theme.css.

These URLs now use absolute `https://bucklerfamily.estate/...` addresses. Checked 1 Jan 2027: each apex URL returns HTTP 200 and the tested fonts, icon and stylesheet allow cross-origin reads (Access-Control-Allow-Origin: *). On the mirror they load from the apex when the apex is reachable. If the apex is down, the mirror still renders with fallback fonts.

Not in scope:
- Root-relative navigation links (`/cyberspace/`, `/choose/`, `/arcade/`, quiz deep link). The fallback script rewrites them for the mirror.
- `data/slice.json` stays relative; it works on both hosts.
- Shared scripts and the tent icon injected at runtime by the apex `ghf-boot.js` / shared code (`/_cedwyn/scope.js`, `cw-graph.js`, `garden-banner.js`, `version-gate.js`, `landing-map-views.js`, `/nomenclature/wikilinks.js`, `_cedwyn/ghf/brand/cedwyn-tent-icon-64.png`). They 404 on the mirror and are outside this repo. The page works without them.
- `/ghf-lang/fonts/barlow-400/700-normal.woff2` requests from `ghf-theme.css` also 404 on the apex; apex-side, not fixed here.

The mirror is not re-checked live until after the PR #9 merge and the `gh-pages` sync. Re-check it in a browser then.

## 6. WebMCP and locked partitions

- No WebMCP, MCP or locked-partition references exist in this repo.
- The Muse Chats API is not published yet. The WebMCP check is in scope only as a manifest, and only after the Muse Chats API is published. Adopt the API and WebMCP manifest together when they are published.
- Until then, use the Muse messenger and do not add WebMCP code or a manifest.

## 7. Editorial and safety rules

- Suspected, not alleged.
- Keep Parcel A and Parcel B distinct.
- Gauges/bars: dashboard lock.
- Never Proton. Never Tab.
- Gameplay is fictionalised. The record slice is real catalogue data, not evidence for gameplay; keep the page disclaimer.

## 8. Pre-merge checklist

- [ ] PR is the only open PR for this work; no parallel PR and no preview redeploy.
- [ ] `CHANGELOG.md`, `README.md` and `agent.md` are updated in the same PR.
- [ ] Version records agree (or an `[Unreleased]` entry is used).
- [ ] Owner approval recorded; PR left draft until then.
- [ ] Cloudflare preview given to the owner before any deploy.
- [ ] Render checks on apex and mirror before any URL is called live.
- [ ] For PR #9: no merge, no `gh-pages` sync, no deploy until the owner approves.
