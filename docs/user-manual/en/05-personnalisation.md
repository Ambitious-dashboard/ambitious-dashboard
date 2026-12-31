# Customizing the dashboard with the Studio <a id="personnalisation"></a>

This chapter explains, step by step, how to change the layout, colours, alerts and profiles from the **Studio** tab.
The list of Studio controls is in [The plugin pages](04-pages.md#page-studio).

## Before you start <a id="personnalisation-avant"></a>

- The Studio sets the **installed** Ambitious dashboard (see [Installation](02-installation.md#installation)).
- Your settings are saved in the plugin's data folder, `%LocalAppData%\AmbitiousDashboard\`, not in SimHub's folder. You can also export your profiles: see [Export and import](#studio-profil-fichier).
- The Studio preview is a **drawn preview**, with example values. It is not a capture of the wheel.

## Choose the wheel and the screen <a id="studio-cible"></a>

1. **Wheel** menu: choose the wheel to set, or "Add a wheel…" (screen format, optional name). The preview takes this wheel's resolution.
2. **Screen** menu: choose the screen shown in the preview (screens, flags, alerts, others).
3. **Class profile** menu: "Default", Hypercar, LMP2, LMP3, LMGT3 or Nascar. The mention of own settings marks a profile that has its own settings. When a class is chosen, each tab (Themes, Identity, Dashboard, Alerts) has a **Sync with Default** switch: on, the class follows Default for the colours, the background, the layout or the alerts; changing a value in the class turns it off; turning it on again removes the class's own values for that category.

## The layout and the zones <a id="studio-ecran"></a>

**Dashboard** tab.

![Capture of the Studio, Display tab: layout and selected zone](../img/studio-dashboard-en.png)

*Studio, Display tab: capture in SimHub (0.5.0), with no game running. The preview is drawn by the Studio.*

1. **Layout**: "Classic" or "Compact centre". "Compact centre" narrows the central block and replaces the two bottom rows with a single bar: the electronic aids of the class (MAP on every class, ABS on the LMGT3 only, traction control cut on the Hypercar and the Nascar), then FUEL (L), FUEL LAPS, and VE % and VE LAPS on the classes that have virtual energy (all but the LMP2). The cells are centred; each one is adjusted as in Classic (click the cell in the preview) and a cell you hide disappears, the others close up. The battery of the central block exists on the Hypercar only. It applies to the Race and Relative screens. The widgets chosen for the bottom rows are kept for "Classic". The side divisions are greyed out: not available.
2. Click a **zone** in the preview: left column, central block, right column, the two bottom rows or the top bar. These zones exist on the Race and Relative screens. The chosen zone is framed in dashed yellow; once a zone is chosen, click an element or a cell: it is framed in solid blue.
3. **Which widget in this zone?**: central block, tyres, energy and fuel, lap times, electronics, or none.
5. **Zone appearance**: tile fill and contour, line width, corner radius; the accent of the central block.
6. **Electronics of**: "Car detected" (standard, LMP2, LMP3, LMGT3 depending on the car) or a fixed choice.

### The style of the Tyres widget <a id="studio-pneus"></a>

In the left column, the central block or the right column, click the **Tyres** card of "Which widget in this zone?": a window offers five styles. Nothing changes before "Save" in that window; "Cancel" leaves everything as it was.

| Style | What you see |
|---|---|
| "Mirrored cards" | Four cards, wear bar on the outer edge (proposed the first time) |
| "Cards, left bars" | Four cards, wear bar always on the left |
| "Bar panel" | One panel, wear bars on the edges |
| "Ring panel" | One panel, wear rings |
| "Original" | The first Tyres widget, unchanged. An existing profile has this one |

The style applies to the whole dashboard. The two bottom rows, and the right column on square screens, keep the "Original" widget. Like the other settings, it reaches the wheel when you save in the Studio.

### The central block style <a id="studio-centre"></a>

As for Tyres, a window offers six styles for the central block, each with its preview.

| Style | What you see |
|---|---|
| "Gear tile" | The gear in a tile, the functions in one row below |
| "Icon strip" | A very large gear, one strip of big function tiles |
| "Flanking icons" | A huge gear, two function tiles on each side |
| "Pedals + icons" | A huge gear between two pedal bars, the functions below |
| "Classic" | The 0.5.4 block without the functions, which stay in the top bar |
| "Legacy" | The 0.5.3 block: gap and sector bars inside it, the three lap times alone |

In the first four styles, the functions (headlights, wipers, engine, deployment) are in the block; the Functions widget of the top bar can then be removed. The gap and the sectors are in the Lap times column, except in "Legacy". A profile written by 0.5.3 opens in "Legacy", with its settings.

On Hypercar, "Battery look" offers "Segments", "Battery icon" (a battery with the percentage, moving chevrons and a Deploy / Regen / Idle tile, "OFF" when the electric motor is cut) and "Square tiles". This choice does not apply to "Classic" or "Legacy".

### The top bar <a id="studio-barre"></a>

The bar is made of blocks: Session, Weather, Functions, Driver and number, Clock, Electronics, Engine system and Fuel. You add, remove and move them; the bar has one, two or three zones and 14 places. The blocks do not all fit together. Click a block of the bar in the preview: you can move it left, move it right or remove it. A bar always keeps at least one block.

## Setting an element <a id="studio-element"></a>

1. Click inside a zone, then on a label, a value or a tile (or pick it in the zone's list).
2. Set what the Studio offers: text, size, colour, fill, contour, depending on the element.
3. A setting marked "NOT AVAILABLE ON THE WHEEL" is greyed out: it does not act on the wheel.
4. "Reset this element" puts it back.

### Colours <a id="studio-element-couleur"></a>

The same picker opens everywhere: hue, saturation, brightness, HEX code (`#RRGGBB` or `#AARRGGBB`) and "Original value".

A tile is set by its fill, its contour, the label colour and the label background. The label background is transparent until you choose one, so the label does not cut the contour of the tile; the "Transparent" button of the picker makes it transparent again.

### Driver name and number <a id="studio-element-identite"></a>

Click the name or the number in the preview (or enter them at the "Who is driving?" step of the assistant).

1. Enter the **name** and the **number**.
2. Choose the **name display**: full name, initial and surname, surname only or 3 letters.
3. Set the **text size of the name** in pixels, if you want.
4. "Back to the original setting" undoes it.

## Themes <a id="studio-themes"></a>

**Themes** tab.

![Capture of the Studio, Themes tab: general theme and screen palette](../img/studio-themes-en.png)

*Studio, Themes tab: capture in SimHub (0.5.0), with no game running.*

Four general themes: **Ambitious original**, **Night endurance**, **High contrast** and **Graphite**. One click applies a theme; "Undo" goes back.

**My themes**: under the shipped themes, the "+" card opens a window to name the colours shown and save them ("Save theme"). A saved theme applies with one click like a shipped one; once chosen, "Rename" and "Delete" appear below. A theme is a set of colours only (no background, layout or alerts), with the screen palettes you set: applying it gives them back on every screen, the menu included, and a screen with no palette in the theme follows the general colours again. A theme saved before this version, and the shipped themes, leave the screen palettes as they are; it is common to all profiles, and a name already taken gets "(2)". It is exported and imported with the Default profile: on import, the themes of the file are added to yours without replacing any.
Flag and tyre colours never change.

The chosen theme also colours the outlines of the tiles, their backgrounds and the wheel menu. After changing the palette, **Update theme** (next to "Rename" and "Delete") saves it into the chosen theme. A text in Accent is lightened when needed to stay readable on the tile background.

## The screen palette <a id="studio-roles"></a>

Below the theme, the palette of the shown screen (choose the screen with the "Screen" selector at the top). Under it, the "Apply to" list: "All screens" and one box per screen. As long as no screen has a palette of its own, everything is ticked: changing a colour sets the general colours of the theme, so every screen, the menu included. Unticking a screen puts it back on the global palette; ticking a screen applies the palette shown to it as its own palette (a dot marks the screens that have one). When the shown screen has a palette of its own, the ticked boxes are the screens that share it and a colour change reaches all of them; ticking "All screens" then makes it the general theme and removes the other palettes of their own. The colour chips of a theme follow the same order as the palette.

| Colour | What it stands for |
|---|---|
| Main colour | The wheel menu: frame of the chosen page, value capsules |
| Secondary colour (labels) | The brakes and the gear lights |
| Accent | The outlines of the tiles, and in the menu the titles, the arrows and the icon of the chosen page |
| Tile background | The background of every tile, including the top bar, the central block, the gap and the sectors |
| Text | The values |
| Secondary text | The labels, units and titles |

State colours (gap, sectors, battery, tyre types) stay fixed.

The alert and flag screens only follow the theme.

## Alerts <a id="studio-alertes"></a>

**Alerts** tab.

![Capture of the Studio, Alerts tab: places and configuration](../img/studio-alerts-en.png)

*Studio, Alerts tab: capture in SimHub (0.5.0), with no game running.*

1. **Alert layout**: top bar, left of centre, centre, right of centre, bottom, or full screen.
2. **Alert style**: "Choose a style…" opens two styles. "Ambitious" is the original solid bar; "Contour" is a dark bar with a glowing outline and an icon block in the alert colour. The style applies to the alerts (traction control, traction control cut, brake bias, MAP, Lift & Coast, Damage, Battery low, Low fuel, Engine off, Engine stall, lap review). The six flags (yellow, blue, green, Full course yellow, red, chequered) have one design, the same in both styles and taken from the files of the EDS team: a solid band in the colour of the flag, a pictogram (pole and flag) at the left, the title at the left next to it and the detail under it, in black (white on the red flag), and a chequer at both ends for the chequered flag. On the top bar this is exactly the EDS design; at the other places the same layout is scaled to the band.

In the "Contour" style, the lap review takes the EDS design: a dark card with a thin contour, the band (position, last lap, gap to the session best, personal best, session best), the large gap of the last lap, the gap of the last lap to the personal best and the four energy values. the title "LAP n" (the lap that was just finished), the three sector cards (the sector time of the last lap, green "PB" when it is your best of that sector, else red with the gap). The purple "BEST" of the sector cards is not drawn: the game does not give the best sector of the session. The Studio preview of the lap review follows the alert style: the original design in "Ambitious", the Contour design in "Contour".

The lap review has its own style (Ambitious or Contour) and its own appearance (Dark or Light): in the Alerts tab, select the lap review and use the two rows "Style" and "Appearance". The background and the texts come from the appearance, never from the Main colour; the theme only gives the contours, lightened or darkened to stay readable.
3. **Display time (s)**: how many seconds the timed alerts stay on screen (traction control, traction control cut, brake bias, MAP, Damage, lap review). 3 seconds by default, from above 0 up to 60. Flags and state alerts stay on while they are active.
3. For each alert and flag, a **switch** and, except for flags, a **colour**.
4. Click an alert to see it in the preview, then click its text: you set the size (8 to 200 pixels; empty for the original size) and, for texts not written by the game, the text. The setting alerts (traction control, traction control cut, brake bias, MAP) show only the name and the value, except on the whole screen.
5. **Test an alert**: it also shows on the wheel, 15 seconds at most. It stops when you leave the tab or when you drive.

Good to know: a text wider than its place ends with "…"; on the Contour band the background is black and the detail is lightened if its colour would be unreadable; a lasting alert (low fuel, low battery) hides the lap review; the preview shows the lap review at the top even with "Bottom".

## Background and logo <a id="studio-fonds"></a>

In the **Display** tab, click the background or the logo in the preview.

1. **Screen background**: choose **Image** or **Colour**. For a picture: "Choose a picture"; "Remove" appears while a picture is used. For a colour: the swatch opens the colour viewer; "Reset" appears while a colour is used.
2. Below, **Apply to**: the ticked screens are the ones the next choice goes to. Opening a screen in the preview ticks that screen alone, plus the screens that already show the same picture or colour as it. "Choose a picture" and the colour swatch change the ticked screens only; the other screens keep their own picture or colour, so each screen can have a different one. The file in use for the screen shown appears next to the buttons (nothing when it has none of its own); every screen that has a background shows a dot after its name and its file name, ticked or not. Ticking a screen gives it the picture or colour of the screen shown (when it has one); unticking a screen gives it its original background back. "Remove" and "Reset" give the original background back to the ticked screens that used it. A click on the background of the preview opens this block.
3. **Screen logo**: "Choose a picture" or restore the original logo.
4. On the **Idle** screen, drag the logo in the preview; the handle at its bottom right changes its size.

Accepted formats: PNG or JPEG, 10 MB at most, 4096 pixels at most on each side.

## Save, undo, redo <a id="studio-enregistrer"></a>

1. Nothing is applied to the dashboard until you click **Save**.
2. **Undo** and **Redo** walk through your changes.
3. **Cancel** drops the unsaved changes.
4. **Reset all…** puts every setting of the chosen profile back (layout, colours, images, elements). The driver name and number are kept.

## Draft found and read-only <a id="studio-brouillon"></a>

- If SimHub closed with unsaved changes, the Studio offers to **Resume** or **Discard** them.
- If the profile comes from a newer version of the plugin, it is read-only: update the plugin.

## My Wheels and their profiles <a id="studio-profils"></a>

**Profiles** tab.

![Capture of the Studio, Profiles tab: my wheels and their profiles](../img/studio-profiles-en.png)

*Studio, Profiles tab: capture in SimHub (0.5.0), wheel not connected.*

Each wheel has its profiles. Open a wheel to see them; its state is "Connected", "Not connected" or "Screen not linked".

| Gesture | Effect |
|---|---|
| "+ New profile" | Creates a profile |
| Pencil | Renames it. The name is common to all wheels |
| Copy icon | Duplicates it as "name (copy)", then asks for its name |
| Bin | Deletes it for all wheels; the rules that lead to it are removed. "Default" cannot be deleted |
| "Copy to" | Copies the ticked profiles to a wheel of the same resolution; the same profiles of that wheel are replaced, after a safety copy |

In the **Wheel** list of the Studio, each wheel has "Rename" and "Remove", and "Add a wheel…" is at the bottom. The name (60 characters at most; empty = "Wheel N") shows everywhere. Removing a wheel deletes its profiles, after a safety copy.

## Export and import <a id="studio-profil-fichier"></a>

**Export**: tick the profiles, then "Export the selection". The `.ambitious-profiles` file carries everything needed to rebuild the same dashboard: settings, car rules, wheel, buttons, language and images.

**Import**: "Import a file". If the file replaces existing settings, a window asks: "Your current configuration will be replaced by the one in this file. Continue?" (Yes / No). With "Yes", everything in the file is applied, as in the assistant, and the dashboard is installed or updated; your previous settings are saved first. With "No", nothing changes. A file identical to your configuration asks nothing.

Importing after a full uninstall has not been tried yet.

## The wheel menu <a id="studio-menu"></a>

The menu ("Ambitious Menu") shows on the wheel with the "Open or close the menu" button. It has six pages: Session, Fuel (litres and virtual energy, laps left for each, what to add at the stop and a warning if one more lap would not be possible), Tyres, Electronics, Pitstop and Dash. It shows the real LMU values. Session appears when a session is detected; Fuel, Tyres, Electronics and Pitstop when the car is started (engine on). Otherwise the page says "Waiting for data, no session started" or "Waiting for data, vehicle not started". Dash is always available. Electronics is read only. On Pitstop you change virtual energy, fuel ratio, tyres, aero, pressures, ducts, brakes and repairs from the wheel: the change is made in the game, like the pit menu, including while driving and online. It goes through the game's local interface, which is not documented: an LMU update can break it.

It has two levels. On the menus you choose the page; OK enters its settings. In the settings you choose the row and change its value with left, right or OK. "Back" goes from the settings to the menus. It never closes the menu: only the "Open or close the menu" button does (the "Open screen" row of the Dash page closes it too, to show the screen). The Session and Tyres pages have nothing to set. The menu reopens where you left it.

| Layout | Choose the page | Enter | Go back to the menus |
|---|---|---|---|
| "Side menus" | Up, down | Right or OK | Back |
| "Top menus (MFD style)" | Left, right | Down or OK | Back, or Up on the first row |

In the Studio, choose the **Menu** screen in the screen selector, then the "Display" tab:

- "Layout": the two layouts;
- "Appearance": four colours (accent, menu bar background, settings background, text) and two sizes (row text, title). The colours follow the palette of the Menu screen (Themes tab, like any other screen), which itself follows the general theme, until you choose one here; "Original" goes back to that palette or to the default size;
- "Reset all…" puts, on this screen, every appearance of the menu back to the theme, without touching the layout or the other screens.

These settings belong to the profile: they are exported and imported with it.

## The dashboard screens <a id="personnalisation-ecrans"></a>

- **Rotation screens**: Race and Relative. These are the ones the wheel buttons scroll through (see [Controls](04-pages.md#page-buttons)).
- **Other screens**: Idle, ignition off, pit limiter.
- **Alerts and flags**: a single alert screen; the plugin decides what to show, one alert at a time, flags before settings. The lap review is an alert.
- Alerts do not show over the Idle and ignition off screens.

Previews drawn by the Studio (example values):

![Drawn preview of the Race screen in the Studio, with example values: not a capture of the wheel](../img/dashboard-course-all.png)

*Preview drawn by the Studio, not a capture of the wheel.*

![Drawn preview of the Relative screen in the Studio, with example values: not a capture of the wheel](../img/dashboard-relative-all.png)

*Preview drawn by the Studio, not a capture of the wheel. Driver names are replaced by white blobs.*

## Known limits of the preview <a id="personnalisation-limites"></a>

- The preview can differ from the real rendering on the wheel.
- The slip measured by the traction control is not displayed.
- The Studio does not move the zones themselves: you choose the widget of each zone and the order of the top bar blocks.

To report a difference between this manual and what you see, see [Troubleshooting](07-depannage.md#depannage-signaler).
