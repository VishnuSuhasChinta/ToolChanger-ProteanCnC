# ToolChanger for Protean CNC

A compact, 3D-printable **tool changer** for the Protean CNC, built for the **Vishwakarma Awards**. A single carriage carries interchangeable tool heads, so one machine can swap between jobs (for example, pen plotting) without rebuilding the gantry.

> **Status:** active development. The carriage is on its third major revision and the first tool head (a pen plotter) is printed and loaded.

---

## Why this exists

A CNC-style machine is only as versatile as the tool on its carriage. Swapping tools by hand means unbolting, re-squaring and re-zeroing every time. This project makes the swap a repeatable, mechanical operation:

- **One carriage, many tools.** The carriage extender holds a standard interface; each tool is a separate printed head.
- **Servo-actuated engagement.** Revisions 2.1 and 3 add a servo and cam to lock and release tools.
- **Fully printable.** Every structural part is designed to print on a desktop FDM printer in common filament.

## Repository layout

```
ToolChanger-ProteanCnC/
├── cad/
│   ├── carriage/                 Carriage extender (tool-changer body)
│   │   ├── carriage-v3-widened-servo-cam.stl     <- current revision
│   │   └── archive/              Earlier revisions, kept for reference
│   └── tools/
│       └── pen-plotter/          Pen plotter tool head, v1 (band loaded)
├── print/
│   └── flashforge/               Pre-sliced .gx files for FlashForge printers
├── docs/                         Notes, photos, build log (growing)
├── LICENSE
└── README.md
```

## Parts

### Carriage (`cad/carriage/`)

| File | Revision | What changed |
| --- | --- | --- |
| `carriage-v3-widened-servo-cam.stl` | **V3 (current)** | Widened body, bigger through-holes, servo and cam mount |
| `archive/carriage-v2.1-servo-cam.stl` | V2.1 | Added servo and cam mount |
| `archive/carriage-v2-pin-holes.stl` | V2 | Added locating pin and holes |
| `archive/carriage-v1.2-holes.stl` | V1.2 | Added mounting holes |
| `archive/carriage-v1.1-base.stl` | V1.1 | Base carriage |
| `archive/carriage-v1.0-extender.stl` | V1.0 | First carriage extender |

Approximate bounding boxes (X × Y × Z, mm): V1.0–V2.1 are **75 × 43 × 55**; V3 is **75 × 66 × 60**.

### Tools (`cad/tools/`)

| File | Description | Bounding box (mm) |
| --- | --- | --- |
| `pen-plotter/pen-plotter-v1-band-loaded.stl` | Pen plotter head, band-loaded | 60 × 45 × 50 |

## Printing

- Print files are plain **STL** and slice in any slicer.
- `print/flashforge/pen-plotter-v1-band-loaded.gx` is a ready-to-print file for FlashForge printers (sliced in FlashPrint).
- Recommended starting point: PETG or PLA+, 0.2 mm layers, 3–4 perimeters, 30–40% infill. Orient the carriage so the cam and servo features print without support where you can, and tune tolerances to your own printer.

## Getting started

```powershell
git clone <repository-url>
cd ToolChanger-ProteanCnC
```

1. Print `cad/carriage/carriage-v3-widened-servo-cam.stl`.
2. Print a tool head from `cad/tools/`.
3. Fit the servo and cam to the carriage and mount it on the Protean CNC.
4. Load the tool head and test engagement before running a job.

## Roadmap

- [ ] Add build photos and a short demo video to `docs/`
- [ ] Publish the bill of materials (servo, fasteners, magnets or pins)
- [ ] Add more tool heads
- [ ] Release the editable source CAD alongside the STLs

## Author

**Vishnu Suhas Chinta**: design, engineering and sole contributor.

Built for the Vishwakarma Awards.

## License

Released under the [MIT License](LICENSE). © 2026 Vishnu Suhas Chinta.
