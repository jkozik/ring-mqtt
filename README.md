# ring-mqtt on osprey

Runs tsightler/ring-mqtt so Home Assistant gets Ring **snapshot cameras**
(`camera.<name>_snapshot`) by MQTT discovery. The official Ring integration
stays in place; its pictures only change after motion recordings.

Main use: `camera.bayou_view_from_deck_snapshot` feeds the Naperville webcam
script (192.168.100.128), which fetches
`https://ha.jackkozik.com/api/camera_proxy/<entity_id>` with a long-lived token.

## Pieces
- `docker-compose.yml`: image pinned to 5.9.3; joins the `osprey-mqtt_default`
  network and talks to the `mosquitto` container as MQTT user `ringmqtt`
  (password in `~/projects/osprey-mqtt/passwords.env`).
- `data/config.json`: settings, including the MQTT URL and password. chmod 600.
- `data/ring-state.json`: Ring refresh token and per-camera settings such as
  snapshot mode. Written by ring-mqtt. Don't edit; don't share.

## Ring login (first time, or after Ring revokes the token)
It's another sign-in to the same Ring account (shows in Ring Control Center
as a device), not a new account. Open http://192.168.0.28:55123 on the Osprey
LAN, or from Naperville: `ssh -L 55123:192.168.0.28:55123 <osprey>` and then
http://localhost:55123. Enter the Ring email, password and 2FA code.
Symptom of a revoked token: snapshot pictures stop updating, and
`docker logs ring-mqtt` says no refresh token / auth failed.

## Bayou camera settings
In HA: Snapshot Mode = Interval. The interval follows the Ring app's Snapshot
Capture setting (14 min) for battery cameras.

## Upgrade
Edit the image tag, then `docker compose pull && docker compose up -d`.

## Scope
`location_ids` in data/config.json limits ring-mqtt to Osprey House
(1b47b2d6-53a6-488a-9241-f432fd063739). Without it, every location on the
account (including Naperville's alarm and Yale lock) shows up in HA. Removing
a location later doesn't delete its HA devices: publish an empty retained
message to each `homeassistant/<component>/<location_id>/<device>_<key>/config`
topic (the topics appear in `docker logs ring-mqtt`).

## Resources (measured 2026-11-28)
About 255 MB RAM (node ~270 MB RSS + go2rtc ~20 MB), under 1% CPU, 394 MB image.

## Moving to another host
`data/` is not in git, so it has to be carried over by hand.
- `data/config.json`: copy it (`scp`, never git), or build it from
  `config.json.example` and put in the `ringmqtt` password from
  `~/projects/osprey-mqtt/passwords.env`. Then `chmod 600`.
- `data/ring-state.json`: copy it too (`scp`, `chmod 600`). It holds the Ring
  login token and per-camera settings. If you skip it, ring-mqtt starts the
  login page again (see "Ring login"), and the Bayou camera has to be set back
  to Snapshot Mode = Interval in HA.
- `data/go2rtc.yaml`: skip it; ring-mqtt rewrites it at every start.
- The broker comes too: `~/projects/osprey-mqtt` must be running first,
  since this container joins its `osprey-mqtt_default` network.
- In `docker-compose.yml`, change `192.168.0.28` in the 55123 port line to the
  new host's LAN address.
