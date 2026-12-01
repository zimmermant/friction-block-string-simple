# Lab notebook — Block pulled by a string (simplified)

## 2026-12-01 — Follow-up changes from Todd, final audit

**Changes (Todd).**
- Auto-reset at every end-point: a force change while the object holds at a wall/stop no longer cancels the reset; after 1.5 s it goes back to its start and is re-checked with the force as it is now (`motionCancelHold` removed; test `endpoint-always-resets`).
- Reset keeps returning the force to the link's value (Todd: "Keep the link's value"); without a link that is the default.

**Checks.** `npm test` green; browser harness clean at 1280×720 and 800×750. Final strict mutation audit: 189/189 caught, 196/196 tests reached.

**Open.** Not yet republished: the public copy still has the first publish (Todd decides). Not tried: Firefox, Safari, a real Canvas iframe.

## 2026-12-01 — Published to GitHub Pages

**Summary.** On Todd's "Publish all four variants": first publish to the public repo `zimmermant/friction-block-string-simple` (public commit f9e9c09), Pages from `main` `/`. Live: https://zimmermant.github.io/friction-block-string-simple/dist/friction_block_string_simple.html (the root `index.html` redirects there).

**How (kit `publishing.md`, first publish).** README live address committed here first (LICENSE and the redirect came with the copy). `git archive HEAD | tar --exclude=docs` into a scratch export; its tests pass; the rebuilt page is byte-identical to `dist/`; scan for local paths, keys and private files: nothing. `gh repo create --public --push`; Pages enabled with `gh api`.

**Checks.** The live page equalled the local build after 2 poll(s) (HTTP 200; redirect 200). Browser harness run from the live site at 1280×720 and 800×750: sweep 12 states, 0 violations; sensitivity flagged; budget ok; 3 query probes, 0 violations.

**Open.** The final strict mutation audit was still running when this was published; its result goes in the next entry (and reaches the public copy with the next update). Not tried: Firefox, Safari, a real Canvas iframe.

## 2026-12-01 — Built, verified, reviewed

**Summary.** Built natively from the plan's task for this variant. Tests: # pass 184, # fail 0, # skipped 13. Browser harness (`tools/browser-harness.js`, fixed-size iframes because the Browser pane was hidden) at 1280×720 and 800×750: sweep 0 violations, sensitivity flagged, budget ok, query probes 0 violations; re-run after the final-review fixes, still clean. Screenshots checked: rest, sliding, at the wall/stop with the hand.

**Decisions (rulings, cost if wrong in the plan ledger).**
- μ fixed at 0.40 (μₖ = 0.30); the force is the only input; the calculation panel and panel.js are gone; `forceText` moved to controls.js. A small "μ = 0.40 (fixed)" line heads the controls (spec silent: students lose the μ readout with the slider).
- Replay (Todd: "Replay, keep T"): arrival at a wall/stop starts `hold: 0`; after `HOLD_S = 1.5` s `motionStep` returns `motionCheck(s, MOTION_START)`, so the slide repeats with the force unchanged. Slider input calls `motionCancelHold` (the object stays); Reset sets `MOTION_START` first, so no replay fires. The status is `aria-busy` while sliding or holding (a replay can loop forever).
- Old links: `parsePresets` collects `mu`/`theta` keys into `fixed`; `describePresets` appends "Fixed here: … (the link's value is not used)". The note survives the pin (`presetsPinned` copies `fixed`).
- Hand: a Codex image (`assets/hand_*.webp`, source in `assets/source/`), class `vb` (decoration), clipped to the scene; it does not grow with the force.
- Harness: `calcId` points at #controls (no calculation); `drive()` settles each state (`__friction.settle()`), so walls/stops are measured with the replay pending.
- Mutation rows: the kit's multi-field store rows (and the allow-list row where the allow-list is empty) are equivalent mutations with one input, and were dropped.
- Wall C moved from x 372 to 280 and became a 10-unit curb (the original wall was 28): the hand follows the string's end (`hx = right + 80`), so at the wall the fist must still fit the 420-unit scene, and its rope tail (17 units below the string) must clear the curb. The C label moved below the floor line (the floor reclassed bg). Block travel on screen: 100 units (was 192).
- Harness floors: graphics 6 (the floor and the handle left the count).

**Problems and fixes.** Inherited tests that read the calculation or varied μ/θ were rewritten for the fixed values; the units lint floors recalibrated (no calculation source). A first strict mutation audit of the block variant missed 7 rows: 5 equivalent with one input (dropped), 2 real gaps closed with tests (`hand-follows-string`, `fixed-note-survives-pin`); 4 unreached tests got rows. The final review (fresh Opus reviewer, all four variants): no critical issues; fixed the incline's rope stub over B at stop C and the block sims' rope tail touching the curb.

**Deferred minors (final review).** Ladder: the palm's heel sits under curb C at stop C; "μ = 0.40 at A" (link note) vs "μ_A = 0.40 (fixed)" (controls); a stale "P and mu unchanged" comment. All: an old link whose μ equals 0.40 still gets the "Fixed here" note. Block sims: an extra `<defs>` for the clip path.

**Open.** The final strict mutation audit was still running at publish time (Todd asked to publish all four); its result goes in the next entry. Not tried: Firefox, Safari, a real Canvas iframe.

## 2026-12-01 — Start

**Summary.** Simplified variant of `../friction_block_string` (copied from its main at 31c9a24): the tension is the only control, μ fixed at 0.40, no worked calculation, replay at wall C, a Codex hand pulling the string. Spec and plan: `../friction_tutorial/docs/superpowers/specs/2026-12-01-simplified-variants-design.md`, `../friction_tutorial/docs/superpowers/plans/2026-12-01-simplified-variants.md`; mockup `../friction_tutorial/docs/superpowers/specs/mockups/simplified-variants-mockup.html` (Todd chose the overhand grip).

**Open.** Everything in the plan's Task 1.
