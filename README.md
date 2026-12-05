# App store

A **Docker Apps** store: self-hosted apps for [Docker Apps](https://github.com/rosenkolev/home-assistant-docker-integration)
(Home Assistant), in English, German and Bulgarian. Versions of the apps listed in `auto_updated_apps.json` follow their releases automatically.

| | App | Description |
| - | - | - |
| <img src="Apps/bluetooth-to-speaker/icon.png" width="32"> | [Bluetooth to Speaker](https://github.com/rosenkolev/bluetooth-to-speaker) | Turn your server into a Bluetooth speaker, with DLNA playback and Home Assistant controls |
| <img src="Apps/bluetooth-to-hdmi-cec/icon.png" width="32"> | [HDMI-CEC](https://github.com/rosenkolev/hdmi-cec) | Control the TV, receiver and other HDMI devices over HDMI-CEC: from Home Assistant (MQTT), the web UI, phones over Bluetooth and other services |
| <img src="https://raw.githubusercontent.com/eclipse-mosquitto/mosquitto/master/logo/mosquitto-logo-only.svg" width="32"> | [Eclipse Mosquitto](https://mosquitto.org) | MQTT broker with a login, for Home Assistant and the apps above (they start after it when it is installed) |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/immich.svg" width="32"> | [Immich](https://immich.app) | Photo and video backup with the RK3588 encoder and NPU; optional public share links and video shrinking |
| <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/opencloud.svg" width="32"> | [OpenCloud](https://opencloud.eu) | File sync and sharing on the NAS folders; optional Collabora Online editor |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/jellyfin.svg" width="32"> | [Jellyfin](https://jellyfin.org) | Media server for movies, shows and music, RK3588 hardware transcoding |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/cloudflare.svg" width="32"> | [Cloudflare Tunnel](https://github.com/cloudflare/cloudflared) | Publish chosen services, such as Immich share links, on your domain without opening ports |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/audiobookshelf.svg" width="32"> | [Audiobookshelf](https://www.audiobookshelf.org) | Audiobooks, ebooks and podcasts |
| <img src="https://www.eufy.com/favicon.ico" width="32"> | [Eufy Security](https://github.com/bropat/eufy-security-ws) | Eufy cameras and doorbells in Home Assistant, with go2rtc live streams (RK3588 H.264) |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/pi-hole.svg" width="32"> | [Pi-hole](https://pi-hole.net) | Network-wide ad blocking DNS |
| <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/radarr.svg" width="32"> | [Mediarr](https://wiki.servarr.com) | Prowlarr and qBittorrent, with Radarr, Sonarr and Listenarr to turn on or off |

## Add the store

**Settings > Devices & services > Docker Apps > Add app store repository**, URL
`https://github.com/rosenkolev/docker-apps-store`, format **Docker Apps**.

## Add an app

1. Add `Apps/<app>/docker-compose.yml` with `x-docker-apps` (texts in `en`, `de` and `bg`) and an `icon.png`.
   See [Create your own app repository](https://github.com/rosenkolev/home-assistant-docker-integration/blob/main/docs/create-a-repository.md).
2. Only to auto-update its version: add it to `auto_updated_apps.json`. The **Store** workflow then
   checks its GitHub repository daily, sets the new image tag on a release and commits.
3. Open a pull request: the **Store** workflow checks it.
