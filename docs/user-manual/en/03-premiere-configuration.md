# First setup <a id="premiere-configuration"></a>

This chapter guides you from installation to your first lap with the dashboard.
It assumes the plugin is installed and enabled: see [Installation](02-installation.md#installation).
Every step is "to be proven in acceptance testing".

## Overview <a id="config-ensemble"></a>

| Step | What you do | Where |
|---|---|---|
| 1 | Open the plugin in SimHub | SimHub's left menu |
| 2 | Check SimHub and the plugin the dashboard depends on | Installation page |
| 3 | Install the dashboard | Installation or Home page |
| 4 | Assign the dashboard to your device | SimHub, "Devices" screen |
| 5 | Start the game and check the detection | Home and Vehicle pages |
| 6 | Map the buttons of your wheel | Buttons page |
| 7 | Customise (optional) | Studio page |

## Step 1: open the plugin <a id="config-ouvrir"></a>

1. Start SimHub.
2. In the left menu, open "Ambitious Dashboard".
3. The Home page opens first.
4. The "Where am I?" block sums up the state: the detected car, the dashboard and the plugin version.
5. When an update waits for you, the "Updates" page says so. Home does not mention it.

You can change page by clicking a tab.
You can also use the keyboard: Tab moves from one element to the next, the left and right arrows move from one tab to another when the tab bar has the focus. There is no shortcut to change page.
These keys are "to be proven in acceptance testing".

## Step 2: check SimHub and the dependency <a id="config-dependance"></a>

1. Open the Installation page.
2. On the right, look at the "SimHub" card. It should say "Compatible".
3. Look at the "NEORED LMU DATA PLUGIN" card.
4. If it says "Absent", install the plugin: see [Installing the plugin the dashboard depends on](02-installation.md#installation-dependances).
5. When it says "Present", go on to the next step.

## Step 3: install the dashboard <a id="config-installer"></a>

1. On the Installation page, look at the "Ambitious Dashboard" card.
2. If it says "Not installed", click "Install".
3. Then click "Confirm".
4. Wait until the copy ends.
5. The card should say "Up to date".

If SimHub is not detected, use "Open in SimHub".
The plugin then prepares the dashboard file.
In Dash Studio, use "Import" with this file.

## Step 4: assign the dashboard to your device <a id="config-affecter"></a>

This step is done in SimHub, not in the plugin.
The plugin shows a help: on the Installation page, click "Assign to the device" (right after an installation, the Home page offers "See the instructions", which takes you there).
The steps below follow this help.
They are indicative: the "Devices" screen may vary with your device.

1. In SimHub's left menu, open "Devices".
2. Choose your device (screen or wheel).
3. Open the dashboard list of that device.
4. Choose the dashboard whose name starts with "Ambitious Dashboard" and carries the installed version number.
5. Check the display on the device.
6. If the dashboard is not in the list, restart SimHub yourself.

After each dashboard update, redo this assignment.
The folder name carries the version number.

## Step 5: start the game and check the detection <a id="config-detection"></a>

1. Start Le Mans Ultimate.
2. Go on track with a car.
3. Open the Home page.
4. The "Where am I?" block should show the game, the car, the class and the profile.
5. The "Detected" chip appears when the car is read.
6. Check in SimHub that the Ambitious dashboard is displayed.

Please note:

- The car catalogue delivered is very short. A car it does not know is classed "Unknown" and gets a neutral profile.
- The Hypercar, LMP2 and LMGT3 classes are "to be proven in acceptance testing".
- The capabilities of the car (hybrid, ABS, traction control, regeneration, boost) stay "Unknown" until they are measured.

To change the profile of a car, open the [Vehicle](04-pages.md#page-vehicle) page.

## Step 6: map the buttons of your wheel <a id="config-boutons"></a>

The rule is "one screen = one button".
Each dashboard screen can have its own button on your wheel.
The mapping is done in SimHub, in "Controls and events".

1. Open the [Buttons](04-pages.md#page-buttons) page.
2. On each line, find the name of the action.
3. In SimHub, open "Controls and events".
4. Choose a button of your wheel, then the Ambitious action you want.
5. To use a keyboard key, turn the keyboard controls on first. They are turned off by default in SimHub.
6. Go back to the Buttons page. The current screen and the last action follow every press.

All the buttons are unproven hypotheses: "to be proven in acceptance testing".
The detail is in [Buttons](04-pages.md#page-buttons).

## Step 7: customise (optional) <a id="config-personnaliser"></a>

The Studio changes colours, texts, sizes and pictures.
Nothing is applied until you click "Save".
You can always go back to the original setting.

1. Open the [Studio](04-pages.md#page-studio) page.
2. Choose a theme in "Role palette".
3. Or click an element of the preview to set it up on its own.
4. Click "Save".

The detail is in [Customisation](05-personnalisation.md#personnalisation).
The effect on the dashboard inside SimHub is "to be proven in acceptance testing".

## The interface language <a id="config-langue"></a>

The plugin interface exists in French and in English.
It follows the language set in SimHub, and refreshes without restarting SimHub.
French (France) displays the interface in French; every other language displays it in English.
The Languages section of Settings shows the detected language. It is read-only: you change the language in SimHub.

## What if something goes wrong? <a id="config-depannage"></a>

- The dashboard does not appear: open [Troubleshooting](07-depannage.md#depannage).
- A value stays "—": open [Troubleshooting](07-depannage.md#depannage).
- A button has no effect: open [Troubleshooting](07-depannage.md#depannage).
- A quick question: open [Frequently asked questions](08-faq.md#faq).
