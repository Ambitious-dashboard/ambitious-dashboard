# Installation <a id="installation"></a>

This chapter explains how to set Ambitious Dashboard up.
The normal procedure is the Windows installer, published on the [releases page](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases) of the public repository. Copying the files by hand remains possible.

## Before you start <a id="installation-avant"></a>

1. Check that SimHub is installed. The product is tested with SimHub 9.13.5.
2. Close SimHub.
3. If you already have a plugin data folder, back it up. It is here: `%LocalAppData%\AmbitiousDashboard\`.
4. Find the SimHub folder. It is the one that contains the file `SimHubWPF.exe`.

## What exists to date <a id="installation-etat"></a>

Each stable version is published on the releases page of the public repository. Here is what you find there.

| Item | State |
|---|---|
| Plugin installer (`AmbitiousDashboard-<version>-setup.exe`) | Published. It is not signed: Windows may show a warning. It includes NeoRed LMU Data Plugin |
| Dashboard (`Ambitious.Dashboard.<version>.simhubdash`) | Published. It is also bundled in the plugin, which installs, uninstalls and repairs it |
| Checksums (`SHA256SUMS.txt`) | Published: one SHA-256 checksum for the installer and one for the dashboard |
| Built-in update files | Published with the signed manifest (`latest.json`): the plugin downloads them itself, after your confirmation |
| Fallback archive (.zip) | Not published. The manual copy uses the three plugin files from the releases page |
| Beta versions | A beta can be published as a pre-release on the releases page, for manual download. It comes before the stable version and has the same number |

Installation, update and uninstallation with the installer were tried by the maintainer for 0.4.2. The on-screen choices of the installer (SimHub folder, keeping or deleting your settings at uninstall) are still described by the installation script.

## Installing the plugin by hand <a id="installation-manuelle"></a>

Take the three plugin files from the stable version's page (the same ones used by the built-in update). The steps below copy them into the SimHub folder.

### The three files <a id="installation-fichiers"></a>

| File | Role |
|---|---|
| `User.Ambitious.dll` | The plugin itself |
| `Ambitious.Core.dll` | The core of the plugin |
| `AmbitiousUpdater.exe` | The helper that replaces the files during an update |

The three files go together.
Do not copy a single file on its own.

The dashboard (`.simhubdash` file) is also attached to the version. It is only a spare (step 6): the plugin already contains it.

### Step by step <a id="installation-pas"></a>

1. Close SimHub. Make sure it is gone from the Windows notification area.
2. Download the three plugin files into a folder of your choice.
3. Right-click each of the three files, then "Properties". If an "Unblock" box is shown at the bottom, tick it and confirm. See [Windows warnings](#installation-windows).
4. Copy the three files to the root of the SimHub folder, next to `SimHubWPF.exe`. That folder often needs administrator rights: accept the Windows prompt. Replace the existing files.
5. Start SimHub and enable the plugin: see [Enabling the plugin in SimHub](#installation-activer).
6. In the plugin, Settings, Installation section, install the dashboard: see [Installing the dashboard](#installation-dashboard). Only if that section does not work, import the `.simhubdash` file of the version into SimHub by hand.

### Windows warnings <a id="installation-windows"></a>

The files and the installer are not signed. Windows may react in two ways.

- Windows may show a SmartScreen-type warning when you open an unsigned file. That would be expected, not a sign of a problem.
- Windows may mark the extracted files as coming from the Internet. The "Unblock" box in Properties (step 3) then removes that mark. Without this step, SimHub might refuse to load the plugin.

If you see another warning, or if the plugin is not loaded, open [Troubleshooting](07-depannage.md#depannage).

### Checking the files (optional) <a id="installation-hash"></a>

The version comes with a `SHA256SUMS.txt` file that gives the SHA-256 checksum of the installer and of the dashboard.
Compare the checksum of a downloaded file with that list, for example with `certutil -hashfile <file> SHA256` in a Windows terminal.
A checksum proves that a file is not damaged or truncated. It does not prove who made it.

## Enabling the plugin in SimHub <a id="installation-activer"></a>

1. In SimHub, open "Add/remove features".
2. Enable the entry "Ambitious Dashboard".
3. Restart SimHub if SimHub asks you to.
4. In SimHub's left menu, open the entry "Ambitious Dashboard".
5. You should see the plugin header and its tabs: Studio, Controls, Car, Settings, plus "Assistant" while a first-start step is missing. Installation, Updates and Languages are sections of Settings.
6. The version number is shown at the top right, in the form "v…".

If the interface does not appear, open [Troubleshooting](07-depannage.md#depannage).

## Installing the plugin the dashboard depends on <a id="installation-dependances"></a>

### Why it is needed <a id="installation-dep-pourquoi"></a>

The dashboard uses Le Mans Ultimate data supplied by the LMU_NeoRedPlugin plugin (NeoRed LMU Data Plugin).
This plugin is the work of **Haagel**: [official page](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/).
In Ambitious Dashboard, it is marked "required".
Ambitious Dashboard downloads nothing.
The installer includes its version 1.6.1.3, and the plugin offers to copy it after your agreement.
Without the installer, you download it from the official page.
The older Redadeg and georace plugins, when they are in the SimHub folder, are reported; nothing is deleted.

The Installation section of Settings ([Installation](04-pages.md#page-install)) shows the state of this plugin:

| Label | What it means |
|---|---|
| Absent | The file `NeoRed.lmuDataPlugin.dll` is not at the root of the SimHub folder |
| Present | The file is found and its version is recent enough |
| Version too old | The file is found, but its version is too old. The card shows the minimum version |
| Unknown | The file or the SimHub folder could not be read |

"Present" does not prove that you enabled it in SimHub.
The Ambitious plugin does not check that.

### Step by step <a id="installation-dep-pas"></a>

When the card offers the supplied version:

1. Open Settings, Installation section. Find the "NEORED LMU DATA PLUGIN" card.
2. Click "Install the supplied version", or "Update with the supplied version" when an older one is there.
3. Read the question: SimHub is going to be closed, save your work first. Click "Confirm".
4. A small Ambitious Dashboard window closes SimHub, copies the file, then starts SimHub again by itself; it reminds you to check that NeoRed is enabled and stays open until you click "Close". Your old file, if there was one, is kept in `%LocalAppData%\AmbitiousDashboard\updates\replaced\`.
5. When SimHub is back, check that the plugin is enabled in "Add/remove features" and enable it if it is not.
6. Go back to the Installation section: the card should say "Present" with version 1.6.1.3.

The installer asks the same question before copying the file, with SimHub closed.

When the card offers nothing, by hand:

1. Click "How to install it". A 4-step help appears.
2. Close SimHub.
3. Download the plugin from its official page ("Official page" link of the card), minimum version shown.
4. Copy the file `NeoRed.lmuDataPlugin.dll` to the root of the SimHub folder, next to `SimHubWPF.exe` (the "Open the SimHub folder" button leads there).
5. Start SimHub, then enable the plugin in "Add/remove features".
6. Go back to the Installation section and click "Check": the label should change to "Present".

## Installing the dashboard <a id="installation-dashboard"></a>

The dashboard is installed from the plugin, with the "Install" button.
It is always the plugin that installs it, never the installer or a manual copy.
Two clicks are enough: "Install", then "Confirm".
The plugin copies the dashboard into SimHub's `DashTemplates` folder.
It deletes and overwrites nothing.
It installs the dashboard in the resolution of the screen declared in the assistant; for another size, the closest shape. The folder carries the version and the resolution, for example "Ambitious Dashboard 0.5.0 854x480".

1. Open Settings, [Installation](04-pages.md#page-install) section, or the [assistant](04-pages.md#page-assistant).
2. Click "Install".
3. Read the confirmation message, then click "Confirm".
4. Wait until the copy ends. Do not close SimHub.
5. The message "Dashboard installed" appears.
6. If the dashboard does not appear in SimHub's list, restart SimHub yourself. The plugin never closes SimHub.
7. Assign the dashboard to your device: see [First setup](03-premiere-configuration.md#config-affecter).

If the installation is impossible, the plugin says so:

| Message | What to do |
|---|---|
| "Cannot write to the SimHub folder" | Restart SimHub as administrator, then try again |
| "Folder not found" | Use "Open in SimHub": the plugin prepares the dashboard file to import |
| "A file of the dashboard is in use" | Close the dashboard in Dash Studio and in SimHub, then try again |

The detail of each case is in [Troubleshooting](07-depannage.md#depannage).

## If you used version 0.2 <a id="installation-ancienne"></a>

At the first start, the plugin may convert your version 0.2 profile.
It first makes a backup copy in the data folder.
This conversion is "to be proven in acceptance testing".

- Do not reopen the old version afterwards. It would not understand the new profile.
- To go back, put the backup copy back.
- The old `Ambitious Dashboard` folders stay in `DashTemplates`. The Installation section marks them "Outdated".
- The new version installs next to them. Your older versions and their edits stay in place.
- The "Archive older versions" button copies them to the backups, then removes them from `DashTemplates`.

## Uninstalling <a id="installation-desinstaller"></a>

Recommended order: first remove the dashboard from Settings, Installation section, while the plugin is still there, then remove the plugin.

| Item | How |
|---|---|
| The dashboard | Settings, Installation section, "Uninstall" button, then "Confirm". Every "Ambitious Dashboard" folder is copied to the backups, then removed. Your profile and your log are not touched. To be proven in acceptance testing |
| The plugin, by hand | Close SimHub, then delete the three files from the SimHub folder. Your settings, profiles and backups stay in `%LocalAppData%\AmbitiousDashboard\`: delete that folder only if you want to lose them. A dashboard still present in SimHub stays there until you remove it yourself. To be proven in acceptance testing |
| The plugin, with the installer | The uninstaller removes the three files, leaves your dashboards as they are, and keeps your data unless you ask for it to be deleted. Tried by the maintainer for 0.4.2 |

## Checking that everything is in place <a id="installation-verifier"></a>

Open Settings, Installation section.
Check these points.

| Point | Expected result |
|---|---|
| "SimHub" card | "Compatible", with the detected version and the `DashTemplates` folder found |
| "Writing to DashTemplates" line | "allowed" |
| "NEORED LMU DATA PLUGIN" card | "Present" |
| "Ambitious Dashboard" card | "Up to date", "Files checked" complete |

If a point is different, open [Troubleshooting](07-depannage.md#depannage).
