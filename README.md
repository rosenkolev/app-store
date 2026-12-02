# App store

A **Docker Apps** store: self-hosted apps for [Docker Apps](https://github.com/rosenkolev/home-assistant-docker-integration)
(Home Assistant), in English, German and Bulgarian. Versions of the apps listed in `auto_updated_apps.json` follow their releases automatically.

| | App | Description |
| - | - | - |
| <img src="Apps/bluetooth-to-speaker/icon.png" width="32"> | [Bluetooth to Speaker](https://github.com/rosenkolev/bluetooth-to-speaker) | Turn your server into a Bluetooth speaker, with DLNA playback and Home Assistant controls |
| <img src="Apps/bluetooth-to-hdmi-cec/icon.png" width="32"> | [Bluetooth to HDMI-CEC](https://github.com/rosenkolev/bluetooth-to-hdmi-cec) | Control the TV and receiver over HDMI-CEC from Home Assistant, phones and Bluetooth to Speaker |
| <img src="https://raw.githubusercontent.com/eclipse-mosquitto/mosquitto/master/logo/mosquitto-logo-only.svg" width="32"> | [Eclipse Mosquitto](https://mosquitto.org) | MQTT broker with a login, for Home Assistant and the apps above (they start after it when it is installed) |

## Add the store

**Settings > Devices & services > Docker Apps > Add app store repository**, URL
`https://github.com/rosenkolev/app-store`, format **Docker Apps**.

## Add an app

1. Add `Apps/<app>/docker-compose.yml` with `x-docker-apps` (texts in `en`, `de` and `bg`) and an `icon.png`.
   See [Create your own app repository](https://github.com/rosenkolev/home-assistant-docker-integration/blob/main/docs/create-a-repository.md).
2. Only to auto-update its version: add it to `auto_updated_apps.json`. The **Store** workflow then
   checks its GitHub repository daily, sets the new image tag on a release and commits.
3. Open a pull request: the **Store** workflow checks it.
