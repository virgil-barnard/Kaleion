# Project status and next milestone

Assessment: December 25, 2026, against merged `main` at `4ccb6c2`.
This is the current priority guide; the longer design studies retain their
historical decisions and possible extensions.

## Goal

Help a person discover mathematics by constructing arrangements, declaring
relations, deriving measurements, and using those measurements to drive other
constructions and recorded motion. Every result should remain explainable through
its actual inputs, exact finite evidence, and saved history.

Success means a person can investigate a new question with the shared vocabulary.
Adding another prepared lesson or proving another isolated lemma is useful only
when it advances that ability.

## Current state

| Area | Delivered | Remaining limit |
| --- | --- | --- |
| Python reference core | Symbolic definitions, exact integer evaluation, explicit identity and keyed reads, measurements, captured provenance, save/reopen and undo | Bounded CPU reference implementation; no general GPU backend or interruptible job runtime |
| Canvas | A continuous authoring scene, parameter cases, measured transformations, evidence inspection, exact comparisons, palettes and saved questions | Experimental local host from a source checkout; not a deployed or packaged end-user application |
| Learning material | Twelve notebooks, eighteen worked canvases plus a blank canvas, a from-blank walkthrough | Prepared examples and automated checks do not demonstrate uncoached transfer to unfamiliar tasks |
| Statements and proof assistance | Supported integer expansion, explicit assumptions and obligations, optional Z3 checks, strict Lean exports, one checked order-indicator proposition | Neither the translator nor the full quotient construction is proved; solver results and finite agreement remain distinct from checked proofs |
| Verification | Existing Python regressions and current JavaScript/browser gates | Before this correction, GitHub ran only a narrowly triggered Lean workflow; physical-touch and accessibility trials remain open |

The architecture still supports the goal: definitions, evaluation, evidence,
history, motion and presentation have separate contracts. The immediate gap is
making the existing discovery path reproducible and understandable. A new core
operation is not justified by this assessment.

## Corrections in this increment

- Automate Python tests, discovery exports, wheel installation, optional adapter
  checks, pure JavaScript contracts and the existing canvas/tutorial browser
  gates on pull requests and `main` pushes.
- Bind the Lean job to the Python checks that regenerate its exact committed
  challenge, and include the generator's dependencies in its trigger.
- Put installation, canvas launch and the first walkthrough near the top of the
  README. Direct ordinary exports to ignored `build/`, preserving reference files.
- Identify current browser gates separately from retired interface experiments;
  correct the checker description and stale tutorial counts.

See [VALIDATION.md](../VALIDATION.md) for observed results and environment limits.
Workflow definitions describe future automation; they are not evidence that a
hosted run has already passed.

## Next milestone: one complete discovery investigation

Use [From a count to a movement](CANVAS_TUTORIAL.md) as the reference task. Then
ask an author to repeat the choices on an unfamiliar small relation using the
same controls. Record instructions needed, blocking controls, incorrect
interpretations, and the saved investigation. Preserve failed attempts too.

| Acceptance step | Evidence to retain |
| --- | --- |
| Construct a parameterized domain and relation from blank | Explicit domain, parameter values and predicate, rather than a loaded answer |
| Count fibers and use those counts to move an independent object | Declared driver keys; a retained zero-count fiber as well as nonzero counts |
| Follow one moved item to its measurement and contributors | Correct source capture and empty/nonempty contributor sets |
| Compare against an independently built formula | Declared expected keys; missing data distinguished from a numerical discrepancy |
| Change a parameter or assumption | A fresh comparison, including a deliberately failing case and its witness |
| Save, close, reopen, undo and replay | Preserved exact results and evidence; replay does not recalculate the mathematics |

The current automated gates cover portions of this route. Completion also
requires an observed human task: begin with the walkthrough, then use an unfamiliar
predicate without step-by-step coaching. Do not interpret a browser-script pass
as evidence of learnability, physical-touch usability or screen-reader access.

## Order of further work

1. Run the corrected checks on GitHub and keep failures actionable. Branch
   protection was disabled at assessment time; once the check names and hosted
   runs are established, select required checks with the maintainer before changing
   repository enforcement.
2. Observe the investigation above, fix the first demonstrated authoring or
   explanation obstacle, and repeat the unfamiliar task. Keep the evaluation and
   capture contracts stable while changing controls.
3. Extend the vocabulary only when a concrete blocked construction needs it.
   Scalar-constructor evidence and reusable constructions are candidates, not
   commitments to add unrelated primitives.
4. Continue formal proof assistance as an optional research track, preserving
   exact statement identities and honest proof status. Its progress does not
   replace the authoring milestone.

No release or general usability claim follows from merging this correction.
