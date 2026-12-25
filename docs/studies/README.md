# Browser study gates

For the current UI, run `node docs/studies/check-continuous-canvas.cjs` with
Playwright and Chromium available. It starts its own local Python host; optional
arguments are an existing origin and an output directory. `KALEION_PYTHON`,
`KALEION_PLAYWRIGHT_MODULE` and `KALEION_BROWSER_OPTIONS` support an existing local
runtime. Core tests do not require a browser.

## Offline model checks

These need Node but no browser or Python host:

```sh
node docs/studies/check-scene-model.mjs
node docs/studies/check-color-model.mjs
node docs/studies/check-comparison-record.mjs
```

They check geometry and lossless view documents, exact integer color scales and
view-format compatibility, and versioned finite questions with exact capture
identities and explicit expansion choices. They do not exercise browser controls.

## Current browser gates

Run each with `node docs/studies/<filename>` from the repository root. All use
the optional runtime configuration described above.

| Script | Main contract exercised |
| --- | --- |
| `check-continuous-canvas.cjs` | Creation, relations, measurements, comparison, coverage, captured evidence, replay, view state and the current single-canvas shell |
| `check-relation-notation.cjs` | Short rules and text/control conversion across modular, lattice and binary projective incidences; invalid drafts and delayed parsing |
| `check-field-guide.cjs` | Captured-field exploration and draft retention |
| `check-canvas-tutorial.cjs` | Introductory workflow from blank, catalog controls, measured motion, contributor inspection, exact comparison and save/reopen |
| `check-division-motion.cjs` | Measured displacement, cyclic reindexing, Euclidean shear, saved division canvases and a modular-composition counterexample |
| `check-reindexing.cjs` | Measured contents, repeat/truncate/join, copied parents, guarded 3D address maps, failure isolation and reversed copy paths |
| `check-residue-fibers.cjs` | Measured fiber ranks, kernel motion, scalar-driven repetition, parameter cases and comparisons |
| `check-colors-equality.cjs` | Themes, exact color limits, successful/failed saved comparisons, evidence navigation and exact document preservation |
| `check-statements.cjs` | Quotient indicators, parameter scope, assumptions, total sums, 3D expansion, invalid formulas and versioned question save/reopen |

Several gates include keyboard operation and narrow emulated-touch layouts.
Passing those checks does not establish physical-touch, screen-reader or
uncoached-user usability.

## Historical browser studies

The following scripts target earlier controls, including the removed Focus
surface and mode toolbar: `check-touch-study.cjs`,
`check-construction-studio.cjs`, `check-spatial-workspace.cjs`,
`check-shared-scene.cjs`, `check-relation-workbench.cjs`,
`check-construction-inspector.cjs`, and `check-saved-canvases.cjs`.
Use the corresponding historical implementation (the pre-reset studio is at
commit `19928e6`) to reproduce those studies. They are not acceptance gates for
the current shell. Their mathematical contracts continue in Python tests and the
current browser gates above.
