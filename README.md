# High-speed PCB RFQ and stackup templates

These engineering formats help organize a high-speed or controlled-impedance PCB fabrication discussion. Tovior is a PCB manufacturer; the files can also support an independent project review.

> **Illustrative planning starting points, not qualified production stackups.** The examples are not measured results, certificates, completed qualifications, or authorization to manufacture a particular design. Confirm the design and acceptance plan with the fabricator.

## Included files

- [High-speed PCB RFQ checklist](templates/csv/tovior-high-speed-pcb-rfq-checklist.csv)
- Illustrative reference constructions: [8-layer](templates/csv/tovior-8layer-reference-stackup.csv), [10-layer](templates/csv/tovior-10layer-reference-stackup.csv), [12-layer](templates/csv/tovior-12layer-reference-stackup.csv), [14-layer](templates/csv/tovior-14layer-reference-stackup.csv), and [16-layer](templates/csv/tovior-16layer-reference-stackup.csv) CSV files
- [Ten application-specific planning blueprints and overview](blueprints/reference-stackup-blueprints.md)
- [Sources and rights](SOURCES.md), [MIT License](LICENSE), and [SHA-256 checksums](SHA256SUMS)

The five stackup CSVs contain examples, not approved pressed constructions or calculated impedance results. The 4- and 6-layer cases are planning notes only; no 4- or 6-layer CSV is included. The ten planning notes do not specify complete layer-by-layer stackups, and the separate CSV constructions are not asserted to be those notes' stackups.

## Prepare a fabrication review

1. Record the drawing revision, layer count, finished thickness, quantities, and signal and reference layers in the RFQ checklist. State which requirements are fixed and which need review.
2. Identify controlled net classes, single-ended or differential targets, and tolerances. Specify known material grades, copper, drill and backdrill constraints, and permissible substitutions; mark missing inputs as open.
3. Use a CSV construction or blueprint as a discussion aid only. Track unresolved engineering questions and written decisions, and agree a transfer method before sending controlled files.
4. Agree coupon representation, test method, measurement window, acceptance limits, and reporting. A blank TDR report is not a test result, and a checklist is not a qualification.
5. Use a stackup field solver for final impedance dimensions and obtain fabricator CAM/DFM review and project approvals before release. The via-stub estimate is a first-order planning aid; it does not replace appropriate signal-integrity or electromagnetic analysis.

## Free Browser Planning Tools & Engineering References

These browser-based tools are provided on Tovior's website, separately from this repository:

- [Impedance calculator](https://tovior.com/resources/impedance-calculator/) — explore initial trace geometry and impedance assumptions.
- [Via aspect ratio and backdrill calculator](https://tovior.com/resources/via-aspect-ratio-and-backdrill-calculator/) — review hole aspect ratio and an estimated residual-stub resonance.
- [Trace width and current calculator](https://tovior.com/resources/trace-width-and-current-calculator/) — explore first-order conductor width, voltage drop and spacing.
- [Insertion loss and bandwidth calculator](https://tovior.com/resources/insertion-loss-and-bandwidth-calculator/) — estimate uniform-trace loss at a selected signaling frequency.
- [RFQ package builder](https://tovior.com/resources/rfq-package-builder/) — assemble a reviewable fabrication-request summary.
- [BGA fanout and via-in-pad calculator](https://tovior.com/resources/bga-fanout-and-via-in-pad-calculator/) — explore first-order breakout geometry and review fabrication questions.
- [Differential skew and length matching calculator](https://tovior.com/resources/differential-skew-and-length-matching-calculator/) — estimate uniform-medium delay and mismatch as an early timing discussion.
- [Second-source qualification checklist](https://tovior.com/resources/second-source-qualification-checklist/) — organize first-article and second-source review; this planning aid is not proof of qualification.
- [4–16 layer high-speed stackup selection guide](https://tovior.com/resources/4-to-16-layer-high-speed-stackup-selection-guide/) — review reference-plane continuity and layer-count tradeoffs; confirm the final construction and acceptance criteria with the fabricator.
- [Via-in-pad, dogbone and microvia decision guide](https://tovior.com/resources/via-in-pad-vippo-vs-dogbone-and-microvia/) — compare fabrication approaches for discussion; confirm project geometry and manufacturability.
- [High-speed PCB cost and lead-time drivers](https://tovior.com/resources/high-speed-pcb-cost-drivers-and-lead-time/) — review qualitative tradeoffs before requesting a quote.
- [MEGTRON 6, FR408HR and RO4350B comparison](https://tovior.com/resources/megtron-6-vs-fr408hr-vs-ro4350b/) — compare manufacturer references and sample conditions; confirm project availability.

Calculators provide first-order planning estimates, not measured results, complete channel simulations, qualified stackups or manufacturing guarantees. Verify material data, geometry and acceptance criteria with the design owner and fabricator. The RFQ builder puts selected values into a URL when prefilling the contact form; do not include confidential information.

## Additional free resources

- [Engineering resources and blank PDF formats](https://tovior.com/resources/) — the separate site provides formats for stackup review, engineering queries, a TDR coupon report, and second-source first-article review. These PDF files are not included in this repository.
- [Impedance and via-stub estimator](https://tovior.com/resources/impedance-calculator/) — early estimates for discussion; confirm inputs and final design independently.
- [Reference stackups and planning blueprints](https://tovior.com/resources/reference-stackups/) — illustrative examples for fabrication review.

## License and scope

The [MIT License](LICENSE) applies to Tovior-authored material in this repository only to the extent that Tovior / Foshan Teweiao Technology Co., Ltd. owns or can grant the relevant rights. It does not grant rights to trademarks or third-party assets. Materials hosted separately on the website are not part of this repository; see [SOURCES.md](SOURCES.md) for provenance and boundaries.

`SHA256SUMS` records SHA-256 hashes for every repository file other than `SHA256SUMS` itself.

### Verify checksums on Windows

Git may convert line endings during checkout, changing working-tree file hashes. For a fresh byte-preserving checkout, run the following in Git Bash:

```bash
git clone --config core.autocrlf=false https://github.com/kongkong6383-sudo/high-speed-pcb-rfq-stackup-templates.git
cd high-speed-pcb-rfq-stackup-templates
sha256sum -c SHA256SUMS
```

For an existing Windows checkout that converted LF to CRLF, compare hashes of the original Git blobs rather than converted working-tree bytes. For example, run `git show HEAD:LICENSE | sha256sum` and compare its output with the LICENSE entry in `git show HEAD:SHA256SUMS`; repeat for each listed path.
