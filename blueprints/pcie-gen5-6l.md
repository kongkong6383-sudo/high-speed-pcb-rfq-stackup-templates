# 6-layer PCIe Gen5 prototype

> **Illustrative planning starting points, not qualified production stackups.**

**Reference ID:** `pcie-gen5-6l`  
**Layer count:** 6  
**Application:** PCIe Gen5 prototype planning

## Material concept

Low-loss or High-Tg FR-4 construction selected after channel-loss review.

## Impedance focus

Illustrative 85 Ω differential target; not a PCIe compliance result.

## CAM/DFM review points

- Check routing capacity and reference continuity on the two proposed outer signal layers.
- Review connector transitions and via features against the channel budget.
- Agree coupon geometry and separately define any channel validation.

## RFQ note

Illustrative 6-layer PCIe Gen5 concept; please review the 85 ohm differential target, stackup and via transition requirements.

## Before fabrication

This planning note does not provide a complete layer-by-layer construction or the full geometry and material data needed for a production stackup. Confirm unlisted details for the actual project, use a stackup field solver for final impedance dimensions, and obtain fabricator CAM/DFM review before release. Agree the test and acceptance scope separately.

[All reference blueprints](reference-stackup-blueprints.md) · [Package guide](../README.md)
