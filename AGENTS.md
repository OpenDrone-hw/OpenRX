# OpenRX family hub

This repository is the durable family home for OpenRX. It preserves the
combined repository history, stars, issues, tags, and releases, and it owns
the ExpressLRS target definitions of every OpenRX board (`firmware/`). It does
not own live KiCad sources after the split.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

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
| `firmware/targets.json` | `opendrone.rx_2400.lite_ufl`, `opendrone.rx_dual.mono` | [ExpressLRS/targets](https://github.com/ExpressLRS/targets), byte for byte the `opendrone` vendor block, through the fork [OpenDrone-hw/ExpressLRS-targets](https://github.com/OpenDrone-hw/ExpressLRS-targets) |
| `firmware/targets-incutec.json` | EU builds (`lite_ufl_eu`, `mono_eu`) and Lite and Gemini (`lite`, `gemini`), which are not in production | Incutec firmware releases only, never upstream |

Every entry is an `overlay` on an upstream `Generic C3` layout file, so there
are no layout files of our own. Pins, RF switch table and power values were
checked against the released schematics (Mono rev2.2, Lite-UFL rev2.3).
`min_version` is the oldest release tested on hardware, ExpressLRS 4.1.0.
Validate a change with the upstream checker in a targets checkout with both
files merged in: `python3 .github/targets_validator.py`. A change to
`targets.json` goes to the fork and upstream in the same step.

To build, deep-merge the files into a targets checkout:
`jq -s '.[0] * .[1] * .[2]' targets.json <this>/firmware/targets.json <this>/firmware/targets-incutec.json`.

## The production panel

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

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).
