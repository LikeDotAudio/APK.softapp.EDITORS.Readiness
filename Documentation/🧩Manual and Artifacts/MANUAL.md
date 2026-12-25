# Equipment Readiness — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to follow each hardware asset through commissioning, from stage D0 Unstaged to stage D8 Air Ready. The app shows the group stage, the percent and the network state.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- The BIM library supplies the assets. **Open Bench** needs `/api/bim/bench.ifc`.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Equipment Readiness**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Equipment Readiness](../%F0%9F%93%B8Shots/readiness.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. A new plan has no assets.*

| Area | Contents |
|---|---|
| Top bar | Plan name, Open, Open Bench, Discovered, Save & Return, close |
| Figures | Completion level, bottleneck stage, assets in flight, estimated time to air |
| Asset table | Asset number, model, location, stage, target date and network state |
| Table buttons | Mark All Air Ready and Library |

## Operate the app

### Add assets

1. Select **Library**, or press Ctrl+Shift+L.
2. Select one or more parts.
3. As an alternative, select **Open Bench** or open a rig `.ifc` file.
4. As an alternative, select **Discovered**, then add a device from its row.

### Record progress

1. Select the stage D0 to D8 on the asset row.
2. Read the bottleneck stage. It is the lowest stage of all assets.
3. **CAUTION:** The next step changes every asset. There is no undo.
4. Select **Mark All Air Ready** only after you test all assets.

### Save and open

1. Select **Save & Return**.
2. Select **Open** to read a `.json` or `.ifc` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| **On the network** shows that there is no MAC or serial | The asset came from the library | Add the asset from Discovered to give it an identity. |
| An asset shows `dead` | The bus does not see its MAC or serial | Make sure that the device is on the network. |
| You cannot change the location | The asset came from a rig model | Change the location in the model, then open it again. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |

## Limits

- The time to air is a simple estimate: half a day for each ten percent of work that remains.
- An empty plan shows 0 percent and about 5 days.
- The model records the confirmation of an IP address. It does not record the address.
