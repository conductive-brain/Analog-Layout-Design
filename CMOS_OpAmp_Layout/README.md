# CMOS Operational Amplifier with Two Output-Stage Options: Layout

**Report:** [CMOS_OpAmp_Layout.pdf](CMOS_OpAmp_Layout.pdf) (Part 2 of 2)

Layouts of the two op-amp versions designed in `Analog IC/CMOS_OpAmp_Design`, in a TSMC 65 nm process with 2.5 V devices, and post-layout simulation on the Part 1 test benches:

- **Op-amp A:** NMOS source-follower output, 20 pF MIM capacitor from the high-impedance node to ground.
- **Op-amp B:** PMOS common-source output, MIM Miller capacitor with a polysilicon nulling resistor.

## Status

| | Op-amp A | Op-amp B |
|---|---|---|
| Layout | done | done |
| Calibre DRC | only density results open | only density results open |
| Calibre LVS (all dummies in the schematic) | match | match |
| Parasitic extraction (R + C + CC) | done | done |
| Post-layout simulation | done | done |

Layout techniques:

- **Both:** two-finger unit cells with shared diffusion, dummies at every row end, and a bias row with M6 at the centre and M7, M8 split evenly around it.
- **Op-amp A:** a two-row common-centroid input pair (A B B A over B A A B), a single-row current mirror with M3 and M4 alternating, a guard ring for every block, and the 20 pF MIM capacitor over the whole cell.
- **Op-amp B:** a one-row interdigitated input pair (D 1 2 1 2 1 2 1 2 D), an interdigitated mirror (D 3 4 3 4 D), the output device M5 as one block of ten units between dummies, and the nulling resistor next to the Miller capacitor.

## Contents

| Path | Content |
|---|---|
| `CMOS_OpAmp_Layout.pdf` | The report |
| `report/` | LaTeX source of the report, its figures and the post-layout plots |
| `data/` | Extracted wiring capacitance per net of op-amp A and op-amp B (CSV, from the Calibre RVE parasitics table) |

## Build

```
cd report
latexmk
```

Needs a LaTeX distribution with biber (for example TeX Live). The PDF appears in `report/build/`.
