# Bugs

Known bugs awaiting attention. Short entries live here; bugs that need more than a few lines of description graduate to a dedicated file under `.nightshift/bugs/<slug>.md`; keep the entry here consistent with that file.

This file is **one of four repo-local indexes** agents consult on demand when relevant (alongside `QUICK_WINS.md`, `FEATURES.md`, `PATTERNS.md`). When a bug is fixed or retired, append its entry to [`BUGS_HISTORY.md`](BUGS_HISTORY.md); do not keep a `## Fixed` section inline.

Readiness and graduation are not approval. Agree meaningful commitments through an investigated understanding readback or concise spec; preserve valid agreement through compatible corrections and compaction.

Backlog prose is one paragraph or one bullet per physical line, never hard-wrapped at a column: a search hit then shows the whole entry, the parsers anchor on whole lines, and an edit shows as one changed line instead of a reflowed block. `/nightshift:ready` reports a hard-wrapped file as a notice so it can receive a scoped repair before handover, such as the targeted unwrap `/nightshift:init-backlog` describes, run on request against the files ready names; inspect the repair's diff and run `/nightshift:ready` again afterwards, since a join can change a hyphenated word or a path without a notice.

**Before adding an entry, look for a feature to fold it into.** If an active feature in `FEATURES.md` would remove or rewrite the lines the fix touches, so that the fix would not survive the feature in its current form, add the fix as one line under that feature record's `## Carried fixes` heading, beginning with the name of the slice whose work removes those lines when the feature is sliced, giving the observed failure, its location, what the replacement must do and a link to the evidence, and create no entry here. When the feature would remove only part of what the fix changes, and that part fails and can be verified on its own, carry that part the same way and add an entry here for the rest that names the part carried and links the feature's `## Carried fixes` heading, while the carried line links its evidence rather than that entry, so either can ship first; a fix whose parts cannot be separated stays whole. A feature that merely touches the same module does not qualify, and neither does an Exploring draft, which has not settled what it replaces. A repeat adds a date to that line, never a paragraph. A tenuous match, or a feature invented so there is somewhere to fold into, means an entry here as before. A defect that blocks runs now gets the smallest stopgap, noted on its carried line, without an entry of its own. `FEATURES.md` describes how carried fixes ship and what happens to them when a feature is retired.

## Requires lines

**Every open bug entry carries a `**Requires:**` line** declaring what must be in place before the fix can land. Dependencies are declared here, never in the breakout file. Comma-separated on one physical line, same shape as `FEATURES.md` (the parser joins a wrapped line, but the line discipline above forbids wrapping):

- A markdown link to a feature, quick win, or bug. The reference is a current blocker; under the walk-and-remove convention below, a satisfied dependency is edited out of the line at the moment it ships or is fixed.
- The literal word `none.` if the fix is unblocked. An empty label is a structural error; `none.` is the only empty form.

Bare text in `**Requires:**` is a structural error. An external primitive (driver release, vendor support, user decision) goes on a separate, optional `**External:**` line directly below it, same grammar; `none.`, an empty label, or a link in it is a structural error. Every structural error names its remedy.

A missing `Requires:` line is a structural error. `/nightshift:ready` parses these lines. History entries carry neither line.

**After adding a new entry (or a bug breakout file), run `/nightshift:ready`** from the repo root to confirm the new entry parses and its `**Requires:**` line resolves against the real grammar in Nightshift's bundled `skills/ready/ready.js`. A malformed line (wrapped without the parser's join rule, a misplaced `none.`, a broken or ambiguous link target, or a missing line entirely) otherwise sits in the backlog until the next readiness pass surfaces it.

**When a bug is fixed or retired**, move its entry to [`BUGS_HISTORY.md`](BUGS_HISTORY.md) with a brief note on the fix and the commit it landed in, or the reason for retirement, never recording a retired bug as fixed; drop its `Requires:` and `External:` lines in the move. If the bug had its own file, keep the file in place as a historical record of the diagnosis.

**Then walk every other `**Requires:**` line in `FEATURES.md` and `BUGS.md`** and remove references to the just-fixed bug: if it was the only item on the line, set the line to `**Requires:** none.`. Mirror of the `FEATURES.md` walk-and-remove convention; `/nightshift:ready` never has to consult `BUGS_HISTORY.md` to resolve dependencies. A retired bug satisfies nothing: re-decide each reference to it as `FEATURES.md` describes for a retired feature. Run `/nightshift:ready` after the move to confirm the walk left no stale reference.

## Open

### Summary-page quick-list rows stay greyed out until Manage lists opens

On a single movie or show details page, the script-owned `data-qlt-entry` rows for Anticipated and Uninterested remain visually greyed out until the Manage lists panel has been opened once. It is not yet known whether this reproduces on every cold details-page load or only under some timing conditions. Identify the disabled-state carrier and determine whether opening the panel initializes membership or rendering state that subsequently heals the summary-menu rows.

Lead, observed 2026-10-17 and unverified as the cause: summary-menu rows carry a `disabled` attribute (`disabled="false"` on Manage lists, Set as cover image and Drop show; absent on Share, History and Report), and `buildEntries` clones the first native row as the template for the injected rows, so each injected row inherits whatever `disabled` value that row held at clone time. The clones carry no Svelte bindings, so the app never updates them; if it renders the template disabled while loading, entries cloned then would stay greyed. Precedent from the other menu surface: the season list management entry, which clones the card popup menu's Report row, already strips both `disabled` and `aria-disabled` from its clone (added in 312c214), so `aria-disabled` is a second candidate carrier (the summary menu's own Report row carries no `disabled`). Unprobed: the template's values at clone time on a cold load, which attribute (if either) greys a row, and why opening Manage lists would heal it (the lead alone does not explain the healing).

**Requires:** none.

### RT score hydration uses the fresh icon for rotten scores

Reported on Ice Cream Man (2026). Trakt Improved renders a tomato icon beside the 27% Rotten Tomatoes critic score, while the Rotten Tomatoes page classifies the score as Rotten and renders the green splat icon. Render the Rotten icon when the hydrated critic score is classified as Rotten; the observed mismatch is on the summary rating tile.

**Requires:** none.

### RT score hydration can break Trakt's Svelte page hydration

Reported on `https://app.trakt.tv/movies/super-troopers-3-2026` while the Rotten Tomatoes rating tiles were being hydrated. Trakt logs `Failed to hydrate: TypeError: e.removeAttribute is not a function` from `+layout.svelte:96`. Investigate whether `trakt_improved.user.js` mutates an app-owned rating node before Svelte finishes hydrating it; the cause is not yet confirmed. Refreshing the page cleared the failure, which makes an initialization-order timing issue highly likely and strengthens the early DOM mutation hypothesis.

**Requires:** none.

### Truncate fails with an item count mismatch for minutes after adds

Truncate walks Uninterested in the list's own order, but Trakt refreshes only page 1 of a cached paginated read on a write. When an earlier read of the same shape (Truncate's plain walk, such as a previous run) cached the list's later pages before an add, the walk misses the new entries for up to about 5.5 minutes and the completeness guard fails closed with "Item count mismatch" (nothing is removed); a page that was not cached reads fresh, so reproducing this needs a walk of the later pages before the add. Sketch: select from the added-order read the membership sweep uses since Trakt Improved 1.50 (oldest-added walk plus the fresh newest-added page 1), keeping the fail-closed guard. Diagnosis: [quick-list adds lose fade](bugs/quick-list-adds-lose-fade.md).

**Requires:** none.

### Quick-list removes past page 1 re-fade for minutes after the write

A quick-list remove of an entry that sits past page 1 of the membership sweep's oldest-added walk (for example undoing a recent add to Uninterested, which holds about 546 entries) unfades at once, then re-fades when the 30-second confirmed-write ledger expires, because Trakt's later-page cache keeps listing the entry for about 5.5 minutes after the write. The sweep that re-fades it stamps the membership cache fresh, so the fade stays until the first sweep after the server copy expires: without another write or invalidation-marker bump, that is the 15-minute membership TTL. Native removes past page 1 read stale the same way. Candidate fix: keep the ledger's protection for a remove while the only contradicting evidence comes from pages past page 1. Diagnosis: [quick-list adds lose fade](bugs/quick-list-adds-lose-fade.md).

**Requires:** none.

## History

Fixed bugs are archived in [`BUGS_HISTORY.md`](BUGS_HISTORY.md), loaded on demand so the active list above stays scannable. When a bug is fixed or retired, append its entry there rather than to this file, AND walk every other `**Requires:**` line in `FEATURES.md` / `BUGS.md`: remove a fixed bug's now-satisfied reference (if it was the only one, set the line to `**Requires:** none.`) and re-decide each reference to a retired one as `## Requires lines` describes. The active `Requires:` lines describe what is *currently* blocking, so `/nightshift:ready` never has to consult the history file; the dependency graph settles as bugs are fixed.
