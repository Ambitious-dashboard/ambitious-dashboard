# Updates <a id="mises-a-jour"></a>

This chapter explains how the plugin looks for a new version of Ambitious Dashboard, how you can install it, and how to go back.

Updates are in Settings, **Updates** section. The plugin accepts only the **signed** update manifest published with the version, and the **AmbitiousUpdater** helper shows the progress and replaces the files. This mechanism was tried by the maintainer in SimHub for 0.4.2. Updating from an installed 0.4.2 to 0.5.0 has not been tried yet (see [Functions and status](91-fonctions-statuts.md#fonctions-statuts)).

## In short <a id="mises-a-jour-bref"></a>

- The plugin checks whether a new version exists **at most every 24 hours**, and on request with "Check now".
- **Nothing is downloaded or installed without your agreement.** Every important step asks for a confirmation.
- A downloaded file is checked before anything is replaced; if it does not match what was announced, it is deleted and nothing is installed.
- If the new version does not start, the previous version is put back automatically.
- The plugin accepts only a **signed** update manifest: if the signature cannot be verified, nothing is downloaded.
- You can go back to the previous version by hand. The return can restore the saved plugin and dashboard files.
- **Pre-releases** (beta) are published on the releases page of the public repository, for manual download. The plugin's Beta channel falls back to Stable and says so while the manifest offers no beta.
- The installer is published on the releases page. See [Installation](02-installation.md#installation-etat).

## What the page shows <a id="mises-a-jour-page"></a>

Open Settings, **Updates** section. It shows:

- on the left: the **installed version**, the time of the last check, the **Check now** button and the **update settings** ("Check when the plugin opens" and the channel);
- on the right: the state of the search, and the **dependencies** (see [Dependencies: NeoRed](#mises-a-jour-dependances)).

![Screenshot of the Updates page in Settings: installed version and settings](../img/updates-ok-en.png)

*Updates: screenshot taken in SimHub (0.5.0) before publication, so the page says the installed version is newer than the latest public one.*

A badge sums up the state: "Not checked yet", "Checking", "Up to date", "Update available", "Downloading", "File checked", "Ready to install", "Waiting for SimHub", "Done", "Offline", "Error", "Failed", "SimHub too old", "Recovery needed".

## Check whether a new version exists <a id="mises-a-jour-verifier"></a>

### Automatic check <a id="mises-a-jour-auto"></a>

- If the **Check when the plugin opens** switch is on, the plugin checks when you open it, provided the last check is more than 24 hours old. Otherwise the page says: "No check was made: the last one is recent."
- If you turn it off, no check starts by itself any more: the "Last check" time does not change until you click "Check now". This setting is kept after SimHub restarts.
- The check only reads the number of the latest version published on GitHub. It downloads and installs nothing.

### Check on request <a id="mises-a-jour-manuelle"></a>

1. Click **Check now**. The badge goes to "Checking".
2. The result is one of these:
   - "You are up to date."
   - "A new version is available. Nothing is downloaded until you agree.": the version, its date ("Published on …") and its notes are shown.
   - an error: see [Troubleshooting](07-depannage.md#depannage-maj).
3. "Check now" ignores the 24-hour delay.

## Install a plugin update, step by step <a id="mises-a-jour-installer"></a>

Before the very first update, copy the `%LocalAppData%\AmbitiousDashboard\` folder (profile, settings, draft, backups) somewhere of your choice, with SimHub closed: this is a precaution.

1. When a version is offered, read its notes.
2. Click **Download the update**. A progress bar is shown; **Cancel the download** stops it. At the end, the plugin checks the file (checksum and size). The badge goes to "File checked": **nothing is replaced yet**.
3. Save what you are doing in SimHub, then click **Close SimHub and install**.
4. The plugin asks a question: "SimHub will close then restart by itself with version … Save what you are doing in SimHub first. Confirm?" Click **Confirm**. **Cancel** gives up: SimHub stays open and no file is replaced.
5. The badge goes to "Waiting for SimHub" and the page says the update is running in AmbitiousUpdater. SimHub closes by itself (expected: in under a minute), AmbitiousUpdater shows the progress and replaces the plugin files, then SimHub restarts by itself. Expected duration: under 3 minutes, with no other action from you.
6. Reopen the **Updates** section: the installed version is the new one, the badge says "Up to date" and the "Last update" card says: "Update done: the new version started correctly."

Your profiles and your plugin settings are not touched. If SimHub does not close in time, the page says: "SimHub did not close in time. Nothing was changed. Close SimHub yourself, then try again."

If you prefer an installer, the **Download the installer** then **Open the installer** buttons exist on the page; they assume an installer was published with the version. You can also download it yourself from the releases page.

## Update the dashboard <a id="mises-a-jour-dashboard"></a>

When a version contains a new dashboard, the page shows a "dashboard ready" card.

1. Click **Install the dashboard**.
2. The plugin asks: "Dashboard … will be installed. If you edited the old one, a safety copy is made first. Confirm?"
3. Click **Confirm**. A success message is shown; check the state in the **Installation** section (see [Installation](04-pages.md#page-install)).
4. The update archives the verified older official dashboards. Then check the dashboard assigned to your device in SimHub: you may need to select it again. The Installation section gives the steps.

The plugin keeps at most 10 backup sets. This function is to be proven in acceptance testing.

## Moving from 0.4.2 to 0.5.0 <a id="mises-a-jour-depuis-042"></a>

> While 0.5.0 is a beta, the plugin does not offer it: install it with the installer of the [pre-release](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/tag/v0.5.0-beta).

1. The update installs "Ambitious Dashboard 0.5.0". The plugin reports it as an old version.
2. In **Settings**, **Installation** section, install the dashboard in your screen's resolution, then archive the old versions.
3. In SimHub, **assign the dashboard to your screen again**.

Your settings are kept; alerts you had switched off stay off. This path has not been tried from an installed 0.4.2 yet.

## Go back to the previous version <a id="mises-a-jour-retour"></a>

After an update, the plugin keeps a copy of the previous version on your PC. The **Previous version** section of the page says so, and you can go back to it **without a connection**. If no valid backup exists, the page says: "No valid local backup of the previous version is available."

1. Click **Back to the previous version**.
2. Read the question: "SimHub will close, version … will be put back, then SimHub will restart. Confirm?" Click **Confirm**.
3. SimHub restarts with the old version.

**The return can also put the dashboard back.** When a dashboard backup exists, the page offers to restore the plugin and the saved dashboards, and says: "The previous plugin and dashboard were restored." Without a dashboard backup, only the plugin files are put back: put the matching dashboard back from the **Installation** section.

## If the new version fails to start <a id="mises-a-jour-echec"></a>

The update assistant keeps a safety copy of the replaced files. After SimHub restarts, it waits about 2 minutes for the new version to signal that it started properly.

- If it does: "Update done: the new version started correctly."
- If not, the assistant closes SimHub (without forcing it), puts the previous files back and restarts SimHub. When you reopen, the page says: "The new version did not start correctly. The previous version was put back automatically." The **Open the copies folder** button helps.
- If SimHub cannot be closed: "Close SimHub, then put the previous version back"; the badge is "Recovery needed" and the **Put the previous version back** button is offered.
- If an update was interrupted (power cut, forced shutdown), the page detects it and offers the same recovery.

This protection is to be proven in acceptance testing; it is one of the functions the acceptance testing must try last, with a simulated failure.

## Stable and Beta channels <a id="mises-a-jour-canal"></a>

The **Channel** setting offers **Stable** and **Beta**. The Beta channel offers trial versions, less proven; nothing installs without your agreement. When the published manifest has no beta, the page says: "No beta version is published. The stable channel result is shown." Pre-releases published on the releases page of the public repository are downloaded by hand. The chosen channel is kept after a restart.

## Dependencies: NeoRed <a id="mises-a-jour-dependances"></a>

The **Dependencies** section of the page, like the one on the Installation section of Settings, shows the state of the NeoRed plugin, which the dashboard needs to read Le Mans Ultimate data (see [Dependencies](02-installation.md#installation-dependances)).

- **Detected**: the card says "Present" and the version found. "Present" means: file found and recent enough; the plugin does not check that you enabled it in SimHub.
- **Absent or too old**: the card credits the author (Haagel), gives their **Official page**, and offers **How to install it** and **Open the SimHub folder**. When the supplied version is there, it also offers to copy it: see [Dependencies](02-installation.md#installation-dependances). The page states: "Ambitious Dashboard downloads nothing for this plugin: its card says how to install it."
- **No download**: Ambitious Dashboard downloads nothing for you for this dependency.

The plugin contains a dependency download mechanism, but it is **switched off**: nothing is downloaded. (to be proven in acceptance testing)

## Administrator rights <a id="mises-a-jour-admin"></a>

If SimHub is installed in a protected folder (for example `C:\Program Files (x86)\SimHub`), replacing the files may need administrator rights.

1. The page says: "This folder needs administrator rights. You can allow them, or copy the files by hand instead."
2. Click **Allow and install**: Windows asks for permission, after a confirmation question from the plugin.
3. If you refuse the Windows prompt, nothing is modified and SimHub stays open: "This folder needs administrator rights. Nothing was changed."

This request is only made after a write failure and with your agreement. You can also use the published installer, or copy the three files by hand (see [Installation](02-installation.md#installation-manuelle)).

## What the checksum guarantees <a id="mises-a-jour-integrite"></a>

Before replacing a file, the plugin compares its checksum (SHA-256) and its size with those published with the version. If they differ: "File refused: it does not match the published checksum or size. Nothing was installed and the file was deleted."

The page says: **"GitHub updates require a signed manifest. Downloaded files are checked against the checksums of that manifest."** The manifest is signed with a key whose public part is built into the plugin: if the signature cannot be verified, the plugin says so ("The signature of the update manifest could not be verified.") and downloads nothing. The installer and the files themselves are not signed: Windows may show a warning.

The plugin also refuses a version older than the one you already have or have already seen, and a version that needs a newer SimHub than yours ("SimHub too old" badge: "Update SimHub first, then check again").

The only connection planned is the update one, towards GitHub: the check sends only the plugin's version number in the request identifier, and the download only starts if you accept it. The plugin sends no other data, no usage statistics. (to be proven in acceptance testing)

## What is not proven <a id="mises-a-jour-statut"></a>

- The check and download of 0.5.0 from a really published version take place after it is published.
- Updating from an installed 0.4.2.

The detail of the acceptance lines is in [Functions and status](91-fonctions-statuts.md#fonctions-statuts).
