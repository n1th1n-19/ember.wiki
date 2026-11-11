# Panel applets

Ember's applets live in the COSMIC top panel. Each one is its own package, so install only the
ones you want.

| Applet | Replaces | In the panel | Popup |
|---|---|---|---|
| `readings` | (new) | CPU, memory and temperature meters | every reading, power profile, Open Ember |
| `clock` | Date and time | date and time | month calendar |
| `sound` | Sound | volume icon | volume and microphone sliders, mute, output and input device |
| `bluetooth` | Bluetooth | Bluetooth icon (dot when connected) | on/off, paired devices, connect, battery level |
| `network` | Network | wired, Wi-Fi or airplane icon | connection, IP, speed, airplane mode, Wi-Fi networks with Connect |
| `power` | Power and battery | battery with percent | profiles, screen and keyboard brightness |
| `dnd` | (beside Notifications) | bell | Do Not Disturb |
| `tiling` | Tiling | tiles icon | new workspaces tiled or floating |
| `session` | Power menu | power icon | lock, log out, suspend, restart, shut down |
| `media` | (new) | note and track title | now playing, previous, play/pause, next |
| `awake` | (new) | coffee cup | click to keep the screen and computer awake |

## Adding and removing

The installer offers to add the applets you installed. Ember's version takes the place of
COSMIC's matching applet; removing it puts COSMIC's back in the same place.

```sh
ember-applet --setup-panel sound,clock
ember-applet --restore-panel sound,clock
```

Or in Ember: **Settings → Panel applets**. Highlighted applets are in your panel; click one to
add or remove it. **All Ember's** and **All COSMIC's** switch everything at once.

The first time Ember changes your panel, it saves your original layout to
`~/.local/state/ember/panel-backup-plugins_wings.ron`.

## Notes

- **Do Not Disturb** sits next to COSMIC's notifications applet instead of replacing it, so you
  keep your notification list.
- **Wi-Fi**: saved networks connect with one click. New secured networks ask for the password
  in the popup; it goes straight to NetworkManager and never appears on a command line.
- **Log out, restart and shut down** ask for a second click.
- **Keep awake** turns itself off when you log out.
