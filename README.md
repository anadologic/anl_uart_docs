# AnadoLogic UART

**Full-duplex UART for VHDL designs and AXI4-Lite systems**

`anl_uart` · v1.0.0 · 28 December 2026

[**Open the datasheet (PDF)**](docs/anl_uart_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [Release notes](CHANGELOG.md)

Send and receive bytes directly from FPGA logic or use a processor to service independent TX and RX FIFOs. Both interfaces support runtime baud changes and selectable parity. The package includes synthesizable VHDL-93 source, self-checking tests, a C driver and two Nexys A7-100T designs.

![The AXI4-Lite UART has separate transmit and receive paths, configurable FIFOs and one interrupt output.](docs/images/architecture.svg)

## Choose an interface

| | Native TX and RX | AXI4-Lite peripheral |
| --- | --- | --- |
| Integration | Instantiate either direction or both | 32-bit memory-mapped slave |
| Data transfer | Start, busy and completion signals | Separate FIFOs, 16 bytes each by default |
| Baud control | Independent clocks per bit for TX and RX | Shared 32-bit clocks-per-bit register |
| Receive faults | Discard invalid bytes and retain the last valid byte | Discard invalid bytes and latch error events |
| Software | No processor required | Polling, loopback or seven interrupt sources on one level interrupt |

Both interfaces use eight data bits, one stop bit and no, odd or even parity. The reset target is 115,200 baud. With a 100 MHz clock, use 868 clocks per bit for 115,200 baud and 109 for 921,600 baud.

## What was tested?

**64 of 64 hardware cases passed** on the Nexys A7-100T. The PC and FPGA sent different patterns at the same time. For each design, the long 8N1 transfers checked one million bytes **in each direction at each rate**. The host checked the data and read the FPGA counters independently over JTAG.

| Test | Native | AXI4-Lite |
| --- | --- | --- |
| 115,200 baud target, 8N1 | 1,000,000 each way, zero mismatches | 1,000,000 each way, zero mismatches |
| 921,600 baud target, 8N1 | 1,000,000 each way, zero mismatches | 1,000,000 each way, zero mismatches |
| 8N1, 8O1 and 8E1 at both rates | 4,096 each way per format and rate | 4,096 each way per format and rate |
| Injected parity error and break | Discard and recovery passed | Discard, interrupt and recovery passed |
| Reset during transmission | 20/20 recovered | 20/20 recovered |

The evidence covers USB-UART traffic. It does not establish pin-level baud accuracy, eight-hour endurance or ASIC silicon behavior.

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [Utilization](reports/utilization.md) | The board-tested AXI peripheral used 711 LUTs and 438 flip-flops, including both FIFOs. Processor and debug resources are listed separately. |
| [Post-route timing](reports/timing.md) | Both reference designs met 100 MHz in Vivado 2023.2. Check setup, hold, crossings and reviewed warnings. |
| [Verification](reports/verification.md) | QuestaSim reported 99.05% RTL code coverage by file. See the test matrix, seed values, negative controls and coverage gaps. |
| [Hardware validation](reports/validation.md) | Transfer times, reset procedure, error injection, interrupt masks and [all 64 results in CSV](reports/nexys_a7_20261228.csv). |
| [Clean rebuild](reports/reproduction.md) | What was rebuilt from the delivered sources and how the second implementation differs from the board-tested one. |

## Commercial package

The purchasing company can use and modify the IP worldwide, indefinitely, across unlimited projects. It may sell finished products incorporating the IP. It may not redistribute the original or modified core as reusable IP. The commercial license disclaims warranties to the extent permitted by law.

This repository contains documentation and test evidence. The customer ZIP contains the implementation, tests, scripts, board examples, C driver and complete license. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact the engineering team](mailto:info@anadologic.com)
