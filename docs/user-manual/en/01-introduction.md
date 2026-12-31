# Introduction <a id="introduction"></a>

This manual explains Ambitious Dashboard, step by step, in driver language.
It exists in French and in English.
Both versions have the same structure.

## What Ambitious Dashboard does <a id="introduction-quoi"></a>

Ambitious Dashboard is a plugin for SimHub.
It shows a dashboard on your wheel's screen while you drive in Le Mans Ultimate.
The plugin installs the dashboard in your screen's resolution: 800×480, 854×480, 1024×600, 1280×400, 480×480 or 800×800. For another size, it takes the closest shape.

The product has two parts.

| Part | What it is | Where you see it |
|---|---|---|
| The plugin | An interface inside SimHub | SimHub's left menu, "Ambitious Dashboard" entry |
| The dashboard | The screens shown on your wheel (Race, Relative…) | Your wheel's screen, once you have assigned it to your device |

The plugin installs the dashboard, adjusts it and keeps it up to date.
It also picks a profile according to your car.
It lets you map your wheel's buttons.

## What you need <a id="introduction-prerequis"></a>

| Item | Detail |
|---|---|
| Windows | The system SimHub runs on |
| SimHub | Tested with SimHub 9.13.5 (recorded 2026-11-23) |
| Le Mans Ultimate | The only supported game |
| NeoRed LMU Data Plugin (by Haagel) | It feeds the dashboard with game data (energy and tyres). See [Install the plugin the dashboard depends on](02-installation.md#installation-dependances) |
| A device that shows a SimHub dashboard | A wheel with a screen, or a dedicated screen |

## Where the product stands <a id="introduction-etat"></a>

This manual describes version 0.5.4. Read this section before relying on a feature. The captures date from 0.5.0, 0.5.1 or later depending on the page: a screen may have changed a little since.

- On a wheel, only the 854×480 size has been tried. The other five resolutions are checked on captures only.
- Updating from 0.5.3 to 0.5.4 through the Beta channel has been tried. The Fuel page, the end-of-race calculation and the battery animation still have to be checked in a real race.
- The dashboard pictures are previews drawn by the Studio. No photo or capture of a real wheel is in this manual.
- The "to be proven in acceptance testing" mention flags a feature whose test is not recorded in this manual. The [Functions and statuses](91-fonctions-statuts.md#fonctions-statuts) table predates 0.5.0: it may still say "to be proven" for a feature already tried.

## How to read this manual <a id="introduction-lire"></a>

| You want to… | Go to |
|---|---|
| Install the product | [Installation](02-installation.md#installation) |
| Set everything up for the first time | [First setup](03-premiere-configuration.md#premiere-configuration) |
| Understand a plugin page | [The plugin pages](04-pages.md#pages) |
| Change the layout, colours, alerts, profiles | [Customization](05-personnalisation.md#personnalisation) |
| Update | [Updates](06-mises-a-jour.md#mises-a-jour) |
| Solve a problem | [Troubleshooting](07-depannage.md#depannage) |
| Find a quick answer | [Frequently asked questions](08-faq.md#faq) |
| Understand a word | [Glossary](90-glossaire.md#glossaire) |

A text in quotes "like this" reproduces a text of the plugin interface.

## The pages at a glance <a id="introduction-pages"></a>

The plugin has four tabs, plus the "Assistant" tab while a first-start step is missing.
They are described one by one in [The plugin pages](04-pages.md#pages).

| Page | What it is for | Detail |
|---|---|---|
| Assistant | The first start, in four steps | [Assistant](04-pages.md#page-assistant) |
| Studio | Layout, themes, alerts, profiles | [Studio](04-pages.md#page-studio) |
| Controls | Choose what each button of your wheel does | [Controls](04-pages.md#page-buttons) |
| Car | The rules that link a car to a profile | [Car](04-pages.md#page-vehicle) |
| Settings | Installation, Updates and Languages sections | [Installation](04-pages.md#page-install), [Updates](04-pages.md#page-updates), [Settings](04-pages.md#page-settings) |
