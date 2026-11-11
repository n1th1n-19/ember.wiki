# Command line

## `ember`

| Command | What it does |
|---|---|
| `ember` | Open Ember |
| `ember --page <name>` | Open on a page: `cpu`, `memory`, `disks`, `network`, `temperatures`, `battery`, `gpu`, `fans`, `processes`, `services`, `control`, `apps`, `settings` |
| `ember --range 1h` | Charts show the last hour (needs the service) |
| `ember update` | Update every installed part |
| `ember install <parts...>` | Add parts |
| `ember uninstall` | Remove everything |
| `ember uninstall <parts...>` | Remove only these parts |
| `ember version` | Show the version |
| `ember help` | Show help |
| `ember --preview <applet>` | Show one panel applet's popup in a window (for layout work) |

`update`, `install` and `uninstall` accept `--yes` and `--dry-run`.

## `ember-install`

Shipped with every part. Same as the web installer:

```
ember-install [--update | --uninstall] [--only parts] [--yes] [--dry-run] [--deb DIR]
```

`--deb DIR` installs from `.deb` files in a folder instead of downloading.

## `ember-applet`

| Command | What it does |
|---|---|
| `ember-applet --setup-panel <names\|all>` | Add applets to the top panel, replacing COSMIC's matching ones |
| `ember-applet --restore-panel <names\|all>` | Take them out and put COSMIC's back |
| `ember-applet <name>` | Run one applet (the panel does this for you) |

Names: `readings clock sound bluetooth network power dnd tiling session media awake`.

## `ember-widget`

| Command | What it does |
|---|---|
| `ember-widget` | Show the desktop widget |
| `ember-widget --autostart on\|off` | Start it at login, or stop doing so |

## `emberd`

| Command | What it does |
|---|---|
| `emberd` | Run the history and alerts service (normally started by systemd) |
| `emberd --test-notify` | Send one test alert, to check notifications work |

```sh
systemctl --user status ember.service
```
