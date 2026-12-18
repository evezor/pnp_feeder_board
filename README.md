# pnp_feeder_board

Pick-and-place feeder board v1.0, an ESP32-WROOM-32U CAN bus node with eight 2x5 feeder-lane connectors, each carrying a servo signal and a button.

![pnp_feeder_board](photos/pnp_feeder_board.jpg)

| Top | Bottom |
|---|---|
| ![top](made/top.png) | ![bottom](made/bottom.png) |

![angle](made/angle.png)

*Renders and every made file come from this repo's KiCad files: see [made/](made/).*

## What it is

An XL1509 buck makes 5 V for the servos.

### From the store

The PNP Feeder Board is used to control up to qty(8) smt feeders

#### Features

- qty(8) 10-pin ide headers for pnp_feeders
- Standard Edge Board Components
    - WIFI 
    - qty(2) Edge CAN Network Ports
    - Function Button
    - Status NeoPixel
    - Hearbeat LED

## Facts

| | |
|---|---|
| Size | 70 × 90 mm, 2 layers |
| Parts | 49 |
| Brain | ESP32-WROOM-32U |
| KiCad | KiCad 9 |
| From | cad: anfroholic/boards@214325b, folder `pnp_feeder` |

## What's where

| | |
|---|---|
| [cad](cad) | the KiCad files, made into made/ |
| [pics](pics) | the pictures this README showed before |

## Editions

| Board | Last changed | Where it stands |
|---|---|---|
| **pnp_feeder_board** (this one) | 2026-02 | DRC (KiCad 10): 2 errors, 0 unconnected |

## Parts

49 parts. The full list, with LCSC numbers where we have them, is [made/bom.csv](made/bom.csv); [made/ibom.html](made/ibom.html) shows where each one sits.

## Make one

No Release yet. When there is one, download `fab.zip` from the latest Release and send it to a board house; `positions.csv` and `bom.csv` are beside it for assembly.

## Where it sits

One of Evezor's Pick & place, toolheads boards. Firmware and examples: [evezor/evezor_ide](https://github.com/evezor/evezor_ide).

## Engineering notes

Pnp Feeder Edge Board

See more about this board and Tobor here: http://crowdsupply.evezor.com

![render](/pics/render.png)
![pic](/pics/copper.png)

![pnp-kit](/pics/evezor-pnp-upgrade-cs-01.jpeg)

## Licence

The hardware is licensed under the CERN Open Hardware Licence Version 2, Permissive (CERN-OHL-P-2.0): see [LICENSE](LICENSE).

Evezor® and all associated marks, logos, and designs are registered trademarks and protected by copyright. Unauthorized use or reproduction of these trademarks and copyrighted materials is strictly prohibited.
