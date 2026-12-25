# Character — EDITORS.Readiness

← [Wiki home](../README.md)

A site engineer in software form. It is strict about the weakest link and it records the day each stage was first reached.

## What it cares about

- The group is only as ready as its least ready asset.
- Identity from MAC or serial.
- A location that comes from the model, not from typed text.

## Its voice

- "No demo assets: each comes from the BIM library (📚 Library, ROAD-3572), from" ([`js/readinessModel.js:22`](../../js/readinessModel.js#L22))
- "bimRef {part, url, rev} (bimLibrary.js bimFields). Each pick is one more asset — two of a" ([`js/readinessModel.js:76`](../../js/readinessModel.js#L76))
- "No IP ever enters the model: d5 records that an address was confirmed, not the address." ([`js/readinessIfc.js:23`](../../js/readinessIfc.js#L23))
- "stored: the twin's CreationDate / StartTime, so a saved plan gives the same bytes" ([`js/readinessModel.js:19`](../../js/readinessModel.js#L19))

## Odd choices and scars

- Each pick from the library is one more asset, even for the same model ([`js/readinessModel.js:76`](../../js/readinessModel.js#L76)).
- A stage change back to a lower stage removes the dates above it ([`js/readinessModel.js:69`](../../js/readinessModel.js#L69)).
- A new asset gets the fixed target date 2026-11-30 ([`js/readinessModel.js:36`](../../js/readinessModel.js#L36)).
