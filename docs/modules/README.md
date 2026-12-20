# Option-card research

Create **one subdirectory per identifiable module type** as investigations expand. Capture card part numbers and revisions, component inventories, board-side photos, FPGA/ASIC markings, interface signals, firmware, schematics, PCI resources and observed behaviors.

## Boards encountered in the initial backplane discussion

| Board | Known from discussion | Needs verification |
| --- | --- | --- |
| Dual Video module | 2 synchronous serial interfaces; 2 RS-366 dialing interfaces; Spartan-II BGA FPGA; GTLP-family interfaces at connector | Exact card P/N/revision, FPGA order code, all transceiver markings and count |
| Board marked `5200222-1C` | Owner-supplied photographs, bus-test-point access | Module function, detailed BOM, mapping |
| Board marked `1200782L1B` | Owner-supplied photographs, bus-test-point access | Module function, detailed BOM, mapping |

See [Dual Video notes](dual-video.md) and [unclassified board observations](observed-boards.md).

### Documentation pattern for future modules

Use `docs/modules/<module-slug>/README.md` when sufficient information exists. Include: purpose, variant/revision matrix, board overview, major components and external ports, FPGA/firmware, PCI interface, TDM interface, connector pin differences, experiments, evidence references and unresolved questions.

**Do not infer the total GTLP signal width from a partial visual count of identical-looking IC packages.**
