# Capture record plan (proposal, not implemented)

An extensible, versioned event stream should distinguish raw measurements from semantic interpretation. Candidate records:

| Record | Fields / intent |
| --- | --- |
| `CAPTURE_HEADER` | Format version, analyzer hardware/firmware rev, sample clocks, selected PLL phase |
| `TIME_DELTA` | Explicit count of skipped PCI clock cycles |
| `PCI_ADDRESS` | Multiplexed AD address, C/BE command, control/status snapshot |
| `PCI_DATA` | Accepted data, C/BE, cycle/state relationship |
| `PCI_WAIT` | Stall length and relevant intermediate control changes |
| `PCI_END` | Normal complete, disconnect/retry/target-abort, unexpected transitions |
| `PCI_SIDEBAND` | IRQ, arbitration, reset and clock-relevant transitions |
| `PCI_RAW` | Cycle samples for unknown or ambiguous transactions |
| `TDM_FRAME` | Lane id, frame-sync relationship, RX/TX payload and timing |
| `OVERFLOW` | Location and amount of data lost (if known) |
| `RESYNC` | Decoder state restart or timebase discontinuity |

General requirements: shared/related timestamps across PCI and TDM clock domains, per-stream sequence counters, monotonically reconstructable time, explicit dropped-event diagnostics, and host decoder able to reinterpret old captures.

**Not yet specified:** byte order, wire framing, word sizes, checksum, timestamp counter width, encoding of PCI turnaround cycles, output rate, USB endpoint format, or TDM data packing.
