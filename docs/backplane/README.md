# Backplane research

## Reported architecture

- **19 slots**, with a **single high-density connector described as 120 contacts** on the photographed option card.
- **Full 32-bit PCI over GTLP**, including address/data and PCI controls (owner-confirmed; pin assignments not yet established).
- **Four GTLP TDM lanes**, each exposing **RX, TX, CLK and FS** per the board labels, totaling 16 logical TDM signals if individually wired.
- Additional pins for supply, ground, reference/termination, control/interrupt/identification and clock distribution remain to be traced.

A 120-contact connector does **not** imply 120 usable signals. Likewise, eight GTLP channels per interface IC does not establish eight distinct connector contacts without continuity measurements.

## Board evidence

The Dual Video module (two synchronous serial plus two RS-366 dial interfaces) includes a Xilinx Spartan-II **BGA** FPGA and a bank of TI GTLP-family interface devices adjacent to the backplane connector. The precise FPGA ordering code, device inventory and signal groupings remain unverified.

Two other boards, marked `5200222-1C` and `1200782L1B`, were photographed with useful PCI/TDM test-point labels. Treat identification and chip counts from photographs as provisional until their top markings and board revisions are recorded.

## GTLP implications

The **TI GTLP2033** family part observed in this investigation has an eight-bit GTLP B-side bus, separate LVTTL input/output data paths and explicit drive/receive control. It is **not** an auto-direction passive QuickSwitch. Device-wide controls mean PCI lines that require differing drive ownership must be organized into compatible groups or handled by other interface parts.

The PCB contains resistor networks reported as common-rail connections on one side and possible series elements on another. Confirm resistance, wiring, rail voltage and whether they serve termination or signal conditioning. Resistor top-code readings are not measurements.

## Mapping procedure

1. Record card model/revision, connector orientation and numbering, IC reference designators/top markings, and labeled LVTTL test points.
2. Ohm-trace a test point to a transceiver **LVTTL-side** pin.
3. Use the *verified exact datasheet* to correlate the LVTTL port to its GTLP B-side channel (ohm continuity **does not** pass through the IC).
4. Ohm-trace the GTLP-side pin through its resistor network, if present, to a numbered backplane contact.
5. Probe OE, input clock/latch and mode pin groupings; record their source nets.
6. Cross-check with another board and mark measured vs inferred entries in [the pin-map CSV](../../hardware/pinmaps/backplane.csv).

Do not use previous conversational estimates of transceiver pin numbers or FPGA package suffixes as validated pin assignments.

## Open electrical/timing issues

- Connector manufacturer, mating part, numbering and keying.
- GTLP reference/termination scheme, physical resistor values, voltage levels, loading and unpowered behavior.
- PCI CLK/RESET/REQ/GNT/interrupt distribution; bus frequency and control-group direction.
- Four TDM clocks, frame-sync relationships, rates, data polarity, framing, timeslots and lane assignments.
- ATLAS 800 vs 800 Plus vs 890 compatibility.

See [research tracking](../../research/README.md).
