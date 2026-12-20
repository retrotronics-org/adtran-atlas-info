(NOTE: This repository is mostly a container for AI assisted research and most of the content within is generated and managed by AI)

# ADTRAN ATLAS home lab and hardware research

Independent hardware, firmware, protocol and software reverse engineering of the **ADTRAN ATLAS** family, including the ATLAS 800-series platform and its expansion modules.

This repository is intended to grow into a broad reference for the ATLAS ecosystem, not just a record of one investigation. Notes marked *reported*, *inferred*, or *proposed* are **not yet validated electrical specifications**.

## Research index

| Area | Scope |
| --- | --- |
| [System architecture](docs/architecture/README.md) | Chassis, controllers, shared PCI/TDM fabrics, initialization |
| [Backplane](docs/backplane/README.md) | 19-slot GTLP PCI/TDM architecture, connector, signal mapping |
| [Option cards](docs/modules/README.md) | Board inventories, FPGA/ASICs, interfaces, firmware, operational experiments |
| [USB 3.2 analyzer](projects/usb-analyzer/README.md) | Passive capture hardware, sampling, compression and Linux decoding |
| [Research methodology and evidence](research/README.md) | Findings, uncertainty, corrections, open measurements |
| [Pin-mapping worksheet](hardware/pinmaps/backplane.csv) | LVTTL test-point to GTLP transceiver to backplane contact mapping |

## Initial findings

The 19-slot ATLAS backplane is reported to transport **full 32-bit PCI via GTLP** and **four GTLP TDM lanes**, each with RX, TX, CLK and FS. The expansion card connector is described as a 120-contact high-density connector. These are working observations from board-level investigation; a complete measured pin map is not yet available.

A **Dual Video** module (2 synchronous serial ports and 2 RS-366 dial interfaces) has a Xilinx Spartan-II **BGA** FPGA and TI GTLP-family interface logic. Additional photographed boards labeled `5200222-1C` and `1200782L1B` have useful labeled PCI/TDM LVTTL test points. Full component inventories, transceiver counts and electrical mappings remain to be established.

## First development project: passive bus analyzer

A planned card will observe the GTLP backplane using **unidirectional GTLP receivers**, an FPGA that performs **PCI bus-cycle-aware capture encoding** and TDM capture, and an **Infineon EZ-USB FX20** USB 3.2 interface. PCI timing will be established by empirically sweeping a programmable PLL phase to find a stable sampling window. The goal is to reconstruct the behavior of different option cards without adding a bus-driving participant.

See [the analyzer design notes](projects/usb-analyzer/README.md) and [proposed event records](projects/usb-analyzer/capture-records.md).

## Research principles

Keep measurement data and interpretation separate. Identify source card model/revision and evidence for each claim. Do not publish assumed connector pinouts, speculative chip variants or partial visual IC counts as proven facts.

This project is not affiliated with or endorsed by ADTRAN.
