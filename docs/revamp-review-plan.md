# Revamp review — work plan

Plan for the deep review that produces [`docs/revamp-proposal.md`](./revamp-proposal.md). Written 2026-11-05 after the first attempt failed. Run it later, in one sitting.

## Goal

MusiPad has been idle since 2026-06-17 (M0–M13 shipped). Produce a proposal the owner can act on to take the project back:

- a deep review of the code, docs and roadmap;
- research on other ways to build an easy browser MusicXML viewer/editor;
- a recommended revamp with milestones, effort and decision points.

## Decisions already made (2026-11-05)

- **Everything is on the table.** Compare three tracks and recommend one:
  - **Evolve:** keep React + OSMD and harden.
  - **Re-render:** replace OSMD with a custom SVG renderer or another engine.
  - **Rebuild:** a ground-up rewrite.
- **Direction broadens to a lead-sheet editor.** Melody/note editing is in scope from the start (post-MVP P10 becomes core). The audio-review relationship with the upstream Session Materials Creator (`~/Projects/Musiversal/audio-tools`) stays.
- **Builder:** the owner solo + Claude Code agents. One PR per milestone, external QA on Vercel previews, scope trimmed hard.
- **Deliverable:** `docs/revamp-proposal.md` on branch `docs/revamp-proposal`, then a draft PR.

## What went wrong the first time

- The run used 18 agents in one workflow. All defaulted to the top model at maximum effort.
- The Mac slept mid-run, which forced retries. The account's 5-hour usage limit was hit after about 2.5 h and about 2M tokens.
- Only 8 agents ever started, and none finished. Every agent wrote its report only at the end, so nothing survived except the raw files listed below.

**Controls for the rerun:**

- Pick the model per agent: Sonnet for reading, research, QA and fact-checks; Opus only for proposals, judging and the final document.
- Split the run into two workflows with a checkpoint between them.
- Every agent writes its report to disk early and appends as it goes.
- Keep the machine awake (`caffeinate -i` in a terminal) and start right after a usage-limit reset.

## Salvage from the failed run

Saved outside the repo in `~/Projects/MusiPad-review-salvage/`:

- **`qa/`** — Playwright scripts (`t1_load` … `t10_kb`) and their `.out` results. Run `npm i` in that folder first. Findings so far:
  - Page/Full toggle on the real 78-bar chart: 3 A4 pages vs 1 long SVG, with no horizontal overflow.
  - Load to overlays-ready: about 230–920 ms. Adding a chord until its pill appears: about 85–170 ms. Transpose until the score re-renders: about 115–245 ms, including one 87–101 ms stretch where the browser's main thread was blocked.
  - With audio loaded, the transport appears in about 44 ms. The console shows two 404 errors and an aborted request for the audio blob (cause not yet investigated).
  - A malformed or empty file shows the browser's raw parser-error text ("This page contains the following errors…") in the error state.
- **`perf/`** — a performance test page and a Verovio spike script (not run yet).
- **`engine-packages/`** — opensheetmusicdisplay 2.2.1 (the repo pins 1.9.9), verovio 6.4.1 and vexflow 5.0.0 tarballs, for local inspection.
- **`failed-run-workflow.js`** — the original workflow script: prompts, schemas and stages. Reuse its prompt text; don't reuse its single-workflow shape or its model defaults.

## Stage A — evidence (one workflow, 8 agents, Sonnet)

Each agent reads only its area, writes `review/<name>.md` incrementally and returns a structured summary: findings by severity with `path:line`, what the lead-sheet editor would need from the area, and open questions.

| #   | Agent          | Job                                                                                                                                                                                                                                                                                                                                                                                                       | Inputs                                                                     | Output                     |
| --- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------- |
| A1  | model-io       | Check that "the DOM is the model" and "patch, don't regenerate" actually hold, and where the load baseline is set. Test robustness on realistic MusicXML (divisions, repeats, multi-part, mid-piece key/time changes). Review transpose spelling and command/history design. Decide whether DOM-as-model survives note editing. List pure, unit-testable modules and dead code left by the M9/M12 pivots. | `src/model`, `src/io`, `src/commands`, `src/store`, guidelines, invariants | `review/model-io.md`       |
| A2  | render         | Pin down what OSMD still contributes after M9. Assess how fragile the code that reads OSMD's internal layout is (private APIs, resize, multi-page). Measure re-render cost and bundle size. Judge whether OSMD can support melody + lyrics + a note-entry cursor, what swapping the renderer would cost, and what is salvageable either way.                                                              | `src/render`, `src/overlay`, `slashGrid.ts`, spikes, PRD §6.5–6.6/§7.4     | `review/render.md`         |
| A3  | audio-upstream | Audio: sync design, drift and edge cases (seek, tempo edits, missing `.bpm`, the bar 1 = t=0 assumption), leaks, and what P18/P19 need. Upstream: the exact contract audio-tools emits today, whether real melody pitches arrive that M9 discards, and any contract changes since June.                                                                                                                   | `src/audio`, PRD §6.7, P3/P18–P20, `~/Projects/Musiversal/audio-tools`     | `review/audio-upstream.md` |
| A4  | shell-docs     | `App.tsx` structure and state, a11y, keyboard handling, error states, tooling (no tests or CI). Docs drift vs code. Triage P1–P20 for the lead-sheet direction. Recommend process-rule changes for a solo owner + agents.                                                                                                                                                                                 | `src/App.tsx`, `src/ui`, configs, all docs, CLAUDE.md                      | `review/shell-docs.md`     |
| A5  | live-qa        | Rerun the salvaged scripts. Fill the gaps: chord editor entry (`Em7`, `C/E`, N.C.), drag, sections/annotations, export fidelity (byte-identical unedited bars), and the audio sync loop (follow, bar-click, edit-pauses). Investigate the 404s. Each bug needs a repro and a screenshot. Needs `npm run dev` running.                                                                                     | salvage `qa/`, samples incl. the Pulse_and_Shine pair                      | `review/live-qa.md`        |
| A6  | engines        | Compare engines for a lead-sheet editor: OSMD 2.x, VexFlow 5, Verovio, alphaTab, abcjs, webmscore, the Flat/Soundslice APIs, open-source web MusicXML editors, and a custom SVG + SMuFL renderer. Criteria: import coverage, hit-testing, editing model, MusicXML export, pagination, size, license, health.                                                                                              | salvage `engine-packages/`, web                                            | `review/engines.md`        |
| A7  | products-ux    | Soundslice, Flat, Noteflight, MuseScore, iReal Pro, Chordify/Moises, Hooktheory, AI transcription apps. Cover chord and note entry UX and audio-sync UX. Output: table stakes, differentiators, and a recommended note-entry model.                                                                                                                                                                       | web                                                                        | `review/products-ux.md`    |
| A8  | arch-deps      | Architecture: DOM vs typed model + fidelity passthrough, MusicXML 4.x / MNX status, undo patterns, React 19 state, SVG vs Canvas, audio sync clocks, waveform libraries, MIDI input, testing (Vitest, Playwright, golden round-trip tests). Dependencies: a current-vs-latest table with breaking changes.                                                                                                | `package.json`, web, `npm view`                                            | `review/arch-deps.md`      |

**Checkpoint:** read the 8 reports, list the gaps, and rerun only the agents that failed or came back thin. Don't start Stage B on thin evidence.

## Stage B — design (one workflow, about 8 agents)

| #     | Agent        | Job                                                                                                                                                                                                                                                                                                                                    | Model  |
| ----- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| B1–B3 | proposals    | One proposal per track (**evolve** / **re-render** / **rebuild**). Each covers: thesis, target architecture with libraries and versions, keep/drop/defer lists (code and P1–P20), phased milestones with effort and exit criteria, risks plus the spikes that de-risk them, owner decision points, and a "first demo in 2 weeks" path. | Opus   |
| B4–B5 | judges       | Score all three proposals. One judge uses the product-fit + effort/sequencing lens, the other engineering risk (fidelity, dependency risk, note-editing feasibility, audio correctness). Each picks a winner and lists ideas to graft from the others.                                                                                 | Opus   |
| B6    | synthesis    | Write `docs/revamp-proposal.md` (≤ ~900 lines). Sections: TL;DR, where things stand, landscape, options with scores, recommended revamp, milestone plan, owner decisions, risks, process/docs changes, and sources. Return the 15–25 most load-bearing claims.                                                                         | Opus   |
| B7    | fact-checks  | One check per claim, trying to refute it against code or primary sources. Run in parallel.                                                                                                                                                                                                                                             | Sonnet |
| B8    | critic + fix | Find gaps (unaddressed decisions, contradictions, unsourced claims), then apply the corrections to the doc.                                                                                                                                                                                                                            | Opus   |

## Decision points the proposal must cover

- **Note entry:** mouse, computer-keyboard step entry, or MIDI.
- **Lyrics** in v1, or later.
- **Upstream melody:** import the Basic Pitch melody instead of discarding it.
- **Fidelity bar** for exported MusicXML: patch-in-place vs a typed model with passthrough.
- **Layout:** keep A4 pagination, or go to a continuous canvas only.
- **Synth:** retire it, or keep it for note audition.
- **M14/M15** as specced in the PRD: keep, merge, or drop.
- **Backend/collaboration:** stays out of scope, or not.

## After the run

1. Review `docs/revamp-proposal.md` against the reports. Then commit it on `docs/revamp-proposal` and open a draft PR.
2. Update `docs/roadmap.md` "Current state" to point at the proposal. Don't renumber milestones until the owner picks a track.
3. Delete `~/Projects/MusiPad-review-salvage/` once its findings are in the proposal.
