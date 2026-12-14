# AGENTS.md

This file provides guidance to coding agents working with code in this repository.

`AGENTS.md` is the canonical instruction file. Edit it directly; keep `CLAUDE.md` as an import-only pointer.

## Commit Conventions

This repo does not use a floating host-specific commit convention. Changes to AGENTS.md, `.claude/*` and `.nightshift/*` files are committed as regular Conventional Commits, and may share a commit with related changes when they belong to the same logical change.

## Repository Overview

This is a collection of userscripts (Greasemonkey/Tampermonkey scripts) that enhance various websites. Each script is a standalone JavaScript file with userscript metadata headers.

## Common Development Tasks

### Creating a New Userscript

When creating a new userscript, follow this template structure:

```javascript
// ==UserScript==
// @name         Script Name
// @namespace    fork-scripts
// @version      0.1
// @description  try to take over the world!
// @author       Andreas Stenlund
// @match        https://example.com/*
// @downloadURL  https://github.com/astenlund/UserScripts/raw/master/filename.user.js
// @updateURL    https://github.com/astenlund/UserScripts/raw/master/filename.user.js
// @grant        none
// @run-at       document-end
// ==/UserScript==

(function() {
    'use strict';

    // Your code here
})();
```

### Script Categories and Patterns

**Search Focuser Scripts** (search_focuser_*.user.js):
- Automatically focus search boxes and handle ESC key
- Use the established pattern with `focusSearch()` and `focusKey()` functions

**Keyboard Navigation Scripts**:
- Add keyboard shortcuts to websites
- Use modern ES6+ syntax with arrow functions
- Wrap in IIFE pattern

**Integration Scripts**:
- Add cross-site functionality (e.g., adding links between services)
- May assume jQuery is available on target sites

## Code Architecture

### No Build Process
- Scripts are edited directly and committed as-is
- No compilation, bundling, or transpilation needed
- No runtime npm dependencies or root package.json; test-only dependencies and commands live under `tests/`

### Script Distribution
- Scripts are distributed via GitHub raw URLs
- Users install by clicking the raw file link in their userscript manager
- The `@downloadURL` metadata enables auto-updates

### Browser tooling for userscript work

- For live userscript investigation and testing, prefer the host's connection to the user's signed-in Chrome (Codex in Chrome or Claude in Chrome). The installed userscript, other extensions, saved settings, and authenticated site state are part of the reproduction environment.
- Discover the connected Chrome browser and relevant tabs first. Tool names differ between hosts; select the capability that controls the user's existing Chrome session rather than assuming a particular tool name.
- A separate Playwright browser or in-app browser may lack the user's login and installed userscripts, so it is not an equivalent reproduction environment. If connected Chrome is unavailable or cannot expose the evidence needed, report the limitation and distinguish fallback observations from behavior verified in the user's browser.

### Code Patterns
- Each script is completely self-contained
- No shared utilities or common code between scripts
- Mix of old-style JavaScript and ES6+ depending on script age
- Most scripts use vanilla JavaScript, some assume jQuery on target site
- Scripts that observe `document.body` with `childList: true, subtree: true` and mutate the DOM from the callback must make those writes idempotent: compare current state to target and return early. A childList observer fires on any node add or remove, including an `innerHTML` write that reproduces byte-identical markup, so an unconditional write retriggers the callback that made it and loops every frame. Attribute-only writes (class toggles, inline styles) do not fire it.

## trakt_improved.user.js

One shared body observer requeues every feature's scan callback per animation frame, so the idempotence rule above applies to every scan callback in this file.

### e2e testing

- The installed Tampermonkey copy keeps running in the tab you inject into: both instances share the localStorage caches (version stamps make them ping-pong as each instance refreshes), both fetch hooks see the same writes, and either can toggle fade classes. Disable the installed script for the run if possible; when it is not (extension pages are unreachable from browser tooling), inject a namespaced build instead: rename the feature's localStorage keys, CSS class/style-id string constants, and DOM marker attributes (e.g. `-e2e` key suffixes, `tff2-*` class and style id, `data-qlt2-*` attrs) so the two instances cannot fight over classes or ping-pong cache versions (the rename must cover every key carrying a version stamp: two builds whose `CACHE_VERSION` values differ under one storage key re-normalize each other's cache to null on every load). Marker attributes are the third rename axis and missing it is not cosmetic: the menu-row template filter selects `li`s lacking *its own* entry attribute, so a renamed instance treats the other instance's injected row as a valid template and clones it, and the clone inherits the other's marker; probes that identify an instance's rows must require its own attribute AND the absence of the other's. The installed copy then doubles as a live regression oracle on surfaces where both are active. As a last resort, verify server-side effects via the API rather than UI state.
- Synthetic `anchor.click()` on an in-DOM `a[href]` performs SPA navigation without a page reload (the app intercepts link clicks), so an injected instance survives route changes; a temporary appended anchor works for routes with no on-page link.
- Page CSP blocks fetches to localhost. Inject code through the browser tooling instead of loading it over HTTP.
- app.trakt.tv card grids are virtualized: cards hydrate only near the viewport and only after real scroll events. Synthetic (untrusted) clicks do not open or close the app's menus; the summary-actions underlay is the one dismissal surface that accepts them. Menus also do not survive tool-call boundaries: the popup and summary-actions menus dismiss when a browser-tooling eval or screenshot runs between trusted clicks (focus/visibility loss from the tooling call), so a screenshot-probe-click sequence spread across separate tool calls cannot hold a menu open. Menus DO survive within a single browser_batch call (verified for the summary actions menu, including open-menu-then-click-row chains and interleaved evals/screenshots), so chain every trusted click a menu interaction needs into one batch, with coordinates taken from a screenshot in an earlier call; outside a batch, verify write paths flow-level instead, driving the feature's entry function through the window handle described below, and reserve real-click probes for what only the UI can prove (row placement, icon state, native styling).
- Since the popup scroll shield shipped (Trakt Improved 1.24), wheel and scroll events are swallowed at window capture while a popup menu is rendered and at least partially in the viewport, so scroll-driven card hydration pauses during that window; close any open popup before e2e steps that rely on real scrolls to hydrate. Related trap for geometry probes: the popup container (`.trakt-popup-menu-container`) is a zero-height positioning anchor on list-page surfaces and during the card popup's open animation; the inner `ul` carries the menu's real geometry, so measure the `ul`, never the container.
- Injected e2e builds live in `.tmp/` as a trimmed bundle: shared plumbing plus only the feature IIFEs under test, with non-behavioral text removed until the whole script fits a single browser-tooling eval call. Page-context probes cannot reach closure state, so the build must also publish the surface under test on a window handle (e.g. `pageWindow.__tff2 = quickLists`). The `.user.js` sources are LF in the index as of 2026-11-08, but no `.gitattributes` pins that, so another checkout can hold CRLF and a Node build script that matches multi-line anchors against them must strip `\r` from a copy used for matching only: single-line substring matches succeed despite the `\r`, so the failure appears solely on multi-line anchors and reads as "anchor not found", masquerading as wrong anchor text. Never write the stripped copy back; that rewrites every line ending in the file.
- The in-app browser network tracker sees at most the OPTIONS preflights of the app's cross-origin apiz calls and misses most GETs and POSTs entirely (observed 2026-08-03: a completed authenticated GET logged only as its preflight, a userscript write POST not at all), so an absent request in read_network_requests is never evidence the request was not sent. Verify server-side effects with an authenticated API read instead.
- Paginated API reads are cached per page server-side: a write refreshes only page 1, and later pages serve the pre-write copy for about 5.5 minutes whatever `marker`, `limit` or `extended` params the read carries (measured on list items 2026-10-10; assume the same for the watchlist and watched collections, untested past their page 1). Verify a write with a page-1 read that must hold the entry (`sort_by=added&sort_how=desc` for an add) or with the lists index's `item_count`/`updated_at`, never with a later page or a full walk. A read shape first requested after the write is fresh only because its cache is cold, so its freshness proves nothing; poll the shape before the write to warm it.
- App-side caching (verified 2026-08-03 while closing the quick-toggle bug): the app's apiz GETs carry a per-page-load `marker=` cache-busting token; the `trakt-marker:invalidate:*` localStorage keys feed that token only at page load, and the app registers no storage listener, so neither bumping a marker key nor dispatching a synthetic StorageEvent invalidates an already-open tab. Panels like Manage lists render from a client-side query cache and fire no request on reopen; they refetch only when the app's own mutation-driven invalidation runs (any native list-affecting action) or on a full reload -- there is no time-based self-convergence (a once-observed ~30s flip was a confounded one-off, falsified 2026-08-04 under 1.29). Userscript writes are therefore invisible to the app's own UI until the user's next native action or reload; verify script writes via the script's surfaces or API reads, never via the app's cached panels.
- Since fresh membership sweeps shipped (Trakt Improved 1.29), every membership sweep GET carries a `marker=` nonce (URL-matching probes must expect it); since 1.50 the list-items and watchlist sweep GETs also carry `sort_by=added` with `sort_how=asc`, plus one `sort_how=desc` page-1 read per multi-page collection. A foreign `trakt-marker:invalidate:*` bump produces TWO sweeps on a tab actively running scans (the immediate scan-driven one plus the 2s-settled storage-triggered one) but exactly ONE on an idle tab; sweep-counting probes must expect this asymmetry.
- An injected page-context build reaches only hosts on the app's CSP connect-src whitelist and has no GM APIs, so its stub seams must cover EVERY remote transport in the driven path (upstream id-resolution fetches included, not just the feature's own new fetch); a single unstubbed hop fails the whole chain before the surface under test runs. Exclude the scan bootstrap from injected builds (an injection-time scan fires before stubs are assigned and sends real traffic); publish the scan-trigger function (`queueScan` in this file) on the window handle alongside the surface under test, so scans can be driven explicitly instead.
- A fully hidden browser window (minimized or behind a locked screen; `document.visibilityState === 'hidden'`) goes beyond timer clamping: trusted computer-tool clicks stop opening the app's menus at all, so any e2e leg that needs a real menu or drawer interaction is blocked until the window is visible again. In-eval sleep-based poll loops also inflate under the clamp and can push the eval past the 45s CDP timeout. Check visibilityState first; when hidden, fall back to flow-level verification through the window handle against a synthetic fixture (real markup shapes, real writes through the feature's entry function, single-shot evals with cross-tool-call gaps standing in for waits), and reserve the real-surface legs for a visible window.
- A tab that loses visibility (any tooling call that focuses elsewhere) has its timers clamped, first to roughly one per second and later to one per minute, so an in-page observation log built by a timer under-samples or stops while the feature's own timers still fire, just late. Never infer "the timer never ran" from a gap in such a log; poll the state directly inside each eval call instead.
- Since the manage-lists row takeover shipped (Trakt Improved 1.35), the installed script owns the Anticipated/Uninterested rows of the Manage lists drawer: it suppresses the full event sequence on owned rows, corrects their membership display per scan (since 1.51, for Trakt's checkbox rows: label, `aria-pressed`, box fill, and the checkmark, hiding the app's own for non-members and drawing a script-owned one marked `data-mlrt-check` for members the app shows unchecked), and stamps `data-mlrt-item` markers, so drawer e2e against a 1.35+ install must rename the `mlrt` marker axis (alongside keys and classes) or the two instances contest row attributes. The rename does not isolate the 1.51+ checkmark: each instance takes any checkmark path lacking its own check attribute for the app's, so it reads the other instance's glyph as app belief, which confounds the glyph and unwind paths. Those legs need the installed copy disabled: while its own list target resolves it keeps owning the row, so it repaints over an injected build's unwind handback and sends a real write on a click that leg expects to be native. When the installed copy cannot be disabled, cover those legs with the fixture tests in `tests/trakt-quick-list-toggles.test.cjs` and record their live verification as pending. Whenever the two instances' engines disagree, they contest label and fill regardless of the rename. Live re-probe 2026-08-07 also falsified two 2026-08-05 records for the current app version: the drawer UNMOUNTS on dismissal (no parked node; each open creates fresh rows), and the menus' "Manage lists" rows no longer open the drawer on synthetic click sequences (trusted clicks required); the row's text is the exact string "Manage lists" plus a trailing U+2026 ellipsis on both menu surfaces.
- The same clamping starves timer-driven scan scheduling in an injected build: a band suite that awaits queueScan's rAF/setTimeout path can exceed the tooling's 45s eval timeout, and the timed-out eval keeps executing as a zombie continuation that resumes on clamped timers and mutates shared state minutes later. Publish the scan-callbacks list (or a synchronous scan driver) on the window handle and drive scans synchronously, draining async completions with microtask chains only (a chained microtask loop also starves macrotasks, which keeps zombies from interleaving mid-eval); before re-running after a timeout, poison the zombie's captured helper methods so its next call throws. A band whose seeded state triggers a fire-and-forget resolution (e.g. an expired entry calling resolveIds) leaks that completion into the next band's microtask drains; isolate such bands or re-run the contaminated one.

## Backlogs and indexes

Four repo-local indexes live under `.nightshift/`. Agents consult them on demand when relevant; any task the user raises may already be queued, designed, diagnosed, or covered by an existing pattern:

- `.nightshift/QUICK_WINS.md`: refactors ready to land when time allows. Shipped entries are appended to `.nightshift/QUICK_WINS_HISTORY.md` (described below).
- `.nightshift/FEATURES.md`: product-level feature ideas, with one file per feature under `.nightshift/features/`. Shipped entries are appended to `.nightshift/FEATURES_HISTORY.md` (described below). When sibling feature files start duplicating shared concerns (machinery, patterns, conventions), promote an umbrella file that hosts the shared content and trim the siblings to deltas; cross-references through an umbrella scale better than pairwise cross-references.
- `.nightshift/BUGS.md`: known bugs awaiting fix, with one file per bug under `.nightshift/bugs/` when more than a few lines of description is needed. Fixed entries are appended to `.nightshift/BUGS_HISTORY.md` (described below).
- `.nightshift/PATTERNS.md`: cross-cutting design patterns that span multiple features, with one file per pattern under `.nightshift/patterns/`. Complementary to the umbrella-promotion heuristic above: umbrellas cluster children of one family; patterns cluster concerns that span families. A pattern graduates here when the same structure would otherwise be re-described in two or more feature files.

Five further locations complement the indexes; consult them when relevant work is in flight:

- `.claude/plans/<date>-<slug>.md`: implementation plans produced by the writing-plans workflow. **Ephemeral**: a plan exists while the implementation is in flight and is deleted once the work lands. The code, tests, and commits are the durable record. Plans are purely mechanical step-by-step instructions for the agent doing the work. There is no "implemented plans" archive.
- `.nightshift/specs/`: standalone design specs, such as the signed-off quick-list toggles design. New brainstorming output still goes in feature files, as described below.
- `.nightshift/QUICK_WINS_HISTORY.md`: archive of shipped quick wins, split out from `QUICK_WINS.md` so the active backlog stays scannable. Append entries here as soon as the quick win lands; the file itself is consulted only when something pulls it in (a pattern-doc cross-reference, an archaeological lookup, a negative-knowledge sweep). Negative-knowledge entries (approaches attempted and reverted) are first-class promotion candidates into the relevant `.nightshift/patterns/<slug>.md` Cautionary tales sections.
- `.nightshift/FEATURES_HISTORY.md`: archive of shipped features and shipped slices, split out from `FEATURES.md` so the active backlog stays scannable. Append entries here as soon as a feature or slice lands.
- `.nightshift/BUGS_HISTORY.md`: archive of fixed bugs, split out from `BUGS.md`. Append entries here as soon as a bug is fixed.

**Walk-and-remove convention.** When a feature, slice, quick win, or bug-fix ships, the same change set that appends its entry to the relevant history archive ALSO walks every other `**Requires:**` line in `FEATURES.md` / `BUGS.md` and drops references to the just-shipped item; if the dropped reference was the only one on the line, the line becomes `**Requires:** none.`. Active `Requires:` lines therefore describe what is *currently* blocking, and `/nightshift:ready` never has to consult the history archives to resolve dependencies; the dependency graph settles as work ships.

Brainstorming output lives in feature files (or in patterns when cross-cutting / in bugs when diagnostic) rather than as separate dated specs. Pre-feature exploratory brainstorms land as draft features with `status: exploring` frontmatter and an entry in `FEATURES.md`'s `## Exploring` section; `/nightshift:ready` lists them separately, never in the readiness set. Graduate a draft only after the user agrees. Follow the graduation procedure in `FEATURES.md`, including the dependency rules for drafts that become quick wins.

The `/nightshift:ready` command parses each entry's `**Requires:**` line in `FEATURES.md` and `BUGS.md` and reports the unblocked work set. Run it when picking what to work on next.
