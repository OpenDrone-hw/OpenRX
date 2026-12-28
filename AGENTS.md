# OpenRX

Home of the OpenRX receivers: the ExpressLRS targets of all four, and the issues
and releases from before they got their own repositories.

| Board | Repository |
|---|---|
| OpenRX Lite | [OpenDrone-hw/OpenRX-Lite](https://github.com/OpenDrone-hw/OpenRX-Lite) |
| OpenRX Lite-UFL | [OpenDrone-hw/OpenRX-Lite-UFL](https://github.com/OpenDrone-hw/OpenRX-Lite-UFL) |
| OpenRX Mono | [OpenDrone-hw/OpenRX-Mono](https://github.com/OpenDrone-hw/OpenRX-Mono) |
| OpenRX Gemini | [OpenDrone-hw/OpenRX-Gemini](https://github.com/OpenDrone-hw/OpenRX-Gemini) |

## ExpressLRS targets

`firmware/` is the one source of the OpenRX ExpressLRS targets. Board
repositories link here and keep no copy.

| File | Holds | Goes to |
|---|---|---|
| `firmware/targets.json` | `opendrone.rx_2400.lite_ufl`, `opendrone.rx_dual.mono` | [ExpressLRS/targets](https://github.com/ExpressLRS/targets), byte for byte the `opendrone` vendor block, through the fork [OpenDrone-hw/ExpressLRS-targets](https://github.com/OpenDrone-hw/ExpressLRS-targets): [ExpressLRS/Targets pull request 280](https://github.com/ExpressLRS/Targets/pull/280) |
| `firmware/targets-incutec.json` | Lite and Gemini (`lite`, `gemini`), which are not in production | Local builds, never upstream |

Validate a change with the upstream checker in a targets checkout with both
files merged in: `python3 .github/targets_validator.py`. A change to
`targets.json` goes to the fork and upstream in the same step.

To build, deep-merge the files into a targets checkout:
`jq -s '.[0] * .[1] * .[2]' targets.json <this>/firmware/targets.json <this>/firmware/targets-incutec.json`.

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.
