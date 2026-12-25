# Architecture — EDITORS.Readiness

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/readinessApp.js` | stages, rollup, estimate and the screen |
| `js/readinessModel.js` | assets, stage dates, block |
| `js/readinessIfc.js` | plan to IFC work schedule and back |
| `js/bimLibrary.js` | the shared library picker client |
| `js/ifc/` | IFC codec shared with BOM and RACI |

## Flow

Assets come from the library, the bus, a rig file or a block. Stage edits record dates. Save writes the block or the `.json` and `.ifc` pair.

## Tests

`npm test` runs node's test runner. The tests are in `tests/`: model, discovery, library, CAD block and IFC round trip.
