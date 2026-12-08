# Functions and status <a id="fonctions-statuts"></a>

This chapter says, function by function, what is **proven** and what remains **to be proven in acceptance testing**. It is the reference for all the other chapters: when a chapter writes "to be proven in acceptance testing", the function concerned is listed here.

## How to read the table <a id="fonctions-statuts-lecture"></a>

- **Function**: what the plugin is meant to do.
- **Page**: where the manual describes the function.
- **Status**: "proven" only if every acceptance line cited has been run and signed with the result OK; otherwise "to be proven in acceptance testing". When this table was written (0.3), no line of the acceptance sheet was signed: **every function was therefore "to be proven in acceptance testing"**.
- **Acceptance lines**: the identifiers of the lines of the final acceptance sheet that serve to prove the function. The original work package can be read in the identifier (for example "R-L5-…" for car tracking). Lines marked P concern the plugin, those marked D concern the dashboard.

"To be proven in acceptance testing" means: the behaviour is described from the plugin's code and texts, automatic tests exist for part of it, but this line is not recorded as tried in SimHub. **This table dates from 0.3 and has not been redone for 0.4:** many functions have since been tried by the maintainer, lot by lot (0.4.0 to 0.4.2), without this table saying so yet.

## Table of functions <a id="fonctions-statuts-tableau"></a>

| Function | Page | Status | Acceptance lines |
|---|---|---|---|
| Taking over a version 0.2 profile at start-up | [Frequently asked questions](08-faq.md#faq-migration) | to be proven in acceptance testing | R-L2-P01 |
| Settings kept after SimHub restarts | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L2-P09, R-L8-P09 |
| Interface language (follows Windows, French or English) | [Frequently asked questions](08-faq.md#faq-langue) | to be proven in acceptance testing | R-L4-P13, R-L5-P14, R-L6-P10 |
| Plugin window: five tabs, mouse, keyboard, resizing | [Home](04-pages.md#page-home) | to be proven in acceptance testing | R-L3-P02, R-L3-P03, R-L3-P05 |
| Detection of the game, the car and the class | [Home](04-pages.md#page-home) | to be proven in acceptance testing | R-L5-P01, R-L5-P02, R-L5-P03 |
| Profiles per class and matching rules | [Vehicle](04-pages.md#page-vehicle) | to be proven in acceptance testing | R-L5-P07, R-L5-P16, R-L5-P17 |
| Recognition of the LMP2 and Hypercar classes | [Vehicle](04-pages.md#page-vehicle) | to be proven in acceptance testing | R-L5-P02 |
| Export and import of car rules | [Vehicle](04-pages.md#page-vehicle) | to be proven in acceptance testing | R-L5-P09 |
| Install, check and repair the dashboard | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L4-P01, R-L4-P02, R-L4-P03, R-L4-P04 |
| Update the installed dashboard (older versions kept) | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L4-P08 |
| Uninstall the dashboard (with a backup copy) | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L4-P09 |
| Steps to assign the dashboard to the device | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L4-P11, R-L4-D02 |
| NeoRed detection and installation from its official page (no download by the plugin) | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L4-P07, R-L10-P09, R-L10-P17 |
| NeoRed supplied with trial versions: copy and replacement after confirmation | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L17-P08, R-L17-P09, R-L17-P11 |
| Reading of the SimHub version | [Installation](04-pages.md#page-install) | to be proven in acceptance testing | R-L17-P07 |
| A single title in SimHub and update announcement on Home | [Home](04-pages.md#page-home) | to be proven in acceptance testing | R-L17-P04, R-L17-P05 |
| Buttons: one screen = one button, mapping in SimHub | [Buttons](04-pages.md#page-buttons) | to be proven in acceptance testing | R-L6-P01, R-L6-P02 |
| Long press and press delay | [Buttons](04-pages.md#page-buttons) | to be proven in acceptance testing | R-L6-P03, R-L6-P07 |
| Disabled screen: the button no longer has any effect | [Buttons](04-pages.md#page-buttons) | to be proven in acceptance testing | R-L6-P04, R-L8-P13 |
| Display of the requested screen on the wheel | [Buttons](04-pages.md#page-buttons) | to be proven in acceptance testing | R-L6-D01 |
| Studio: set up an element (text, size, title, source, colour) | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L8-P01, R-L8-P02 |
| Studio: themes and role palette | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L8-P03, R-L8-P12 |
| Studio: backgrounds and logo | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L8-P08 |
| Studio: idle page logo chosen, placed and restored by clicking it | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L17-P06, R-L17-D01 |
| Studio: settings specific to a car profile | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L8-P11 |
| Studio: undo, redo, draft found | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L8-P05, R-L8-P09 |
| Studio: export and import of a profile | [Studio](04-pages.md#page-studio) | to be proven in acceptance testing | R-L8-P04, R-L8-P07 |
| Studio settings reflected in the dashboard in game | [The dashboard screens](05-personnalisation.md#personnalisation-ecrans) | to be proven in acceptance testing | R-L8-D01, R-L8-D02, R-L8-D04 |
| Dashboard values: bindings, "—" and never "0" | [The dashboard screens](05-personnalisation.md#personnalisation-ecrans) | to be proven in acceptance testing | R-L7-D03, R-L9-D01 |
| Idle, lap review, pit limiter, flag and alert screens | [The dashboard screens](05-personnalisation.md#personnalisation-ecrans) | to be proven in acceptance testing | R-L9-D03, R-L9-D06, R-L9-D10 |
| Update check (at most every 24 hours) | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P01, R-L10-P07, R-L10-P16 |
| Checked download, closing and restarting SimHub | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P03, R-L10-P03b, R-L10-P08 |
| Automatic restore if the new version does not start | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P04 |
| Back to the previous plugin version | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P10 |
| Offline, refused version, SimHub too old | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P05, R-L10-P14, R-L10-P15 |
| Administrator rights for an update | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P19 |
| Beta channel | [Updates](04-pages.md#page-updates) | to be proven in acceptance testing | R-L10-P11 |

## What is not in the table <a id="fonctions-statuts-absent"></a>

- The **Settings** page (Installation, Updates, Languages and Developer sections) has no line in this table: its functions are described in [Settings](04-pages.md#page-settings) and in the sections it groups.
- The **installer**, the manual copy, the silent mode and the uninstallation of the plugin are not plugin functions and are not in the table. The installer is published on the releases page: see [Installation](02-installation.md#installation-etat).
- The dashboard images are previews drawn in the Studio: a real capture from the wheel is awaited.
- The check of the update mechanism on a really published stable version takes place after 0.4.2 is published.
