# Customise the dashboard with the Studio <a id="personnalisation"></a>

This chapter explains, step by step, how to change the look and content of the dashboard from the plugin's **Studio** tab: texts, sizes, value sources, colours, themes, backgrounds, active screens, import and export.

The Studio is described from the plugin as it exists, but it has not yet been tried in SimHub by the final acceptance testing. Every function described here is therefore **to be proven in acceptance testing**; the table in [Functions and status](91-fonctions-statuts.md#fonctions-statuts) lists the acceptance lines that belong to each one. Technical words are explained in the [glossary](90-glossaire.md#glossaire).

## Before you start <a id="personnalisation-avant"></a>

- The Studio sets up the **installed** Ambitious dashboard (see [Installation](02-installation.md#installation)). With no dashboard installed, there is nothing to set up in game.
- Your settings are saved in the plugin's data folder, `%LocalAppData%\AmbitiousDashboard\`, not in the SimHub folder. Before your first settings session, copy this folder (with SimHub closed) somewhere of your choice: that is your backup.
- The Studio preview is a **drawn preview** of the dashboard, with sample values. It is not a capture from the wheel: the real rendering in SimHub is to be proven in acceptance testing.

## Open the Studio <a id="studio-ouvrir"></a>

1. Open the Ambitious Dashboard plugin in SimHub.
2. Click the **Studio** tab.
3. On first launch, a banner says "First launch: Original profile: nothing has been changed yet."

The page is split in two. On the left: the preview of the chosen screen and the "Screen and pictures" card. On the right: the screen choice and two tabs, **Role palette** and **Selected element**.

![Screenshot of the Studio page: drawn preview of the Race screen and setting of one element](../img/studio-selected-en.png)

*Screenshot of the Studio page, taken on a test bench outside SimHub with sample data. The drawn preview is not a capture from the wheel.*

## Choose what you set up <a id="studio-cible"></a>

At the top left, the **I am setting up** list offers:

- **All vehicles**: the global profile, which applies to every car;
- a **car profile** (for example "Hypercar"), marked "(own settings)" when it has some. A car profile only keeps the settings you change for it; everything else follows the global profile.

When you set up a car profile, the Studio reminds you: "only the settings you change here apply to this car, the rest follows the global profile". A setting that comes from the global profile cannot be undone from a car profile: switch back to "All vehicles".

If you change target with unsaved changes, the Studio asks: "Save them before changing target?". You can save, discard the changes or stay here.

Car profiles and the rules that match them to cars are managed on the Vehicle page (see [Vehicle](04-pages.md#page-vehicle)).

## Choose the screen <a id="studio-ecran"></a>

On the right, under "Screen", the drop-down list and the previous and next arrows change the screen shown in the preview: Race, Relative, Idle, Lap review, flags, alerts, and so on. The full list is given below, in [The dashboard screens](#personnalisation-ecrans).

## Set up an element <a id="studio-element"></a>

1. In the preview, click the element to change: it gets an outline. Click it again to deselect it. You can also look for it by name with "Find an element" (**Selected element** tab, with no element chosen).
2. The path of the element is shown (for example "Race > Tile > Traction control"), with a badge **Original** (nothing changed) or **Modified**.
3. Set what the Studio offers for this element (see below).
4. The "Reset this element" button puts the original element back; "Back to the list" closes its sheet.

The settings offered depend on the kind of element: label, tile, frame, value. They are not the same everywhere.

### Title, text and size <a id="studio-element-texte"></a>

- **Text** (label): at most 40 characters.
- **Title** (tile): at most 16 characters.
- **Text size**: "−" and "+" buttons, from 60% to 130%.

If a field is refused, the Studio explains why: "This field is required", "At most 40 characters", "Enter a number between … and …". (expected limits, to be proven in acceptance testing)

### Value source <a id="studio-element-source"></a>

A tile or a value shows a piece of data chosen from a list. To change it:

1. Open the "Value source" list.
2. Choose a source among those that are **compatible** with this value: the list announces how many there are ("n sources compatible with this value"). The current source is marked "Current".
3. Sources are grouped by family: battery, fuel and energy, lap times, ranking, gap to best lap, brakes, clock, weather, lap number, pedals, tyres, car settings, session time, estimated lap.
4. A source marked "To confirm in game" has not yet been checked on track.

If the car does not have the chosen data (for example no battery on a car without a hybrid system), the preview and the dashboard must show "—" and not "0": "Value unavailable: the preview shows "—"". (to be proven in acceptance testing)

### Colour <a id="studio-element-couleur"></a>

1. Click the colour swatch of the element.
2. Type the colour as `#RRGGBB` (6 digits), or as `#AARRGGBB` (8 digits) for a translucent colour. Example given by the Studio: `#0F9ED8`.
3. Click **Apply**, or **Close** to give up.
4. "Back to the role" gives the element the colour of its role again (see [Role palette](#studio-roles)).

A colour only contains the digits 0 to 9 and the letters A to F. A "Follows:" badge followed by the role name shows that the element's colour follows its role's colour; "Custom" shows that it was changed for this element alone.

### Elements that cannot be adjusted <a id="studio-element-fixes"></a>

Some elements carry the note **"Not adjustable (fixed design)"**: they are displayed but their sheet is read-only (for example speed, the engaged gear, sectors, the LEDs). The dashboard does not provide a setting for them in this version. An element with no adjustable colour answers: "This element has no adjustable colour."

### Driver name and number <a id="studio-element-identite"></a>

1. Choose the **Idle** screen.
2. Click the name or the number in the preview.
3. Type the name (40 characters at most) and choose how it is shown: full name, initial and surname, surname only or 3 letters. The number holds in 4 characters.
4. Click **Save** to send your changes to the dashboard.

**Reset all** and **Reset this screen** keep your name and number. **Reset this element** puts them back to the original. To be proven in acceptance testing.

## Themes <a id="studio-themes"></a>

A theme changes the colours of the whole dashboard at once. Four themes are offered: **A5 original**, **Night endurance**, **High contrast** and **Graphite**.

1. Open the **Role palette** tab.
2. In the "Themes" area, click the card of the theme you want. The current theme shows "Current theme"; if you then change a colour by hand, the state becomes "Custom".
3. Look at the preview: all the colours changed in a single action.
4. To cancel, click **Undo**: the previous colours come back.

The colours that carry race information never change with a theme: flags, alerts, tyres, brakes, classes, gaps and battery. A few colours written inside computed values do not follow the theme yet. (to be proven in acceptance testing)

![Screenshot of the Studio page: themes and role palette](../img/studio-palette-en.png)

*Screenshot of the Studio page, taken on a test bench outside SimHub with sample data: the four themes, then the role palette.*

## Role palette <a id="studio-roles"></a>

A **role** colours a whole family of elements: you change the colour of the role and all its elements follow. For a single element, switch to the "Selected element" tab.

| Role | What it colours, according to the Studio |
|---|---|
| Main colour | Title bars and the gear indicator |
| Secondary colour (labels) | Labels in the team colour and their bars |
| Accent | The outline of tiles and panels, and other uses still to be defined |
| Tile background | The background of tiles and panels; under "Advanced", the dark background and the veil |
| Text | Texts and main values |
| Secondary text | The quieter texts: zone titles and small labels |
| Details and markers | Unlit segments, muted labels and screen markers; under "Advanced", black backgrounds, the row tint and a few texts of special screens |

To change the colour of a role:

1. Click the role's swatch and type the colour (see [Colour](#studio-element-couleur)), then **Apply**.
2. Click **See the zones** to outline, on the preview, the places this role colours on the screen shown; **Hide the zones** hides them. The Studio counts these zones and states those that are "planned for a later version".
3. **Back to the original** puts the role's original colour back; the badge goes from "Modified" back to "Original".
4. The **Advanced** switch shows the extra settings (dark background, veil).

Good to know: at the date of this manual, the "secondary" role mostly colours alert markers and the "main" role colours few visible elements on Race and Relative. The name of some roles and the list of their zones are still to be confirmed in acceptance testing; if you see no change on a screen, try "See the zones" or another screen.

## Screen and pictures <a id="studio-images"></a>

The **Screen and pictures** card (under the preview) sets up the screen shown and its backgrounds.

### Remove or put back a screen in the rotation <a id="studio-ecran-rotation"></a>

1. Choose the screen in the "Screen" list.
2. In the card, use the "This screen is part of the rotation" switch.
3. A disabled screen carries the badge "Screen off"; the matching button on the Buttons page no longer has any effect (see [Buttons](04-pages.md#page-buttons)).
4. **Reset this screen** puts back every setting of this screen.

The Studio refuses to disable the **last main screen**: "At least one main screen must stay on: this one cannot be switched off." Safety screens cannot be disabled either. (to be proven in acceptance testing)

### Background and logo <a id="studio-fonds"></a>

1. In the "Pictures" list, choose the target: "Background of every screen", "Background of the … screen" or "Logo of the idle screen".
2. Choose **Original** (the dashboard's original background) or **Picture**.
3. With **Picture**, click "Choose a picture" and select a PNG or JPEG file (10 MB at most, 4096 pixels at most on each side).
4. Set the **framing** (the part of the picture kept in view), the **darkening** and the **blur**.
5. "Remove the picture" goes back to the original background.

The logo of the idle screen is also set by clicking it in the preview of the Idle screen (to be proven in acceptance testing):

1. Choose the "Idle" screen, then click the logo: its settings open on the right.
2. "Choose a picture" replaces the logo.
3. The **Framing** grid places the logo in its frame. It is never cropped: depending on its shape, only the rows or only the columns have an effect.
4. "Back to the original logo" removes your picture and centres the logo again.

The size of the logo cannot be set in this version.

The Studio refuses and explains: "This file is not a PNG or JPEG picture", "This picture is too heavy (10 MB at most)", "This picture is too large (4096 pixels at most on each side)", "This picture is damaged: it cannot be read". In all these cases nothing is added. If a picture has disappeared from the pictures folder, the original setting is shown meanwhile. (to be proven in acceptance testing)

## Save, undo, redo <a id="studio-enregistrer"></a>

At the bottom of the right column you will find the buttons **Save**, **Discard**, **Undo**, **Redo** and **Reset everything**.

1. Your changes are not applied to the dashboard until you click **Save**: before that, the page shows "Not saved yet". Afterwards, it shows "Everything is saved."
2. **Undo** and **Redo** walk through your changes, up to 50: the page says "n change(s) can be undone (50 at most)".
3. The shortcuts Ctrl+Z, Ctrl+Y and Ctrl+S are planned (to be proven in acceptance testing).
4. **Discard** throws away unsaved changes; **Reset everything** puts the whole original profile back.

If saving fails, the Studio keeps your changes and says so: "The disk is full", "Access to the data folder was refused", "Disk error"; free some space or check the folder's rights, then click "Try again".

## Draft found and read-only <a id="studio-brouillon"></a>

- **Draft found**: if SimHub closed with unsaved changes, the Studio offers on reopening to resume them (**Resume**) or throw them away (**Discard**). If the safety copy could not be written, a banner advises you to save as soon as you can.
- **Read only**: if the profile comes from a newer version of the plugin, the Studio shows it read-only ("you can look at it but not change it"); typing, saving and import are disabled and nothing is written. Update the plugin (see [Updates](06-mises-a-jour.md#mises-a-jour)).

Both behaviours are to be proven in acceptance testing.

## Export and import a profile <a id="studio-profil-fichier"></a>

A profile is a settings file that you can keep or share.

**Export**

1. Click **Export the profile**.
2. Choose the folder and the name; the suggested name ends with `.ambitious-profile.json`. If the file already exists, the Studio asks "Replace it?".
3. The message "Profile exported." confirms the export.

**Import**

1. First choose "All vehicles" in "I am setting up": the import replaces the global profile.
2. Click **Import a profile** and choose an `.ambitious-profile.json` file.
3. If all goes well: "Profile imported. You can undo it." A single **Undo** action cancels the whole import.
4. If the file is a problem, the Studio refuses without changing anything: invalid or unreadable file, too old, read-only profile, or a profile from a newer version of the plugin ("update the plugin to import it").
5. Invalid settings in a file are ignored and counted in the message. If a picture of the profile is missing, the Studio points it out: pictures do not seem to travel inside the file but stay in the pictures folder of your PC (to be confirmed in acceptance testing). To share a profile with pictures, copy the pictures too.

Export and import are to be proven in acceptance testing.

## The dashboard screens <a id="personnalisation-ecrans"></a>

The dashboard has 22 screens, all adjustable in the Studio.

- **Rotation screens**: Race and Relative. These are the ones the wheel buttons cycle through (see [Buttons](04-pages.md#page-buttons)).
- **Other screens**: Idle, Lap review, Pit limiter, Ignition off.
- **Flags**: blue, chequered, full course yellow, green, red, yellow.
- **Alerts**: low battery, brake bias changed, damage, engine off, engine stalled, lift and coast, low fuel, engine map changed, traction control changed, traction control cut changed.

Screens other than Race and Relative show up by themselves when the situation arises (for example the lap review after a lap). The exact moment each one appears is to be proven in acceptance testing.

Drawn previews in the Studio (sample values):

![Drawn preview of the Race screen in the Studio, with sample values: not a capture from the wheel](../img/dashboard-course-all.png)

*Drawn preview in the Studio, not a capture from the wheel; real capture awaited.*

![Drawn preview of the Relative screen in the Studio, with sample values: not a capture from the wheel](../img/dashboard-relative-all.png)

*Drawn preview in the Studio, not a capture from the wheel; real capture awaited. Driver names are replaced by white pills.*

## Known limits of the preview <a id="personnalisation-limites"></a>

- The preview is drawn from the dashboard: it may differ from the real rendering on the wheel. Icons are replaced there by an outlined square.
- The list of sources opens under the field, not in a floating window.
- An imported profile is checked at import (invalid settings ignored); a profile that is already saved is not checked again.
- The Studio offers no setting for the position or size of blocks: only texts, text sizes, sources, colours, the visibility of some frames, active screens and pictures can be set.

To report a gap between this manual and what you see, see [Troubleshooting](07-depannage.md#depannage-signaler).
