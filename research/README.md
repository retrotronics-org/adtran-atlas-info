# Research process and evidence log

This repository is intended to grow beyond the initial backplane investigation. New work should be filed under its relevant system, module or tool area, with links back to source measurements.

## Evidence levels

| Label | Meaning |
| --- | --- |
| **Measured** | Repeatable observation from continuity, instrumented electrical measurement or captured traffic; specify setup |
| **Observed** | Directly legible board marking, photograph, or silk label |
| **Owner-reported** | First-hand statement about owned equipment and operation; measurements may be forthcoming |
| **Derived** | Calculation or strict implication of observed facts |
| **Hypothesis** | Plausible architecture/behavior not yet experimentally supported |
| **Open** | Needs a measurement, source or explanation |

A datasheet confirms the **IC specification**, not that a pictured board actually wired every pin as expected. Trace LVTTL side and GTLP side separately because ohmmeter continuity does not pass through active transceivers.

## Session summary: backplane and analyzer

**Owner-reported/observed:** 19 chassis slots; one high-density 120-contact card connector; 32-bit PCI using GTLP; four TDM lanes with RX/TX/CLK/FS on each; Dual Video card has two sync-serial and two RS-366 interfaces; its FPGA is a Spartan-II **BGA**; two additional pictured boards carry labels `5200222-1C` and `1200782L1B`. Named LVTTL test points are available for tracing.

**Inferred:** a distributed PCI and TDM interface, with GTLP transceivers near connectors and local logic performing direction/clock control; device-wide transceiver enables impose grouping constraints.

**Decided:** first build a **passive USB 3.2 analyzer** with dedicated unidirectional GTLP receivers, FPGA protocol-aware compression, experimentally phase-trained PCI sampling, and Infineon FX20 USB transport.

## Corrections and caution

- A previous answer called the Dual Video FPGA **PQFP-208**, then guessed an exact FG257 part. It is **BGA**; exact ordering code still needs direct verification.
- The earlier four/five visible 48-pin counts on the other cards were **partial**, not complete signal capacity.
- Previous exact GTLP2033 pin-number and control-truth-table claims have not been independently rechecked against the datasheet in this documentation and should not drive a PCB design.
- Resistor codes `120` and `105` can suggest 12 Ω and 1 MΩ under common notation, but actual networks and rail connections need measurement.
- Assumed 33 MHz PCI and 45° training increments are **design examples**, not verified ATLAS timing facts.

## High-priority evidence gaps

1. Connector make/model, contact numbering and complete pinout.
2. PCI signal-to-LVTTL test-point-to-IC-channel-to-GTLP-pin-to-connector mapping.
3. Four TDM lane mapping, clock/FS rates and timeslot structures.
4. GTLP voltage/reference/termination, resistor network measurements, and loading.
5. Exact chip inventory (including OE groupings and FPGA marking) by card revision.
6. Sniffer receiver FPGA and FX20 detailed interface selections.
7. Traffic experiments establishing PCI bus semantics and module registers.

## Record conventions

For net maps use [the CSV worksheet](../hardware/pinmaps/backplane.csv). Record source card/revision, physical test point, transceiver ref and exact part, LVTTL port/pin, GTLP channel/pin, intervening components, connector contact, method, and confidence. Verify connector-contact numbering before publishing mappings.
