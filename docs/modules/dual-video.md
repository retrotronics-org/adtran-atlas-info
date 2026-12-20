# Dual Video module — initial hardware notes

**Function (owner report):** two synchronous serial interfaces and two RS-366 dial interfaces.

## Observed

- A single high-density backplane connection, described as 120 contacts.
- Repeated TI GTLP-family interface ICs and nearby resistor networks.
- A **Xilinx Spartan-II FPGA in a BGA package**, shown in a close-up photograph.

## Not established

- Exact FPGA `XC2S...` ordering code; an earlier answer incorrectly identified a PQFP package and then guessed a BGA ordering code. Only the **BGA** package and Spartan-II family should be treated as supported so far.
- Count of GTLP interface ICs; which ones serve PCI vs TDM vs auxiliary signaling.
- Whether the FPGA terminates the PCI interface directly, controls transceivers, or primarily services the TDM and serial paths.
- Firmware/configuration source for the FPGA and serial interface implementation.

## Hypothesis to test

The FPGA likely participates in coordinating local serial/TDM functions and may generate GTLP-transceiver enables or clocks. This is an engineering inference, **not a reverse-engineered logic description**.

## Recommended evidence

Legible chip-top photographs, both PCB sides, explicit U/RN mapping, configuration-device trace, GTLP enable net tracing, pinout continuity, and live PCI/TDM captures from the planned analyzer.
