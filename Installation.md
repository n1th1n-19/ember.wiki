# Installation

**Needs:** Pop!_OS 24.04 or Ubuntu 24.04 with the COSMIC desktop, on x86-64. Other
Debian-based COSMIC setups should work but aren't tested.

```sh
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/ember/main/install.sh | bash
```

The installer asks which parts you want, shows exactly what it will install, and asks before
changing anything. It needs your password once, to install the packages.

## Parts

| Part | Package | What it is |
|---|---|---|
| `app` | `ember` | The Ember window, plus the small root helper used by its controls |
| `service` | `ember-service` | `emberd`: keeps an hour of history for the charts and sends alerts |
| `widget` | `ember-widget` | A readings card on your desktop |
| `applets` | `ember-applet-*` | All eleven panel applets |
| `readings` `clock` `sound` `bluetooth` `network` `power` `dnd` `tiling` `session` `media` `awake` | `ember-applet-<name>` | One panel applet each |
| `all` | `ember-full` | Everything |

Every part also brings `ember-common` (icon, licenses, the `ember-install` script). Applets
share one program, `ember-applet`, which is pulled in automatically.

## Choose parts without questions

```sh
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/ember/main/install.sh | bash -s -- --only app,widget,sound,clock
```

Add `--yes` to accept every question, or `--dry-run` to only print what would happen.

## What the installer does

1. **Downloads** the packages for the latest release (with a progress bar).
2. **Installs** them with `apt` (asks for your password).
3. **Sets up**, asking each time:
   - start the history and alerts service now and at login
   - put the applets you chose into your top panel (see [Panel applets](Panel-Applets))
   - show the desktop widget now and at login

## Where files go

| Where | What |
|---|---|
| `/usr/bin/` | `ember`, `ember-applet`, `ember-widget`, `emberd`, `ember-install` |
| `/usr/libexec/ember/ember-helper` | root helper, only run through a password prompt |
| `/usr/share/applications/` | launchers for the app, applets and widget |
| `/usr/share/icons/hicolor/` | the icon |
| `/usr/share/polkit-1/actions/` | the helper's polkit policy |
| `/usr/lib/systemd/user/ember.service` | the background service |
| `~/.config/cosmic/io.github.n1th1n_19.Ember/` | your settings |
| `~/.local/state/ember/` | history and a backup of your panel layout |

## Install a downloaded package by hand

Every release has the `.deb` files attached:
[Releases](https://github.com/n1th1n-19/ember/releases). For example:

```sh
sudo apt install ./ember-common_*_all.deb ./ember_*_amd64.deb
```
