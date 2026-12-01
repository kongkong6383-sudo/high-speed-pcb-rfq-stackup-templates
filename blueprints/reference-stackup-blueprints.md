# Reference stackup planning blueprints

> **Illustrative planning starting points, not qualified production stackups.**

These ten notes are drawn from Tovior’s reference blueprint data and describe application, material and impedance discussion points. They are not customer designs, measured results, validated channel performance, or manufacturing approvals. A layer count alone does not define a construction.

| Planning case | Layers | Impedance focus |
| --- | ---: | --- |
| [4-layer industrial vision interface](vision-4l.md) | 4 | Illustrative 100 Ω differential target; actual nets and tolerance to be agreed. |
| [6-layer PCIe Gen5 prototype](pcie-gen5-6l.md) | 6 | Illustrative 85 Ω differential target; not a PCIe compliance result. |
| [8-layer DDR5 industrial controller](ddr5-8l.md) | 8 | Illustrative 50 Ω single-ended and 100 Ω differential targets; identify net classes and tolerances. |
| [10-layer 112G PAM4 channel discussion](pam4-10l.md) | 10 | Illustrative 100 Ω differential target; 112 Gb/s is a lane-planning context, not measured performance. |
| [10-layer RO4350B and FR-4 hybrid](rogers-hybrid-10l.md) | 10 | Illustrative 50 Ω single-ended and 100 Ω differential targets; geometry and tolerances remain open. |
| [8-layer heavy copper with controlled signals](heavy-copper-8l.md) | 8 | Illustrative 100 Ω differential target alongside heavy-copper planes; no current or temperature result implied. |
| [14-layer communications line card with backdrill](backdrill-14l.md) | 14 | Illustrative 100 Ω differential target; remaining stub and measurement method require agreement. |
| [12-layer high-reliability industrial controller](class3-12l.md) | 12 | Illustrative 50 Ω single-ended and 100 Ω differential targets; acceptance is project-defined. |
| [16-layer second-source FPGA platform](fpga-second-source-16l.md) | 16 | Illustrative 85 Ω and 100 Ω differential targets for separately defined net classes. |
| [12-layer mixed-signal precision instrument](mixed-signal-12l.md) | 12 | Illustrative 50 Ω single-ended and 100 Ω differential targets for selected net classes. |

The source data does not provide complete layer-by-layer stackups, dielectric thicknesses, trace geometries, or approved manufacturing tolerances for these cases. Confirm missing inputs and the fabrication and test plan with the manufacturer. Use a field solver for the final controlled-impedance dimensions.

The separate CSV reference constructions cover 8, 10, 12, 14 and 16 layers; they are also illustrative and are not implied to be the constructions for the ten planning cases. See the [package guide](../README.md) and [source and rights notes](../SOURCES.md).
