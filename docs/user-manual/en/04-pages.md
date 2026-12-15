# The plugin pages <a id="pages"></a>

This chapter describes the pages one by one, in tab order.
The Studio step by step is in [Customization](05-personnalisation.md#personnalisation).

## The common frame <a id="pages-cadre"></a>

All pages share the same frame: a header, a tab bar and, sometimes, a banner.

### The header <a id="cadre-entete"></a>

The header shows the logo, the name "Ambitious Dashboard" and the version number.

### The tab bar <a id="cadre-onglets"></a>

The tabs are: Studio, Buttons, Car, Settings. An "Assistant" tab is added first while a first-start step is missing.
The plugin opens on the Studio. When the window is narrow, two arrows scroll the tabs.

| Key | Effect |
|---|---|
| Tab, Shift+Tab | Move to the next, previous element |
| Left arrow, right arrow | Move from one tab to another when the tab bar has the focus |

There is no shortcut to change page.

### Banners <a id="cadre-bandeaux"></a>

| Banner | When | Button |
|---|---|---|
| "Cannot write to the SimHub folder" | Windows refuses the writing | "Show how"; the message asks you to restart SimHub as administrator |
| "The plugin ran into a problem" | An error occurred | None: restart SimHub |
| "The interface could not be displayed" | The interface failed to show. A detail for support is given | None |

### The captures in this manual <a id="cadre-captures"></a>

- The version 0.5.0 captures are taken in SimHub, with no game running, except the assistant one, taken outside SimHub with example data.
- The dashboard pictures are previews drawn by the Studio, with example values. They are not renderings of the wheel.

## Assistant <a id="page-assistant"></a>

### What this page is for <a id="assistant-role"></a>

The assistant guides you on first start.
It opens in a window over the plugin, which you can close (cross or Esc). The tab stays while a step is missing, then disappears.
It comes back if NeoRed is missing, or if the dashboard is missing, old or damaged.

### What you see <a id="assistant-voir"></a>

![Capture of the assistant, step 1: dependency check](../img/assistant-ok-en.png)

*Assistant, step 1: version 0.5.0 capture taken outside SimHub, with example data.*

| Step | Content |
|---|---|
| 1. Dependencies | Le Mans Ultimate, SimHub, the plugin and NeoRed LMU Data |
| 2. Wheel screen | The screen resolution, an optional name, several wheels possible |
| 3. Dashboard | The dashboard state and its installation |
| 4. End | Access to the Studio |

The formats offered at step 2 are 800×480, 854×480, 1024×600, 1280×400, 480×480 (square or round) and "Other screen".
If several SimHub screens can match a wheel, the plugin asks "Which screen is the one of this wheel?" ("Link" or "Later").

### Buttons <a id="assistant-boutons"></a>

| Button | What it does |
|---|---|
| "Install" or "Update" | Puts NeoRed or the dashboard in place, after confirmation |
| "+ Add a wheel" | Keeps the wheel entered and lets you enter another one |
| "Remove" | Removes an entered wheel |
| "Back", "Continue", "Finish" | Moves from one step to another |
| "Open the Studio" | Opens the Studio |

### States <a id="assistant-etats"></a>

| Situation | What the assistant does |
|---|---|
| NeoRed missing | "Continue" stays greyed until it is installed |
| NeoRed old | The update is offered, it is optional |
| Game not detected | "Start the game to detect it"; it does not block |

## Studio <a id="page-studio"></a>

### What this page is for <a id="studio-role"></a>

The Studio sets the dashboard: layout, theme, alerts, identity, and manages your profiles.
A drawn preview shows the screen you are setting, in the resolution of the chosen wheel and with the dashboard version.

### What you see <a id="studio-voir"></a>

![Capture of the Studio, Dashboard tab: layout and selected zone](../img/studio-dashboard-en.png)

*Studio, Dashboard tab: capture in SimHub (0.5.0), with no game running. The preview is drawn by the Studio with example values, it is not a rendering of the wheel.*

| Area | Content |
|---|---|
| Above the preview | The "Wheel" menu (choose or add a wheel) and the "Screen" menu (Screens, Flags, Alerts, Others) |
| On the left | The preview. A click on a zone or an element opens its settings on the right |
| On the right | Five tabs: "Dashboard", "Themes", "Alerts", "Identity", "Profiles" |
| Action bar | "Undo", "Redo", "Reset all…", "Cancel", "Save" |

### The Studio tabs <a id="studio-boutons"></a>

| Tab | What you set there |
|---|---|
| Dashboard | The class profile, the layout, the widget of each zone, the zone appearance, the top bar, elements one by one |
| Themes | The general theme and the screen palette |
| Alerts | Where alerts show, on or off, colour, text and size, the test alert |
| Identity | Name, number, name display, screen background and logo |
| Profiles | "My Wheels" and their profiles: new, rename, duplicate, delete, export, import, copy |

### States <a id="studio-etats"></a>

| State | What it means |
|---|---|
| First start message | Original profile: nothing has been changed yet |
| Unsaved changes found | "Resume" keeps them, "Discard" drops them |
| Unsaved changes | You changed something without saving |
| Everything saved | There is nothing to save |
| Read-only | The profile comes from a newer version: you can look at it, not change it |
| "Not available on the wheel" | The setting is greyed out: it does not act on the wheel |
| Value unavailable | The preview shows "—": the car does not have the data |

### To be proven in acceptance testing <a id="studio-recette"></a>

- How faithful the preview is to the real dashboard.
- The effect of the settings on the five resolutions other than 854×480.
- Two wheels of different resolutions, and the "Connected" state of a wheel.

## Buttons <a id="page-buttons"></a>

### What this page is for <a id="buttons-role"></a>

The Buttons page says what each button of your wheel does.
The rule is "one screen = one button".

### What you see <a id="buttons-voir"></a>

![Capture of the Buttons page: one button per screen and global actions](../img/buttons-ok-en.png)

*Buttons: capture in SimHub (0.5.0), with no game running; no wheel button had been received yet.*

| Area | Content |
|---|---|
| "One screen = one button" | One row per screen (Race, Relative): short press, long press and "Button in SimHub" |
| "Global actions" | "Next screen", "Previous screen", "Menu", "Dismiss the displayed alert", "Back to the master screen" |
| "Menu navigation" | Up, down, left, right, confirm, back. The menu has no screen on the dashboard yet: its state is published, nothing is drawn |
| "Live state" | "Current screen", "Last action received" and "Menu" |
| "Long press" | A switch and a delay |
| "Options" | "One button that cycles through the screens" and "Master screen" |

### Mapping a button <a id="buttons-associer"></a>

1. In SimHub, open "Controls and events".
2. Choose the button of your wheel, then the Ambitious action you want. Its name is shown on the row.
3. For a keyboard key, turn the keyboard controls on first: they are off by default in SimHub.
4. Come back to this page. The current screen and the last action follow every press.
5. If SimHub does not see your wheel, plug it in, then check it in "Devices".

The "How to" button of the banner opens this help in the plugin.

### Buttons and settings <a id="buttons-boutons"></a>

| Button or setting | What it does |
|---|---|
| "Short press" list | Chooses the short press action |
| "Long press" list | Chooses the long press action. Greyed while the long press is off |
| "Turn the long press on" | Off by default: the short press then acts at once. On, the short press acts on release |
| "−50 ms" / "+50 ms" | Shortens or lengthens the long press delay, from 300 to 800 ms |
| "One button that cycles through the screens" | Short press: next screen. Long press: back to the master screen |
| "Master screen" | Chooses the screen reached by "Back to the master screen" |

### States <a id="buttons-etats"></a>

| Message | What it means |
|---|---|
| "No button press received yet" | Nothing is mapped yet, or the button has not been pressed |
| "Long press unavailable" | SimHub did not accept the press and release inputs |
| "SimHub did not accept everything" | SimHub refused to register actions. The detail is in the log |
| "Settings not saved" | Disk full, access refused or error |
| "Initialization failed" | This part of the plugin could not start |

### To be proven in acceptance testing <a id="buttons-recette"></a>

- Short and long press on a real wheel.
- The "one button" option.

## Car <a id="page-vehicle"></a>

### What this page is for <a id="vehicle-role"></a>

The Car page links cars to profiles with rules.
The profiles themselves are created and set in the [Studio](#page-studio).

### What you see <a id="vehicle-voir"></a>

![Capture of the Car tab: profiles and rules](../img/vehicle-ok-en.png)

*Car: capture in SimHub (0.5.0), with no game running. The catalogue knows only one car here.*

| Area | Content |
|---|---|
| "Profiles" | The list of profiles. "Active" marks the applied profile |
| "Rules" | The table: number, "Pattern", "Matches", "Profile" |
| "Rule tester" | A field to test a car name |

### Rules <a id="vehicle-regles"></a>

A rule says: "if the car matches this pattern, use this profile".

- The pattern applies to the car's name, class or identifier.
- Wildcards: `*` matches several characters, `?` matches one.
- The topmost rule wins.
- A car that no rule recognizes uses the default profile.
- Five class rules are delivered: Hypercar, LMGT3, LMP2, LMP3 and Nascar.

### Buttons <a id="vehicle-boutons"></a>

| Button | What it does |
|---|---|
| "Add a rule" | Opens the form: "Field", "Pattern", "Profile". The rule is added at the top |
| Arrows of a rule | Move the rule up or down |
| Pencil, bin | Edit or delete the rule |
| "Import rules" | Replaces your rules with those of a file, after confirmation and a safety copy |
| "Export rules" | Writes your rules to a `.ambitious-rules.json` file |
| "Restore the original rules" | Replaces your rules with the original ones, after confirmation |

### States <a id="vehicle-etats"></a>

| State | What it means |
|---|---|
| "No rules" | Every car uses the default profile |
| "Masked by rule n: it can never win" | A higher rule covers it |
| "Changes are turned off" | The profiles come from a newer version: read-only |

### To be proven in acceptance testing <a id="vehicle-recette"></a>

- The class names the game sends for LMP2, LMP3, LMGT3 and Nascar.
- The profile change when you change cars, for these classes.

## Installation <a id="page-install"></a>

### What this page is for <a id="install-role"></a>

The Installation section of Settings installs the dashboard into SimHub.
It also checks what it depends on: SimHub and NeoRed LMU Data Plugin.

### What you see <a id="install-voir"></a>

![Capture of the Installation section of Settings: dashboard installed and up to date](../img/settings-ok-en.png)

*Installation: capture in SimHub (0.5.0), dashboard installed and up to date.*

| Card | Content |
|---|---|
| "Ambitious Dashboard" | The version, the state, the "Location" (`DashTemplates\Ambitious Dashboard 0.5.0 854x480` for example) and "Files checked" |
| "NeoRed LMU Data Plugin" | Absent, Present, Version too old or Unknown; author Haagel and official page |
| "SimHub" | Compatible or To check, detected version, `DashTemplates` folder, write access |

### Buttons <a id="install-boutons"></a>

| Button | When | What it does |
|---|---|---|
| "Install" | Dashboard not installed | Asks for confirmation, then copies the dashboard. Nothing is deleted or overwritten |
| "Update" | Outdated version | Installs the new version next to it |
| "Repair" | Dashboard installed | Puts the original files back; your current version is copied to the backups first |
| "Keep my version" | Modified dashboard | Keeps your edited version |
| "Archive older versions" | Older versions present | Copies them to the backups, then removes them from `DashTemplates` |
| "Uninstall" | Dashboard installed | Copies every "Ambitious Dashboard" folder to the backups, then removes it |
| "Assign to the device" | Up-to-date dashboard | Shows the 4-step help |
| "Open folder" | Depending on the state | Opens the folder concerned |
| "Check" | Dependency card, or state not checked | Reads the state again |

The plugin never downloads NeoRed. The installer includes the supplied version.

### Assigning the dashboard to the device <a id="install-affecter"></a>

The plugin cannot assign the dashboard for you. It shows a 4-step help, to follow in SimHub's "Devices" screen.
The steps are repeated in [First setup](03-premiere-configuration.md#config-affecter).

### States <a id="install-etats"></a>

| Dashboard label | What it means |
|---|---|
| "Not installed" | The dashboard is not in SimHub yet |
| "Up to date" | Identical to the plugin's version |
| "Outdated" | An older version is installed |
| "Modified" | You edited it in Dash Studio |
| "Corrupted" | Files are missing or unreadable |
| "Not checked" | The state could not be read |
| "Invalid archive" | The dashboard supplied with the plugin is damaged: reinstall the plugin |

### To be proven in acceptance testing <a id="install-recette"></a>

- Installing and repairing with the new dashboards, in the six resolutions.
- The full uninstall.

## Updates <a id="page-updates"></a>

### What this page is for <a id="updates-role"></a>

The Updates section of Settings checks whether a new version exists, then installs it if you decide to.
The detail is in [Updates](06-mises-a-jour.md#mises-a-jour).

### What you see <a id="updates-voir"></a>

![Capture of the Updates section of Settings: installed version and settings](../img/updates-ok-en.png)

*Updates: capture in SimHub (0.5.0) made before publication; the page therefore says the installed version is newer than the latest public release.*

| Area | Content |
|---|---|
| "Installed version" | The version, the last check, "Check now" |
| "Previous version" | Going back to the previous version, when a backup exists |
| Search state | Up to date, the offered version with its notes, or a newer installed version |
| Update settings | The "Stable" or "Beta" channel and "Check when the plugin opens" |

### Buttons <a id="updates-boutons"></a>

| Button | What it does |
|---|---|
| "Check now" | Looks for a new version at once |
| "Download the update" | Downloads the files and checks their checksum |
| "Close SimHub and install" | Asks for confirmation, closes SimHub, replaces the files and starts SimHub again |
| "Allow and install" | When the folder requires administrator rights |
| "Install the dashboard" | Installs the dashboard of the version |
| "Back to the previous version" | Puts back the previous version, kept on this PC |

### How an update goes <a id="updates-deroulement"></a>

See [Installing a plugin update](06-mises-a-jour.md#mises-a-jour-installer).

### States <a id="updates-etats"></a>

| Label | What it means |
|---|---|
| Not checked yet | Use "Check now" |
| Up to date | You have the latest version of the chosen channel |
| Update available | Nothing is downloaded until you accept |
| Ready to install | The files are verified; nothing is installed before your confirmation |
| Recovery needed | A previous update is unfinished |
| Offline, Error | Nothing was changed |

## Settings <a id="page-settings"></a>

### What this page is for <a id="settings-etat"></a>

The Settings page lists its sections on the left and shows their content on the right.

| Section | Content |
|---|---|
| Installation | See [Installation](#page-install) |
| Updates | See [Updates](#page-updates), with an "About" section and the credits |
| Languages | The language follows SimHub's: French (France) in French, every other one in English. Read-only |

### Developer mode <a id="settings-developpeur"></a>

Nine quick clicks on the version number, then a confirmation, add test tools at the bottom of the "Updates" page, until the plugin is closed. You do not need them to use the dashboard.

### Where the language is <a id="settings-langue"></a>

Open Settings, Languages section. See also [First setup](03-premiere-configuration.md#config-langue).
