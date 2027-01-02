# cedwyn-cyberspace

The Digital Estate online arcade, served at
https://bucklerfamily.estate/cyberspace/ (split from
unclehowell/cedwyn section/cyberspace). One static file, `index.html`;
no build step. The Arcade page at https://bucklerfamily.estate/arcade/
is the carousel front door; the games themselves play here.

## Games

| Game | Deep link |
|---|---|
| Farm Attack | https://bucklerfamily.estate/cyberspace/?game=farm-attack |
| Hold the House | https://bucklerfamily.estate/cyberspace/?game=hold-house |
| Registry Rush | https://bucklerfamily.estate/cyberspace/?game=registry-rush |
| Courtroom 87 | https://bucklerfamily.estate/cyberspace/?game=courtroom-87 |
| Daily Personality Quiz | https://bucklerfamily.estate/cyberspace/?game=daily-quiz |

Selecting a game updates the address bar to its deep link, so any game
can be shared directly. The four cabinets share one canvas engine in
`index.html` (see `configs`); the quiz is a separate script block in
the same file.

## Saved on the visitor's device only

- `cedwyn-arcade-best-v1` — best score per cabinet.
- `cedwyn-daily-quiz-v1` — quiz archive and retakes.
- `arcade_fx` — screen-effects on/off.

Nothing is sent to a server. Gameplay is fictionalised and does not
represent findings about the BP v Buckler case; the page says so.

## Version

v1.1.0, 28 Dec 2026: Digital Estate naming reconciled, at-a-glance
strip, best scores saved per cabinet, deep links for every game,
touch-first controls wording, no-JavaScript games list, daily
personality quiz and game carousel. See `CHANGELOG.md` for details.
Changes after 28 Dec 2026 stay under `[Unreleased]` in `CHANGELOG.md`
until the next patch release.

## Catalogue slice and fallback mirror

`data/cited.json` lists the five catalogue records cited on the page,
grouped by game; `tools/sync_slice.py` rebuilds `data/slice.json`
(full payloads + checksums) from the central catalogue mirror.
`FLYWHEEL.md` holds the update cycle. `agent.md` holds the release
procedure, rollback plan and `gh-pages` sync plan.

Channel and ownership: watch MCP
(https://watch.bucklerfamily.estate/mcp, seat `Freebuff-cyberspace`,
clock-in `seen-Freebuff-cyberspace`) is the primary channel with Muse
Cyberspace; GitHub comments and hive are the fallback. Freebuff-cyberspace
owns the `gh-pages` sync after merge and owner approval, and opens the
post-merge v1.1.1 re-release PR. See `agent.md` sections 0 and 4.

Fallback mirror: https://unclehowell.github.io/cedwyn-cyberspace/ is
live on GitHub Pages, served from the `gh-pages` branch. That branch
holds the same files as `main` plus `.nojekyll`. Nothing deploys it
automatically: when `main` changes, update `gh-pages` to match `main`
plus `.nojekyll`, then check the mirror. `.github/workflows/mirror.yml`
is only a split-repo source guard and does not deploy the mirror.

Mirror assets: `index.html` points its favicon, touch icon, web
manifest, Barlow and Press Start 2P fonts, and `ghf-theme.css` at
absolute `https://bucklerfamily.estate/...` addresses, so they work on
both hosts while the apex is reachable. If the apex is down, the
mirror still shows its "Fallback copy" banner, loads the record slice,
and the games and quiz play with fallback fonts. Shared scripts and
the tent icon injected at runtime by the apex `ghf-boot.js` still
resolve against the mirror host and 404; they are outside this repo
and the page works without them.

Apex source check (read-only, 1 Jan 2027): the live apex at
https://bucklerfamily.estate/cyberspace/ is served from the
`bucklerfamily-estate` repository copy (`cyberspace/index.html`), not
from this split repo. It still uses `/dartboard/fonts/...` paths, so
the PR #9 asset fix will not appear on the apex until the owner decides
how the apex gets the split-repo build. See `agent.md` section 7.

### Secondary-account preview — current target (2 January 2027)

The current PR #9 preview is now served from the separate Cloudflare account:
https://cedwyn-cyberspace-preview.cedwyn-labs.workers.dev/

- Worker: `cedwyn-cyberspace-preview` in the `cedwyn-labs.workers.dev` account namespace.
- Exact snapshot: the same 11-file PR #9 preview Worker pinned to source commit `8a54ef9990e4ef239e5d870cbd05cac14a922aee`, with `x-cedwyn-preview: PR9 8a54ef9`.
- External check via Cloudflare Browser Rendering returned HTTP 200, the expected page title, and the correct preview marker. `/data/slice.json` returned `webapp=cyberspace`, five records, and `missing=[]`.
- The Worker has no bindings, custom domain, production route, or data-store attachment. It is a staging preview only; no apex/DNS or production service was moved.
- The original primary-account preview at `https://cedwyn-cyberspace-preview.righteous.workers.dev/` was deleted on 2 January 2027 after the secondary endpoint passed the external checks. The primary Worker inventory fell from 100 to 99; the secondary account now carries this isolated preview. The old URL below is historical and is no longer active. Use the `cedwyn-labs` URL above for review.
Original PR #9 preview on the primary account (1 Jan 2027; retired 2 Jan 2027):
https://cedwyn-cyberspace-preview.righteous.workers.dev/ is served by
the separate preview Worker `cedwyn-cyberspace-preview` (direct upload,
pinned to head `5be245c`), with no Pages project and no production
route. External browser check passed for footer `v1.1.0 · Updated 28
Dec 2026`, five records, quiz, Farm Attack and absolute apex asset
URLs. The "Fallback copy" banner shows only on `.github.io` hosts.
Rollback: delete the preview Worker. See `agent.md` section 6.

Owner feedback revision (1 Jan 2027): the top hero/strip and boxed cabinet
framing are removed; each game fills the viewport below the shared
bucklerfamily header. The carousel, control deck, touch pad and app
menu/FX bar are hidden by default, appear on touch or mouse move,
auto-hide after 4 seconds idle, and reappear on the next touch.
Selecting a game closes the carousel; a GAMES button reopens it (also
during play). The preview Worker `cedwyn-cyberspace-preview` was
redeployed (deployment `c651f4be6941426bbe9fb993d0fe24e6`, pinned to code
commit `376d228`). External check passed on desktop 1366x900 and touch
mobile 390x844: full-window game, no horizontal overflow, shared
header/footer/theme present, 4-second auto-hide timing, quiz and Farm
Attack work. See `agent.md` section 6.

Owner correction (1 Jan 2027, 20:03 GMT): the game selector is a minimal
strip at the top of the stage, and PRESS START sits in a clear band
between that strip and the lower controls (control deck, plus touch pad
on touch), so the start button is never covered and a game can be
started. The preview Worker `cedwyn-cyberspace-preview` was redeployed
(deployment `3fc5ac0e94f746fa90ce49eb72ebb38e`, pinned to code commit
`b14a866`). External check passed on desktop 1366x900 and touch mobile
390x844 and 375x667: shared header/footer/theme present, start button
clear, a real click or tap starts the game, and controls still auto-hide
after 4 seconds idle and reappear on the next touch. Rollback: delete
the preview Worker. See `agent.md` section 6.

Owner correction (1 Jan 2027, 21:06 GMT): no playable object may sit behind
the controls, and no scroll is needed to reach the ship. The selector,
touch pad and control deck now take their own space in the page flow, and
the game box is a clear window between them with the HUD in its own row;
the canvas is sized to that window, so the ship, targets, hazards, exit,
start button and quiz panel can never be behind a control. Page scroll is
locked while a game runs, and the old `scrollIntoView` calls were removed.
On screens up to 570 px the LOAD row is hidden and the selector is one
compact row. Preview Worker `cedwyn-cyberspace-preview` was redeployed
(deployment `7e36cb35cfce42d69603e31e7bbef28c`, pinned to code commit
`8a54ef9`). External check passed on desktop 1366x900 and touch mobile
390x844 and 375x667 for all five games: nothing hidden behind controls,
no page scroll, real start and play on each game, shared
header/footer/theme present. Rollback: delete the preview Worker. See
`agent.md` section 6.
