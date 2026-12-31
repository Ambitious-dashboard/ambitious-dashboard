# First setup <a id="premiere-configuration"></a>

This chapter takes you from installation to your first lap with the dashboard.
It assumes the plugin is installed and enabled: see [Installation](02-installation.md#installation).

## Overview <a id="config-ensemble"></a>

| Step | What you do | Where |
|---|---|---|
| 1 | Open the plugin in SimHub | SimHub's left menu |
| 2 | Check SimHub and the plugin the dashboard depends on | Assistant, step 1 |
| 3 | Declare your wheel's screen and install the dashboard | Assistant, steps 2 to 4 |
| 4 | Assign the dashboard to your device | SimHub, "Devices" screen |
| 5 | Start the game and check the display | Le Mans Ultimate |
| 6 | Map your wheel's buttons | Controls page |
| 7 | Customize (optional) | Studio page |

## Step 1: open the plugin <a id="config-ouvrir"></a>

1. Start SimHub.
2. In the left menu, open "Ambitious Dashboard".
3. On first start, the assistant opens in a window over the plugin.
4. You can close it (cross or Esc): while a step is missing, the "Assistant" tab stays in the bar.

## Step 2: check SimHub and the dependency <a id="config-dependance"></a>

1. The first step of the assistant lists Le Mans Ultimate, SimHub, the plugin and NeoRed LMU Data.
2. The game is not required at this point: "Start the game to detect it" does not block you.
3. If NeoRed is missing, click "Install" and confirm. See [Install the plugin the dashboard depends on](02-installation.md#installation-dependances).
4. The "Shared memory plugin" line says whether the LMU plugin is there. "Install" or "Enable" asks for your confirmation, with the game closed, then copies the file that SimHub provides and adds its entry to the game configuration (a copy of it is kept). This plugin does not block the assistant.
5. Click "Continue".

## Step 3: install the dashboard <a id="config-installer"></a>

1. Choose the format of your wheel's screen. The wheels listed under each format are examples.
2. If your screen is not listed, choose "Other screen" and enter its width and height.
3. You can name the wheel, and add others with "+ Add a wheel".
4. At the next step, install the dashboard and confirm.
5. At the last step, "Open the Studio" or "Finish".

You can also install the dashboard later, in Settings, [Installation](04-pages.md#page-install) section.

## Step 4: assign the dashboard to your device <a id="config-affecter"></a>

This step is done in SimHub, not in the plugin.
The plugin shows a help: in Settings, Installation section, click "Assign to the device".
The steps below repeat that help.
They are indicative: the "Devices" screen can vary with your device.

1. In SimHub's left menu, open "Devices".
2. Choose your device (screen or wheel).
3. Open the dashboard list of this device.
4. Choose the dashboard whose name starts with "Ambitious Dashboard" and carries the installed version and resolution, for example "Ambitious Dashboard 0.5.0 854x480".
5. Check the display on the device.
6. If the dashboard is not in the list, restart SimHub yourself.

After each dashboard update, assign it again.
The folder name carries the version number.

## Step 5: start the game and check detection <a id="config-detection"></a>

1. Start Le Mans Ultimate.
2. Go on track with a car.
3. Check that the Ambitious dashboard is shown on your wheel and that its values move.
4. In the [Car](04-pages.md#page-vehicle) page, the profile marked "Active" is the one that applies.

Note:

- The built-in car catalogue is very short. A car it does not know is classed "Unknown".
- The class names the game sends for LMP2, LMP3, LMGT3 and Nascar are still to be confirmed: the rules depend on them.

## Step 6: map your wheel's buttons <a id="config-boutons"></a>

The rule is "one screen = one button".
The mapping is done in SimHub, in "Controls and events".

1. Open the [Controls](04-pages.md#page-buttons) page.
2. On each row, note the name of the action.
3. In SimHub, open "Controls and events".
4. Choose a button of your wheel, then the Ambitious action you want.
5. To use a keyboard key, turn the keyboard controls on first. They are off by default in SimHub.
6. Come back to the Controls page. The current screen and the last action follow every press.

The detail is in [Controls](04-pages.md#page-buttons).

## Step 7: customize (optional) <a id="config-personnaliser"></a>

The Studio changes the layout, colours, alerts, your name and your number.
Nothing is applied until you click "Save".
You can always go back to the original setting.

1. Open the [Studio](04-pages.md#page-studio) page.
2. Click your name or number in the preview and enter them (the dashboard ships with "Ambitious" and number 1). The assistant already asked for them at the "Who is driving?" step.
3. In "Themes", choose a theme.
4. Click "Save".

The detail is in [Customization](05-personnalisation.md#personnalisation).

## The interface language <a id="config-langue"></a>

The plugin interface exists in French and in English.
It follows the language set in SimHub, and refreshes without restarting SimHub.
French (France) shows the interface in French; every other language shows it in English.
The Languages section of Settings shows the detected language. It is read-only: you change the language in SimHub.

## And if something is wrong? <a id="config-depannage"></a>

- The dashboard does not appear: open [Troubleshooting](07-depannage.md#depannage).
- A value stays "—": open [Troubleshooting](07-depannage.md#depannage).
- A button does nothing: open [Troubleshooting](07-depannage.md#depannage).
- A quick question: open [Frequently asked questions](08-faq.md#faq).
