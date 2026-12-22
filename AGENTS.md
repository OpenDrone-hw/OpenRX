# OpenRX family hub

This repository is the durable family home for OpenRX. It preserves the
combined repository history, stars, issues, tags, and releases, and it owns
the ExpressLRS target definitions of every OpenRX board (`firmware/`). It does
not own live KiCad sources after the split.

## Scope routing

| Board | Authoritative repository |
|---|---|
| OpenRX Lite (not in production) | [OpenDrone-hw/OpenRX-Lite](https://github.com/OpenDrone-hw/OpenRX-Lite) |
| OpenRX Lite-UFL | [OpenDrone-hw/OpenRX-Lite-UFL](https://github.com/OpenDrone-hw/OpenRX-Lite-UFL) |
| OpenRX Mono | [OpenDrone-hw/OpenRX-Mono](https://github.com/OpenDrone-hw/OpenRX-Mono) |
| OpenRX Gemini (not in production) | [OpenDrone-hw/OpenRX-Gemini](https://github.com/OpenDrone-hw/OpenRX-Gemini) |

Route board design, validation, rendering, and release work to the
corresponding repository; ExpressLRS target work stays here. Keep family navigation and cross-board context
here; historical discussion stays in Git history and GitHub threads. Do not
copy board facts back into this repo when a link to the authoritative board
README or AGENTS file is sufficient.

The original combined source remains available through Git history and the
`rev2` and `rev2.1` tags. Do not recreate a second live copy on this branch.

## ExpressLRS targets

`firmware/` is the one source of the OpenRX ExpressLRS targets. Board
repositories link here and keep no copy.

| File | Holds | Goes to |
|---|---|---|
| `firmware/targets.json` | `opendrone.rx_2400.lite_ufl`, `opendrone.rx_dual.mono` | [ExpressLRS/targets](https://github.com/ExpressLRS/targets), byte for byte the `opendrone` vendor block, through the fork [OpenDrone-hw/ExpressLRS-targets](https://github.com/OpenDrone-hw/ExpressLRS-targets): [ExpressLRS/Targets pull request 280](https://github.com/ExpressLRS/Targets/pull/280) |
| `firmware/targets-incutec.json` | Lite and Gemini (`lite`, `gemini`), which are not in production | Local builds, never upstream |

One target per board serves every region. The region is a build option: EU
`Regulatory_Domain_EU_CE_2400` and `eu_868`, US `Regulatory_Domain_ISM_2400`
and `fcc_915`.

Every entry is an `overlay` on an upstream `Generic C3` layout file, so there
are no layout files of our own. Pins, RF switch table and power values were
checked against the released schematics (Mono rev2.2, Lite-UFL rev2.3); Mono
rev2.3 and Lite-UFL rev2.4 have the same pins and RF path.
`min_version` is the oldest release tested on hardware, ExpressLRS 4.1.0.
Validate a change with the upstream checker in a targets checkout with both
files merged in: `python3 .github/targets_validator.py`. A change to
`targets.json` goes to the fork and upstream in the same step.

To build, deep-merge the files into a targets checkout:
`jq -s '.[0] * .[1] * .[2]' targets.json <this>/firmware/targets.json <this>/firmware/targets-incutec.json`.

## The sample panel

`panel/` holds `OpenRX-panel-rev2.2`: the four boards joined into one 4-in-1
panel by breakaway webs with mouse-bite rows, for combined fabrication and
assembly. The fab arrays this panel and adds rails and fiducials; it does not
panelise mixed designs or edit customer Gerbers. It is manufacturing geometry,
not a design source.

It is generated, never edited: `panel/panel.json` names each board's
repository, tag, offset and reference block, and
`$KPY <hardware-tooling>/hardware/kicad/panel_merge.py panel/panel.json` rebuilds it
from the tagged board files, refills every zone and writes the refmap.
`--check` must pass before a release. A hand-edited panel shipped an empty
Mono In3 +3V3 plane in 2026 and every Mono built from it was dead.
The webs and mouse bites come from `frame` in `panel.json`: the outline and
`Panelization:` footprints of the earlier panel at commit 0459acc, nothing else
of it. Copper keepouts over each web keep the planes as on the released boards.

A change to nets, footprints or component values goes to the owning board
repository; tag it, update the tag in `panel.json` and rebuild. References are
unique in blocks of 100 per board, so `U217` is OpenRX-Lite-UFL's `U17`; nets
are named `<board>/<net>`. `mpn_renumber` holds only manufacturer renumbers of
the same part, with the source.

Release it with the production handoff adapter and `--panel-of` naming the four
released board BOMs: the adapter checks the panel BOM line by line against them.
`panel/single/<board>/` holds one board per variant, built the same way from
a one-board `panel.json` with no frame: the board at tag `rev2.2` with its
own references and outline, titleblock `rev2.2` and the same `mpn_renumber`
(Mono and Gemini). Lite and Lite-UFL are `rev2.3`, with the 1 Nov 2026 fix:
released directly from their board repositories, whose titleblock says
`rev2.3`, so no single board is kept here for them.
It is for fabricating each variant on its own, where the fab arrays each
design itself. Release each with `--panel-of` naming that
board's released BOM.
The OpenDrone release standard is
[RELEASES.md](https://github.com/OpenDrone-hw/.github/blob/main/RELEASES.md).

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.
