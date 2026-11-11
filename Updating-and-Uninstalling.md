# Updating and uninstalling

## Update

```sh
ember update
```

or, if you don't have the app installed:

```sh
ember-install --update
```

This updates every Ember part you have to the latest release, deletes files that newer
versions no longer use, and restarts the service, widget and applets. If you're already on the
latest version it says so and stops.

## Add parts later

```sh
ember install service clock
```

## Uninstall everything

```sh
ember uninstall
```

This removes everything Ember ever put on your machine:

1. Takes Ember's applets out of your top panel and puts COSMIC's own applets back in their
   places. If that ever fails, it restores the panel layout saved before Ember was installed.
2. Shows the app launchers you hid with Ember again.
3. Stops the service, widget, applets and any open Ember window.
4. Removes all Ember packages.
5. Deletes your Ember settings, history and caches.
6. Lists anything it couldn't remove (normally nothing).

## Uninstall only some parts

```sh
ember uninstall widget sound
```

Only those parts are removed. Removed applets come out of the panel, with COSMIC's applet
put back. Shared packages (`ember-applet`, `ember-common`) are removed once nothing needs them.

## Without the `ember` command

The same works from the web, which is handy if Ember is half-installed:

```sh
curl -fsSL https://raw.githubusercontent.com/n1th1n-19/ember/main/install.sh | bash -s -- --uninstall
```
