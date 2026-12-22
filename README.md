# LIQ HDR & HDMI

Home-cage, two-bottle lickometry hardware for rats (LIQ HDR) and mice (LIQ HDMI), adapted from the original LIQ HD system.

![LIQ HDR installed on a rat cage top](docs/images/rat/cover.jpg)

## Overview

- **LIQ HDR (rat):** bottle holder, left/right cable protectors and clips, and a mechanical sipper blocker.
- **LIQ HDMI (mouse):** adapted bottle holder, cable protector, clips and sipper blocker for standard shoebox mouse cages.

![LIQ HDMI mouse variant (CAD rendering)](docs/images/mouse/view-01.jpg)

Both variants share Arduino interface and capacitive sensor enclosures, as well as several small hardware parts. The published rat configuration supports up to 18 two-bottle lickometers (36 bottles).

## Print

- Choose the appropriate parts from `print/rat/` or `print/mouse/`, plus the corresponding common parts from `print/shared/`. Parts are organized by assembly.
- Shared parts include the cable clip nut, lickometer letters, sipper blocker nut and worm, Arduino case, and sensor cases A–C.
- Print the bottle holder in PETG; the sipper brackets need some flexibility. PLA is suitable for the remaining in-cage parts.
- **Do not use supports for the bottle holder or cable protectors.** Supports can obstruct their internal passages. Use supports where needed for other parts, including the electronics cases.
- Print parts in their default orientation. Recommended starting settings: 0.2 mm layer height and 10–20% infill.
- Laser-cut the protective panel from 1/8-inch clear acrylic using `cad/shared/acrylic-panel.dxf`. The corresponding STL is provided for reference.
- Editable Shapr3D projects are in `cad/`. Check fit with your cage, bottles and hardware before batch fabrication.

## Assembly & use

![Arduino interface case](docs/images/arduino/cover.jpg)

![Sensor unit case and numbered cable positions](docs/images/sensor/view-01.jpg)

- Follow the [published JoVE protocol](https://doi.org/10.3791/67486), particularly Figures 2–6, Supplementary Figure 1 and the materials table, for sensor and Arduino setup, lickometer construction, installation, sipper blockers and operation.
- For the rat build, the published bottle holder fits 8 mm diameter sipper tubes. Insulate the cage top where needed and make sure the sippers do not touch its metal wires; only the tip should remain accessible past the acrylic panel. Confirm the cable is not pinched by the cage lid.
- Use the corresponding mouse-specific parts for LIQ HDMI. Check fit and clearance on the intended mouse cage; do not assume every rat-specific dimension applies.
- Firmware and original LIQ HD construction instructions are maintained in the [upstream LIQ HD repository](https://github.com/nickpetersen93/LIQ_HD). No duplicate firmware is included here.

## Additional views

### Rat (LIQ HDR)

<img src="docs/images/rat/view-02.jpg" alt="Rat (LIQ HDR) — additional view 1" width="300"> <img src="docs/images/rat/view-03.jpg" alt="Rat (LIQ HDR) — additional view 2" width="300">

<img src="docs/images/rat/view-04.jpg" alt="Rat (LIQ HDR) — additional view 3" width="300"> <img src="docs/images/rat/view-05.jpg" alt="Rat (LIQ HDR) — additional view 4" width="300">

<img src="docs/images/rat/view-06.jpg" alt="Rat (LIQ HDR) — additional view 5" width="300">

### Mouse (LIQ HDMI)

<img src="docs/images/mouse/cover.jpg" alt="Mouse (LIQ HDMI) — additional view 1" width="300"> <img src="docs/images/mouse/view-03.jpg" alt="Mouse (LIQ HDMI) — additional view 2" width="300">

<img src="docs/images/mouse/view-04.jpg" alt="Mouse (LIQ HDMI) — additional view 3" width="300">

### Arduino interface

<img src="docs/images/arduino/view-02.jpg" alt="Arduino interface — additional view 1" width="300"> <img src="docs/images/arduino/view-03.jpg" alt="Arduino interface — additional view 2" width="300">

### Sensor unit

<img src="docs/images/sensor/cover.jpg" alt="Sensor unit — additional view 1" width="300"> <img src="docs/images/sensor/view-02.jpg" alt="Sensor unit — additional view 2" width="300">

<img src="docs/images/sensor/view-03.jpg" alt="Sensor unit — additional view 3" width="300"> <img src="docs/images/sensor/view-04.jpg" alt="Sensor unit — additional view 4" width="300">

## Updates

- **2026-12-19:** Consolidated the current rat/mouse CAD exports, common parts and existing illustrations into a single repository. No designs were modified.

## Citation & license

Hou, S., Arce Soto, N. M., & Glover, E. J. (2024). *Modeling Alcohol Consumption in Rodents Using Two-Bottle Choice Home Cage Drinking and Microstructural Analysis.* JoVE, 213. [Paper](https://doi.org/10.3791/67486).

Original LIQ HD: [eNeuro, 2023](https://doi.org/10.1523/ENEURO.0506-22.2023) and its upstream repository.

GloverLab-authored materials — CC BY-NC 4.0 International, unless otherwise indicated. See `LICENSE`.
