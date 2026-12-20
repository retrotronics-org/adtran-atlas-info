# USB 3.2 passive ATLAS bus analyzer

## Purpose

Observe option-card behavior on the ATLAS backplane: PCI accesses, configuration, interrupts and live TDM channels. Record timing-correlated captures to characterize existing modules before attempting any compatible card implementation.

## Chosen architecture

```text
ATLAS connector: GTLP PCI + four GTLP TDM lanes
       |
Dedicated unidirectional GTLP receivers (no drive path)
       |
FPGA input registers + clock phase calibration
   | PCI protocol-aware encoder
   | Four TDM capture engines
   | common timestamps + FIFOs + overflow reporting
       |
Infineon EZ-USB FX20 USB 3.2 data interface
       |
Linux host capture, decoding and analysis
```

**Design decisions:** FPGA compression is **context aware by PCI bus-access cycle**, not a generic full-pin sample dump. Dedicated unidirectional GTLP transceivers are preferred. FX20 is the selected USB interface. No external DDR has been specified as a requirement; evaluate buffering after estimating peak encoded traffic.

## Input/load assumptions

Test chassis is expected to have the analyzer plus 2–3 option cards in a **19-slot** backplane. This leaves potential electrical loading headroom relative to full population but does not excuse wrong termination, reflection, reference-voltage, unpowered-input or hot-plug design.

An input-only front end must remain passive during power-up, FPGA configuration, and USB reset. Choose receiver devices and power-domain isolation based on actual GTLP voltage/reference requirements and input characteristics.

## PCI sampling

Route the distributed PCI clock through a low-latency clock-capable FPGA pin to an internal PLL and dedicated clock distribution. Register GTLP-receiver data at I/O cells if the selected FPGA allows it.

**Empirical phase calibration is essential.** The absolute data-to-register phase includes clock receiver/PLL latency, clock routing, LVTTL receiver delay, PCB routing, setup/hold and jitter. A programmable nominal **45° phase step** is proposed; at 33 MHz that is ~3.79 ns. This is not a guarantee of timing margin.

Training algorithm:

1. Sweep all supported PLL phase steps while observing repeatable PCI cycles.
2. Score PCI parity, protocol-state validity and capture repeatability.
3. Identify the **widest contiguous stable phase window**, including 0°/360° wraparound.
4. Select its center, retain measured margin and record the phase in capture metadata.
5. Change phase only while acquisition is stopped and PLL/capture state can be reinitialized.

PCI PAR belongs to an earlier address/data phase. Parity alone cannot prove absence of a whole-cycle capture error. Consider raw-mode comparison or multi-phase diagnostic capture during bring-up.

## Event encoding

Sample every PCI bus clock but emit compact **semantic records**: idle elapsed cycles, address/command, accepted data phases, byte enables, wait-state counts, completion/retry/disconnect/abort, sideband changes and timestamps. Preserve unusual cycles through raw escape records and explicit overflow/resynchronization markers. Maintain the ability to disable filtering for discovery.

Capture the four TDM lanes independently with their **RX/TX/CLK/FS** pins. Preserve clock/frame relationships without presupposing frequency, PCM framing, timeslot width or bit encoding. Cross-domain time correlation is needed to relate PCI control events to TDM changes.

See [capture records](capture-records.md).

## Open design choices

Exact dedicated GTLP receiver IC, selected FPGA/device pinout and PLL capabilities, reference network, connector footprint, FX20 bus mode and external DMA interface, clock-domain crossings, capture format and worst-case throughput/overrun behavior.

## Initial milestones

1. Complete **measured backplane pin map**.
2. Verify the GTLP receiver front end electrically.
3. Implement PCI clock/phase sweep + register capture.
4. Implement loss-aware PCI semantic encoder with raw fallback.
5. Add four TDM capture lanes and correlated timestamps.
6. Integrate FX20 streaming and Linux host decoding.
7. Validate capture margin and loading in lightly populated live chassis.
