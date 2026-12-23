# UDP Packet Filter IP Core

A UDP packet filter written in Verilog. Ethernet frames come in on AXI-Stream,
only UDP packets for a chosen port come out, and a CPU configures the core and
reads its counters over AXI4-Lite.

**Key design idea:** every drop decision (EtherType, IP version, fragmentation,
protocol, checksum, port, UDP length) is known before the payload starts, so the
core forwards or drops the payload as it streams past, with no packet buffer.

> **Status:** work in progress. This README currently holds the specification;
> results and run instructions will be added as the stages are completed.

**Tools:** Verilog (RTL), SystemVerilog (testbench), Vivado simulator, Vivado
synthesis and implementation targeting an Artix-7 (xc7a35tcpg236-1).

---

## Spec

The core has three interfaces: an AXI-Stream input for frames, an AXI-Stream
output for matching payloads, and an AXI4-Lite slave for registers.

### Block diagram

Every drop decision is made before the payload arrives. Bytes flow left to right
on AXI-Stream; the register block sets the filter and collects the counters.

```mermaid
flowchart LR
    IN["Stream in<br/>Ethernet frames<br/>s_axis, 8-bit"] --> P["Header parser<br/>FSM, byte count,<br/>field capture"]
    P --> D["Forward or drop<br/>type, csum, port<br/>before payload"]
    D --> OUT["Stream out<br/>UDP payload<br/>m_axis"]
    P -->|counters| R["AXI4-Lite register block<br/>CTRL, FILTER_PORT (read/write)<br/>5 counters and ID (read-only)"]
    R -->|"FILTER_PORT, enable"| D
    TB["Testbench<br/>or CPU"] <-->|AXI4-Lite| R
```

### Interfaces

| Port group | Signals (8-bit version) | Notes |
|---|---|---|
| Clock and reset | `aclk`, `aresetn` | One clock domain; active-low reset, as AXI specifies |
| `s_axis` (input) | `tdata[7:0]`, `tvalid`, `tready`, `tlast` | One Ethernet frame per packet, `tlast` on its final byte; no preamble or frame check sequence (the Ethernet MAC strips them) |
| `m_axis` (output) | `tdata[7:0]`, `tvalid`, `tready`, `tlast`, `tuser` | UDP payload of forwarded packets only; `tuser` is a 1-bit error flag, valid with `tlast` |
| `s_axi` (AXI4-Lite) | AW (with `AWPROT`), W (with `WSTRB`), B, AR (with `ARPROT`), R channels; 5-bit address, 32-bit data | Five independent channels, each with its own valid/ready. `AWPROT`/`ARPROT` are accepted and ignored; `BRESP` and `RRESP` are always OKAY |

### Packet format

Byte offsets assume no IPv4 options (IHL = 5). With options, every offset after
byte 33 shifts by (IHL − 5) × 4.

| Bytes | Field | Check |
|---|---|---|
| 0–5 | Destination MAC | None (optional stretch: MAC filter register) |
| 6–11 | Source MAC | None |
| 12–13 | EtherType | Drop unless `0x0800` (IPv4) |
| 14 | Version and IHL | Drop unless version = 4 and IHL ≥ 5 |
| 20–21 | Flags and fragment offset | Drop fragments: drop unless (value & `0x3FFF`) = 0 |
| 23 | Protocol | Drop unless 17 (UDP) |
| 14–33, plus options | Whole IPv4 header | Ones'-complement sum of 16-bit words must equal `0xFFFF` |
| 34+ | IPv4 options | (IHL − 5) × 4 bytes: ignore their meaning, but include them in the checksum |
| 36–37 | UDP destination port | Drop unless it equals `FILTER_PORT` |
| 38–39 | UDP length | Drop if below 8; payload size = UDP length − 8 bytes |
| 42+ | Payload | Forward (UDP length − 8) bytes, then discard any padding. Output: `m_axis` |

#### Truncated frames and padding

- **Truncated header:** a frame whose `tlast` arrives before the UDP header ends
  is dropped and adds one to `TRUNC_COUNT`, unless an earlier check has already
  dropped it.
- **Padding:** Ethernet pads short frames to 60 bytes (before the frame check
  sequence), so the input `tlast` does not mark the end of a short payload. The
  UDP length field does, and the core generates the output `tlast` from it.
- **Empty payload:** a UDP length of 8 means an empty payload. The packet counts
  as forwarded, but nothing is sent on `m_axis`.
- **Truncated payload:** if the input `tlast` arrives before the payload is
  complete, some bytes have already been forwarded. The output packet ends at
  that byte with `tlast` and the error flag `m_axis_tuser` both high, and
  `TRUNC_COUNT` increases by one.
- **Frame ends on the last UDP header byte:** if the UDP length is above 8,
  there is no payload byte to mark. Nothing is sent and `TRUNC_COUNT` increases
  by one.

### Register map

| Offset | Name | Access | Bits |
|---|---|---|---|
| `0x00` | `CTRL` | R/W | bit 0 enable; bit 1 clear counters (self-clearing, always reads as 0) |
| `0x04` | `FILTER_PORT` | R/W | [15:0] UDP port to forward |
| `0x08` | `RX_COUNT` | RO | Frames received |
| `0x0C` | `FWD_COUNT` | RO | Packets forwarded |
| `0x10` | `DROP_COUNT` | RO | Packets dropped by any header check except the checksum |
| `0x14` | `CSUM_ERR_COUNT` | RO | IPv4 checksum failures |
| `0x18` | `TRUNC_COUNT` | RO | Truncated frames |
| `0x1C` | `ID` | RO | Fixed constant `0x55DF0001` |

#### Register access

- Registers are 32 bits wide and word-aligned. Address bits [1:0] are ignored,
  so every address selects one of the eight registers (the 5-bit address space
  holds exactly eight words).
- Unused bits read as 0, and writes to them are ignored.
- Writes to read-only registers change nothing but still get a B response
  (OKAY), so the bus never hangs.

### Behaviour rules

- **Reset:** every register and counter resets to 0, so the filter starts
  disabled.
- **Settings change between frames:** the core samples `CTRL.enable` and
  `FILTER_PORT` on the first byte of each frame. A write during a frame takes
  effect from the next one.
- **Disabled:** a frame that starts while the filter is disabled is discarded
  and not counted.
- **One outcome per frame:** each counted frame adds one to `RX_COUNT` and one
  to exactly one of the other four counters. The first check to fail, in byte
  order, decides which.
- **Timing:** counters update when the input `tlast` is accepted. If a clear
  happens in the same cycle, the clear wins.
- **Counters** saturate rather than wrap.
- **Out of scope:** the UDP checksum, the IPv4 total length field and VLAN tags
  are not checked. A VLAN-tagged frame has a different EtherType, so it is
  dropped.

---

## Repository layout

```
rtl/          Verilog design
tb/           SystemVerilog testbench
sim/          Scripts to run the simulation
constraints/  Vivado constraints (XDC)
docs/         Diagrams and notes
```
