# TechCNC Machine Library

Fusion 360 machine library and source design files for the TechCNC CNC machine range.

When imported into Autodesk Fusion 360, these files let the Manufacture workspace render
the actual machine around your toolpath, detect collisions before posting, validate tool
reach, and check that every move stays inside the machine envelope.

## Repository structure

```
TechCNC/Machine-Library
├── AP4060/
│   └── Fusion_360/
│       ├── TechCNC_AP4060_DDMMYYYY.f3d        ← Fusion 360 design source (machine model)
│       └── TechCNC_AP4060_DDMMYYYY.machine    ← Fusion 360 machine library file (coming)
└── README.md                                   ← this file
```

Every file is **date-stamped** (`DDMMYYYY`). When a newer revision is published, the
previous one is kept in place for traceability — always download the most recent one.

## Available machines

| Machine | Configurations | Status |
|---|---|---|
| **CNC Router AP4060** | Creator / Hobbyist / Standard / Professional / Expert | `.f3d` source published · `.machine` in preparation |

More machines will be added here as their digital twins are validated.

## How to use the `.f3d` source

The `.f3d` is the editable Fusion 360 design of the machine. You can:

- **Open it directly** in Fusion 360 to inspect the machine geometry, take measurements,
  or check clearances against a custom fixture.
- **Reference it from your own `.machine` definition** if you are building a custom
  Machine Builder profile.
- **Use it as visual reference** for sales documents, training material, or CAD
  exchange with integrators.

## How to use the `.machine` library file (once published)

1. Download the `.machine` file for your machine configuration.
2. In Fusion 360 → Manufacture workspace → **Manage → Machine Library**.
3. Expand **Local → My Machines**, click **Import** and select the downloaded file.
4. Open a Setup → **Machine tab → Select** → pick the imported TechCNC machine.
5. Run **Actions → Simulate** with the **Machine** and **Collisions** options ticked.

Full step-by-step instructions, including how to bind the matching postprocessor, are in
the [AP4060 user manual](https://techcnc.ca/manual/ap4060/) under
**Operation → Postprocessor & Machine Library → Machine library**.

## Companion repositories

- [TechCNC/Postprocessors](https://github.com/TechCNC/Postprocessors) — Fusion 360, Mastercam,
  and other CAM postprocessors. Use the post from the same date stamp as the machine library
  to keep WCS, tool change, and spindle commands consistent.

## Contact

- Web: [techcnc.ca](https://techcnc.ca)
- Shop: [shop.techcnc.ca](https://shop.techcnc.ca)
- Email: [info@techcnc.ca](mailto:info@techcnc.ca)
- Phone: +1 226-990-0364

Designed &amp; Made in Canada 🇨🇦
