**English** · [Français](README.md)

# Ambitious Dashboard <a id="ambitious-dashboard"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/user-manual/img/logo-horizontal-dark.png">
  <img src="docs/user-manual/img/logo-horizontal.png" alt="Ambitious Dashboard logo">
</picture>

*Your dashboard. Your identity. Your race.*

Free sim racing dashboard for SimHub: a plugin and a dashboard for wheels with a screen, built for Le Mans Ultimate. You choose the layout, colours, images and alerts, with one profile per type of car.

## Download <a id="telecharger"></a>

> **0.5.0 is a beta.** The plugin does not offer it as an update: install it by hand with the installer below. The latest stable version is still [0.4.2](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/tag/v0.4.2).

**[Windows installer 0.5.0 beta](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/download/v0.5.0-beta/AmbitiousDashboard-0.5.0-setup.exe)** · [SHA-256 sums](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/download/v0.5.0-beta/SHA256SUMS.txt) · [Release notes](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases/tag/v0.5.0-beta)

The dashboard is included in the plugin: its assistant installs the one that matches your screen (854×480, 800×480, 1024×600, 1280×400, 480×480 or 800×800).

> Windows may show a warning, because the installer is not signed.

## What you need <a id="prerequis"></a>

- SimHub (target version: 9.13.5), Le Mans Ultimate and a wheel with a screen.
- NeoRed LMU Data Plugin, by Haagel. The installer includes version 1.6.1.3. [Official page](https://community.lemansultimate.com/index.php?threads/simhub-plugin-dashboards-overlays-led-profiles-streamdeck-strategy-planner-and-more-last-update-26-06-2026-v1-6-1-3.7638/).

## Install <a id="installer"></a>

1. Run the installer and point it to the SimHub folder. If SimHub is open, the installer asks before closing it.
2. Open SimHub and enable Ambitious Dashboard and NeoRed in “Add/remove features”.
3. Follow the Ambitious Dashboard assistant (dependencies, screen format, dashboard), then assign the dashboard to your wheel in SimHub.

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

![Studio, Identity tab: name, number, background and logo](docs/user-manual/img/studio-identity-en.png)

*Studio: driver identity (demo name)*

![Studio, Profiles tab: my wheels and their profiles](docs/user-manual/img/studio-profiles-en.png)

*Studio: my wheels and their profiles, export and import*

![Screenshot of the Buttons page: one button per screen and the global actions](docs/user-manual/img/buttons-ok-en.png)

*Buttons: change screens from the wheel*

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
- Wheel button mapping still has to be checked.

## Manuals <a id="manuels"></a>

[User manual](docs/user-manual/README.md) (French and English).

## Feedback <a id="retours"></a>

A problem or an idea: open an [issue](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Do not attach personal data or passwords.

## Credits and licence <a id="credits"></a>

NeoRed LMU Data Plugin is the work of Haagel.

No licence has been chosen yet: all rights reserved.
