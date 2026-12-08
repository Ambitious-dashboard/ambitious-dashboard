# The plugin pages <a id="pages"></a>

The plugin has 5 pages.
Each page is a tab at the top of the window. Since 0.4.2, Installation, Updates and Languages are sections of the Settings page.
This chapter describes the pages one by one, in the order of the tabs.

For each page, you find:

- what it is for;
- what you see;
- what each button does;
- the possible states;
- what is "to be proven in acceptance testing".

The "to be proven in acceptance testing" mention comes from 0.3 and flags a function whose test is not recorded in this manual. Several have been tried since by the maintainer, in SimHub.
The table [Functions and statuses](91-fonctions-statuts.md#fonctions-statuts) lists them.

## The common frame <a id="pages-cadre"></a>

All pages share the same frame: a header, a tab bar and, sometimes, a banner.

### The header <a id="cadre-entete"></a>

The header shows the logo, the name "Ambitious Dashboard" and the version number.
The plugin hides the title SimHub draws above its page, so that there is only one, and gives it back when you open another SimHub page. If that title cannot be found, the plugin removes its own (to be proven in acceptance testing).
The state is read in the pages: the car on Home and Vehicle, the dashboard on Home and Installation, the updates on Home and Updates.

### The tab bar <a id="cadre-onglets"></a>

The tabs are: Home, Studio, Buttons, Vehicle, Settings.
When the window is narrow, two arrows scroll the tabs.

| Key | Effect |
|---|---|
| Tab, Shift+Tab | Move to the next element, to the previous one |
| Left arrow, right arrow | Move from one tab to another when the tab bar has the focus |

No shortcut is planned to change page: Ctrl+digit and Ctrl+Tab are removed. Ctrl+Page Down and Ctrl+Page Up were not removed and may still work when the tab bar has focus: this is "to be proven in acceptance testing".

### The banners <a id="cadre-bandeaux"></a>

A banner appears under the tabs when there is something to know.

| Banner | When | Button |
|---|---|---|
| "Cannot write to the SimHub folder" | Windows refuses the writing | "Show how": opens Settings, Installation section; the message asks you to restart SimHub as administrator |
| "The plugin ran into a problem" | An error occurred | None: restart SimHub |
| "The interface could not be displayed" | The interface failed to display. A detail for support is given | None |

### The screenshots of this manual <a id="cadre-captures"></a>

- The screenshots come from a test bench outside SimHub. The data are examples: "simulated", not real.
- The version number visible on a screenshot is the one of the test bench at that time. It changes from one screenshot to another.
- The dashboard images are previews drawn by the Studio. They are not captures of the wheel.
- Some screenshots show the previous version of the interface, where Installation and Updates were tabs. The Diagnostics tab no longer exists.

## Home <a id="page-home"></a>

### What this page is for <a id="home-role"></a>

Home answers the question "Where am I?".
It shows the game, the car, the class, the profile and the state of the dashboard.
It is the page that opens first.

### What you see <a id="home-voir"></a>

![Screenshot of the Home page: detected game, car, class and profile, dashboard state](../img/home-ok-en.png)

*Screenshot of the Home page, taken on the test bench outside SimHub. Sample data: the car is fictional.*

The page has three blocks.

| Block | Content |
|---|---|
| "Where am I?" | Game, Car, Class, Profile. A label on the right gives the state (for example "Detected"). A line reminds you to check in SimHub that the Ambitious dashboard is displayed |
| "Ambitious Dashboard" card | The state of the installed dashboard and its description. For example "Installed in DashTemplates, identical to version…" |
| "Plugin" line | The plugin version, the last check and the update state. It does not appear on the screenshot: the test bench did not show it |

When an operation ends, a message appears at the top of the page.
It sums up the result.

### The buttons <a id="home-boutons"></a>

| Button | What it does | Status |
|---|---|---|
| "Open vehicle and profiles" | Opens the Vehicle page | To be proven in acceptance testing |
| Main button of the dashboard card ("Install", "Update", "Repair", "Check", "Open in SimHub" depending on the state) | Does the same as on the Installation page. "Install" asks for a confirmation: two clicks in all | To be proven in acceptance testing |
| "See details" | Opens the Installation page | To be proven in acceptance testing |
| Link of the "Plugin" line | Opens the Updates page | To be proven in acceptance testing |
| Buttons of the end-of-operation message ("Open backups folder", "Open folder", "Open in SimHub", "Assign to the device", "Dismiss") | Open a folder, start the assignment help or close the message | To be proven in acceptance testing |

### The states <a id="home-etats"></a>

| State shown | What it means |
|---|---|
| "Waiting for the game" | The game is not running. Start Le Mans Ultimate: the car and its profile will show up here |
| "Detected" | The game and the car are read |
| "Unknown class: neutral profile" | The car is not in the catalogue. A neutral profile applies |
| "Game not supported" | Only Le Mans Ultimate is supported |
| "Dashboard adapted" | The dashboard is adapted to the detected car |
| "Ready to race" | The car is detected and the dashboard is read. The plugin does not show it without having read the dashboard |
| "No car on track" | Pick a car, it will show up here |
| "Loading" | The plugin is reading the state. There is nothing to do |

### To be proven in acceptance testing <a id="home-recette"></a>

- Reading the game, the car, the class and the profile from SimHub.
- Changing car while SimHub is running.
- The "Ready to race" state.
- Installing the dashboard from this page.

## Studio <a id="page-studio"></a>

### What this page is for <a id="studio-role"></a>

The Studio sets up the look of the dashboard: colours, texts, sizes, data sources and pictures.
A drawn preview shows you the screen you are setting up.
The step-by-step detail is in [Customisation](05-personnalisation.md#personnalisation) and [The themes](05-personnalisation.md#studio-themes).

### What you see <a id="studio-voir"></a>

![Screenshot of the Studio page: drawn preview of the Race screen and setting of one element](../img/studio-selected-en.png)

*Screenshot of the Studio page, taken on the test bench outside SimHub. The preview is drawn by the Studio, with sample values: it is not a rendering of the wheel.*

![Screenshot of the Studio page: themes and role palette](../img/studio-palette-en.png)

*Screenshot of the Studio page, "Role palette" tab, taken on the test bench outside SimHub.*

The page has two columns.

| Area | Content |
|---|---|
| At the top | "I am setting up" ("All vehicles" or a car profile), "Import a profile", "Export the profile" |
| On the left | The preview of the screen, then the "Screen and pictures" card |
| On the right | The screen choice (arrows and list), then two tabs: "Role palette" and "Selected element" |
| Bottom right | The action bar: "Save", "Discard", "Undo", "Redo", "Reset everything" |

The Studio sets up the screens of the dashboard: Race, Relative, Idle, Lap review, alerts, flags…
The rotation screens (the ones the buttons cycle through) are Race and Relative.

### The buttons <a id="studio-boutons"></a>

| Button or setting | What it does |
|---|---|
| "I am setting up" | Chooses what you set up: "All vehicles", or the profile of a car. For a car, only the settings you change apply to it; the rest follows the global profile |
| "Import a profile" | Loads a profile file (`.ambitious-profile.json`). The import replaces the global profile: choose "All vehicles" first. You can undo the import |
| "Export the profile" | Writes your profile into a file. The proposed name is `my-profile.ambitious-profile.json`. If the file exists, the plugin asks before replacing it |
| Arrows and "Screen" list | Changes the screen shown in the preview |
| "Role palette" tab | Sets the colours by family of elements. See below |
| "Selected element" tab | Sets up a single element, the one you clicked in the preview |
| A click on the preview | Selects an element. A second click deselects it |
| "Find an element" | Filters the list of elements of the screen by name |
| "Back to the list" | Closes the setting of an element and shows the list |
| Title or text | Changes the text of an element. Elements without an adjustable text do not offer it |
| "Value source" | Chooses which data feeds a value. The list only offers compatible sources. A source may carry "To confirm in game" |
| Colour | Changes the colour of an element. Write it as #RRGGBB, or #AARRGGBB for a translucent colour. "Apply" confirms, "Close" closes, "Back to the role" gives back the colour of the role |
| "Text size" | Enlarges (+) or reduces (−) the text, as a percentage |
| "Visible" / "Hidden" | Shows or hides an element |
| "Reset this element" | Gives the element back its original setting |
| "This screen is part of the rotation" | Switch. A safety screen cannot be switched off. Neither can the last active main screen |
| "Reset this screen" | Gives the screen back its original settings |
| Pictures | Chooses the target (background of every screen, background of one screen, logo of the idle screen), then "Original" or "Picture". "Choose a picture" opens a choice window. "Remove the picture" gives back the original background. "Blur", "Darkening" and "Framing" adjust the picture. Formats: PNG or JPEG, 10 MB at most, 4096 pixels at most on each side |
| Themes | Four themes: "A5 original", "Night endurance", "High contrast", "Graphite". One click applies the theme. The current theme carries the label "Current theme" |
| Roles | Seven roles: "Main colour", "Secondary colour (labels)", "Accent", "Tile background", "Text", "Secondary text", "Details and markers". Changing a role changes all its elements |
| "Advanced" | Switch of the palette. It shows extra settings, such as the dark background and the veil |
| "See the zones" / "Hide the zones" | Outlines on the preview the zones coloured by a role |
| "Back to the original" | Gives the role its original colour |
| "Save" | Saves your settings. Nothing is saved before this click |
| "Discard" | Discards the unsaved changes |
| "Undo" / "Redo" | Cancels or restores a change. 50 changes at most |
| "Reset everything" | Puts all settings back to the original |

Some elements are shown as "Not adjustable (fixed design)".
You can look at them, not change them.

### The states <a id="studio-etats"></a>

| State | What it means |
|---|---|
| "First launch" | Original profile: nothing has been changed yet |
| "Draft found" | Unsaved changes were found. "Resume" keeps them, "Discard" throws them away |
| "Not saved yet" / "Unsaved changes" | You changed something without saving. The plugin asks before you change target |
| "Everything is saved" | There is nothing to save |
| "Read only" | The profile is read-only: you can look at it, not change it. It happens for example if the profile comes from a newer version |
| "Could not save" | Disk full, access denied or disk error. Your changes are kept: free some space or check the rights, then try again |
| "Preview unavailable" | The preview could not be loaded. The element list and the settings stay usable |
| "Screen switched off" | The screen is out of the rotation. The element no longer appears |
| "Value unavailable" | The preview shows "—" |
| "No safety copy" | The safety copy of your changes could not be written. Save as soon as possible |

### To be proven in acceptance testing <a id="studio-recette"></a>

- The fidelity of the preview compared with the real dashboard.
- The effect of each saved setting on the dashboard inside SimHub (colour, title, source, size, visibility).
- The themes and the list of elements coloured by each role ("See the zones").
- The file choice windows (import, export, picture).
- The setting per car profile.
- Switching a screen off in the rotation.

## Buttons <a id="page-buttons"></a>

### What this page is for <a id="buttons-role"></a>

The Buttons page tells what each button of your wheel does.
The rule is "one screen = one button".
Each rotation screen has its line, and you map a button of your wheel to it.

### What you see <a id="buttons-voir"></a>

![Screenshot of the Buttons page: one screen = one button, global actions and live state](../img/buttons-ok-en.png)

*Screenshot of the Buttons page, taken on the test bench outside SimHub. The button names are examples; the mappings are not proven.*

| Area | Content |
|---|---|
| "One screen = one button" | One line per screen (Race, Relative): short press, long press and "Button in SimHub" |
| "Global actions" | "Next screen", "Previous screen", "Menu", "Dismiss the displayed alert", "Back to the master screen" |
| "Menu navigation" | Up, down, left, right, confirm, back. The menu has no screen on the dashboard yet: its state is published, nothing is drawn |
| "Live state" | "Current screen", "Last action received" and "Menu" |
| "Long press" | A switch and a delay |
| "Options" | "One button that cycles through the screens" and "Master screen" |

### Mapping a button <a id="buttons-associer"></a>

The mapping is done in SimHub.
Each line shows the name of the action to choose.

1. In SimHub, open "Controls and events".
2. Choose the button of your wheel, then the Ambitious action you want. Its name is shown on the line.
3. For a keyboard key, turn the keyboard controls on first: they are turned off by default in SimHub.
4. Come back to this page. The current screen and the last action follow every press.
5. If SimHub does not see your wheel, plug it in, then check it in "Devices".

The "How to" button of the banner opens this help inside the plugin.

### The buttons <a id="buttons-boutons"></a>

| Button or setting | What it does | Status |
|---|---|---|
| "Short press" list of a line | Chooses the action of the short press. For example "Go to the Race screen" | To be proven in acceptance testing |
| "Long press" list of a line | Chooses the action of the long press. It stays greyed out on "No action" while the long press is off | To be proven in acceptance testing |
| "Button in SimHub" control | Shows the wheel button mapped to the action. It carries the name of the action to map | To be proven in acceptance testing |
| "Turn the long press on" | Turns the long press on. Off by default: the short press then acts at once. On, the short press acts when the button is released | To be proven in acceptance testing |
| "−50 ms" / "+50 ms" | Shortens or lengthens the long press delay. Beyond this delay, the press is long. The delay goes from 300 to 800 ms | To be proven in acceptance testing |
| "One button that cycles through the screens" | Short press: next screen. Long press: back to the master screen. Applies to the "Next screen" line only | To be proven in acceptance testing |
| "Master screen" | Chooses the screen reached by "Back to the master screen" | To be proven in acceptance testing |
| "How to" | Opens the 5-step help. "Close the help" closes it | To be proven in acceptance testing |
| "Open the Studio" | Appears when no rotation screen is switched on | To be proven in acceptance testing |
| "Try again" | Tries saving again after an error | To be proven in acceptance testing |

### The states <a id="buttons-etats"></a>

| Message | What it means |
|---|---|
| "No button press received yet" | Nothing is mapped yet, or the button has not been pressed. Open the help |
| "Map the buttons in SimHub" | The mapping control is not available here. Map the button in "Controls and events" with the action name shown |
| "Long press unavailable" | SimHub did not accept the press and release inputs, or this SimHub version does not allow it. The short press acts on press |
| "SimHub did not accept everything" | SimHub refused to register some actions. The detail is in the log |
| "Turn the long press on" | With the single-button option, the long press returns to the master screen: turn it on |
| "No rotation screen is switched on" | Without an active screen, no button can change the screen. Switch a screen on in the Studio |
| "Settings not saved" | Disk full, access denied or error. Your changes stay active until SimHub closes |
| "Initialization failed" | This part of the plugin could not start |

### To be proven in acceptance testing <a id="buttons-recette"></a>

Every button mapping is an unproven hypothesis.

- The registration of the actions and inputs in SimHub.
- The mapping control created inside the plugin.
- The short press and the long press on a real wheel.
- The "one button" option.
- The follow-up of the current screen on the page.
- What the dashboard displays in response: to be proven in acceptance testing.
- The menu: its state is published, but nothing is drawn on the dashboard.

## Vehicle <a id="page-vehicle"></a>

### What this page is for <a id="vehicle-role"></a>

The Vehicle page shows the detected car.
It also manages the profiles and the rules.
A rule links a car to a profile.

### What you see <a id="vehicle-voir"></a>

![Screenshot of the Vehicle page: profiles per class and matching rules](../img/vehicle-ok-en.png)

*Screenshot of the Vehicle page, taken on the test bench outside SimHub. The catalogue is an example, with a synthetic car.*

| Area | Content |
|---|---|
| At the top | "Game", "Car", "Class", "Applied profile" and a state label |
| "Car capabilities" | Hybrid, ABS, Traction control, Regeneration, Boost: "Yes", "No" or "Unknown" |
| On the left: "Profiles" | The list of profiles ("Default" and yours). The "Active" label marks the applied profile. "Fallback" marks the profile of cars without a rule |
| On the right: "Link a car to a profile" | The table of rules |
| At the bottom: "Rule tester" | A field to test a car name |

The capabilities stay "Unknown" until they are measured.
An "Unknown" hides nothing on the dashboard.

### The rules <a id="vehicle-regles"></a>

A profile groups settings for a family of cars.
A rule says: "if the car matches this pattern, use this profile".

- The table has four columns: number, "Pattern", "Matches", "Profile".
- The pattern applies to the car name, its class or its identifier.
- The wildcards are: `*` matches several characters, `?` matches one.
- The topmost rule of the list wins.
- The "Applied" label marks the rule that wins for the current car.
- A rule masked by a higher rule says so: "Masked by rule n: it can never win".
- For the class, write hypercar, lmp2, lmgt3 or unknown.
- A car that no rule recognizes uses the default profile.
- The built-in car catalogue is very short. Any other car is classed "Unknown".

### The buttons <a id="vehicle-boutons"></a>

| Button | What it does | Status |
|---|---|---|
| "New profile" | Creates a profile. You choose its name | To be proven in acceptance testing |
| "Rename" | Renames the chosen profile. The "Default" profile can be neither renamed nor deleted | To be proven in acceptance testing |
| "Duplicate" | Creates a copy of the profile, with the name you give | To be proven in acceptance testing |
| "Reset" | Puts the profile back to its original state, after confirmation | To be proven in acceptance testing |
| "Delete" | Deletes the profile, after confirmation. The rules that lead to it are removed | To be proven in acceptance testing |
| "Use by default" | This profile applies to cars that no rule recognizes | To be proven in acceptance testing |
| "Add a rule" / "Create a rule" | Opens the form of a rule: "Field", "Pattern", "Profile". The new rule is added at the top | To be proven in acceptance testing |
| Up and down arrows of a rule | Moves the rule up or down. The order decides which one wins | To be proven in acceptance testing |
| Pencil of a rule | Edits the rule | To be proven in acceptance testing |
| Bin of a rule | Deletes the rule | To be proven in acceptance testing |
| "Import rules" | Replaces your rules with those of a file, after a safety copy and a confirmation | To be proven in acceptance testing |
| "Export rules" | Writes your rules into a file. The proposed name is `ambitious-rules.ambitious-rules.json` | To be proven in acceptance testing |
| "Restore the original rules" | Replaces your rules with the original ones, after confirmation | To be proven in acceptance testing |
| "Name of the car to test" field | Shows which rule wins for this name, or "No rule: profile …" | To be proven in acceptance testing |
| "Save", "Cancel", "Confirm", "Close", "Try again" | Confirm, abandon or close an operation | To be proven in acceptance testing |

### The states <a id="vehicle-etats"></a>

| State | What it means |
|---|---|
| "Waiting for the game" | Start Le Mans Ultimate: the car and its profile will show up here |
| "Detected" | The car is read |
| "Unknown class: neutral profile" | The car is in no known class |
| "This car matches no rule" | It uses the default profile. Create a rule, for example from its name or class |
| "No rules" | Without a rule, all cars use the default profile |
| "Changes are turned off" | The profiles come from a newer version: they are read-only. Update the plugin to change them |
| Damaged profiles file | It is set aside and replaced by the original values. The plugin says so |
| Unreadable profiles | Rights or locked file: the original values are used and nothing is saved |
| Maximum reached | The plugin limits the number of profiles and rules. It shows the limit |
| "Could not complete" / "Done" | Result of an operation |

### To be proven in acceptance testing <a id="vehicle-recette"></a>

- The detection of the game, the car and the class in SimHub.
- The classes: the delivered catalogue holds only one measured car, of the Hypercar class. The LMP2 and LMGT3 classes are "to be proven in acceptance testing". Real cars of these classes come out "Unknown" with the delivered catalogue.
- The capabilities of the car: none is measured.
- Hiding dashboard elements according to the capabilities of the car.
- The effect of a profile on the dashboard.
- The file choice windows (import, export).

## Installation <a id="page-install"></a>

### What this page is for <a id="install-role"></a>

The Installation section of Settings (the Installation page in earlier versions) installs the dashboard into SimHub.
It also checks what the dashboard depends on: SimHub and the LMU_NeoRedPlugin plugin.
It keeps backup copies before any operation that replaces files.

### What you see <a id="install-voir"></a>

![Screenshot of the Installation page: dashboard not installed, Install button, missing dependency](../img/install-absent-en.png)

*Screenshot of the Installation page, taken on the test bench outside SimHub. The dashboard is not installed and the dependency is absent: this is a simulated example.*

![Screenshot of the Installation page, French interface: dashboard up to date, dependency detected](../img/install-current-fr.png)

*Screenshot of the Installation page, French interface, taken on the test bench outside SimHub. Simulated data: the version of the dependency is fictional. No English capture of this state exists.*

| Column | Content |
|---|---|
| On the left: "Dashboard" | The "Ambitious Dashboard" card with its state label, its description, "Location" (`DashTemplates\Ambitious Dashboard` followed by the version number) and "Files checked" |
| On the right: "Dependencies" | The "NEORED LMU DATA PLUGIN" card (Absent, Present, Version too old, Unknown; author Haagel and official page; older files reported) and the "SimHub" card (Compatible or To check, detected version, `DashTemplates` folder, write test) |

### The buttons <a id="install-boutons"></a>

| Button | When | What it does | Status |
|---|---|---|---|
| "Install" | Dashboard not installed | Asks for a confirmation, then copies the dashboard into `DashTemplates`. Nothing is deleted or overwritten | To be proven in acceptance testing |
| "Update" | Outdated version | Installs the new version next to the old one. Your older versions and their edits stay in place | To be proven in acceptance testing |
| "Repair" | Dashboard up to date or corrupted | Replaces the files with the original. For an up-to-date dashboard, your current version is first copied to the backups | To be proven in acceptance testing |
| "Repair (keeps a copy)" | Dashboard modified | Keeps a dated copy of your version, then restores the original | To be proven in acceptance testing |
| "Keep my version" | Dashboard modified | Keeps your edited version. The plugin no longer warns you until you change it | To be proven in acceptance testing |
| "Archive older versions" | Older versions present | Copies the older versions to the backups (verified copy), then removes them from `DashTemplates`. The current version is not touched | To be proven in acceptance testing |
| "Uninstall" | Dashboard up to date | Copies each "Ambitious Dashboard" folder to the backups, then removes it. Your profile and your log are not touched | To be proven in acceptance testing |
| "Open in SimHub" | Dashboard absent, outdated, rights denied or folder not found | Asks SimHub to open the dashboard file. If nothing appears, use "Import" in Dash Studio with this file | To be proven in acceptance testing |
| "Open folder" | Depending on the state | Opens a folder: the one of SimHub's dashboards (`DashTemplates`), or the one of the file to import | To be proven in acceptance testing |
| "Open backups folder" | After an operation | Opens the folder of the dated copies | To be proven in acceptance testing |
| "Assign to the device" | Dashboard up to date | Shows the 4-step help. See below | To be proven in acceptance testing |
| "Check" | State not checked, or dependency card | Reads again the state of the dashboard, of SimHub or of the dependency | To be proven in acceptance testing |
| "Confirm" / "Cancel" | After a button that changes files | Starts or abandons the operation | To be proven in acceptance testing |
| "Install the supplied version" / "Update with the supplied version" | The supplied version is there, the dependency absent or too old | Asks a question, then copies the file (absent) or replaces it when you close SimHub (too old) | To be proven in acceptance testing |
| "Official page" | Card of the dependency | Opens the page of its author in your browser | To be proven in acceptance testing |
| "How to install it" | Dependency absent | Shows the 4-step help to install the plugin by hand | To be proven in acceptance testing |
| "Open the SimHub folder" | Dependency absent | Opens the SimHub folder, where to copy the file | To be proven in acceptance testing |
| "See details" | On Home | Opens this page | To be proven in acceptance testing |

The plugin never downloads the dependency. The installer includes the supplied version.

### Assigning the dashboard to the device <a id="install-affecter"></a>

The plugin cannot assign the dashboard for you.
It shows the help: "Assign the dashboard to your device".
It has 4 steps, done in SimHub's "Devices" screen.
The steps are indicative: the screen may vary with your device.
They are repeated in [First setup](03-premiere-configuration.md#config-affecter).

### The states <a id="install-etats"></a>

| Dashboard label | What it means |
|---|---|
| "Not installed" | The dashboard is not in SimHub yet |
| "Up to date" | Installed in `DashTemplates`, identical to the plugin version |
| "Outdated" | An older version is installed. The new one is available |
| "Modified" | You edited it in Dash Studio |
| "Corrupted" | Some files are missing or unreadable |
| "Not checked" | The state could not be read. Click "Check" |
| "Invalid archive" | The dashboard delivered with the plugin is damaged. Reinstall the plugin |
| "Folder not found" | SimHub was not detected or its `DashTemplates` folder is not found |
| "Cannot install" | Windows refuses the writing. Restart SimHub as administrator, or use "Open in SimHub" |
| "Installing" | The copy is in progress. Do not close SimHub |

A line may report a newer version already installed: nothing is then changed.
An end-of-operation message sums up the result.

### To be proven in acceptance testing <a id="install-recette"></a>

- Installing, updating, repairing, archiving and uninstalling in a real `DashTemplates` folder.
- The detection of SimHub, of its version and of the right to write.
- The detection of the LMU_NeoRedPlugin plugin and of its version.
- The dashboard appearing in SimHub without a restart.
- The steps to assign to the device: they are indicative.
- SimHub opening the dashboard file ("Open in SimHub").

## Updates <a id="page-updates"></a>

### What this page is for <a id="updates-role"></a>

The Updates section of Settings checks whether a new version of the plugin exists, then installs it if you decide so. An "About" section gives the credits.
Nothing installs without your approval.
The detail is in [Updates](06-mises-a-jour.md#mises-a-jour).

### What you see <a id="updates-voir"></a>

![Screenshot of the Updates page: installed version, manual check and settings](../img/updates-up-to-date-en.png)

*Screenshot of the Updates page, taken on the test bench outside SimHub. Simulated data: the check time is an example, no real network call.*

![Screenshot of the Updates page: a simulated update is offered, nothing installs without consent](../img/updates-available-en.png)

*Screenshot of the Updates page, taken on the test bench outside SimHub. This is a simulation: the version and the notes are invented. It is not a real release.*

| Area | Content |
|---|---|
| On the left: "Installed version" | The version, the last check, "Check now" |
| On the left: "Update settings" | "Check when the plugin opens", the "Stable" or "Beta" channel, and a note about the checksum |
| On the right | The state ("Up to date", or the offered version with "Published on…" and its notes), then the "Dependencies" section |
| At the top | A "Local test source" banner, only when the local test source is active |

The note on the page says GitHub updates require a signed manifest and that downloaded files are checked against the checksums of that manifest.

### The buttons <a id="updates-boutons"></a>

| Button | What it does | Status |
|---|---|---|
| "Check now" | Looks for a new version right away. Ignores the 24-hour delay and the check-on-open switch | To be proven in acceptance testing |
| "Check when the plugin opens" | Switch. On, the plugin checks when the page opens, at most once every 24 hours | To be proven in acceptance testing |
| "Stable" / "Beta" | Chooses the channel. While the manifest offers no beta, the page says so ("No beta version is published") and shows the stable channel result. Pre-releases on the releases page are downloaded by hand | To be proven in acceptance testing |
| "Download the update" | Downloads the files and checks their checksum (SHA-256) | To be proven in acceptance testing |
| "Cancel the download" | Stops the download | To be proven in acceptance testing |
| "Close SimHub and install" | Asks for a confirmation, then closes SimHub, replaces the files and restarts SimHub | To be proven in acceptance testing |
| "Allow and install" | Appears when the folder needs administrator rights. Windows asks for your permission | To be proven in acceptance testing |
| "Download the installer" / "Open the installer" | Variant with the installer of the version, in its own window. Close SimHub before you run it | To be proven in acceptance testing |
| "Install the dashboard" | Installs the dashboard of the version. A safety copy of the old one is made first | To be proven in acceptance testing |
| "Back to the previous version" | Puts back the previous plugin version, kept on this PC | To be proven in acceptance testing |
| "Put the previous version back" | Appears after an interrupted update | To be proven in acceptance testing |
| "Confirm" / "Cancel" | Confirms or abandons the step that changes files | To be proven in acceptance testing |
| "Open the copies folder" | Opens the folder of the safety copies | To be proven in acceptance testing |
| "Open the release page" | Opens the page of the version in your browser | To be proven in acceptance testing |
| "Try again", "Close" | Starts the check again, or closes a message | To be proven in acceptance testing |

### How an update runs <a id="updates-deroulement"></a>

1. Click "Check now", or open the page.
2. If a version is offered, read its notes.
3. Click "Download the update". A bar shows the progress. The checksum is verified at the end.
4. When the page says "Ready to install", click "Close SimHub and install".
5. First save what you are doing in SimHub, then click "Confirm".
6. SimHub closes, AmbitiousUpdater shows the progress and replaces the files, then SimHub restarts by itself.
7. The plugin waits for the new version to start properly. If the start fails, the previous version is put back automatically.
8. The "Last update" card gives the result.

Your profiles and your plugin settings are not touched.
The update archives the verified older official dashboards. After a dashboard update, check the dashboard assigned to your device in SimHub: you may need to select it again.

### Going back to the previous version <a id="updates-retour"></a>

"Back to the previous version" works without a connection.
SimHub closes, then restarts.
The return can restore the saved plugin and dashboard files: the page offers to restore the plugin and the dashboards saved when the version changed, when a dashboard backup exists.
Otherwise only the plugin files are put back, and you put back the matching dashboard from the Installation section.

### The states <a id="updates-etats"></a>

| Label | What it means |
|---|---|
| "Not checked yet" | No check has been made. Use "Check now" |
| "Checking" | Looking for a new version |
| "Up to date" | You have the latest version of the chosen channel |
| "Update available" | A new version is available. Nothing is downloaded until you agree |
| "Downloading" | Downloading and checking the files |
| "File checked" | The file matches the published checksum |
| "Ready to install" | The files are downloaded and checked. Nothing is installed before you confirm |
| "Waiting for SimHub" | SimHub is about to close, then restarts by itself |
| "Done" | The new version started properly |
| "Failed, previous version restored" | The update failed and the previous version came back |
| "Recovery needed" | A previous update is unfinished. Put the previous version back first |
| "Offline" | No connection. Check your network, then try again |
| "SimHub too old" | This version needs a newer SimHub. Update SimHub |
| "Error" | An incident occurred. Nothing was changed |

The update is refused in these cases:

- the file does not match the published checksum or size: it is deleted;
- the version is older than the one you already have or have already seen;
- the address is not an authorised update address.

A "Local test source" banner shows that updates come from a test folder on this PC, not from GitHub.
Do not use it outside tests.

### To be proven in acceptance testing <a id="updates-recette"></a>

Detection, AmbitiousUpdater, dashboard replacement and the return to the previous version of 0.4.2 were tried by the maintainer in SimHub. The check on a really published stable version takes place after 0.4.2 is published.

- The check with GitHub and the download.
- Closing, replacing the files and restarting SimHub.
- The automatic return to the previous version on failure.
- Administrator rights and "Allow and install".
- Going back to the previous version.
- The beta channel: the published manifest has no beta channel; pre-releases are downloaded by hand.

## Settings <a id="page-settings"></a>

### What this page is for <a id="settings-etat"></a>

The Settings page groups the plugin sections you do not use every day. The sections are on the left, their content on the right.

| Section | Content |
|---|---|
| Installation | Install, repair or uninstall the dashboard and check what it depends on: see [Installation](#page-install) |
| Updates | Check for and install a new version, go back, choose the channel, and the "About" section with the credits: see [Updates](#page-updates) |
| Languages | The interface language follows SimHub's. French (France) displays the interface in French; every other language displays it in English. This section is read-only: you change the language in SimHub, and the plugin refreshes the interface without restarting |
| Developer | Trial tools. This section is hidden until you turn it on |

### Developer mode <a id="settings-developpeur"></a>

To turn it on, click the version number quickly nine times, then confirm ("Turn on developer mode?"). It adds trial tools: the plugin offers proofs to run, with their results and their export. It stays on until the plugin is closed. You do not need it to use the dashboard.

### Where the language is <a id="settings-langue"></a>

Open Settings, Languages section. The page shows the language detected in SimHub. See also [First setup](03-premiere-configuration.md#config-langue).
