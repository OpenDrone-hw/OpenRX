# OpenRX

OpenRX is the home of the OpenDrone open-source ExpressLRS receiver family.
Each board has its own repository, listed below. This repository is the
family hub.

<p>
<img src="images/openrx-lite-front.png" width="200" alt="OpenRX Lite" />
<img src="images/openrx-lite-ufl-front.png" width="200" alt="OpenRX Lite-UFL" />
<img src="images/openrx-mono-front.png" width="200" alt="OpenRX Mono" />
<img src="images/openrx-gemini-front.png" width="200" alt="OpenRX Gemini" />
</p>

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenRX.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)
[![Shop](https://img.shields.io/badge/shop-opendrone.be-ffb700)](https://opendrone.be/products/openrx)
[![Discord](https://img.shields.io/badge/Discord-%23receivers-5865F2?logo=discord&logoColor=white)](https://discord.com/channels/1494019459822653512/1494758332903456969)
[![Video](https://img.shields.io/badge/YouTube-How%20ExpressLRS%20Receivers%20Work-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ssmQkRkXE84)

## Board repositories

| Board | Radio and antenna | Source and releases |
|---|---|---|
| OpenRX Lite (not in production) | SX1281, 2.4 GHz, on-board ceramic | [OpenDrone-hw/OpenRX-Lite](https://github.com/OpenDrone-hw/OpenRX-Lite) |
| OpenRX Lite-UFL | SX1281, 2.4 GHz, U.FL | [OpenDrone-hw/OpenRX-Lite-UFL](https://github.com/OpenDrone-hw/OpenRX-Lite-UFL) |
| OpenRX Mono | LR1121, dual band, one U.FL | [OpenDrone-hw/OpenRX-Mono](https://github.com/OpenDrone-hw/OpenRX-Mono) |
| OpenRX Gemini (not in production) | Two LR1121 radios, dual band, two U.FL | [OpenDrone-hw/OpenRX-Gemini](https://github.com/OpenDrone-hw/OpenRX-Gemini) |

Incutec makes and sells Lite-UFL and Mono. Lite and Gemini are not in
production; their designs stay open source.

Each board repository holds its KiCad source and releases; the ExpressLRS
targets of all four live here in [`firmware/`](firmware/), and the production
panel in `panel/`. Tags Rev 2 and Rev 2.1 are the original combined repository.

## Specifications

Per-board specifications are in each board repository's README.

OSHWA certification is issued per board:
[Lite BE000030](https://certification.oshwa.org/be000030.html),
[Lite-UFL BE000031](https://certification.oshwa.org/be000031.html),
[Mono BE000032](https://certification.oshwa.org/be000032.html), and
[Gemini BE000033](https://certification.oshwa.org/be000033.html).

## In the line

What pairs with what, and what is available:
[opendrone.be](https://opendrone.be).

## Contributing

Choose the board repository above for hardware changes. Family-wide questions
and historical discussion remain welcome here. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE).
