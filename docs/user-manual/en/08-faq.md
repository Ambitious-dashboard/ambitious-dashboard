# Frequently asked questions <a id="faq"></a>

The answers describe the plugin from its code and its texts. What has not yet been seen in SimHub is flagged "to be proven in acceptance testing"; the list is in [Functions and status](91-fonctions-statuts.md#fonctions-statuts). Technical words are in the [glossary](90-glossaire.md#glossaire).

## Compatibility and requirements <a id="faq-compatibilite"></a>

### Which versions of SimHub and of the game? <a id="faq-versions"></a>

The plugin is tested with **SimHub 9.13.5** (survey of 2026-11-23). It targets Le Mans Ultimate; no game version number is announced. With another SimHub version, behaviour is not guaranteed: the Installation section of Settings shows the SimHub version detected.

### Do I need another plugin? <a id="faq-neored"></a>

Yes: the dashboard reads Le Mans Ultimate data through the **NeoRed** plugin ("required", according to the Installation section of Settings). It is the work of Haagel. The Ambitious Dashboard plugin detects it, never downloads it, and guides you ("Official page", "How to install it", "Open the SimHub folder"); trial versions also offer to copy the supplied version, after your agreement. See [Dependencies](02-installation.md#installation-dependances) and [Dependencies: NeoRed](06-mises-a-jour.md#mises-a-jour-dependances).

### Which screen does the dashboard show on? <a id="faq-ecran"></a>

On your wheel's screen or a dedicated screen, in the 800×480, 854×480, 1024×600, 1280×400, 480×480 and 800×800 resolutions; for another size, the closest shape. It has to be assigned to your device in SimHub: the Installation section of Settings gives the steps, which are indicative. On a wheel, only 854×480 has been tried.

## My data <a id="faq-donnees"></a>

### Is my version 0.2 configuration kept? <a id="faq-migration"></a>

When SimHub starts, the plugin is designed to take your profile from the 0.2 series and convert it. Before that, it makes a backup copy next to it (a `profile.backup-0.2.x-<date>.json` file in the data folder). A migration report can be read afterwards.

**Warning:** once converted, the profile can no longer be read by the old version. If you reopen the old version, it may damage it: put the backup copy back then. Before any installation, make your own copy of `%LocalAppData%\AmbitiousDashboard\`, with SimHub closed.

This migration is to be proven in acceptance testing.

### Where are my settings? <a id="faq-dossier"></a>

In `%LocalAppData%\AmbitiousDashboard\`: your profile and settings, the car rules, the pictures you chose, the log (`logs\`), the backups (`backups\`) and the update files (`updates\`). To back up your settings, copy this folder with SimHub closed. The plugin does not write its settings in the SimHub folder; it only writes the dashboard there (in DashTemplates) when you install it, and the plugin files during an update you confirmed.

### Does the plugin send data? <a id="faq-donnees-envoyees"></a>

The only connection planned is the update check towards GitHub: it only sends the plugin's version number. No usage statistics are sent. A download only starts if you accept it. As no network call has been run for real, this remains to be proven in acceptance testing.

### Which language does the plugin use? <a id="faq-langue"></a>

The plugin exists in **French** and **English**. It follows the language set in SimHub: French (France) displays the interface in French, every other language displays it in English. The Languages section of Settings shows the detected language; it is read-only (see [Settings](04-pages.md#page-settings)). The texts of the dashboard itself (POS, LAPS, TYRES…) are in English whatever the choice.

## Use <a id="faq-usage"></a>

### Can I have several wheels? <a id="faq-volants"></a>

Yes: declare them in the assistant or in the Studio's "Wheel" menu. Each wheel has its profiles, and "Copy to" copies them to a wheel of the same resolution. Two wheels of different resolutions have not been tried yet.

### How do I keep my settings if I reinstall my PC? <a id="faq-sauvegarde"></a>

In Studio, "Profiles" tab, tick the profiles then "Export the selection". After reinstalling, "Import a file". The file carries the settings, car rules, wheel, buttons, language and images. This full path has not been tried after an uninstall yet.

### Does the plugin close SimHub? <a id="faq-fermeture"></a>

Not to install or repair the dashboard: the plugin neither closes nor restarts SimHub then. For a **plugin update**, SimHub must close and then restarts by itself, but only after your confirmation (see [Install a plugin update](06-mises-a-jour.md#mises-a-jour-installer)). This closing and restarting is to be proven in acceptance testing.

### Does an update erase my settings? <a id="faq-maj-reglages"></a>

The Updates page says your profiles and plugin settings are not touched. For the dashboard, a safety copy of your edited version is made before it is replaced. Still make your own copy the first time. To be proven in acceptance testing.

### What does "Uninstall" do on the Installation section of Settings? <a id="faq-desinstaller"></a>

It copies every "Ambitious Dashboard" folder to the backups (verified copy), then removes it from DashTemplates. Your profile and your log are not touched. It does not uninstall the plugin itself: to remove it, delete the three files from the SimHub folder by hand (see [Uninstalling](02-installation.md#installation-desinstaller)); uninstalling with the installer was tried by the maintainer for 0.4.2. To be proven in acceptance testing.

### Can I use the keyboard instead of the wheel buttons? <a id="faq-clavier"></a>

In principle yes, but in SimHub keyboard controls are turned off by default: turn them on in "Controls and events". The Controls page reminds you of this as long as no press has been received. To be proven in acceptance testing.

### Why does my screen show "—"? <a id="faq-tiret"></a>

The dash means "value unavailable", not zero: no game running, a car without that data, or a source that is not provided. See [Some values show "—"](07-depannage.md#depannage-valeurs).

### Where do the captures of this manual come from? <a id="faq-captures"></a>

From SimHub with version 0.5.0, with no game running, except the assistant one, taken outside SimHub with example data. The dashboard pictures are previews drawn by the Studio: none shows a real wheel.

## Updates and publication <a id="faq-publication"></a>

### Is there a beta version? <a id="faq-beta"></a>

A beta can be published as a pre-release on the releases page of the public repository, for manual download. It has the same number as the stable version that follows it. The "Beta" channel choice in the Updates section falls back to the stable channel and says so while the update manifest offers no beta.

### Is there an installer? <a id="faq-installeur"></a>

Yes. The Windows installer is published on the releases page of the public repository. It is not signed: Windows may show a warning. It includes NeoRed LMU Data Plugin. Follow the [Installation](02-installation.md#installation) chapter. The dashboard itself is installed by the plugin, never by the installer.

### Are the updates signed? <a id="faq-signature"></a>

The update **manifest** is signed: the plugin refuses a manifest whose signature it cannot verify, then checks every downloaded file against the SHA-256 checksum and size in the manifest. The installer and the plugin files themselves are not signed, though: Windows may show a warning. See [Windows warnings](02-installation.md#installation-windows).

## The project <a id="faq-projet"></a>

### Can I propose code or changes? <a id="faq-contribuer"></a>

The plugin's code is not public: no change request (pull request) is possible. You can, however, open a ticket to report a problem or give feedback.

### Where do I report a problem? <a id="faq-signaler"></a>

On the tickets page of the public repository: [github.com/Ambitious-dashboard/ambitious-dashboard/issues](https://github.com/Ambitious-dashboard/ambitious-dashboard/issues). Give the plugin version, what you were doing and the text of the message, with no sensitive information. Details: [Report a problem](07-depannage.md#depannage-signaler). Published versions, when there are some, will be on the [releases](https://github.com/Ambitious-dashboard/ambitious-dashboard/releases) page.
