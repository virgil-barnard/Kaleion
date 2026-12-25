# Validation · 0.1.0

## Project health and discovery milestone · December 25, 2026

Assessment started from merged `main` at `4ccb6c2`. This increment changes CI and
documentation; it does not change mathematical operations, saved formats, browser
behavior, dependencies or proof claims. [Project status](docs/PROJECT_STATUS.md)
records the goal, delivered capabilities and next acceptance milestone.

- Python 3.12.16, NumPy 2.3.5: the baseline without optional adapters ran 286
  tests with five skip entries (the Z3 test class and four Plotly tests).
  After installing Z3 4.16.0 and Plotly 6.9.0, `python3 -m unittest discover -s
  tests -v` ran **303 tests, all passing, no skips**.
- `python3 examples/discovery.py --out build/example-output` passes, leaving
  committed reference exports untouched.
- `python3 -m pip wheel --no-build-isolation --no-deps . --wheel-dir dist`
  passes. Installing that wheel into a separate venv with NumPy 2.5.5 and running
  Python in isolated mode resolves `kaleion` from that venv and preserves exact
  arithmetic above 64 bits. The new CI also executes its wheel smoke outside the
  checkout. The normal isolated build also passes with `python3 -m pip wheel
  --no-deps . --wheel-dir build/isolated-wheel`.
- Node 24.24.0 passes `check-scene-model.mjs`, `check-color-model.mjs` and
  `check-comparison-record.mjs`. Workflow YAML parsing, embedded shell syntax,
  edited documentation paths and `git diff --check` pass.
- The current continuous-canvas and tutorial browser gates were attempted but
  could not launch: the system Chromium wrapper points to a missing executable,
  and Playwright's browser download returned HTTP 403. No browser assertion ran;
  this is neither a UI pass nor an observed application regression. The workflow
  adds both existing gates on a runner that installs Chromium.

Python 3.11, hosted workflow execution, and Lean compilation were not run locally.
The new workflow results must be checked on the pull request. Lean request tests
are part of the passing Python suite; they are not a fresh Lean kernel check.
No notebook/video reexecution, physical-touch trial, screen-reader trial or
uncoached usability study is claimed.

## Pinned Lean proof boundary · September 30, 2026

- The committed order-indicator challenge is byte-for-byte identical to the source
  regenerated from goal
  `d86610f8ec97af19ec0140991615020802c3e479d17bf5fc5e43d143a238ebb6`
  (source SHA-256
  `23aa0bfc6d8615613f671b7a3ef40212811dbf2f35d299a49365a70ce86f1491`).
  It contains only a reducible proposition abbreviation; a separate imported module
  supplies the theorem and cannot restate the challenge or contain `sorry`, `admit`,
  a new axiom, or a replacement challenge definition under the Python regression
  checks.
- GitHub Actions [Lean proof checks run 11](https://github.com/virgil-barnard/Kaleion/actions/runs/36724051090)
  passed with pinned Lean `v4.35.0-rc3`, Mathlib commit
  `6bd5e549d902323693ddf9128120376848331c85`, and a complete transitive Lake lock.
  `lake build --wfail` completed all 8,980 jobs. Lean reported that
  `KaleionProofs.indicatorOrderProof` depends only on `propext` and `Quot.sound`.
  Bundled LeanChecker passed. Axiom-audit v0.1.2 audited all six declarations under
  `KaleionProofs` and found only the allowlisted `propext`, `Classical.choice`, and
  `Quot.sound`.
- The required Python suite has **303 passing tests**, no skips. The discovery
  example, all three strict Lean-request exports, exact committed-source comparison,
  Python compilation, and `git diff --check` pass. The separate Z3 report remains
  17 `solver_valid` goals and one independently replayed `counterexample`; those
  results are not promoted to Lean proofs.

Nano-Do 0.3.2 is not a passing checker for this toolchain. A compatibility probe
correctly found and exported `KaleionProofs`, then rejected the Lean 4.35 stream with
`invalid digit found in string`, matching the open Lean 4.28+ incompatibility in
[lean-action issue 169](https://github.com/leanprover/lean-action/issues/169). The
gate is disabled rather than made permissive and should return only when it supports
the pinned format with `sorry` forbidden. This increment checks one generated lemma;
it does not prove the translator, the coprime-interior lemma, or the complete quotient
construction. No browser UI, notebook, animation/video export, core operation, saved
proof status, runtime dependency, or workspace schema changed.

## Exact Lean proposition requests · September 29, 2026

- `examples/statements/lean.py` maps an exact backend-neutral goal into one closed
  Lean `Prop` definition. Generated identifiers isolate user labels from Lean code;
  the manifest retains the complete goal, both request fingerprints, source digest,
  and reversible symbol map. Strict decoding regenerates and compares every field.
- The source contains no theorem, axiom, `sorry`, or `admit`. Unsettled floor
  division, modulus, bounded sums, literal tables and absolute-value semantics are
  rejected. `python3 -m examples.lean_request --out build/lean-requests` exports
  three requests: the order lemma, coprime-interior lemma, and actual quotient
  comparison. Their manifests and emitted files pass independent digest checks.
- Focused Lean/proof tests: **23 pass**. The required full suite has **300 passing
  tests**, no skips. `python3 examples/discovery.py --out
  build/lean-request-example-output`, the existing 18-attempt Z3 report,
  compilation, and `git diff --check` pass. The Z3 result remains 17
  `solver_valid` goals and one independently replayed `counterexample`.

Lean and Lake are not installed on this host. The generated source was therefore
not elaborated or kernel-checked, and no proof is claimed. This increment adds no
dependency, browser UI, notebook, animation/video export, core operation, saved
proof status, or workspace-schema change.

## Exact theorem-request identity · September 28, 2026

- Backend-neutral goal definition, decomposition, strict decoding and fingerprinting
  now live in `examples/statements/goals.py`, separate from Z3 translation. The
  version-1 fingerprint covers the parent statement, exact hypotheses, domain and
  proposition while excluding mutable display labels and backend results.
- Every CLI attempt is paired with its full theorem request and returns the same
  goal fingerprint. Strict decoding recomputes the identity; changed mathematical
  content is rejected, while a renamed explanation remains the same request.
- Targeted proof-assistance tests: **17 pass**. The required full suite has **294
  passing tests**, no skips. `python3 examples/discovery.py --out
  build/goal-request-example-output`, compilation, and `git diff --check` pass.
- `python3 -m examples.proof_assistance --out
  build/goal-request-proof-report.json` retains 17 `solver_valid` attempts and one
  independently replayed `counterexample`. A separate check strictly decodes all
  18 theorem requests and verifies both fingerprints against their paired attempts.

Lean/lake is not installed on this host, so no kernel check is claimed. This
increment prepares an unambiguous request boundary; it does not generate a proof,
store a verdict, alter the browser UI, or add a dependency/core/schema change.

## Backend-neutral named-rule plans · September 27, 2026

- The named Bézout and coprime-interior pattern recognition has moved from the
  Z3 adapter into `examples/statements/rules.py`. Each recognized step now exports
  exact neutral premises, semantic bindings, introduced witnesses, consequence,
  dependencies and readable explanation. Importing the planner does not import Z3.
- The Z3 adapter consumes this plan and retains it in each attempt while preserving
  the existing rule identifiers, hidden backend witnesses, independent countermodel
  replay and status taxonomy. The boundary-inclusive rectangle still receives only
  the Bézout step and returns its exact common-corner counterexample.
- Targeted proof-assistance tests: **15 pass**. The required full suite has **292
  passing tests**, no skips. `python3 examples/discovery.py --out
  build/rule-plan-example-output`, compilation, and `git diff --check` pass.
- `python3 -m examples.proof_assistance --out
  build/rule-plan-proof-report.json` retains the prior mathematical result: 17
  `solver_valid` attempts and one independently replayed `counterexample`. Sixteen
  attempts carry neutral rule plans; a separate report check validates their rule
  identifiers, witnesses, dependencies and status counts.

No dependency, browser UI, notebook, animation/video export, core operation,
workspace schema or saved proof status changes. A neutral rule plan is still
trusted application output, not a checked proof certificate.

## Named coprime assistance rules · September 26, 2026

- Required venv gates: **291 tests pass**, no skips;
  `python3 examples/discovery.py --out build/bezout-example-output` passes. Four
  focused additions check signed/zero Bézout equivalence against Python's exact
  gcd, the shared coprime-interior lemma, the actual fingerprinted quotient
  comparison, and an assumption-breaking boundary-inclusive rectangle.
- `python3 -m examples.proof_assistance --out build/bezout-proof-report.json`
  passes with Z3 4.16.0. Seventeen goals are `solver_valid`: the order and
  coprime-interior lemmas plus all coverage, value and construction-obligation
  goals for the actual coprime statement. Each attempt records
  `bezout-coprime/1` and, only for the exact open rectangle,
  `coprime-interior/1` when used.
- The stronger statement without coprimality returns one exact `counterexample`,
  independently replayed by the neutral evaluator. Enlarging the domain to
  include its far corner also returns a replayed common-corner counterexample;
  the interior rule is not applied. General gcd claims remain `unsupported`.

No notebook, browser UI, animation/video export, dependency, core operation, or
saved-format changes. The named rules are reviewed adapter code and remain part
of the solver trust boundary; these results are not Lean-kernel-checked proofs or
formal verification of the construction translator.

## Optional proof-assistance boundary · September 25, 2026

- Required venv gates: **287 tests pass**, no skips;
  `python3 examples/discovery.py --out build/proof-example-output` passes. Ten
  focused tests exercise the generic indicator-order lemma, decomposed quotient
  coverage/value/obligation goals, an independently replayed exact countermodel,
  inconsistent assumptions, timeout/input budgets, rejected term payloads,
  deliberately unsupported gcd/floor-division semantics, and lazy optional-backend
  loading, and validated statement sections/fingerprints.
- `python3 -m examples.proof_assistance --out build/proof-assistance.json` passes
  with Z3 4.16.0. The indicator identity, both independent key domains, extent
  requirements, and keyed-read obligations are `solver_valid`. With coprimality
  deliberately omitted, the pointwise quotient equality returns an exact tied-cell
  `counterexample` that the neutral Kaleion term evaluator independently reproduces.
  Adding `gcd(a,b)=1` reports `unsupported`; the assumption is never discarded.
- `python3 -m pip wheel --no-deps . --wheel-dir dist` builds
  `kaleion-0.1.0-py3-none-any.whl`. Z3 remains in the optional `proof` extra;
  importing ordinary statement support does not import it. The core runtime and
  workspace schemas are unchanged.

No notebooks, browser UI, animation/video exports, core operations, or saved
formats changed. Existing Plotly contracts run in the complete optional environment.
No browser or physical-device check was needed for this programmatic adapter. An
SMT `unsat` result is backend validation in the supported fragment, not a
kernel-checked proof or formal verification of Kaleion's translator.

## Construction statements and assumptions · September 25, 2026

- Required venv gates: **277 tests pass**, no skips;
  `python3 examples/discovery.py --out build/example-output` passes. Twelve new
  tests cover quotient indicators/independent floor sums at seven cases, the same
  translation in 3D, native zero groups and empty-axis totals, lexical case
  isolation, fixed literals, exact large integers, signed floor division and
  positive moduli, scalar versus column divisor checks, keyed coverage, recorded
  requirements, and unsupported operations. A matching pair of zero fields still
  fails coverage when the independent domain has a key missing from both.
  A small shared graph that would expand exponentially stops at a term budget.
- Read-only adapter checks disable construction evaluation, preserve the exact
  workspace bytes, distinguish failed coprimality from failed finite equality,
  reject stale requests/invalid assumptions, and keep fingerprints stable across
  save/open and parameter storage order. These are finite translation checks,
  not a formal verification of the translator or a universal theorem.
- `node docs/studies/check-comparison-record.mjs` passes for question versions
  1 and 2, exact workspace preservation, saved parameter/assumption choices,
  unknown translator versions, stale captures and rejected proof-status fields.
- `check-statements.cjs` and the existing `check-colors-equality.cjs` pass in
  **Chromium 153.0.8010.0**, with no page errors. Real controls cover expansion of
  quotient indicators and total sums, transfer to the 3D ownership example,
  saved choices/re-expansion, invalid-formula recovery, retaining a finite-only
  question, the non-coprime case, return from contributor inspection, keyboard
  activation and phone-width layout. Mathematical exports remain unchanged by
  expansion. Screenshots were inspected separately from numerical tests.
- The programmatic documentation example executes and changed local document
  links resolve. Proof-tool recommendations use primary documentation checked
  September 25. No external prover was installed or executed.

No notebook, Plotly/video export, dependency, core operation, or core workspace
schema changes. No physical tablet, screen-reader or novice usability study was
performed. Gather/Tile/Roll, observed grouping and other unsupported definitions
remain explicit expansion limits; their finite captures are still usable.


## Value colors and portable finite equality · September 25, 2026

- Required venv gates: **265 tests pass**, no skips;
  `python3 examples/discovery.py --out build/example-output` passes. Four new
  tests check seven exact quotient cases against floor sums and the gcd overlap
  correction, reversed source/reduction order, independently created occurrences,
  zero and nonzero contributors, saved evidence and captured reverse motion
  with evaluator execution disabled. The saved-example catalog gate opens the
  new 13-root capture without evaluation. A revisioned-export regression rejects
  a save after another client changes the captured session.
- Offline JavaScript: `check-color-model.mjs`, `check-comparison-record.mjs` and
  `check-scene-model.mjs` pass. Cases include neighboring 401-digit integers,
  signed/constant/empty ranges, unavailable fields, fixed-range clamping,
  replay endpoint bounds, invalid view declarations, exact original workspace
  text, v1/v2 compatibility, and stale/mismatched comparison capture IDs.
- Browser: `check-colors-equality.cjs` and the existing
  `check-continuous-canvas.cjs` pass in **Chromium 153.0.8010.0**, no page errors.
  The new gate uses actual controls for palettes/ranges/theme, exact exports,
  passing and failed questions, saved-case reopening, contributor inspection,
  history/replay, 91-digit neighboring values, keyboard actions and phone-width
  layout. Color edits leave revision and mathematical export unchanged. Browser
  screenshots were inspected; the new README preview is a rendered counterexample.
- No notebooks or Plotly/video exports changed. The new motion is native canvas
  replay, checked separately at start/middle/end and against retained mathematics.
  This does not establish physical tablet, screen-reader, color-vision or novice
  usability. Automatic algebraic expansion and proof assistance remain unimplemented.

Only the presentation document gains a new version. Existing core workspace
schemas, evaluator vocabulary, dependencies and notebook outputs are unchanged.


## Residue fibers and measured repetition · September 25, 2026

- `python3 -m unittest discover -s tests -v`: **260 tests pass**, no skips.
  The venv now has the already-declared optional notebook dependencies, so the
  four Plotly contracts run too. Six new lesson tests independently check fiber
  multiplicities, gcd/lcm counts, zero witnesses, guarded inverses, rank receipts,
  copied ancestry, group addition with a carry, and captured reversal. Three new
  adapter tests check live singleton repeat counts, zero/multiple/unvalued/negative
  inputs, changed parameter arity, failure isolation and save/reopen.
- `python3 examples/discovery.py --out build/example-output` passes.
- `check-residue-fibers.cjs` builds a kernel count, period, rank-driven 3D
  placement and cyclic action from blank, then drives unrelated repetition with
  the measured total. It checks coprime case changes, invalid multiple drivers,
  both keyed comparisons, saved three-step replay, and 360px layout. The existing
  `check-reindexing.cjs` also passes. Chromium **153.0.8010.0**, no page errors;
  desktop and phone captures reviewed. Test development corrected selectors for
  the second parameter and the comparison instrument's retained key choices.
- Lesson 12's **10 code cells** execute in fresh in-process IPython sessions for
  `(6,4)` and `(7,5)`. Source outputs remain cleared. Normal `nbconvert --execute`
  fails at kernel startup because this host denies network-interface/socket
  access; the fallback does not establish a live JupyterLab session.
- Five default Plotly exports render in Chromium, and both exported animations
  traverse to their last frames. HTML conversion and `export_gallery.py --only
  12-residue-fibers` pass; the 960×600 Plotly PNG is visually reviewed. Each case's
  MP4 independently decodes **100 frames**, H.264, 960×640, 20 fps, five seconds.
  [Notebook evidence and limits](notebooks/VALIDATION.md) record the scope.

No installed-core operation, dependency declaration or capture schema changes.
The new optional Repeat argument lowers to the existing scalar expression;
old formula commands remain valid. Pointwise inspection does not yet explain
scalar-constructor reads. General standalone ordering, physical-touch usability
and novice discovery remain open. The witness domain has `(a*b)^2` items and
uses the existing 2,000-item studio budget.

## Copying, periodic extension and guarded addresses · September 25, 2026

- `python3 -m unittest discover -s tests -v`: **251 tests run, 247 pass,
  4 optional Plotly tests skipped** because Plotly remains unavailable. Ten new
  tests cover copied identities/ancestry, recorded split/truncation reversal,
  address ordering independent of storage, persistent tie guards, optional
  bijections, invalid and very large addresses, explicit zero joins, incompatible
  sources, empty/tuple-only/3D copies, retained zero measurement receipts,
  periodic-factor identities, nonunit guarded addresses and failure isolation.
- `python3 examples/discovery.py --out build/example-output` passes. The virtual
  environment and existing dependencies are reused; no core operation or saved
  schema changes. No notebooks or video exports are changed.
- `node docs/studies/check-reindexing.cjs` passes in **Chromium 153.0.8010.0**:
  from blank, construct singleton measurements and read them as grid contents,
  repeat and truncate, explicitly join zeros, follow copied parents, derive
  guarded addresses through coverage and apply them to identical labels in 3D.
  A nonunit parameter case fails dependent constructions and leaves independent
  ones usable. Both new saved canvases restore and reverse; a 360px emulated-touch
  sheet fits without horizontal overflow. Desktop and phone screenshots reviewed;
  no uncaught page errors. The first run exposed an always-toggle assumption in
  the test's item chooser; the helper now opens it only when closed.
- `check-continuous-canvas.cjs` and `check-division-motion.cjs` pass again, covering
  the changed value editor and the earlier motion/composition constructions.
  Three canvas files were deliberately generated with `--only`: the existing
  relation factor now depends on actual copies; two additional investigations
  capture copy/truncation and guarded addressing. Temporary evidence stays in
  ignored `build/reindex-check`.

Limits: the chosen axis uses one shared address list across its fibers; order is
one uniquely identifying scalar field. Per-fiber maps can be explicitly flattened
but have no dedicated editor. Linear copy paths can overlap. Index charts are
declared placements, not proof evidence; general arguments accompany finite
checks in [Division in motion](docs/DIVISION_MOTION.md). Physical-touch comfort
and novice comprehension still require human trials.

## Quotient/remainder motion and shared transformations · September 25, 2026

- `python3 -m unittest discover -s tests -v`: **241 tests run, 237 pass,
  4 optional Plotly tests skipped** because this environment lacks Plotly.
  Nine new tests cover quotient reconstruction, noncoprime collisions, Q/R
  extraction with a contributing zero, modular factor composition and its
  counterexample, Euclidean extension/reassembly, keyed displacement versus
  cyclic addressing, large signed integer shifts, missing keys and invalid axes,
  empty 1D and scattered 3D inputs, and captured reverse paths after reopening
  with evaluation disabled. No core operation or schema changes.
- `python3 examples/discovery.py --out build/example-output` passes with the
  existing counts, drivers, sieve and history exports. Work uses a Python 3
  virtual environment and existing dependencies. No notebooks or video exports
  are changed by this increment.
- `node docs/studies/check-division-motion.cjs` passes in Chromium
  **153.0.8010.0**. It builds a counted displacement, cyclic shift and Euclidean
  shear from blank through public controls; checks Preview/Cancel, syntax
  round trips, failed-fiber isolation, exact integer comparison, the `(12,8)`
  modular counterexample, all four saved investigations and reversed stages;
  and exercises the arithmetic editor at 360px with emulated touch. Read-only
  API calls supply outcome checks. Desktop and phone screenshots were reviewed.
- The current `check-canvas-tutorial.cjs`, `check-field-guide.cjs`, and
  `check-relation-notation.cjs` browser gates also pass, with no uncaught page
  errors. The original tutorial's measured-height connection still works through
  **Drive a transformation → Coordinates**. The new gate covers the same
  connection's Displacement and Cyclic shift choices.
- The README image is the new browser gate's applied measured-shear endpoint.
  Test captures and temporary exports remain under ignored `build/`; only the
  four deliberate worked canvases and that preview are committed.

Finite checks accompany the mathematical arguments in
[Division in motion](docs/DIVISION_MOTION.md); they are not automatic universal
proofs. Browser automation does not establish unprompted novice usability or
physical-touch comfort. Cyclic cells still follow captured linear paths and can
overlap in transit. Domain extension is explicitly constructed, not animated as
a bijection between different cardinalities. General periodic extension/gather
controls and synchronized multi-object replay remain future work.

## Continuous canvas and tuple domains · September 23, 2026

- **219 offline Python tests pass**. Seven new tests exercise optional contents,
  exact index formulas, explicit value assignment, reindexing, zero fibers,
  tuple products, contributor evidence, ambiguous names, failure isolation and
  schema-1/schema-2 save/undo/redo with graph evaluation disabled.
- `python3 examples/discovery.py --out build/example-output` passes with the
  existing counts, measured drivers, sieve and history exports.
- `node docs/studies/check-scene-model.mjs` passes the geometry and lossless
  canvas-document contracts.
- `node docs/studies/check-continuous-canvas.cjs` passes in Chromium
  **153.0.8010.0**, with no uncaught page errors. It exercises real constructor
  controls, exact values beyond 2^53, invalid-formula recovery, contextual menus,
  unchanged camera on inspection/return, relations and axis totals, draft
  retention, keyed comparison, coverage, ordered sums, five saved lessons,
  weighted Radon evidence and return, shared-scene replay without evaluation,
  3D orbit/slices, saved view state, native emulated touch holds and 320/360px
  layouts. Reviewed desktop and phone screenshots.
- Historical scripts for the removed Focus/mode UI are identified in
  [the study README](docs/studies/README.md). They are not reported as passing
  current gates. These checks establish executable contracts, not child/novice
  usability, physical-touch comfort or accessibility conformance.


## Saved canvas prototypes · September 23, 2026

- **190 tests pass** with `python3 -m unittest discover -s tests -v`. Six new
  tests read the four saved files: independent counts/reconstruction expectations,
  zero bins, measured rank/prefix evidence, composite and non-coprime cases,
  continued authoring, and save/open/undo/redo with graph evaluation disabled.
- `python3 examples/discovery.py --out build/example-output` passes.
- `docs/studies/check-saved-canvases.cjs` passes in Chromium 153. It opens every
  file through the existing Open control, runs Undo/Redo, scrubs in both directions
  with no API requests, and verifies the exported workspace remains unchanged.
  It follows the guide's rank/zero-count path, adds and reopens a new relation,
  follows a Young offset through its layer to its cells, and checks a 320px layout.
  No page errors were reported; desktop and phone evidence screenshots were inspected.
- The recipes use ordinary schema-1 workspaces, 6–10 named objects, one or two
  recorded movements, and the existing 2000-item / 40-edit studio limits. There
  are no changes to the application controls, host, core operations, or saved format.
- These are focused 2D adaptations of lessons 02, 05, 06 and 07. The existing
  scrubber still requires Undo/Redo or a recent action after Open. Human usability
  and physical touch remain untested; the user's difficulty getting started is
  recorded in the [design study](docs/UI_DESIGN_STUDY.md).

Files, first steps, and regeneration instructions are in the
[saved canvas guide](examples/canvases/README.md).

## Ordered weighted prefixes · September 23, 2026

- **184 tests pass** with `python3 -m unittest discover -s tests -v`. Eight new
  core tests and three studio contracts cover Young/quotient packing, grouped
  signed weights, strict order and unique keys, empty/zero inputs, exact integers,
  compact evidence, scoped weight reads, saved inspection and history.
- `python3 examples/discovery.py --out build/example-output` retains its expected
  counts, drivers, sieve and saved outputs. Existing Rank and legacy capture
  contracts remain in the passing suite.
- The expanded Chromium 153 studio gate authors both prefix constructions,
  rejects tied order, preserves a parked draft, follows measured layers to their
  cells, restores selection/cameras on return, and checks zero/signed weight
  reads. Desktop and 320px screenshots were inspected; physical touch and novice
  usability remain untested.
- Lesson 06's seven code cells execute in fresh in-process IPython sessions for
  default and empty heights. Dense-reference equality, 84 recorded motion frames,
  reverse paths, saved workspaces and nested prefix receipts pass. The host denies
  TCP and IPC kernel sockets; no live JupyterLab execution is claimed. See the
  [notebook record](notebooks/VALIDATION.md#lesson-06--ordered-weighted-prefixes).
- `prefix_sum` is a new version-1 operation using existing contributor-prefix
  format 1. The updated implementation reads old schema-1 captures; older
  evaluators cannot execute new definitions and older inspectors cannot recover
  their weights. No runtime dependency or outer schema changes.

The [implementation brief](docs/ORDERED_PREFIX.md) records the contract, completed
acceptance tasks and next development sequence. Finite fixtures are not universal
proofs or human usability evidence.

## Captured inspection and exploration workflow · September 21, 2026

- **122 tests pass** with `python3 -m unittest discover -s tests -v`; nine new
  tests exercise read-only scoped inspection, exact weights, zero groups, ranks,
  copied evidence, local parameter cases, failures, and reopened history without
  operation execution.
- `python3 examples/discovery.py --out build/example-output` retains its reference
  results. `python3 examples/inspection_choices.py` exercises the new query with
  a reordered target, zero count, cancelling sum, missing-key failure, and undo.
- Lessons 04–05 execute all 21 code cells in separate fresh IPython sessions;
  the all-one `p=2` Radon case also runs. Reopened explanations for 75 plane columns
  and 25 pixels match independent enumeration with operation execution disabled.
  Export and host limits are in the [notebook record](notebooks/VALIDATION.md#lessons-0405--shared-captured-inspection).
- All five authoring-guide Python blocks execute, and affected local links and
  cleared notebook outputs validate. No dependency, opcode, or saved-schema change.

The [workflow audit](docs/EXPLORATION_WORKFLOW.md) distinguishes delivered inspection
from proposed UI controls and future product/prefix/family/replay contracts.
This is evidence for the constructions and query boundary, not novice usability.

## Earlier validation

Executed September 19, 2026 on Python 3.12.14 with NumPy 2.3.5. The tests exercise the Python implementation; prior browser-prototype checks are recorded separately in the architecture document.

## Explicit grouping, order, coverage, and placement

- **94 tests pass** with `python3 -m unittest discover -s tests -v`. Twelve new
  public-contract regressions cover strict order and ties, composite keys (including
  a field named `key`), exact integers beyond 64 bits, zero groups, reordered
  drivers, compact rank evidence, missing/duplicate coverage, failure isolation,
  named 3D placement, and captured undo/redo without reevaluation. The eight
  finite-geometry tests now exercise the refactored notebook definitions.
- `python3 examples/discovery.py --out build/example-output` retains its results.
  The committed baseline and fresh example captures reproduce every saved root
  exactly under reevaluation. Schema-1 and legacy compatibility tests still pass.
  New `rank` and `require` operations and contributor-prefix version 1 require
  the updated implementation; dependencies and the outer saved schema are unchanged.
- `python3 examples/grouping_choices.py` checks measured stacks, independent
  3D probe placement and reverse motion, unique representatives, and bad coverage
  `[0,1,2,1,1,1]` despite an unchanged total. All eight README Python blocks and
  all four authoring-guide Python blocks execute in sequence.
- Changed lessons 07 and 10 execute all 19 code cells in fresh in-process IPython
  sessions. Nine workspace files reopen; their compact rank evidence is queryable
  with evaluation disabled. Source notebooks validate and retain cleared outputs.
- Offline browser checks load their 12 standalone views and both converted
  notebooks, verify measured endpoints and exact reverse paths, and exercise
  playback controls. Both MP4s decode completely. See the
  [viewer record](notebooks/VALIDATION.md#explicit-choice-refinement).
- The [reproducible diagnostic](examples/grouping_probe.py) compares the old dense
  predecessor recipe and ordered ranks in the same current evaluator. For 96 items
  in six groups, both match an independent predecessor-count oracle:

  | Measure | Dense recipe | Ordered rank |
  | --- | ---: | ---: |
  | Largest intermediate extent | 9,216 | 96 |
  | Evaluated nodes | 6 | 3 |
  | Compact workspace bytes | 6,357,997 | 80,962 |
  | Peak traced allocations | 3,700,180 B | 77,227 B |
  | Median evaluation, three runs | 47.295 ms | 1.305 ms |

The [raw results](docs/reviews/2026-09-grouping-probes.json) record the base revision
and core-source digest. These are one host's finite fixture, with inputs prebuilt;
no timing threshold or general speedup is asserted. Rank evidence stores 96 ordered
occurrences and 96 prefix ranges; querying all prefixes can still emit quadratic
output. Coverage uses the existing pre-mask group domain and does not manufacture
absent expected keys. Arbitrary key-domain comparisons and general driver-read
explanations remain future work. Earlier validation sections below are historical;
the eight unchanged notebooks were not reexecuted for this pass.

## Finite-geometry discovery lessons

- **82 tests pass** with `python3 -m unittest discover -s tests -v`. Eight new
  independent-oracle tests exercise the actual norm-fiber and Hermitian notebook
  definitions, including exact field coordinates, quotient contributors, keyed
  coverage/ranks, invalid choices, and saved reverse motion.
- `python3 examples/discovery.py --out build/example-output` retains all reference
  results. No core implementation, dependency, operation version, or schema changes.
- Both new notebooks execute 23 code cells in fresh in-process IPython sessions;
  the norm lesson also runs fully at `P=11`. Their source outputs remain cleared.
  Offline browser checks cover 13 new views, both converted notebooks, every polar
  selection, animation endpoints, reversed paths, camera retention, and controls.
  Both 100-frame MP4s decode completely. Two new static previews extend the gallery.
- All new captures reopen with provenance and history. The full Hermitian motion
  capture is about 18.3 MiB in compact JSON, below the unchanged 32 MiB import budget.
  The notebook narrows explicit pair domains and removes JSON whitespace; it does
  not discard evaluated states or evidence.

The [notebook validation record](notebooks/VALIDATION.md#norm-fibers-and-hermitian-partitions)
details these finite fixtures, visual checks, the existing Plotly Pause cancellation
event, and the host's lack of live kernel sockets. Prior checks below remain
historical evidence; the existing eight notebooks were not rerun for this addition.

## Snapshot ownership and shared indexing

- **74 tests pass.** Nine new tests cover external array/container aliasing,
  immutable field elements and references, exact NumPy integer inputs, validated
  internal updates, unchanged-buffer sharing, captured history, and independent
  coordinate oracles for all three axes. Large positive and negative fiber shifts,
  repeated gathers, tiling, concatenation, occurrence policies, and budgets are checked.
- The reference example retains all results. Both the committed baseline workspace
  and freshly exported workspace reopen; every saved root reproduces its serialized
  result under reevaluation, and JSON round trips are exact.
- All eight notebooks rerun their 77 code cells in fresh in-process IPython
  sessions, including videos and captured-state assertions. Notebook sources remain
  cleared. Live kernel sockets are unavailable on this host, as documented below.
- The [recorded comparison](docs/reviews/2026-09-ownership-indexing-probes.json)
  uses the same diagnostic against merged core `0b7d61c` and the refactored working
  tree, with both source digests recorded. For 2,000 items and 24 moves:

  | Measure | Merged baseline | Refactored |
  | --- | ---: | ---: |
  | Retained snapshots | 26 | 26 |
  | Integer-value buffers | 26 | 1 |
  | Attribute buffers | 52 | 2 |
  | Position buffers | 25 | 25 |
  | Value/attribute array storage | 1,248,000 B | 48,000 B |
  | Peak traced allocations during evaluation | 8.2 MB | 6.9 MB |
  | Median evaluation time, three runs | 54 ms | 42 ms |

The array-storage count excludes Python scalar objects, references, and metadata;
the traced peak includes allocations during one evaluation, excluding the prebuilt
definition. Timing and peak memory describe this fixture on one host. Internal
node-only updates share contents, positions, and all fields; public replacement
still copies. Separate evaluators and saved files do not deduplicate buffers.
No operation version or saved schema changes in this pass.

## README lesson gallery

Eight 960 × 600 PNG previews were exported from the freshly executed lessons,
using Plotly.js in Chromium with HTTP(S) requests blocked. All eight loaded and
exported without page errors. Their figures, selected frames, camera framing,
and README links were checked; together the PNGs are about 0.5 MB. The
[export recipe](docs/images/lessons/README.md) preserves the source selections.
This is a static export check, not a repeat of the full playback regression.
The optional Kaleido batch route is documented but was not used on this host.

## First core refinement

- **65 tests pass**, including ten new regressions for scoped Boolean incidences,
  typed selection, nested/scalar bindings, empty domains, failure isolation, graph
  and captured-history round trips, ordered contributors with signed weights,
  prepared/reversed motion, and the independent field interpreter.
- `python3 examples/discovery.py --out build/example-output` retains all reference
  values. The committed baseline workspace reopens, and reevaluating its saved
  definitions reproduces every serialized result exactly. Legacy Icarus import and
  pending-redo tests remain in the suite.
- All seven README Python blocks run in sequence. All eight notebooks execute
  their 77 code cells in fresh IPython processes, including MP4 exports and saved
  investigations. Source notebooks retain cleared outputs. See the host limitation
  and playback results in [notebooks/VALIDATION.md](notebooks/VALIDATION.md).
- The [refactor diagnostic](docs/reviews/2026-09-core-refactor-probes.json) records
  the working tree's core-source digest and its base revision. At 2,000 one-item
  groups, median evaluation time is about 0.027 s, versus about 0.50 s in the
  [baseline](docs/reviews/2026-09-core-design-probes.json). Contributor assembly is
  now one pass, with exact contributor ordering and zero groups retained.
- The captured 200-item transition prepares correspondence once during validation;
  21 forward and 21 reverse samples perform no additional preparation. Motion
  regressions also check duplicate gathers through several ancestors, fades,
  incidence membership, frozen path inputs, and sampling without source execution.

The timing comparison describes this finite fixture on one host. At that stage,
snapshot sharing and per-target driver-alignment evidence remained separate work. Prepared
tracks add retained presentation data per transition; they are rebuilt from saved
snapshots on reopening. Schema-1 and legacy imports remain supported; executing
the new `incidence_boolean` operation requires the updated evaluator.

## Reproduce

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -e .
python3 -m unittest discover -s tests -v
python3 examples/discovery.py --out build/example-output
```

Baseline observation: **30 tests passed**, with no test failures. Editable installation and a wheel build also succeeded. All six then-existing Python code blocks in README.md were executed in sequence successfully. Runtime needs NumPy; tests require no extra test framework. The current refactor results appear above.

The original v0.1 archive's exported workspace was also loaded directly: all JSON data except the renamed format identifier was preserved on re-export, and its pending redo executed successfully. At that original release, the numerical, expression, model, and motion modules matched the baseline source after accounting for the package docstring rename.

Packaging check:

```sh
python3 -m pip wheel --no-deps --no-build-isolation . --wheel-dir dist
```

This command assumes setuptools and wheel are available in the build environment. It produced `kaleion-0.1.0-py3-none-any.whl`. The source ZIP excludes temporary environments, caches, and build outputs.

## Mathematical and construction fixtures

| Fixture | Verified result |
| --- | --- |
| Quotient incidence and Gather/Roll | For all 144 pairs 2 ≤ a,b ≤ 13, row counts equal floor(ai/b) and transformed values equal (ai+bj) mod ab |
| Non-coprime row mapping | Repeated sources are allowed by Gather; occurrences remain distinct; invalid Permute fails |
| a=11, b=7 counts | `[0,1,3,4,6,7,9]`; zero group and 11-item population retained |
| a=11, b=7 gathered/rolled first column | `[0,11,22,33,44,55,66]` |
| Column counts | `[0,0,1,1,2,3,3,4,5,5,6]` |
| Empty fibers | A 3-by-0 declared matrix counted for each i gives `[0,0,0]` |
| Count reuse | Counts receive another lens/reduction; changed placement preserves contributors |
| Measurement interpretation | Changing a count's label preserves its graph derivation without claiming the changed label is the original cardinality |
| General bindings | Count values drive scattered 3D positions, labels, and a spiral constructor argument; driver ordering does not change keyed results |
| Missing/duplicate driver keys | Explicit dependent failure, with independent results retained |
| Spiral | Contiguous nonoverlapping walk, completed rectangular prefixes, structural roles independent of later movement |
| Composite sweep through 36 | n=1 through 17 retains exactly the 24 composites, without a primality predicate in the construction |
| Backward sweep | Smaller requested intervals discard later-case retained matches |
| Extension matrices | E[7→11], E[11→7], E[7→7] built from shared Grid, Concat, Tile, and Gather operations |
| Lookup and Gather | Pointwise lookup commutes with the same fixed gather in the supplied fixture |
| 3D incidence | x=0 selects 16 points from a 4-by-4-by-4 lattice |
| Young filling | Valid partition indices and filling; no automatic standard-tableau assertion |
| Integer arithmetic | Values around 2**80 are transformed, squared, and summed without int64 overflow; exact integer floor/ceil remain exact |
| Invalid numerical work | Non-Boolean predicates, noninteger labels, invalid addresses, nonpositive moduli, and excessive powers fail explicitly |

## State, history, and motion

| Fixture | Verified result |
| --- | --- |
| Symbolic definitions | Expression truth coercion and ambiguous construction equality fail; typed pipelines evaluate correctly |
| Source ownership | Mutating constructor input arrays does not mutate retained definitions/results |
| Operation graph | JSON round trip preserves definition identity and results; a dependency cycle is rejected |
| Local parameter cases | Shared definitions evaluated at different local n values do not contaminate sibling caches |
| Curved reverse motion | Undo samples equal forward samples at 1−t for both coordinates and opacity |
| Lens edit | Before/after membership pairs and reversed fraction preserve highlight-transition semantics |
| Lossy edits | Duplicate Gather, Reduce, and replacement with zeros restore exact prior snapshots |
| Document changes | Creation, removal, parameter edits, and restoration are undoable; a new edit clears redo |
| Captures | Earlier observations retain their original parameters, values, contributors, and provenance |
| Failure | Failed branches leave unrelated roots usable; undo restores the prior state |
| Invalid path | Endpoint-invalid motion is rejected without committing the workspace edit |
| Saved history | JSON preserves pending redo, custom curved paths, labels, and contributor provenance |
| Rename compatibility | Legacy `icarus-python` schema 1 workspaces preserve exact state/history and re-export as `kaleion-python`; unknown formats remain rejected |
| Empty geometry | An empty 3D arrangement retains its coordinate dimension through JSON |

The runnable example exports 21 forward and 21 reverse frames for an arc-driven 3D displacement. It also writes a complete portable workspace and a standalone operation graph.

## What this evidence does not establish

These are finite executable fixtures, not proofs for all possible parameters, expressions, or future observations. Browser and renderer checks are recorded separately above and in [notebooks/VALIDATION.md](notebooks/VALIDATION.md). No GPU/autodiff backend, external proof system, or existing repository migration was exercised. There is no performance or usability claim for arbitrary recursive programs; the general recursive authoring mechanism remains future work.

The reference evaluator uses exact integer contents and floating-point geometry. Reversal compares the same recorded path samples; it does not establish that floating-point geometry represents exact real arithmetic. Process isolation, asynchronous cancellation, streaming extents, and compressed persistent history are also outside this release.
