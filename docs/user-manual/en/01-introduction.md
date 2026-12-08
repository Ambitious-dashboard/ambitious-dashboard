# Introduction <a id="introduction"></a>

This manual explains Ambitious Dashboard step by step, in plain driver language.
It exists in French and in English.
Both versions have the same structure.

## What Ambitious Dashboard does <a id="introduction-quoi"></a>

Ambitious Dashboard is a plugin for SimHub.
It shows a dashboard on your wheel screen while you drive in Le Mans Ultimate.
The dashboard has a fixed size of 850 × 480 pixels.

The product has two parts.

| Part | What it is | Where you see it |
|---|---|---|
| The plugin | An interface inside SimHub, with 5 pages | SimHub's left menu, entry "Ambitious Dashboard" |
| The dashboard | The screens shown on your wheel (Race, Relative…) | Your wheel screen, once assigned to your device |

The plugin installs the dashboard, sets it up and keeps it up to date.
It also detects your car and its profiles.
It lets you map the buttons of your wheel.

## What you need <a id="introduction-prerequis"></a>

| Item | Detail |
|---|---|
| Windows | The system SimHub runs on |
| SimHub | Tested with SimHub 9.13.5 (checked on 2026-11-23) |
| Le Mans Ultimate | The only game supported |
| The LMU_NeoRedPlugin plugin (by Haagel) | It gives the dashboard some game data. See [Installing the plugin the dashboard depends on](02-installation.md#installation-dependances) |
| A device that shows a SimHub dashboard | A wheel with a screen, or a dedicated screen |

## Where the product stands <a id="introduction-etat"></a>

This manual describes version 0.4.2, published on the releases page of the public repository. Read this section before you rely on any function.

- Several chapters date from 0.3 and have not been fully rewritten. The "to be proven in acceptance testing" mentions come from that time: many functions have since been tried in SimHub by the maintainer, lot by lot, from 0.4.0 to 0.4.2. The table [Functions and statuses](91-fonctions-statuts.md#fonctions-statuts) has not been refreshed yet: it may show "to be proven" for a function that has already been tried.
- The screenshots come from a test bench outside SimHub, with sample data. Some show an earlier version of the interface.
- No real capture of the dashboard on a wheel exists in this manual. The dashboard images are previews drawn by the Studio.
- The installer and the updates are described in [Installation](02-installation.md#installation) and [Updates](06-mises-a-jour.md#mises-a-jour).
- Since 0.4.2, Installation, Updates and Languages are sections of the Settings page, and the Diagnostics tab no longer exists.

## How to read this manual <a id="introduction-lire"></a>

| You want to… | Go to |
|---|---|
| Install the product | [Installation](02-installation.md#installation) |
| Set everything up for the first time | [First setup](03-premiere-configuration.md#premiere-configuration) |
| Understand a plugin page | [The plugin pages](04-pages.md#pages) |
| Change colours, texts, pictures | [Customisation](05-personnalisation.md#personnalisation) |
| Update | [Updates](06-mises-a-jour.md#mises-a-jour) |
| Solve a problem | [Troubleshooting](07-depannage.md#depannage) |
| Find a quick answer | [Frequently asked questions](08-faq.md#faq) |
| Understand a word | [Glossary](90-glossaire.md#glossaire) |

The mention "to be proven in acceptance testing" flags a function whose test is not recorded in this manual.
A text in quotation marks "like this" reproduces a text of the plugin interface.

## The 5 pages at a glance <a id="introduction-pages"></a>

The plugin has 5 pages, in this order.
They are described one by one in [The plugin pages](04-pages.md#pages).

| Page | What it is for | Detail |
|---|---|---|
| Home | See where you stand: game, car, class, profile, dashboard | [Home](04-pages.md#page-home) |
| Studio | Set up the colours, texts and pictures of the dashboard | [Studio](04-pages.md#page-studio) |
| Buttons | Choose what each button of your wheel does | [Buttons](04-pages.md#page-buttons) |
| Vehicle | Manage the profiles and the rules that link a car to a profile | [Vehicle](04-pages.md#page-vehicle) |
| Settings | Sections Installation (install the dashboard and check what it depends on), Updates (check for and install a new version) and Languages. A Developer section appears once developer mode is on | [Installation](04-pages.md#page-install), [Updates](04-pages.md#page-updates), [Settings](04-pages.md#page-settings) |
