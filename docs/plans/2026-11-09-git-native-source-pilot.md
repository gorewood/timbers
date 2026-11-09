# Pilot: Does the Ledger Still Earn Its Keep?

**Date:** 2026-11-09
**Owner bead:** `timbers-col`
**Status:** Ready for Phase 0. Checkpoints resolved in §7.

## 1. Question

Timbers was built because agents would not reliably record reasoning in commit
messages. Since then, per-commit entries have added up to 34–43% of history,
and Conduit rollups drop 60–75% of entries to fit their budget.

Commit-body rates measured on 2026-11-09 (non-merge, non-ledger commits; a
body means non-empty text after stripping trailers):

| Window | Repo | Commits | With body | Who did the work | AGENTS.md asks for a *why* body? |
|---|---|---|---|---|---|
| 10-18..10-25 | downshift | 184 | 4 (2%) | Codex / direct | no |
| 10-25..11-01 | downshift | 85 | 1 (1%) | Codex / direct | no |
| 11-01..11-08 | downshift | 251 | 198 (79%) | mostly Claude branches | no |
| 10-18..11-08 | longlight | 563 | 550 (98%) | mostly Codex | **yes**, one line |

Longlight's one line of steering ("Body explains *why* when the diff doesn't
make it obvious") gets close to full compliance from Codex. Downshift has no
such line and gets close to none. The likely cause is steering, not which
model did the work, and steering is exactly what Timbers was built to avoid
relying on.

**The question that would most change the plan:** where commits do have
bodies, does a rollup built from git carry as much *why* as one built from
`.timbers/` entries?

- **Prediction:** about as good, with one loss: felt rationale quoted from
  Bob ("Bob: the ◎ glyph looked wonky…"), which appears in entries but rarely
  in commits.
- **Falsifier:** Bob prefers the ledger version blind on most pairs, or the
  git version misses decisions a reader would want. Then the ledger earns its
  keep, and the follow-up is to capture per merge instead of per commit, not
  to remove it.

The October downshift weeks are **not** part of the A/B: with ~1% bodies, A
wins by default. They are recorded as evidence that body capture needs either
steering or enforcement.

## 2. Shape: add before you delete

Phase 0 changes no hooks, deletes nothing and runs against history that
already exists. Every later phase is a separate checkpoint.

### Phase 0: Retroactive A/B (this bead)

**Windows** (default; see §7):

- downshift 2026-11-01..2026-11-08 (Claude, no steering, 79% bodies)
- longlight 2026-10-25..2026-11-01 (Codex with steering, 97% bodies)

For each window, take the first-parent commits that mark its start and end,
`S` and `E`. Both sides use **the same git range `S..E`**:

- **A (ledger):** `timbers draft <template> --range S..E`, unchanged.
- **B (git):** the same template text (`timbers draft <template> --show`), with
  the entries block replaced by every commit in `git log S..E`, excluding
  `timbers: document` commits. That includes direct commits on main and merge
  commits. Each commit contributes its subject and body; trailers are
  stripped, except `Refs`/`Work-item`. Merge messages carry little more than
  a PR title, so B is in practice "commit bodies".

**Equal size.** A is about 410 KB for a downshift week, B about 115 KB. Both
inputs are capped at the same **150,000 characters**, the budget Conduit uses
in production. When an input is over the cap, keep the most recent items until
it fits, using the same rule on both sides. Record bytes before and after
capping and the number of items kept and dropped.

**Templates** (chosen by Bob, 2026-11-09):

- `decision-digest` and `project-update`, on both weekly windows: four pairs.
- **Monthly retrospective**, on longlight 2026-10-01..2026-11-01: one pair.
  This is the retrospective rollup proposed for Conduit. A one-week window is
  too short for it, and downshift's October bodies were written under a
  different regime. Its template is written ad hoc in
  `history/2026-11-pilot/` and used for both A and B. It looks back over the
  month: themes, decisions and their reasons, what changed direction, what is
  still open.

Five pairs, ten outputs. The 150k cap applies to the monthly window too, so
both sides drop most of their input. That is the test: whether the same
budget yields a better month from entries or from commits.

**Generation:** the same model and settings for every output
(`claude -p --model opus`). The blind X/Y assignment is fixed with a recorded
seed **before** generating anything.

**Judging:**

1. **Bob, blind:** for each pair, X, Y or tie, plus one line on what the loser
   was missing.
2. **Mechanical tally**, as a check beside Bob's verdict, not instead of it:
   decisions or rationales stated in one output and absent from the other, and
   quoted felt-rationale lines that appear only in A.

The B input builder is a throwaway script in `history/2026-11-pilot/`, along
with prompts, outputs, the seed and assignment key, and verdicts. It goes into
the Timbers CLI only if Phase 0 passes.

### Decision rule (per pair, then overall)

| Overall result (5 pairs) | Next step |
|---|---|
| B wins or ties at least 4 of 5, and no loss is about decisions | Phase 1 |
| B's losses are only about felt rationale | Phase 1, plus a `Why:` trailer convention for operator quotes |
| B loses 2 or more on decisions | Stop. Keep the ledger and open a granularity bead (capture per merge or PR) |
| Results split by repo (one repo all wins, the other all losses) | Write up the difference in the pilot notes; Bob decides, and that decision is recorded |

### Phase 1: Live switch in downshift (separate checkpoint, not this bead)

- Add longlight's commit-body line to downshift's AGENTS.md.
- Add a git `commit-msg` hook that requires a body on non-trivial commits.
  Docs-only, merge, revert and bot commits are exempt. Because it's a git
  hook, it applies to Claude, Codex and humans alike.
- Turn off Timbers' Stop, PreCompact and SessionStart hooks in downshift.
  Keep `.timbers/` as read-only history.
- Run for two weeks. Measure body rate, how often the hook rejected a
  commit, and repeat the A/B against weeks from before the switch.

### Later: only if Phase 1 holds

- A git-range source in `timbers draft`/`report`, with legacy `.timbers/`
  entries merged into the same input.
- Retrospective rollups (monthly or per milestone) for Conduit, added **before**
  anything is removed. Measure Conduit readership in parallel.
- Only after both: decide what plumbing to delete (entry commits, pending, ack,
  anchor relinking, most of doctor/init/uninstall).

## 3. Out of scope

- Any code change to the Timbers CLI.
- osprey-strike, Conduit or any team repo.
- The game autoblog.
- Deleting or migrating `.timbers/` entries.

## 4. Acceptance criteria (Phase 0)

- [ ] `history/2026-11-pilot/` holds the B input builder, the
      monthly-retrospective template, all 10 prompts, all 10 outputs, the seed
      and assignment key (recorded before generation), and Bob's verdicts.
- [ ] For each window: `S`, `E`, body rate, A's entry count and B's commit
      count, and bytes before and after capping, with items kept and dropped.
- [ ] A and B prompts in each pair differ only in the input block (checked
      by diffing the two prompts).
- [ ] B excludes ledger commits and includes direct first-parent commits.
- [ ] The mechanical tally is recorded for each pair.
- [ ] One paragraph applies the decision rule, and the next bead is filed or
      the pilot is closed.

## 5. What the instrument cannot see

- **Small sample:** two weeks in two solo repos. A pass is evidence for
  work like this, not proof for team repos like osprey-strike.
- **Steering as a confound:** the longlight window tests "git with steering",
  and the downshift window tests "git with Claude's habits". Neither tests a
  harness that ignores steering.
- **Regime bias:** these bodies were written while Timbers was active. Agents
  may have put reasoning in entries rather than bodies, which biases *against*
  B. Phase 1 measures the regime without Timbers directly.
- **Capping changes the inputs:** capping at 150k characters drops part of
  A's input (as Conduit already does) and maybe none of B's. That matches how
  production behaves, so it is intended, but it does mean the test compares
  pipelines, not raw information content.
- **Judging rollups only:** this tests rollups, not whether entries help a
  cold agent understand old code. No evidence of that use exists today
  (`timbers query` appeared 5 times in 60 days of Claude transcripts), but its
  absence is not tested here.

## 6. Reviewer findings applied (2026-11-09)

A fresh-context review of the first draft found:

- the first window chosen was a ~1%-body Codex week;
- B dropped direct commits on main;
- A and B used different date semantics, so their windows didn't match;
- the inputs differed in size by about 4×;
- the decision rule had no row for mixed results.

All are addressed above. The finding about the Codex week led to the
steering result in §1.

## 7. Checkpoints (resolved by Bob, 2026-11-09)

1. **Judge:** Bob's blind preference, with the mechanical tally as a
   tiebreak. No second judge.
2. **Windows:** the defaults, downshift 2026-11-01..08 and longlight
   2026-10-25..11-01, plus longlight October for the monthly pair.
3. **Templates:** `decision-digest`, `project-update` and a monthly
   retrospective. `devblog` was dropped.
4. **Size:** a 150k-character cap, keeping the most recent items, on both
   sides.
