# Customizing the dashboard with the Studio <a id="personnalisation"></a>

This chapter explains, step by step, how to change the layout, colours, alerts, identity and profiles from the **Studio** tab.
The list of Studio controls is in [The plugin pages](04-pages.md#page-studio).

## Before you start <a id="personnalisation-avant"></a>

- The Studio sets the **installed** Ambitious dashboard (see [Installation](02-installation.md#installation)).
- Your settings are saved in the plugin's data folder, `%LocalAppData%\AmbitiousDashboard\`, not in SimHub's folder. You can also export your profiles: see [Export and import](#studio-profil-fichier).
- The Studio preview is a **drawn preview**, with example values. It is not a capture of the wheel.

## Choose the wheel and the screen <a id="studio-cible"></a>

1. **Wheel** menu: choose the wheel to set, or "Add a wheel…" (screen format, optional name). The preview takes this wheel's resolution.
2. **Screen** menu: choose the screen shown in the preview (screens, flags, alerts, others).

## The layout and the zones <a id="studio-ecran"></a>

**Dashboard** tab.

![Capture of the Studio, Dashboard tab: layout and selected zone](../img/studio-dashboard-en.png)

*Studio, Dashboard tab: capture in SimHub (0.5.0), with no game running. The preview is drawn by the Studio.*

1. **Class profile**: "Default", Hypercar, LMP2, LMP3, LMGT3 or Nascar. The mention of own settings marks a profile that has its own settings.
2. **Layout**: "Classic". "Compact centre" and the side divisions are greyed out: not available.
3. Click a **zone** in the preview: left column, central block, right column, the two bottom rows or the top bar. These zones exist on the Race and Relative screens.
4. **Which widget in this zone?**: central block, tyres, energy and fuel, lap times, electronics, or none.
5. **Zone appearance**: tile fill and contour, line width, corner radius; the accent of the central block.
6. **Electronics of**: "Car detected" (standard, LMP2, LMP3, LMGT3 depending on the car) or a fixed choice.

### The top bar <a id="studio-barre"></a>

The bar is made of blocks: Session, Weather, Functions, Driver and number, Clock. You add, remove and move them; the bar has one, two or three zones and 14 places. The five blocks do not all fit together.

## Setting an element <a id="studio-element"></a>

1. Click inside a zone, then on a label, a value or a tile (or pick it in the zone's list).
2. Set what the Studio offers: text, size, colour, fill, contour, depending on the element.
3. A setting marked "NOT AVAILABLE ON THE WHEEL" is greyed out: it does not act on the wheel.
4. "Reset this element" puts it back.

### Colours <a id="studio-element-couleur"></a>

The same picker opens everywhere: hue, saturation, brightness, HEX code (`#RRGGBB` or `#AARRGGBB`) and "Original value".

### Driver name and number <a id="studio-element-identite"></a>

**Identity** tab.

![Capture of the Studio, Identity tab: name, number, background and logo](../img/studio-identity-en.png)

*Studio, Identity tab: capture in SimHub (0.5.0), with the delivered identity "Ambitious" number 1.*

1. Enter the **name** and the **number**.
2. Choose the **name display**: full name, initial and surname, surname only or 3 letters.
3. Set the **text size of the name** in pixels, if you want.
4. "Back to the original setting" undoes it.

## Themes <a id="studio-themes"></a>

**Themes** tab.

![Capture of the Studio, Themes tab: general theme and screen palette](../img/studio-themes-en.png)

*Studio, Themes tab: capture in SimHub (0.5.0), with no game running.*

Four general themes: **Ambitious original**, **Night endurance**, **High contrast** and **Graphite**. One click applies a theme; "Undo" goes back.
Flag and tyre colours never change.

## The screen palette <a id="studio-roles"></a>

Below the theme, the palette of the shown screen follows the global palette until you change it.

| Colour | What it stands for |
|---|---|
| Main colour | The theme's main colour |
| Secondary colour (labels) | Labels and markers |
| Accent | Contours and highlights |
| Tile background | The background of the tiles |
| Text, Secondary text | The values, then the discreet texts |

"Restore global palette" undoes the colours of this screen. Some screens only follow the theme: their own colours are not available on the wheel.

## Alerts <a id="studio-alertes"></a>

**Alerts** tab.

![Capture of the Studio, Alerts tab: places and configuration](../img/studio-alerts-en.png)

*Studio, Alerts tab: capture in SimHub (0.5.0), with no game running.*

1. **Where the alerts show**: top bar, left of centre, centre, right of centre, bottom, or full screen.
2. For each alert and flag, a **switch** and, except for flags, a **colour**.
3. Click an alert to see it in the preview, then click its text: you set the size (8 to 200 pixels; empty for the original size) and, for texts not written by the game, the text.
4. **Test an alert**: it also shows on the wheel, 15 seconds at most. It stops when you leave the tab or when you drive.

Good to know: a line wider than its frame is cut; a lasting alert (low fuel, low battery) hides the lap review; the preview shows the lap review at the top even with "Bottom".

## Background and logo <a id="studio-fonds"></a>

In the **Identity** tab.

1. **Screen background**: "Choose a picture" or restore the original background.
2. **Screen logo**: "Choose a picture" or restore the original logo.
3. On the **Idle** screen, drag the logo in the preview; the handle at its bottom right changes its size.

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

Removing a wheel deletes its profiles, after a safety copy.

## Export and import <a id="studio-profil-fichier"></a>

**Export**: tick the profiles, then "Export the selection". The `.ambitious-profiles` file carries everything needed to rebuild the same dashboard: settings, car rules, wheel, buttons, language and images.

**Import**: "Import a file". If some profiles already have settings, the plugin asks what to do: "Skip", "Replace" or "Keep both". Your previous settings are saved first.

Conflicts at import, and importing after a full uninstall, have not been tried yet.

## The dashboard screens <a id="personnalisation-ecrans"></a>

- **Rotation screens**: Race and Relative. These are the ones the wheel buttons scroll through (see [Buttons](04-pages.md#page-buttons)).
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
