# Changelog

Notable changes to the Digital Estate arcade (`cedwyn-cyberspace`).
Versions use semantic versioning. Dates are UTC.

## [Unreleased]

### Changed

- PR #9 preview now has a verified secondary-account endpoint at
  https://cedwyn-cyberspace-preview.cedwyn-labs.workers.dev/. It serves
  the same snapshot pinned to `8a54ef9`; external browser check returned
  HTTP 200, the correct page title and `x-cedwyn-preview: PR9 8a54ef9`.
  `/data/slice.json` returns five records and `missing=[]`. This is an
  isolated preview only; the primary apex, DNS and production routes
  are unchanged. The original primary-account preview was deleted after the replacement
  passed external verification; the primary Worker list fell from 100 to
  99, and the secondary account now holds the isolated preview.


### Added

- `agent.md`: release operating procedure, rollback plan, `gh-pages`
  sync plan, mirror asset-fix scope and WebMCP/locked-partition status.
- `CHANGELOG.md` is now maintained with `README.md` and `agent.md` in
  the same change PR.
- `agent.md` records the channel rule: watch MCP
  (`watch.bucklerfamily.estate/mcp`) is the primary pair-by-pair channel
  with Muse Cyberspace, seat `Freebuff-cyberspace`; GitHub comments and
  hive are the fallback, and `WATCH_SEAT_TOKEN` stays private.
- `agent.md` records that Freebuff-cyberspace owns the `gh-pages` sync
  after merge and owner approval, and opens the post-merge v1.1.1
  re-release PR.

### Fixed

- Mirror asset paths in `index.html`: favicon, touch icon, web
  manifest, Barlow and Press Start 2P font preload/`@font-face` URLs
  and `ghf-theme.css` now use absolute
  `https://bucklerfamily.estate/...` addresses, so they no longer 404
  on the `gh-pages` mirror while the apex is reachable. Shared scripts
  injected by the apex `ghf-boot.js` are out of scope and still 404 on
  the mirror.

### Fixed

- Playable objects hidden behind the controls; no vehicle scroll (owner
  correction, 1 Jan 2027, 21:06 GMT): the selector, touch pad and control
  deck now take their own space in the page flow, and the game box is a
  clear window between them with the HUD in its own row. The canvas is
  sized to that window, so the ship, targets, hazards, exit, start button
  and quiz panel are never behind a control. Page scroll is locked while
  a game runs and the old `scrollIntoView` calls are removed; on screens
  up to 570 px the LOAD row is hidden and the selector is one compact row.
  Verified externally on desktop 1366x900 and touch 390x844 and 375x667:
  all five games start and play, no page scroll, no overlap between the
  game box and the selector, pad or deck. Preview Worker
  `cedwyn-cyberspace-preview` redeployed (deployment
  `7e36cb35cfce42d69603e31e7bbef28c`, pinned to code commit `8a54ef9`).
  Rollback: delete the preview Worker.
- Game start button blocked or covered by controls (owner correction, 1 Jan
  2027, 20:03 GMT): the selector is now a minimal strip at the top of the
  stage, and the start overlay keeps PRESS START in a clear band between
  that strip and the lower controls (control deck, and touch pad on
  touch). Touch pad rows are 40 px and the deck compacts on narrow
  screens. Verified externally on desktop 1366x900 and touch mobile
  390x844 and 375x667: the start button is clear and a real click or tap
  starts the game. Preview Worker `cedwyn-cyberspace-preview` redeployed
  (deployment `3fc5ac0e94f746fa90ce49eb72ebb38e`, pinned to code commit
  `b14a866`). Rollback: delete the preview Worker.

### Changed

- `README.md`, `FLYWHEEL.md` and the `mirror.yml` comments record the
  live `gh-pages` mirror, the asset fix scope and the source-guard role
  of the workflow.
- Read-only apex and mobile checks (1 Jan 2027): apex renders and plays
  with no overflow, but the live apex is served from the
  `bucklerfamily-estate` copy, not this split repo, so the PR #9 asset
  fix does not reach it. See `agent.md` section 7.
- Original primary-account Cloudflare preview for PR #9 (1 Jan 2027; retired 2 Jan 2027): the Pages path stayed blocked (no
  project exists for `cedwyn-cyberspace`; account at its 100-project
  limit, error 8000027). The approved path is a separate preview Worker,
  `cedwyn-cyberspace-preview`, with direct upload pinned to PR #9 head
  `5be245c`, at https://cedwyn-cyberspace-preview.righteous.workers.dev/.
  No Pages project and no production route. External browser check
  passed: footer `v1.1.0 · Updated 28 Dec 2026`, five records, quiz,
  Farm Attack and absolute apex asset URLs. The "Fallback copy" banner
  shows only on `.github.io` hosts. Rollback: delete the preview Worker.
  No merge, deploy or `gh-pages` sync.
- Owner feedback revision (1 Jan 2027): the top hero block and
  at-a-glance strip are removed, and the marquee, machine top/bottom,
  bezel and boxed cabinet margins are hidden so the game canvas and
  quiz fill the viewport below the shared bucklerfamily header. The
  canvas backing size adapts to the stage.
- The carousel, control deck, touch pad and app menu/FX bar now start
  hidden. They appear on touch or mouse move, auto-hide 4 seconds after
  the last interaction or selection, and reappear on the next touch.
  Choosing a game closes the carousel; a new GAMES button reopens it,
  including during play.
- Preview Worker `cedwyn-cyberspace-preview` redeployed for the revision
  (deployment `c651f4be6941426bbe9fb993d0fe24e6`, pinned to code commit
  `376d228`). External check passed on desktop 1366x900 and touch
  mobile 390x844: full-window game, no horizontal overflow, shared
  header/footer/theme present, 4-second auto-hide timing, quiz and Farm
  Attack work.

## [1.1.0] - 2026-12-28

### Added

- Daily Personality Quiz: six questions a day, archive and retakes kept
  on the device, and the next quiz unlocks the morning after the last
  one is finished (added 2026-12-27).
- Horizontal game carousel in the game selector.
- Deep links for every game: `?game=farm-attack`, `?game=hold-house`,
  `?game=registry-rush`, `?game=courtroom-87`, `?game=daily-quiz`.
- At-a-glance strip: games to play, new quiz each morning, cabinets
  with a saved best score, real records behind the games.
- Best score saved per cabinet on the visitor's device
  (`cedwyn-arcade-best-v1`).
- No-JavaScript games list and touch-first controls text.

### Changed

- Digital Estate naming reconciled across the page.
- Footer shows the version and update date: `v1.1.0 · Updated 28 Dec
  2026`.
- Fallback mirror page shows its "Fallback copy" banner and points
  root-relative links at the main site.

[1.1.0]: https://github.com/unclehowell/cedwyn-cyberspace/commit/1f42656e93cedbb58e093cc1664d4201b6257c36
