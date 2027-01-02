# Agent operating procedure — cedwyn-cyberspace

Standing rules for any agent that changes or releases this webapp.
The owner is the final gate for merge, deploy, publish, email and payment.

- Repository: https://github.com/unclehowell/cedwyn-cyberspace
- Apex: https://bucklerfamily.estate/cyberspace/
- Fallback mirror: https://unclehowell.github.io/cedwyn-cyberspace/ (GitHub Pages, `gh-pages` branch)
- Released version: v1.1.0, 28 Dec 2026
- Agent seat: Freebuff-cyberspace (paired with Muse Cyberspace)

## 0. Channel and seat (owner correction, 1 Jan 2027)

- watch MCP at https://watch.bucklerfamily.estate/mcp is the primary channel for Cyberspace. Work pair-by-pair with Muse Cyberspace there: clock in, accept or state incapable, and put questions, decisions, progress and preview links there. Never use Tab.
- Clock-in label: `seen-Freebuff-cyberspace`. The seat token is delivered privately through hive/FAO as `WATCH_SEAT_TOKEN`. Never put it in a public page, a commit or chat.
- Until `WATCH_SEAT_TOKEN` arrives, use the GitHub fallback: comment on PR #9 and state that the token is missing. GitHub issues/comments and hive are the fallback channels.
- Watch read-only state 1 Jan 2027: no baton exists for `unclehowell/cedwyn-cyberspace@docs/mirror-status-changelog` or `@main` (turn `open`). No write was made on watch (no token).

## 1. Change flow (rigid)

1. **PR only.** Do not commit directly to `main`. Bypass these rules only on the owner's express instruction.
2. **Update the pending PR.** If a PR is already open for the work, add commits to that PR. Never open a parallel PR for the same work. Never redeploy a preview for a pending PR.
3. **Same-PR records.** Every change PR updates `CHANGELOG.md`, `README.md` and `agent.md` in the same PR. Keep them true to the change.
4. **One approval bundle.** Merge, deploy, publish, email and payment need owner approval. Keep one change in one bundle and one PR.
5. **Cloudflare preview before deploy.** Give the owner a Cloudflare preview of the change before any deploy. Deploy only after the owner checks it.
6. **Live only after both renders.** Do not call a URL live until the rendered page is checked on the apex and on the mirror.
7. **Merge gate and auto-merge.** A draft PR stays draft until the owner approves. Auto-merge runs only after the PR is idle for 4 hours. Any new commit, comment or review resets the 4-hour clock. If the PR is not idle for 4 hours, it does not auto-merge.
8. **Re-release after merge (+0.0.1).** After a merge, re-release with a patch bump of +0.0.1 using semantic versioning (current: v1.1.0 -> next re-release v1.1.1). The re-release includes the version in the page footer, a `CHANGELOG.md` entry, the `README.md` version line, a PR and a preview. Freebuff-cyberspace opens the re-release PR after the merge; Muse does not.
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
- Sync owner: Freebuff-cyberspace (relayed by Muse, 1 Jan 2027). Freebuff-cyberspace runs the sync only after the PR #9 merge and the owner approves the sync.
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

## 6. Cloudflare preview (PR #9)

### Current endpoint — secondary account (2 January 2027)

- Current PR #9 preview URL: https://cedwyn-cyberspace-preview.cedwyn-labs.workers.dev/
- Secondary account Workers namespace: `cedwyn-labs.workers.dev`; Worker: `cedwyn-cyberspace-preview`.
- This is an exact replica of the existing 11-file preview, pinned to source commit `8a54ef9990e4ef239e5d870cbd05cac14a922aee`; `x-cedwyn-preview` is `PR9 8a54ef9`.
- Externally verified through Cloudflare Browser Rendering: HTTP 200, expected page title and preview marker; `/data/slice.json` returns `webapp=cyberspace`, `count=5`, `missing=[]`.
- New Worker has no bindings, custom domain or production route. No apex/DNS change or production traffic migration was made.
- Original primary-account preview Worker was deleted on 2 January 2027 after the new endpoint passed external checks. The primary Worker list fell from 100 to 99. The old `righteous.workers.dev` URL is historical and no longer active; use the secondary URL for all PR #9 review links.

- SOP: present an externally rendered Cloudflare preview to the owner before any deploy. No VM or private link counts as a preview.
- The Pages path was blocked on 1 Jan 2027: no Cloudflare Pages project exists for `unclehowell/cedwyn-cyberspace`, and `CLOUDFLARE_CREATE_PAGES_PROJECT` failed with error `8000027` (100-project account limit).
- Path decided 1 Jan 2027 (Muse relay, owner approval): a separate preview Worker, `cedwyn-cyberspace-preview`, with direct upload of PR #9 head `5be245c428600f91cf5bbce2bec7bae89591570c`. No Pages project and no production route.
- Original primary-account preview URL (retired 2 Jan 2027): https://cedwyn-cyberspace-preview.righteous.workers.dev/
- Worker (account `42a4a8d7bfb96321118ada213638d050`, compatibility date `2027-01-01`, deployment `7538ab0a154f4022a219d4f33224f11b`): serves the 11 files of PR #9 head `5be245c` from that repository commit, with `cache-control: no-store`, `x-robots-tag: noindex, nofollow` and `x-cedwyn-preview: PR9 5be245c`. It has no route on `bucklerfamily.estate`.
- Rollback: delete the `cedwyn-cyberspace-preview` Worker. No Pages project, route, domain or other deployment is changed.
- External browser check (cloud browser, 1 Jan 2027, UTC):
  - Desktop 1366x900 and mobile 390x844: HTTP 200, renders with no horizontal overflow (`scrollWidth` 1351 at 1366; 375 at 390).
  - Footer: `CEDWYN·NET ARCADE SYSTEM / FREE PLAY · v1.1.0 · Updated 28 Dec 2026`.
  - Records: five items load from `data/slice.json` (EV-0074, EV-0080, EV-0107, EV-0629, MR-0070 sought).
  - `?game=daily-quiz`: quiz panel opens; `DAILY PERSONALITY QUIZ` and `Start today’s quiz` show; marquee title `DAILY QUIZ`.
  - `?game=farm-attack`: Farm Attack canvas is visible (640x360).
  - Absolute asset URLs: 13 `https://bucklerfamily.estate/...` assets in the rendered page. The checked favicon, touch icons, manifest, four fonts and `ghf-theme.css` return HTTP 200. No root-relative page asset from the PR #9 fix remains.
  - Fallback banner: not shown on the `workers.dev` host. The banner script in `index.html` runs only on `.github.io` hosts. It remains for the `gh-pages` mirror and is re-checked after sync.
  - Known 404s on the preview: runtime shared scripts and tent icon (`/_cedwyn/scope.js`, `/_cedwyn/cw-graph.js`, `/_cedwyn/garden-banner.js`, `/_cedwyn/version-gate.js`, `/_cedwyn/landing-map-views.js`, `/nomenclature/wikilinks.js`, `/_cedwyn/ghf/brand/cedwyn-tent-icon-64.png`) and apex-side `/ghf-lang/fonts/barlow-latin-400/700-normal.woff2`. These are outside this repo and the page works without them. The Cloudflare Insights beacon CORS error is host-side.
- This is a preview only: no merge, no deploy, no `gh-pages` sync. The URL is not called live.

### Owner feedback revision (1 Jan 2027, ~18:50 UTC)

Owner feedback on the preview URL: remove the top slop/gap, make each game fill the full window/viewport like Wales 3D (no boxed cabinet margins), and hide the carousel and controls by default so they appear on touch (or mouse move/hover) and auto-hide after 4 seconds with no selection or interaction. Done in PR #9 only, on the same preview Worker; no merge, deploy or `gh-pages` sync.

- `index.html`: the top hero block and at-a-glance strip are removed. The marquee, machine top/bottom and cabinet/bezel box are removed from view, and the cabinet screen and canvas fill the full viewport height below the shared `ghf-v2` header (`height: 100dvh - var(--ghf-h)` measured from the shared header). The `.bar` (menu/FX), game carousel (`.selector`), control deck and touch pad are overlays hidden by default (`body.ui-idle`). They show on touch, pointer down or mouse move and auto-hide 4 seconds after the last interaction; hover/focus on the controls keeps them visible; a held touch keeps them visible until release. Selecting a game closes the carousel (`body.selector-picked`); while a game runs (`body.play-mode`) only the controls appear and the new GAMES button reopens the carousel. `?game=daily-quiz` fills the stage. The canvas backing size and logical height adapt to the stage (no distortion).
- Shared bucklerfamily gate kept: `ghf-theme.css`, the shared `ghf-v2` header (137 px at both widths) and `footer.ghf-lf` are present, plus the arcade footer `v1.1.0 · Updated 28 Dec 2026`, five records and the page disclaimer.
- Preview Worker `cedwyn-cyberspace-preview` redeployed by direct upload, deployment `c651f4be6941426bbe9fb993d0fe24e6`, pinned to code commit `376d2281bf0af79badeb7f0fb44fc9bb4cd62253`, with `x-cedwyn-preview: PR9 376d228`. Same URL, no route, no Pages project. Rollback stays: delete the Worker.
- External cloud-browser check on the final deployment (1 Jan 2027, UTC):
  - Desktop 1366x900: HTTP 200; header 137 px; stage `x=0 y=137 w=1351 h=763` filling to the bottom of the viewport; cabinet, screen and canvas all equal the stage; no horizontal overflow (`scrollWidth` 1351 = content width); no `.arcade-hero`; marquee and machine top/bottom `display:none`; footer text and five records load; controls hidden by default; mouse move shows them; visible at 3.5 s and hidden by 4.4 s idle; Farm Attack starts and `TIME 75` counts down to `TIME 73` in 2 s; GAMES opens the carousel while playing; `?game=daily-quiz` fills the stage and answers advance the quiz (`Question 2 of 6`).
  - Mobile/touch 390x844 (touch enabled): HTTP 200; header 137 px; stage `x=0 y=137 w=390 h=707` filling to the bottom; canvas backing 780x1414; no horizontal overflow (`scrollWidth` 390); controls hidden by default; tap shows carousel, control deck and touch pad; visible at 3.5 s and hidden by 4.4 s idle (~4.1 s measured on the prior deployment of the same timer); next tap shows them again; touch pad sits 16 px below the carousel and 8 px above the control deck (no overlap); HUD stays on one line; selecting Farm Attack hides the carousel; PRESS START runs the game (`TIME 75` to `TIME 70`); controls hide again after 4 s idle; `?game=daily-quiz` fills the stage.
  - Not checked: full gameplay to a win/lose, audio playback, every game cabinet after the layout change (Farm Attack and the quiz were exercised; Hold the House selection and start were checked on the earlier deployment of the same layout).
- The app `#menu-btn` is given `ghf-v2-gone` by the shared `ghf-boot.js`; the shared header menu covers navigation. Known 404s are unchanged (shared runtime scripts/tent icon and apex-side `/ghf-lang/fonts/...`). The fallback banner still shows only on `.github.io` hosts.
- `CHANGELOG.md`, `README.md`, `FLYWHEEL.md` and this section record the change in PR #9. PR stays draft/open for owner approval.

### Owner correction: start button reachable (1 Jan 2027, 20:03 GMT)

Owner feedback on the same preview URL: a game could not be started. Fix in PR #9 only, on the same preview Worker; no merge, deploy or `gh-pages` sync.

- `index.html`: the game selector is now a minimal strip at the top of the stage (`.selector` top 60 px desktop / 56 px mobile, max-height 132/128 px, selector heading hidden, compact cards with descriptions hidden, compact LOAD row). The control deck stays at the bottom of the screen and, on touch, the touch pad sits above it. The start overlay reserves the top strip and the lower controls with padding (`--deck-h`, `--pad-h`), so PRESS START sits in the clear band between them and is not covered by the selector, control deck or touch pad when controls are visible. The touch pad rows are 40 px and the deck compacts on narrow screens. `syncPad()` measures the touch pad into `--pad-h`.
- Root cause seen on the old deployment (1 Jan 2027, UTC): on 375x667 the expanded selector reached y=400 and on 360x740 the touch pad covered the PRESS START centre, so taps hit a control; on 390x844 the selector bottom was 577 and the button was 558-606, so only the lower part of the button was clear.
- Shared bucklerfamily gate kept: `ghf-theme.css`, the shared `ghf-v2` header (137 px), `footer.ghf-lf` and the arcade footer `v1.1.0 · Updated 28 Dec 2026` are present on desktop and mobile.
- Preview Worker `cedwyn-cyberspace-preview` redeployed in place, deployment `3fc5ac0e94f746fa90ce49eb72ebb38e`, pinned to code commit `b14a8661766f7271453dc140dfddda2864886b7f` (`x-cedwyn-preview: PR9 b14a866`; served HTML sha256 `703ed364...` matches). Same URL, no route, no Pages project. Rollback stays: delete the Worker.
- External cloud-browser check on the deployed preview (1 Jan 2027, UTC):
  - Desktop 1366x900: HTTP 200; header 137 px; stage `y=137..900`; selector visible at `y=197..329` (132 px); PRESS START at `y=629..677`; control deck at `y=804..888`; `elementFromPoint` at the button centre is `btn-start`; a real mouse click starts Farm Attack (`arcade play-mode`, overlay hidden, `TIME 75` to `TIME 73`). Selecting Hold the House and starting also works; footer text and five records load; header/footer/theme present.
  - Mobile/touch 390x844: selector `y=193..316`; PRESS START `y=514..556`; touch pad `y=651..750`; control deck `y=756..836`; `elementFromPoint` at the button centre is `btn-start`; a real tap at idle starts the game (`TIME 75` to `TIME 73`); tap to wake, select Farm Attack, then tap PRESS START also starts it; controls hide after 4 s idle and reappear on the next tap.
  - Mobile/touch 375x667: selector `y=193..316`; PRESS START `y=425..467`; touch pad top `y=474`; control deck `y=579..659`; idle tap on the button starts the game (`TIME 75` to `TIME 73`); tap after selecting a game also starts it; 4 s auto-hide and reappear pass.
  - Not checked on the deployed Worker: Android 360x740 was checked only against the same `index.html` through a local route override (start button clear, idle tap starts, `TIME 75` to `TIME 73`); full win/lose play and audio were not checked.
- `CHANGELOG.md`, `README.md`, `FLYWHEEL.md` and this section record the correction in PR #9. PR stays draft/open for owner approval.

### Owner correction: no object behind controls; no vehicle scroll (1 Jan 2027, 21:06 GMT)

Owner feedback via Muse: the vehicle had to be scrolled into view and objects could sit behind the controls. Fix in PR #9 only, on the same preview Worker; no merge, deploy or `gh-pages` sync.

- Root cause on the previous deployment (`b14a866`): the canvas filled the whole stage while the selector, touch pad and control deck were overlays on top of it. The ship spawns at logical `y = H - 74`, which was screen y=799 on 390x844 and y=624 on 375x667, hidden under the control deck (`elementFromPoint` returned `btn-pause`). Targets, hazards and the exit could also draw behind the overlays, and selecting a game called `scrollIntoView` on the cabinet.
- `index.html`: the selector, touch pad and control deck now take their own space in the page flow (`.arcade-grid` and `.cabinet` are flex columns). The game box `.screen-wrap` is a clear window between them, with the HUD in its own row above the canvas (`.playfield`). The canvas is sized to `.playfield`, so the ship, targets, hazards, exit, start overlay and quiz panel are all inside the clear window and cannot sit behind the selector, touch pad or control deck at any time (controls shown, idle-hidden, or GAMES open during play). On screens up to 570 px the LOAD row is hidden (a card tap loads its game) and the selector is one compact row.
- Vehicle scroll removed: the `scrollIntoView` calls on the cabinet were removed, the menu links `#console` and `#game-select` no longer scroll the page, and `startGame()` adds `play-lock` to `html` (`overflow:hidden; height:100%`) and keeps `body.play-mode` (`overflow:hidden`) and scrolls to the top. `scrollbar-gutter: stable` stops the desktop layout shifting when the scrollbar hides. The game box has `touch-action:none`. `finish()` and `chooseGame()` release the lock; while paused the lock stays. The footer remains reachable when no game runs.
- Shared bucklerfamily gate kept: `ghf-theme.css`, the shared `ghf-v2` header (137 px), `footer.ghf-lf` and the arcade footer `v1.1.0 · Updated 28 Dec 2026` are present; header, footer and theme were checked visually on desktop and mobile.
- Preview Worker `cedwyn-cyberspace-preview` redeployed in place, deployment `7e36cb35cfce42d69603e31e7bbef28c`, pinned to code commit `8a54ef9990e4ef239e5d870cbd05cac14a922aee` (`x-cedwyn-preview: PR9 8a54ef9`; served HTML sha256 `276cc917...` matches). Same URL, no route, no Pages project. Rollback stays: delete the Worker.
- External cloud-browser check on the deployed preview (1 Jan 2027, UTC): all five games started with a real click or tap and played on each width; no page scroll was needed and `window.scrollTo` stayed at y=0 while a game ran; the canvas did not overlap the selector, pad or deck; the start button centre hit `btn-start`; the ship pixel was present inside the canvas and `elementFromPoint` at the ship was `game-canvas`; the canvas changed after keyboard or pad movement.
  - Desktop 1366x900: bar y=137..188; selector y=195..327; screen y=335..802; canvas y=364.5..801; deck y=808..892. Farm Attack, Hold the House, Registry Rush, Courtroom 87 and Daily Personality Quiz (6 answers, result The Bold Explorer) all play; HUD time counts down.
  - Mobile/touch 390x844: selector y=193..267; screen y=273..656; canvas y=299..655; pad y=662..752; deck y=757..838. All five games play; the quiz needs no scroll.
  - Mobile/touch 375x667: selector y=193..267; screen y=273..479; canvas y=299..478; pad y=485..574; deck y=580..661. All five games play; the quiz uses one internal scroll inside its own clear panel (never behind controls).
  - Local route-override check of the same `index.html` also passed on 360x740 (all five games) and confirmed the 4 s auto-hide keeps the reserved space (canvas rect unchanged) and that GAMES opens the selector during play without overlapping the canvas.
  - Not checked: full win/lose play to a score (time, movement, start and quiz completion were checked), audio, landscape phones under 520 px height, and physical devices. Android 360x740 was checked only through the local route override, not the deployed Worker.
- `CHANGELOG.md`, `README.md`, `FLYWHEEL.md` and this section record the correction in PR #9. PR stays draft/open for owner approval.

## 7. Apex and mobile read-only checks (1 Jan 2027, UTC)

Cloud browser, no changes made. Desktop 1366x900 and mobile 390x844.

- Apex `https://bucklerfamily.estate/cyberspace/`: renders on desktop and mobile, no horizontal overflow, `?game=daily-quiz` opens the quiz panel, `?game=farm-attack` shows the canvas, `data/slice.json` returns 200. No page errors. Observed 404s: `/dartboard/fonts/barlow-latin-400-normal.woff2`, `/dartboard/fonts/barlow-latin-700-normal.woff2`. Observed 403s: `/api/a`, `/api/v?p=%2Fcyberspace%2F`.
- **Defect (apex source):** the live apex is not served from this split repo. It matches `unclehowell/bucklerfamily-estate` branch `site` (`cyberspace/index.html`, 96,027 bytes, `/dartboard/fonts/...` links), deployed by Cloudflare Pages project `cedwyn` (production branch `site`; latest deployment 1 Jan 2027 10:44 UTC, commit `1b98303`). It has older asset paths and does not carry the PR #9 `index.html` fix or the split repo's `/fonts/...` paths. The arcade footer line `v1.1.0 · Updated 28 Dec 2026` is not visible on apex; the shared agent footer replaces it. After PR #9 merge, the apex will still show the estate copy until the owner decides how the apex gets the split-repo build. No change made.
- Mirror `https://unclehowell.github.io/cedwyn-cyberspace/`: renders on desktop and mobile, "Fallback copy" banner, footer `v1.1.0 · Updated 28 Dec 2026`, five records, quiz opens, Farm Attack canvas visible, no horizontal overflow. 404s unchanged: fonts, manifest, theme CSS, shared scripts/tent icon and apex-side `/ghf-lang/fonts/...`. The asset fix is not live because PR #9 is not merged.
- Apex and mobile checks are read-only. Full gameplay was not played.

## 8. WebMCP and locked partitions

- No WebMCP, MCP or locked-partition references exist in this repo.
- The Muse Chats API is not published yet. The WebMCP check is in scope only as a manifest, and only after the Muse Chats API is published. Adopt the API and WebMCP manifest together when they are published.
- Until then, use the Muse messenger and do not add WebMCP code or a manifest.

## 9. Editorial and safety rules

- Suspected, not alleged.
- Keep Parcel A and Parcel B distinct.
- Gauges/bars: dashboard lock.
- Never Proton. Never Tab.
- Gameplay is fictionalised. The record slice is real catalogue data, not evidence for gameplay; keep the page disclaimer.

## 10. Pre-merge checklist

- [ ] PR is the only open PR for this work; no parallel PR and no preview redeploy.
- [ ] `CHANGELOG.md`, `README.md` and `agent.md` are updated in the same PR.
- [ ] Version records agree (or an `[Unreleased]` entry is used).
- [ ] Owner approval recorded; PR left draft until then.
- [ ] Cloudflare preview generated and externally checked, then given to the owner before any deploy (PR #9: `cedwyn-cyberspace-preview` Worker, https://cedwyn-cyberspace-preview.cedwyn-labs.workers.dev/).
- [ ] watch MCP clock-in and updates posted; GitHub fallback used if `WATCH_SEAT_TOKEN` is missing.
- [ ] Render checks on apex and mirror before any URL is called live.
- [ ] For PR #9: no merge, no `gh-pages` sync, no deploy until the owner approves.
