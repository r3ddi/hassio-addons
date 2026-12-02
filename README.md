# Home Assistant Add-ons by r3ddi

Personal Home Assistant app (add-on) repository. Each add-on lives in its own folder and is
built locally by Home Assistant from source (most of them from a fork pinned to a specific commit).

## Installation

Settings → Apps → App store → ⋮ → Repositories → add:

```
https://github.com/r3ddi/hassio-addons
```

> Do not rename or move this repository: Home Assistant derives the app slug prefix from the
> repository URL, so a new URL means reinstalling and reconfiguring every app.

## Add-ons

| Add-on | Folder | Version | Source | Upstream | Changes vs. upstream |
|--------|--------|---------|--------|----------|----------------------|
| Noah-MQTT (PV1/PV2) | [`noah-mqtt`](noah-mqtt) | 0.0.29-pv.1 | [r3ddi/noah-mqtt](https://github.com/r3ddi/noah-mqtt) | [mtrossbach/noah-mqtt](https://github.com/mtrossbach/noah-mqtt) | Publishes per-MPPT PV1/PV2 voltage and current of the Growatt NOAH 2000 |

## Adding a new add-on

1. Create a folder `<addon>/` with `config.json` (unique `slug`), `build.yaml`, `Dockerfile`,
   `CHANGELOG.md` and optional `translations/` / `rootfs/`.
2. `build.yaml` is required: current Supervisor versions no longer pass `BUILD_FROM` on their own.
3. For forks: build in a multi-stage Dockerfile from the fork at a pinned commit (`ARG ..._REF=<sha>`).
4. Add a row to the table above.

## Updating an add-on

1. Push the change to the source fork.
2. Bump the pinned commit in the add-on's `Dockerfile` and `version` in `config.json`, add a `CHANGELOG.md` entry.
3. Push — Home Assistant offers the update after the next store refresh.
