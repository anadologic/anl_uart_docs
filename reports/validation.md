# UART validation record

**28 December 2026 · Nexys A7-100T**

**64 of 64 cases passed across 11 final hardware runs.** Both designs transferred **1,000,000 bytes in each direction at each of two baud rates** in 8N1. The PC and FPGA reported exact counts and zero mismatches. Both designs recovered from the injected faults and all 20 resets per design. This release makes no independent pin timing or extended endurance claim.

These results were recorded for v1.0.0. Version 1.0.1 changes no RTL, driver, firmware or board design file, so they apply to it as well. The board tests were not repeated for v1.0.1.

## Hardware and method

- One Digilent Nexys A7-100T with an XC7A100T identified over JTAG. The JTAG cable and FTDI USB-UART interface had matching board identifiers. The PCB revision was unavailable through the connection. Programming used volatile FPGA memory only.
- The board uses the 100 MHz input on E3. The host drives C4 and receives D4 through the onboard bridge, with eight data bits, one stop bit and no flow control. Windows Python 3.13.5 and pySerial 3.5 ran the peer.
- Both tests use an independent JTAG control path. During full duplex, a PC worker writes while the main thread reads. Each source XORs the four bytes of the running index with its own seed, `0x5A` from the PC and `0xA5` from the FPGA. Every 256-byte block exercises all byte values.
- The PC compares every received byte and checks for trailing data. Native VIO returns completed TX frames, accepted RX frames and mismatches. MicroBlaze reports bytes queued for TX, RX data comparisons, interrupt history and final UART status. The PC comparison, TX-complete interrupt and idle status confirm AXI delivery.

## External traffic

Each cell gives host elapsed time for one full-duplex exchange. The byte count applies **in each direction**. Times include JTAG coordination, USB buffering and a final quiet interval of at least 200 ms.

| Design | Target baud | 4,096 B 8N1 | 4,096 B 8O1 | 4,096 B 8E1 | 1,000,000 B 8N1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native | 115,200 | 0.658 s | 0.709 s | 0.708 s | 87.130 s |
| Native | 921,600 | 0.371 s | 0.356 s | 0.334 s | 11.245 s |
| AXI4-Lite | 115,200 | 0.830 s | 0.778 s | 0.809 s | 87.266 s |
| AXI4-Lite | 921,600 | 0.483 s | 0.447 s | 0.484 s | 11.535 s |

The AXI rows use the base bitstream and separate ELF. The million-byte runs recorded 249,376 and 245,043 interrupt handler entries respectively. Every clean AXI transfer reported sources `0x07` (RX threshold, TX threshold and TX complete), error mask `0x00` and final status `0x45` (both FIFOs empty and TX idle).

The standalone AXI image with embedded firmware separately passed 4,096 bytes each way in 8N1 at 115,200 and 921,600 baud in 0.791 s and 0.452 s. Including the valid recovery payloads below, the [complete results](nexys_a7_20261228.csv) account for **4,222,208 verified bytes each way**. Native and AXI with a separate ELF each contributed 2,107,008 and the embedded image contributed 8,192. Injected faults, interrupted streams and boot loopback are excluded.

## Recovery on the board

| Stimulus | Native result | AXI4-Lite result |
| --- | --- | --- |
| PC sends `0x55` in 8E1 to 8O1 at 115,200 | Bad byte discarded. Next 256 accepted without reset | No byte delivered. Only parity IRQ `0x10`. Next 256 bytes each way passed in 8O1 |
| PC holds break for 20 ms in 8N1 at 115,200 | No spurious byte. Next 256 accepted without reset | No byte delivered. Only framing IRQ `0x20`. Next 256 bytes each way passed in 8N1 |
| RX overrun | Native interface has no FIFO | On-chip loopback filled all 16 entries. The 17th byte set overrun. The first 16 remained intact. Mask, enable, clear and RX flush passed |
| Reset during TX, 10 per rate | 20/20 passed after synchronous reset via VIO | 20/20 passed after JTAG system reset and firmware restart |

For each native fault test, TX finished its 256 bytes before the PC injected the fault and sent valid data. Native RX exposes no error flags, so the evidence is the exact count and contents of valid frames. For AXI faults, firmware recorded the interrupt and the PC verified zero delivered bytes before running the clean transfer.

Each reset interrupted a requested million-byte transmission. On native hardware two increasing TX counts proved progress before reset, and VIO confirmed zero counters afterward. On AXI the PC checked the first 512 bytes on the wire before requesting reset. Each reboot had to restore the cleared mailbox signature and pass the interrupt test. **Every reset was followed by 4,096 correct bytes each way** at the same baud rate. Interrupted traffic and boot loopback are excluded from the clean payload counts. These tests exercised logic reset during traffic, with power left on.

## Scope and open checks

| Project check | Evidence |
| --- | --- |
| U05 traffic | Passed on both designs at both rates. All compared payloads and counts matched. |
| U05 TX pin rate | Unmeasured. The 1% pin-rate criterion requires independent instrumentation on D4. |
| U06 recovery | Passed for both designs. FIFO overrun and IRQ checks apply to AXI4-Lite. |
| U07 endurance | Skipped for v1.0.0 and v1.0.1. No eight-hour endurance result is claimed. |

The programmed divisors give 115,207.37 baud at 868 clocks per bit (+0.0064%) and 917,431.19 baud at 109 clocks per bit (−0.4523%), assuming exactly 100 MHz. These are calculated values. USB transfer durations cannot establish pin timing.

## AXI4-Lite MicroBlaze example

The board procedure covers the software, JTAG mailbox, UART peer and reprogramming steps. This example reuses the verified UART VHDL without changing the UART RTL. Vivado 2023.2 build 4029153 implemented the system on `xc7a100tcsg324-1`. Vitis 2023.2 produced a little-endian MicroBlaze ELF with GCC 12.2.0 and the standalone BSP. The software uses 8,516 bytes of text, 320 of initialized data and 3,308 of BSS including reserved stack and heap. All loadable segments fit within the local 128 KiB.

The Vivado project is `out/build/axil/mb/uart.xpr`. Files below are relative to `out/build/axil/`. The base bitstream and ELF are a pair for the XSCT test. Use the boot image by itself to load the self-test from block RAM.

| File | SHA-256 for this build |
| --- | --- |
| `nexys_axil_boot.bit` | `1c02118e8b5463e22570d045642b3333bc1da3185068476227e368cf0d8573da` |
| `nexys_axil.bit` | `f5813e2f76b9c3be7ec0aed7bf6b9ccc318576828399e762c4b385a03092d052` |
| `uart.elf` | `bf429675350a8f60c6c11264680e7c5e9aeca99700055d97941aeb3eeee6c63a` |
| `uart.xsa` | `9daaea551c5824a9190dd4b7e7410ca406b3b7bcef9857463eeba564c1960224` |

An in-place firmware rebuild produced the same ELF hash. A separate clean build matched the [firmware load image](reproduction.md) with different ELF metadata. Vivado UpdateMEM embedded the ELF using the routed address map for `soc_i/mb`. The boot image hash can change on regeneration. The build script writes the current hashes to `sha256.txt`.

| Check | Result |
| --- | --- |
| 100 MHz implementation | [Timing met](timing.md#axi4-lite-microblaze-example), [resources recorded](utilization.md#axi4-lite-microblaze-example) |
| Processor, driver, loopback and IRQ simulation | [Passed in XSim](verification.md#microblaze-system-simulation) |
| Boot with XSCT download and boot with embedded ELF | Both passed. The embedded image also passed 4,096 bytes each way in 8N1 at both rates |
| Boot register tests | Reset values, byte write strobes, invalid divisor protection and thresholds passed |
| Data and FIFO tests | All 256 byte values passed under each of four parity encodings. TX full, backpressure and flush passed. RX results are above |
| Interrupt loopback | 19 bytes, IRQ mask `0x47`, six handler entries. RX threshold, TX threshold, TX complete and RX timeout all observed |
| JTAG mailbox | Firmware signature `0x414E4C31`, independent commands and result readback passed |

Before connection, seven offline checks used simulated XSCT and serial responses to exercise boot-only reporting, clean transfers and fault handling, missing interrupts, mismatches in each direction, the wrong FPGA variant and firmware failure. These are excluded from the hardware results.

## Native example

Vivado programmed the bitstream and matched the VIO probes. The host verified the fixture identity and each control readback before accepting counters.

| Item | Value |
| --- | --- |
| Target | Nexys A7-100T, `xc7a100tcsg324-1`, 100 MHz on E3 |
| Pin reference | [Digilent master XDC](https://raw.githubusercontent.com/Digilent/digilent-xdc/master/Nexys-A7-100T-Master.xdc) and the selected constraints |
| Native RTL | The verification report identifies the tested native source files. The fixture and build scripts are included in the customer package. |
| Tools | Vivado 2023.2 build 4029153, QuestaSim 10.7c, Windows Python 3.13.5, pySerial 3.5 |
| Project | `out/build/nexys_a7/uart.xpr`, top `nexys_uart` |
| Bitstream | `out/build/nexys_uart.bit`, 3,825,895 bytes |
| Bitstream SHA-256 | `E4C9A4780DB985625E5DF64A42A8BFDA4EF3B3EF1BD288414F0B5A703040310B` |
| Probe file | `out/build/nexys_uart.ltx`, 32,999 bytes |
| Probe SHA-256 | `FADF02E317D13A4A6719B31E06178CA4340561036BA840EE1C653588DCAA89A6` |

The exported files match the corresponding `impl_1` outputs. Rebuilding can change the hashes, including through the bitstream timestamp. The commercial package includes build and board instructions.

### Evidence before connection

- [Questa verification](verification.md) passed the board fixture and full UART regression.
- [Post-route timing and clock crossings](timing.md) passed the native example's 100 MHz checks. [Utilization](utilization.md) separates UART instances and instrumentation.
- Offline tests used simulated serial and JTAG responses to check the host scripts. Clean data passed, corrupt data and count discrepancies failed, and a simulated XC7A50T was rejected. These checks did not exercise the Windows serial driver, Hardware Manager connection or board.

## Test records

The [per-test results](nexys_a7_20261228.csv) identify each run by UTC directory and zero-based step. The frame column describes the FPGA setting. Blank cells indicate an inapplicable measurement or no first difference.

Five earlier AXI attempts stopped during test setup or reset development. One target filter matched both the debug module and CPU, one Windows marker was temporarily locked, one restart timed out and two pre-reset status checks failed to establish active traffic. The tests now select `MicroBlaze #0`, retry a locked marker within the timeout, verify active traffic at the PC and explicitly resume the CPU after system reset. No UART RTL or firmware change was needed. Earlier trial runs are excluded from the reported totals.
