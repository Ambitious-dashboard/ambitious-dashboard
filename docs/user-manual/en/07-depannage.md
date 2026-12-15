# Troubleshooting <a id="depannage"></a>

This chapter lists the messages the plugin shows when something is wrong, and what you can try. Each tip is a lead, not a guarantee: several cases have not been reproduced in SimHub (see [Functions and status](91-fonctions-statuts.md#fonctions-statuts)). Technical words are in the [glossary](90-glossaire.md#glossaire).

## First of all <a id="depannage-avant"></a>

1. **Reread the message on the page.** The plugin's texts almost always say what happened and whether anything was changed ("Nothing was changed" is common).
2. **Restart SimHub.** Several messages recommend it.
3. **Note the plugin version**, shown at the top right of the window ("v" followed by the number). You will need it to report a problem.
4. **Back up your data folder** `%LocalAppData%\AmbitiousDashboard\` (with SimHub closed) before trying heavier operations.
5. The plugin never closes or restarts SimHub by itself, except for an update you confirmed (see [Updates](06-mises-a-jour.md#mises-a-jour)).

## The plugin does not show up or reports a problem <a id="depannage-plugin"></a>

If the plugin does not appear at all in SimHub, go back over the steps of the [Installation](02-installation.md#installation) chapter.

### "The interface could not be displayed" <a id="depannage-interface"></a>

The plugin window shows a simple message in place of the pages, with a "Detail for support" line. The interface could not be built.

- Restart SimHub, then reopen the plugin.
- If the message comes back, note the "Detail for support" line and report it (see [Report a problem](#depannage-signaler)). The detail is also written in the log.

### "The plugin could not start" or "The plugin ran into a problem" <a id="depannage-demarrage"></a>

A banner says: "Try again after restarting SimHub."

- Restart SimHub and see whether the banner goes away.
- Otherwise, find the plugin log (see [Log](#depannage-journal)) and attach it to your report.
- On the Buttons page, the same situation looks like this: "Initialization failed: this part of the plugin could not start."

### A page is empty <a id="depannage-page-vide"></a>

The **Settings** page groups Installation, Updates and Languages (see [Settings](04-pages.md#page-settings)). If a section shows "Nothing to show yet", that is normal: nothing is broken.

## The dashboard <a id="depannage-dashboard"></a>

### The dashboard does not appear in the SimHub list <a id="depannage-dashboard-absent"></a>

1. Open Settings, **Installation** section: the state should be "Up to date" (see [Installation](04-pages.md#page-install)).
2. If the dashboard is installed but missing from the SimHub list, **restart SimHub yourself**: the plugin never closes or restarts it when installing the dashboard.
3. The dashboard must then be **assigned to your device** (screen or wheel) in SimHub, under "Devices". The Installation section of Settings gives these steps, flagged as indicative: SimHub's screen may vary with your device.
4. After a dashboard update, redo this assignment: the folder name carries the version number.

### The Modified, Corrupted and Outdated states <a id="depannage-dashboard-etat"></a>

The Installation section of Settings compares the installed dashboard with the one shipped with the plugin.

| State shown | What it means | What you can do |
|---|---|---|
| Not installed | The dashboard is not in SimHub yet. | **Install**, then **Confirm**. |
| Up to date | Identical to the plugin's version. | Nothing. |
| Modified | You edited it in Dash Studio. | **Keep my version**, or **Repair (keeps a copy)**: a dated copy of your version is made before the original is restored. |
| Corrupted | Some files are missing or unreadable. | **Repair**. |
| Outdated | An older version is installed. | **Update**: the new one installs next to it, the older ones and their edits stay in place. |
| Not checked | The state could not be read. | Click **Check**. |
| Invalid archive | The dashboard shipped with the plugin is damaged. | Reinstall the plugin. |

Backups are in the data folder, under `backups\`; the "Open backups folder" button leads there.

### Folder not found or insufficient rights <a id="depannage-dashboard-droits"></a>

- **"Folder not found"**: SimHub was not detected or its DashTemplates folder does not exist. Use **Open in SimHub**: the plugin writes the dashboard file to `%LocalAppData%\AmbitiousDashboard\import\`. If nothing opens, the message gives the file path and the "Open folder" button; import it yourself with "Dash Studio > Import".
- **"Cannot write to the SimHub folder"**: "Restart SimHub as administrator to install the dashboard." The "Show how" button details the procedure. Installation is then disabled, but "Open in SimHub" stays possible.

### Some values show "—" <a id="depannage-valeurs"></a>

The dash "—" means "value unavailable", not zero. This happens, for example:

- when no game is running, or in the game menus;
- when the car does not have the data (no battery on a car without a hybrid system);
- when the NeoRed plugin, which supplies Le Mans Ultimate data, is absent or inactive: check it on the Installation section of Settings ("Present" does not guarantee that you enabled it in SimHub);
- when you chose, in the Studio, a source the car does not provide.

The dashboard is designed never to show "0" in place of a missing value; this is to be proven in acceptance testing. If you see a misleading "0", report it.

### My Studio settings do not show in game <a id="depannage-reglages"></a>

- Check that the Studio page says everything is saved: a change is applied only after **Save**.
- Check that the Ambitious dashboard shown on your device is the one of the installed version and resolution.
- Check the **class profile** you set and the one that applies to your car ([Car](04-pages.md#page-vehicle) page).
- A setting greyed out as "NOT AVAILABLE ON THE WHEEL" does not act on the wheel.
- The preview is drawn: it can differ from the real rendering.

## Car and class <a id="depannage-voiture"></a>

- **My car keeps the "Default" profile**: no rule recognises it. On the Car page, the rule tester lets you type a car name to see which rule wins, and "Add a rule" adds one (see [Car](04-pages.md#page-vehicle)).
- **LMP2, LMP3, LMGT3 and Nascar classes**: the exact names sent by the game are still to be confirmed. The built-in catalogue holds only one measured car.
- **Rule import refused**: the message says the file is not a valid list of rules, holds too many rules, comes from a newer version (update the plugin) or cannot be read. In all these cases nothing is imported; a safety copy of your rules is made before any accepted import.

## The buttons <a id="depannage-boutons"></a>

| What you see | What it means | Lead |
|---|---|---|
| "No button press received yet" | No press has reached the plugin yet. | In SimHub, keyboard controls are turned off by default: turn them on in Controls and events if you want to use a key. |
| "Map the buttons in SimHub" | The mapping control is not available in the page. | In Controls and events, map your button to the action whose name is shown on each line. |
| "Turn the long press on" | With the single-button option, the long press returns to the master screen. | Turn the long press on in the settings of the page. |
| "Long press unavailable" | "The long press is unavailable with this version of SimHub: the short press acts at the press", or SimHub did not accept the press and release inputs. | The short press keeps working; check the SimHub version and report it. |
| "SimHub did not accept everything" | For example: "SimHub refused to register the actions: the buttons cannot be mapped. The details are in the log." | Restart SimHub; if it continues, attach the log to your report. |
| "Settings not saved" | The page settings could not be written. | Free some space or check the rights of the data folder, then try again. |

The wheel buttons, the long press and the display of the requested screen on the wheel are **to be proven in acceptance testing**. SimHub's keys and buttons depend on your set-up: if a button does not appear in SimHub's list, note the SimHub version and report it.

## The Studio <a id="depannage-studio"></a>

### Saving is impossible <a id="depannage-studio-enregistrement"></a>

The Studio always keeps your changes when saving fails:

- "The disk is full: nothing was saved. Free some space and try again; your changes are kept."
- "Access to the data folder was refused: nothing was saved. Your changes are kept."
- "Disk error: nothing was saved. Your changes are kept, try again."
- "The profile is read-only: nothing was saved." (a profile from a newer version of the plugin: update the plugin)
- "This car profile no longer exists: nothing was saved."

Click **Try again** once the cause is fixed.

### Import or picture refused <a id="depannage-studio-import"></a>

- **Profile file**: "This file is not an Ambitious profile file", "This file is damaged", cannot be read, or comes from a newer version (update the plugin). In these cases nothing is imported.
- **Import stopped**: the message gives the backup file to import to go back.
- **Picture**: only PNG or JPEG files of 10 MB at most and 4096 pixels at most on each side are accepted. A missing, unreadable or damaged file is refused and nothing is added.

### An alert does not show, or is cut <a id="depannage-alertes"></a>

- Check its switch in Studio, **Alerts** tab.
- One alert shows at a time, flags before settings; nothing shows on the Idle and ignition off screens, or without the game.
- A line wider than its frame is cut: reduce the text size.
- A lasting alert (low fuel, low battery) hides the lap review.

### My wheel is "Not connected" or "Screen not linked" <a id="depannage-volant"></a>

- Check in SimHub's "Devices" that SimHub sees the wheel's screen.
- Do the link again when the plugin offers it ("Link").
- The live connection state has not been proven with several wheels: report it if it is wrong.

## Updates <a id="depannage-maj"></a>

### Error messages <a id="depannage-maj-erreurs"></a>

| Message | Lead |
|---|---|
| "No connection. Check your network, then try again." | Restore the connection, then click **Try again**. The rest of SimHub stays usable. |
| "GitHub limits the number of requests. Try again in a few minutes." | Wait a few minutes. |
| "The server took too long to answer." or "The server has a problem." | Try again later. |
| "No published version was found." | Nothing is published on the chosen channel. Try again later, or download the latest version from the releases page. |
| "This version is older than the one you already have or have already seen. The update is refused." | Deliberate protection: the plugin does not go backwards by itself. |
| "File refused: it does not match the published checksum or size…" | The file is deleted and nothing is installed. Try again; if it repeats, report it. |
| "The update information is damaged" or "Update not understood: this plugin does not know this format" | Nothing is changed. A newer version of the plugin may be needed. |
| "The update folder cannot be written…" | Free some space or check the rights of your folder. |
| "SimHub too old" | "Update SimHub first, then check again." |
| "This folder needs administrator rights." | See [Administrator rights](06-mises-a-jour.md#mises-a-jour-admin). |
| "The update assistant is missing from the plugin folder" | Nothing is changed. The plugin files are incomplete: reinstall the plugin with the published installer, or by copying the three files of the version again (see [Installation](02-installation.md#installation-manuelle)). |
| "Something unexpected happened. Nothing was changed." | Attach the log to your report (see [Log](#depannage-journal)). |
| "Local test source" banner | Updates come from a test folder on this PC, not from GitHub. This banner does not appear in normal use. |

### Interrupted update <a id="depannage-maj-interrompue"></a>

If the badge says "Recovery needed" or "Failed, previous version restored", or if the page mentions an interrupted update, follow the directions in [If the new version fails to start](06-mises-a-jour.md#mises-a-jour-echec). The **Open the copies folder** button shows the safety copies.

## Log <a id="depannage-journal"></a>

The plugin log is written in the data folder, under `logs\`. Attach it to your report when you are asked for details.

## Report a problem <a id="depannage-signaler"></a>

The plugin's code is not public: the way to report a problem is a **ticket** on the public repository, at [github.com/Ambitious-dashboard/ambitious-dashboard/issues](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). It is not possible to propose code there.

In your ticket, give:

- the plugin version (top right of the window) and the SimHub version;
- what you were doing, what you expected and what happened;
- the exact text of the message shown;
- if useful, the plugin log.

**Put no sensitive information in a public ticket** (Windows account name, personal path, identifier). No contact e-mail address is offered to date.
