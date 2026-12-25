**English** | [Italiano](README.it.md)

![Škoda Octavia IV](images/banner-en.svg)

# Škoda port of n3oka's MOI3 HMI mod

Adaptation for the **Škoda Octavia IV** of the HMI mod that **n3oka** developed for the LG-built MIB3 infotainment units (MOI3) of the VW Golf 8.

> **Port completed.** As of release 1133, Škoda support is built directly into n3oka's mod. It is experimental and covers software 1989.
> Downloads, instructions and updates are available only in his repository:
> **[n3oka/MOI3-LG-VW-HMI-enhancements](https://github.com/n3oka/MOI3-LG-VW-HMI-enhancements)**

<p align="center"><a href="https://github.com/n3oka/MOI3-LG-VW-HMI-enhancements"><img src="images/button-en.svg" width="520" alt="Get the mod from n3oka’s repository"></a></p>

This page documents the work. It contains no files to download.

## Result

| Sport page and Škoda bar | Android Auto in the digital cluster |
|---|---|
| ![Sport page with gauges and bottom bar showing voltage](images/sport-page.jpg) | ![Android Auto map in the digital instrument cluster](images/android-auto-cluster.jpg) |
| Port based on 1127, 22 Dec 2026 | Port based on 1127, 24 Dec 2026 |

Photos taken in my own car. Street names, route details and mileage are masked.

## Platform

| | |
|---|---|
| Vehicle | Škoda Octavia IV Combi, 12/2021, digital cluster |
| Unit | MIB3 OI (LG), 10" screen |
| Software | 1989 |
| Original mod | n3oka's MOI3 HMI enhancements for the VW Golf 8 |

## Why a port was needed

The Golf 8 and Octavia IV share a platform but not an interface. The Golf package cannot be installed on a Škoda as it is:

![Bar at the side on the Golf 8, at the bottom on the Octavia IV](images/layout-en.svg)

- **Screen layout**: the bar is at the side on the Golf and at the bottom on the Škoda. The usable area and the proportions of every tile change.
- **Graphic resources**: images, animations and easing curves are numbered differently. A reference left unconverted shows the wrong element or breaks the page.
- **Skins and fonts**: each brand has its own skin structure and typefaces.
- **Vehicle data**: some values come from different sources.
- **Safety checks**: the installer identifies factory files by their hash, which must be verified for the Škoda software.

## What was adapted

- **Tiles**: 422 graphic classes recalculated for the four tile formats of the Škoda screen.
- **Advanced settings**: more than 700 classes regenerated for each of the three skins, with Škoda images, animations and fonts.
- **Bottom bar**: oil level and system voltage integrated into the Škoda bar, replacing the VW minibar.
- **Backgrounds and menu**: the mod's patterns brought to the Škoda Home screen, menu and system background.
- **CarPlay and Android Auto in the cluster**: Škoda system components verified and compatibility checks adapted.
- **Installer**: locked to brand and software version. On an unrecognised unit it stops without changing anything.

## Method and testing

Each release was ported keeping the functions of the original and changing only what differs on the Škoda. Before installation in the car, the packages were tested on a simulated unit:

1. installation from scratch;
2. update from an earlier version;
3. reinstallation;
4. restore, compared against the factory files;
5. check of the Java classes and search for leftover Golf references.

Faults found in the car were traced through the unit's logs. Those fixed include a wrong voltage reading, a settings page that would not open and overlapping bar elements during phone calls.

## Timeline

![Timeline of the releases](images/timeline-en.svg)

| Base | Status |
|---|---|
| 1115 | First port: settings, tiles, bar |
| 1123 | First version installed and working in the car (19 Dec 2026) |
| 1127 | Installed in the car (22 Dec 2026): backgrounds, menu styles, bar |
| 1129 | Ported and tested on a simulated unit only, never installed in the car |
| **1133** | **Škoda support integrated by n3oka (24 Dec 2026)**; installed in my car |

## Credits

The original mod and the Škoda integration in the official release are the work of **n3oka**, who credits this contribution in his project's README. The port described here is by [Pirrotto](https://github.com/Pirrotto).

## Disclaimer

- Independent project, not affiliated with Škoda Auto, Volkswagen AG or LG. Trademarks belong to their respective owners.
- Modifying infotainment software is at your own risk and can leave the unit unusable.
- For support and bug reports, please use n3oka's repository.
