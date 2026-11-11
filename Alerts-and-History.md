# Alerts and history

The service (`emberd`, package `ember-service`) runs in the background as your user.

## History

Every 2 seconds it records CPU, memory, swap, network, disk, CPU temperature, battery and GPU
clock to `~/.local/state/ember/history.bin`, keeping the last hour. In Ember, set **Range: 1 h**
in the header to see it in every chart.

## Alerts

| Alert | When | Re-arms when | At most every |
|---|---|---|---|
| CPU | above 90% | below 75% | 5 minutes |
| Memory | above 90% | below 85% | 10 minutes |
| CPU temperature | above 90 °C | below 82 °C | 5 minutes |
| Battery (on battery only) | below 15% | above 20% | 15 minutes |

Each check uses a 10-second average, so a brief spike doesn't trigger an alert.

Test that notifications reach you: `emberd --test-notify`.

```sh
systemctl --user status ember.service     # is it running?
systemctl --user restart ember.service
```
