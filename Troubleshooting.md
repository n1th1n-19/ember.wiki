# Troubleshooting

## The installer says "no terminal to ask on"

It was run somewhere without a terminal. Name the parts and accept the questions:

```sh
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/ember/main/install.sh | bash -s -- --only all --yes
```

## Ember shows as "unknown" in the launcher, without its icon

COSMIC's launcher reads the list of apps at login. The installer refreshes it after installing
the app; if you installed by hand, log out and back in, or run `pkill -x cosmic-launcher`
(COSMIC starts it again straight away).

## An applet doesn't appear in the panel

- Check it's installed: `dpkg -l 'ember-applet-*'`
- Add it: `ember-applet --setup-panel sound` (use the applet's name)
- Your panel may hide when a window overlaps it. Move the mouse to the top of the screen.
- Restart the panel: `pkill -x cosmic-panel` (it comes straight back)

## COSMIC's own applet is missing after removing Ember's

```sh
ember-applet --restore-panel all
```

If Ember is already gone, copy back the layout saved before Ember:

```sh
cp ~/.local/state/ember/panel-backup-plugins_wings.ron ~/.config/cosmic/com.system76.CosmicPanel.Panel/v1/plugins_wings
```

Or add the applet in **COSMIC Settings → Desktop → Panel**.

## I can't see the desktop widget

It sits under your windows. Show the desktop, or turn on **Settings → Desktop widget → Float
above windows**. Check it's running in **Settings → Desktop widget**.

## Charts are empty on "Range: 1 h"

The hour of history comes from the service. Install and start it:

```sh
ember install service
systemctl --user enable --now ember.service
```

## No alerts

Run `emberd --test-notify`. If nothing appears, check Do Not Disturb is off and that the service
is running: `systemctl --user status ember.service`.

## A reading shows `--`

Ember couldn't measure it on your machine (for example, fans hidden by the firmware, or a GPU
whose driver isn't loaded). It shows `--` instead of guessing.

## Power profile or graphics mode is missing

Those need `system76-power`, which Pop!_OS includes. On other systems the Control page hides them.

## A control asks for a password

That's expected for system changes: other users' processes, system services, CPU settings and
fans. Ember's own root helper only accepts a fixed set of commands; see
[Permissions and security](Permissions-and-Security).
