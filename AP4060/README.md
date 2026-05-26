# CNC Router AP4060 — Machine Library

Digital twin of the TechCNC CNC Router AP4060 for Autodesk Fusion 360.

## Specifications

| Parameter | Value |
|---|---|
| Work envelope | X = 1010 mm · Y = 610 mm · Z = 200 mm |
| Spindle | BT40 · 10 kW · 24,000 rpm max |
| Controller | myCNC ET6 |
| Configurations | Creator · Hobbyist · Standard · Professional · Expert |

## Files in `Fusion_360/`

- `TechCNC_AP4060_DDMMYYYY.f3d` — Fusion 360 design source of the machine geometry
  (gantry, Z-saddle, spindle housing, table, vacuum cells). Open it in Fusion 360 to
  inspect, measure or reference from a custom Machine Builder profile.
- `TechCNC_AP4060_DDMMYYYY.machine` — *(coming)* ready-to-import Fusion 360 machine
  library file, pre-bound to the matching `TechCNC_AP4060_DDMMYYYY.cps` postprocessor
  from [TechCNC/Postprocessors](https://github.com/TechCNC/Postprocessors).

## Quick start

For installation, Setup integration, simulation and collision checking, see the AP4060
manual:

> **[techcnc.ca/manual/ap4060/](https://techcnc.ca/manual/ap4060/)** →
> Operation → Postprocessor & Machine Library → Machine library

## Versioning

Every file is date-stamped (`DDMMYYYY`). Always download the most recent one. Older
versions remain in the repo for traceability.

## Related

- Postprocessor: [TechCNC/Postprocessors/AP4060/Fusion_360](https://github.com/TechCNC/Postprocessors/tree/main/AP4060/Fusion_360)
- Manual: [techcnc.ca/manual/ap4060/](https://techcnc.ca/manual/ap4060/)
