# System architecture

This area will grow to include ATLAS chassis variants, system controllers, processor/firmware boot paths, power, clocking, and the relationships between the control and telephony data planes.

## Current evidence

The ATLAS 800-series hardware discussed in this project has a **19-slot backplane** (owner report). Option modules interface to a shared **GTLP-encoded 32-bit PCI bus** and a **four-lane GTLP TDM fabric** (owner observation corroborated by PCB test-point labels; exact pin mapping pending).

The PCI control path and TDM payload path are distinct logical fabrics. Specific bridge/controller implementation, bus frequency, arbitration, memory map, TDM timing, and system-controller ownership are **not yet measured**.

## Related studies

- [Backplane](../backplane/README.md)
- [Option boards](../modules/README.md)
- [USB sniffer project](../../projects/usb-analyzer/README.md)

## Future documentation

System-controller BOM and major ICs; boot stages and firmware revisions; card discovery and configuration protocol; PCI topology and enumeration; chassis clock distribution and TDM switching; differences among ATLAS 800 / 800 Plus / 890 variants. Do not assume hardware is identical across models until compared.
