# Contracts — EDITORS.Readiness

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "readiness_rollup", schema: "apk.readiness/2", id, planName, createdOn, source, devices: [{id, name, location, stage, targetDate, gid?, mac?, serial?, maker?, bimId?, bimRef?, ifcClass?, reached?}]}` ([`js/readinessModel.js:145`](../../js/readinessModel.js#L145)).

## Stages and rollup

`d0` Unstaged, `d1` Delivered, `d2` Mounted, `d3` Cabled, `d4` Powered, `d5` IP Assigned, `d6` Firmware Updated, `d7` Configured, `d8` Air Ready ([`js/readinessApp.js:19`](../../js/readinessApp.js#L19)). The group stage is the minimum; percent is the average rank over 8 ([`js/readinessApp.js:41`](../../js/readinessApp.js#L41)). `estimateTimeToAir` ([`js/readinessApp.js:92`](../../js/readinessApp.js#L92)).

## IFC twin

An `IfcWorkSchedule` with one `IfcTask` for each device, status `<code> <name>` and `APK_Readiness.StageCode`, written over the opened rig ([`js/readinessIfc.js:44`](../../js/readinessIfc.js#L44), [`js/readinessIfc.js:158`](../../js/readinessIfc.js#L158)). The GlobalId comes from MAC or serial, never from an IP address ([`js/readinessIfc.js:35`](../../js/readinessIfc.js#L35)).

## HTTP and library

`GET /api/bim/bench.ifc` for Open Bench. The library picker comes from `/APK%3AOS/system/bim/library/picker.js` and returns `[{bim, ref}]` ([`js/bimLibrary.js:21`](../../js/bimLibrary.js#L21)). Drag data type `application/x-apk-bim` ([`js/bimLibrary.js:26`](../../js/bimLibrary.js#L26)).

## Config

`config/discovery.json` key `kinds`; an empty list shows all ([`config/discovery.json:3`](../../config/discovery.json#L3)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `readiness_rollup`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/readinessApp.js:131`](../../js/readinessApp.js#L131)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:3`](../../display.json#L3)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |
| ISO 8601 | dates in the block and the schedule |

## Other contracts

| Item | Contract | Kept by |
|---|---|---|
| exports | `READINESS_STAGES`, `readinessLabel`, `stageRank`, `calculateGroupReadiness`, `readinessBadge`, `readinessTitle`, `estimateTimeToAir` | [`js/readinessApp.js:19`](../../js/readinessApp.js#L19) |
| IFC sets | `APK_Readiness.StageCode`, `APK_Identity` (IdentityKey, MacAddress), `Pset_ManufacturerOccurrence.SerialNumber` | [`js/readinessIfc.js:75`](../../js/readinessIfc.js#L75) |
| display registration | also `id`, `role`, `route` `#/editors-readiness`, `topic` `APK.audio/Gui/Display/Readiness` | [`display.json:2`](../../display.json#L2) |
| table | APKTable ids `readiness-assets`, `readiness-discovered` | [`js/readinessApp.js:314`](../../js/readinessApp.js#L314) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: display.json, config/discovery.json, js/readinessModel.js, js/readinessApp.js, js/readinessIfc.js, js/ifc/ifcOut.mjs (same bytes as EDITORS.RACI).

Not read: js/bimLibrary.js, index.html, css/theme.css, package.json, tests/*, README.md (js/ifc/apk-ifc.mjs is generated).

Rows above that concern the files that were not read were not re-checked.
