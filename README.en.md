**English** · [Français](README.md)

# Ambitious Dashboard <a id="ambitious-dashboard"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/user-manual/img/logo-horizontal-dark.png">
  <img src="docs/user-manual/img/logo-horizontal.png" alt="Ambitious Dashboard logo">
</picture>

*Your dashboard. Your identity. Your race.*

Free sim racing dashboard for SimHub: a plugin and a dashboard for wheels with a screen, built for Le Mans Ultimate. You choose the layout, colours, images and alerts, with one profile per type of car.

## Download <a id="telecharger"></a>

**[Windows installer 0.5.4](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/download/v0.5.4/AmbitiousDashboard-0.5.4-setup.exe)** · [SHA-256 sums](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/download/v0.5.4/SHA256SUMS.txt) · [Release notes](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/tag/v0.5.4)

The dashboard is included in the plugin: its assistant installs the one that matches your screen (854×480, 800×480, 1024×600, 1280×400, 480×480 or 800×800).

> Windows may show a warning, because the installer is not signed.

## What you need <a id="prerequis"></a>

- SimHub (target version: 9.13.5), Le Mans Ultimate and a wheel with a screen.
- NeoRed LMU Data Plugin, by Haagel. The installer includes version 1.6.1.3. [Official page](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/).

## Install <a id="installer"></a>

1. Run the installer and point it to the SimHub folder. If SimHub is open, the installer asks before closing it.
2. Open SimHub and enable Ambitious Dashboard and NeoRed in “Add/remove features”.
3. Follow the Ambitious Dashboard assistant (dependencies, screen format, dashboard), then assign the dashboard to your wheel in SimHub.

## New in 0.5.4 <a id="nouveautes-054"></a>

- **Fuel**: more reliable calculation (litres and virtual energy), easier to read, warning if one more lap would not be possible.
- **Central block**: five styles to choose from, built-in functions, three battery looks. The 0.5.3 Legacy model is still available.
- **Themes and alerts**: outlines, tile backgrounds and the menu follow the theme; Lap review is easy to read with every theme; adjustable alert display time; the Roboto Condensed font installs itself.
- **Wheels and bars**: renameable wheels, larger top bar, widgets to move or remove, Controls and Display menus.
- **Assistant and updates**: driver name and number, profile import with a simple confirmation, betas offered on the Beta channel.

## New in 0.5.3 <a id="nouveautes-053"></a>

- **Composable bars**: choose the top and bottom widgets, click a tile to change its content, colours and size. New Classic layout by default; no more Identity tab (click the name, number or logo).
- **Startup assistant**: import a profile or create your look, and the dashboard installs itself.
- **New installer and uninstaller**: keep or delete your data.

## New in 0.5.2 <a id="nouveautes-052"></a>

- **Ambitious Menu**: it shows the real LMU values. On Pitstop you change virtual energy, fuel ratio, tyres, aero, pressures, ducts, brakes and repairs from the wheel; Electronics stays read only.
- **LMU shared memory plugin**: the assistant installs and enables it after you confirm. The Installation page has one card per element.
- **Dashboard**: Compact centre layout, tiles editable one by one, Tyres widget in five styles, alerts in Contour style, six flags redone, background per screen, palette on every screen, My themes, class profile in the header with Sync with Default.
- **Updating**: AmbitiousUpdater forces SimHub to close when it does not close by itself.

## New in 0.5.1 <a id="nouveautes-051"></a>

- **Buttons**: the page is rebuilt. A list of actions (screens, screen navigation) where each row takes a button from your wheel. A button assigned to Relative now shows the Relative screen. The press type (short, long) is chosen in SimHub.
- **About and reporting**: Settings → About shows the versions and links. "Report a bug or suggestion" opens the repository's "new issue" page, prefilled; nothing is sent for you. A link also lets you support the project (free amount).
- **Reset**: Settings → Reset returns Ambitious Dashboard to its factory state, with an automatic backup before anything is erased and an update offer if a new version exists.

## New in 0.5.0 <a id="nouveautes"></a>

- **Assistant** on first start, with the choice of your wheel screen resolution.
- Reworked **Studio**: zone layout, colours and themes, background and logo, driver identity.
- **Alerts**: position, on/off one by one, text sizes.
- **Profiles per wheel**: Default, Hypercar, LMP2, LMP3, LMGT3 and Nascar; create, rename, duplicate, delete, copy from one wheel to another.
- **Backup**: exporting the selection writes a file that rebuilds the same dashboard; importing reads it back.
- **Car**: rules link a car or a class to a profile.

## Preview <a id="apercu"></a>

![Screenshot of the assistant, step 1: dependency check](docs/user-manual/img/assistant-ok-en.png)

*Assistant: the dependency check on first start*

![Studio, Dashboard tab: layout and selected zone](docs/user-manual/img/studio-dashboard-en.png)

*Studio: the layout, and the settings of the zone clicked in the preview*

![Studio, Themes tab: general theme and screen palette](docs/user-manual/img/studio-themes-en.png)

*Studio: themes and colours*

![Studio, Alerts tab: places and switches](docs/user-manual/img/studio-alerts-en.png)

*Studio: where the alerts show, and which ones*

![Studio, Profiles tab: my wheels and their profiles](docs/user-manual/img/studio-profiles-en.png)

*Studio: my wheels and their profiles, export and import*

![Screenshot of the Buttons page: the list of actions and the wheel button for each](docs/user-manual/img/buttons-ok-en.png)

*Buttons: one action per row, the wheel button on the right*

![Car tab: the rules](docs/user-manual/img/vehicle-ok-en.png)

*Car: which car uses which profile*

![Settings, Installation page: dashboard up to date](docs/user-manual/img/settings-ok-en.png)

*Settings: the installed dashboard and its dependencies*

![Drawn preview of the Race screen](docs/user-manual/img/dashboard-course-all.png)

*Race screen (preview drawn by the Studio, sample values).*

![Drawn preview of the Relative screen](docs/user-manual/img/dashboard-relative-all.png)

*Relative screen (preview drawn by the Studio)*

## Updates <a id="mises-a-jour"></a>

The plugin looks for new versions in **Settings → Updates**. Nothing is downloaded or installed without your confirmation. The AmbitiousUpdater assistant shows the progress and replaces the files. The plugin only accepts the signed update manifest published with the release. You can also download the installer by hand from the [releases page](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases).

After an update from 0.4.2, go back to **Settings → Installation**: install the dashboard in your screen's resolution, then assign it to the screen again in SimHub.

## Known limits <a id="limites"></a>

- Only the 854×480 format has been tried on a wheel; the other five have not.
- Recognition of the LMP2, LMP3, LMGT3 and NASCAR classes still has to be checked in game.
- The Fuel page, the end-of-race calculation and the battery animation still have to be checked in a real race.

## Manuals <a id="manuels"></a>

[User manual](docs/user-manual/README.md) (French and English).

## Feedback <a id="retours"></a>

A problem or an idea: use Settings → About → "Report a bug or suggestion", or open an [issue](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Do not attach personal data or passwords.

## Credits and licence <a id="credits"></a>

NeoRed LMU Data Plugin is the work of Haagel.

No licence has been chosen yet: all rights reserved.
