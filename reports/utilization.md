# UART utilization

These are hierarchical counts for the board-tested images. In the [independent rebuild](reproduction.md), the AXI UART used 713 LUTs and 438 flip-flops. The full system totals were unchanged.

## Native example

**Nexys A7-100T · 28 December 2026 · Vivado 2023.2 · post-route**

The example build uses `xc7a100tcsg324-1`, a 100 MHz system clock, two RX synchronization stages, selectable parity, the native default baud and a selectable 109-clock bit period. The full-duplex fixture generates and checks traffic.

| Resource | Used | Available | Used (%) |
| --- | ---: | ---: | ---: |
| Slice LUTs | 1,261 | 63,400 | 1.99 |
| Slice registers | 2,077 | 126,800 | 1.64 |
| Slices | 573 | 15,850 | 3.62 |
| Block RAM tiles | 0 | 135 | 0 |
| DSPs | 0 | 240 | 0 |
| Bonded I/O | 7 | 210 | 3.33 |
| BUFGCTRL | 2 | 32 | 6.25 |
| BSCANE2 | 1 | 4 | 25.00 |

### Hierarchy

| Instance | LUTs | Flip-flops |
| --- | ---: | ---: |
| `test/transmitter` including `anl_uart_tx` | 108 | 58 |
| `test/receiver` including `anl_uart_rx_core` | 130 | 70 |
| `test` including both native cores and the fixture | 283 | 298 |
| `debug` VIO | 530 | 1,038 |
| `dbg_hub` | 448 | 741 |
| **Complete design** | **1,261** | **2,077** |

Rows include their children. Logic optimization and LUT sharing can cross hierarchy boundaries. The displayed UART counts reflect this build's fixed baud choices and the surrounding logic. A design with a fully dynamic 32-bit divisor or an AXI4-Lite wrapper can have different costs. The debug hub accounts for all 24 LUTs used as memory.

Raw reports are `out/build/utilization.rpt` and `out/build/hierarchy.rpt`. See [timing](timing.md) and the [validation record](validation.md) for the same build.

## AXI4-Lite MicroBlaze example

**Nexys A7-100T · 28 December 2026 · Vivado 2023.2 · post-route**

The block design uses 100 MHz, 32-bit AXI data, 12-bit local byte addresses, two RX synchronization stages, 16-byte TX and RX FIFOs, programmable parity and a 32-bit bit-period register.

| Instance | LUTs | Flip-flops | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: |
| **UART peripheral including both FIFOs** | **711** | **438** | **0** | **0** |
| MicroBlaze | 1,338 | 1,113 | 0 | 3 |
| SmartConnect | 951 | 933 | 0 | 0 |
| Debug module | 318 | 374 | 0 | 0 |
| Interrupt controller | 68 | 64 | 0 | 0 |
| Timer | 197 | 172 | 0 | 0 |
| Local RAM | 8 | 12 | 32 | 0 |
| Mailbox RAM | 4 | 5 | 1 | 0 |
| **Entire design including controllers and reset logic** | **3,690** | **3,213** | **33** | **3** |

The UART uses 12 LUTs as memory. Overall utilization is 5.82% of LUTs, 2.53% of registers, 24.44% of block RAM tiles and 1.25% of DSPs. The project uses four package I/O pins. These hierarchical numbers include synthesis optimizations in this system. See `out/build/axil/utilization.rpt` and `out/build/axil/hierarchy.rpt`.
