# UART verification

**PASS · 30 December 2026 · QuestaSim 10.7c and Vivado XSim 2023.2, 64-bit Windows**

The v1.0.1 benches ran against the unchanged v1.0.0 RTL. In each simulator the combined run passed **3,790 AXI4-Lite transactions**, **1,104 frames in the AXI loopback sweeps**, **12,288 standalone FIFO cycles**, and the existing **9,343 valid native frames**. The quick and full Questa runs compiled and simulated with zero errors and zero warnings. See [routed timing and CDC](timing.md) and [board validation status](validation.md) for the native example.

## Vivado XSim regression

**Passed on 30 December 2026 in Vivado XSim 2023.2.** The XSim script runs the same benches as Questa, followed by the board fixture bench. Every count in this report for the native, FIFO and AXI4-Lite tests was identical in both simulators. XSim supplies no coverage figure here.

The v1.0.0 benches failed in XSim with messages such as `TX line/busy/done at tick 1`. The TX pin, busy and done values were correct at the reported time. The expected frame, held in a procedure constant across a `wait`, had changed value inside the simulator. An independent monitor written without such constants checked 768 TX frames in XSim with zero errors. From v1.0.1 the wire model returns one symbol per call, and the benches store no frame across a `wait`. The Questa results did not change.

Run `vivado -mode batch -source sim/xsim.tcl` from the customer package root, or add `-tclargs quick` for a short run. Look for `UART XSIM PASS`. XSim itself can exit with code 0 after a failed assertion, so the script checks the transcript and sets the exit code.

## MicroBlaze system simulation

**Passed on 28 December 2026 in Vivado XSim 2023.2.** The simulation loads the compiled C firmware into the simulated local RAM. It runs the MicroBlaze, SmartConnect, AXI INTC, timer, mailbox and UART together at 100 MHz. The external RX pin remains high. The Python checker decodes the wire transitions and watches writes on the mailbox BRAM port.

| Firmware phase | TX frames | Evidence |
| --- | ---: | --- |
| Polling loopback | 1,024 | All byte values in each parity encoding at 109 clocks per bit |
| FIFO and masking | 18 | Sixteen queued bytes, a discarded overrun byte and a byte flushed from RX at 868 clocks per bit |
| Interrupt-driven loopback | 19 | Both FIFO thresholds, TX complete and the three-byte RX tail below threshold |
| **Total** | **1,061** | **Firmware READY, signature `0x414E4C31`, six ISR entries, source mask `0x47`, failure line zero** |

The final frame began at 15.517995 ms. The TX-complete interrupt rose 8,681 clocks later. The RX timeout interrupt rose 42,970 clocks after that frame began. The expected enqueue point is 8,250 clocks after the start, accounting for the stop midpoint and four clocks of synchronization, detection and FIFO latency. The resulting timeout is **34,720 clocks (347.2 µs)**. These are simulated hardware IRQ edges, independent of ISR execution time.

Five negative controls altered copies of the decoded trace in memory. The checker rejected a shifted TX transition, an extra start bit, a missing RX-timeout source bit, a firmware failure status and a timeout IRQ delayed by one clock. The original capture stayed unchanged. The separate full Questa regression also passed again with zero warnings and zero errors.

Run `python build/axil.py --simulate` from the customer package root or add `--firmware-only` to reuse the implemented hardware. Recheck the captured `out/sim/mb/mailbox.vcd` with `python sim/check_microblaze.py`. Counts here are separate from the Questa regression. The XSim behavioral memory model does not establish physical collision behavior. See the [board validation record](validation.md) for JTAG and USB traffic results and the scope of physical measurements.

## Native board fixture

On 30 December 2026 the separate board testbench passed in QuestaSim 10.7c with zero errors and zero warnings, and in Vivado XSim 2023.2. Run `vsim -c -do "do sim/nexys_a7.do"` from the customer package root. The transcript in `out/sim/nexys_a7/questa.log` reports `NEXYS UART PASS` at 26.706836555 ms. The full combined regression above also passed again.

The bench drives uart_test at the synchronous control boundary in place of the Vivado VIO. It checks simultaneous transfers of 260 bytes per direction at each of 115,200 and 921,600 baud in 8N1, including the transition between 256-byte blocks. Short tests cover odd parity, even parity and the second no-parity encoding. It checks TX data and completion, counter reset and LED status, injects a wrong byte and an extra byte, and verifies that TX finishes even with RX silent. These counts are separate from the combined regression. The USB bridge and JTAG transport require the board.

## Reproduce the run

Run `vsim -c -do "do sim/run.do"` from the customer package root. The Questa macro compiles RTL in VHDL-93 and verification code in VHDL-2008. The full run uses 1 ps resolution and ends at 325.804562765 ms of simulated time. Look for `UART REGRESSION PASS full=true` and process exit code 0.

The local `out/sim/full/` directory contains `questa.log`, `coverage.txt`, `coverage_details.txt`, and `uart.ucdb`. The quick profile writes to `out/sim/quick/`. Counts below come from the full run only.

## AXI4-Lite and FIFO results

The bus testbench drives the external AXI and serial pins, checks responses and interrupt levels, and uses its own register offsets and timing expectations. The counted reads and writes include expected error responses. Loopback frames count only the data sweeps, excluding directed tests.

| Clock | TX/RX depth | RX sync stages | Address bits | Reset clocks/bit | Writes | Reads | Loopback sweep |
| --- | --- | --- | --- | --- | ---: | ---: | ---: |
| 100 MHz | 16/16 | 2 | 6 | 868 | 1,369 | 1,680 | 1,024 frames |
| 50 MHz | 3/5 | 3 | 32 | 434 | 292 | 449 | 80 frames |

The default configuration sent all 256 byte values for each of the four parity encodings through TX FIFO, TX, internal loopback, RX, RX FIFO and AXI reads. The smaller, asymmetric FIFOs exercised non-power-of-two wraparound. The sweeps used a divider of 109 and IEEE `uniform` seeds 73 and 2026 for transaction timing.

| Test | Checks passed |
| --- | --- |
| AXI channels | Address first, data first and together. Randomized separation of 0–4 clocks and response stalls of 0–7 clocks. Stable R and B while stalled, early READY, held VALID, concurrent reads and writes, and reset with incomplete or stalled transfers. |
| Register access | Reset values, all 16 byte-strobe combinations, high address bits, misalignment, permissions, unmapped offsets, zero divisor, invalid threshold pairs and full TX write rejection. |
| FIFO side effects | One pop per read address handshake, stable data across later flush, simultaneous push/pop at full and empty, full TX replacement, flush on the launch or arrival clock, and preservation of unread bytes on overflow. |
| TX and RX | Independent pin checks at the reset baud, internal loopback, different simultaneous TX/RX data, busy versus idle, pause, flush, disable, changes during traffic, and recovery after reset while the peer is still transmitting. |
| Interrupts | All seven sources. Raw versus enabled status, selective write-one clears, set priority on a simultaneous error and clear, level persistence, final stop-bit completion, parity and framing faults individually and together. Corrupt frames produced zero FIFO entries. |
| Timeout | Checked the last quiet clock before expiry and the exact expiry edge at 40 or 44 bit periods for every parity code. Checked partial drain, an unread tail, new reception, flush, threshold and baud changes, and a large 32-bit divider without early expiry. |

The standalone FIFO bench compares the hardware against a shifting reference queue for 4,096 clocks at each depth of 1, 7 and 16. It checks the head and occupancy after randomized push/pop requests, including simultaneous requests, resets and flushes. Seeds are 404 and the tested depth.

## Native UART results

The wire model serializes bits in transmission order and computes parity by counting ones. It does not import the RTL package. The link bench checks TX against the model every clock and independently checks the received byte and completion time. The RX bench drives the serial pin with its own time-based clock and monitors data stability and completion pulses even during faults and silence.

| Test | Conditions | Result |
| --- | --- | --- |
| TX and loopback | 100 MHz, 2 sync stages, reset divisor 868 | 2,088 frames passed |
| TX and loopback | 50 MHz, 1 stage, reset divisor 434 | 39 frames passed |
| TX and loopback | 20 MHz, 4 stages, reset divisor 174 | 39 frames passed |
| Independent RX | 100 MHz, 2 stages, all 256 byte values × 4 parity codes × 2 nominal rates × 3 peer offsets | 6,144 consecutive frames passed in 24 streams |
| Independent RX | Pseudorandom byte, parity, phase, divisor 32–255 and peer rate offset within ±2%. IEEE `uniform` seeds 73 and 2026 | 512 frames passed |
| Independent RX | Directed configuration and recovery cases, including a valid frame immediately after each parity error | 521 frames passed |

The 2,166 loopback frames and 7,177 independent RX frames are disjoint. The peer sweeps targeted 115,200 and 921,600 baud at −2%, nominal, and +2%. At 100 MHz the TX sweep also exercised all 256 bytes with each parity code at both integer divisors, 868 and 109. The one-stage synchronizer test checks simulated latency only.

| Behavior | Check | Result |
| --- | --- | --- |
| TX handshake | Start while idle, attempts while busy and on the final busy edge, repeated bytes, changed input data, full stop length, one-cycle done | Pass |
| Configuration | Write coincident with start, update during a frame, change live parity, ignore zero, restore default on reset | Pass |
| Timing | Exact TX symbol widths and RX completion cycles, including divisors 1–8, 11, 17, 109 and a complete 65,537-clock-per-bit frame | Pass |
| Fault rejection | Inverted parity for all 256 values under odd and even parity, one low stop per parity code, 11 short low pulses and a 37-bit break | No false completions or data corruption |
| Reset | Abort in each of 11 symbol positions at each link configuration, including the parity check, plus independent RX reset mid-byte | Pass |
| Large counts | Start a frame with `0x80000001` and `0xFFFFFFFF`, observe launch and 64 more clocks, then reset | Start interval checked only |

## Measured RTL code coverage

Questa reported **99.05% total code coverage by file** with `+cover=bsceft` across the simulated instances. All 213 statements, 163 branches, 54 condition terms, 27 expression terms and 12 recognized FSM transitions were exercised. No manual exclusions were applied.

| RTL file | Statements | Branches | FSM states | FSM transitions | Toggle bins |
| --- | ---: | ---: | ---: | ---: | ---: |
| `anl_uart_axil.vhd` | 110/110 | 97/97 | — | — | 818/912 |
| `anl_uart_fifo.vhd` | 16/16 | 16/16 | — | — | 50/50 |
| `anl_uart_pkg.vhd` | 10/10 | 4/4 | — | — | — |
| `anl_uart_tx.vhd` | 27/27 | 11/11 | — | — | 311/311 |
| `anl_uart_rx.vhd` | 50/50 | 35/35 | 6/6 | 12/12 | 413/415 |

The 94 missing wrapper toggle bins are the high bits of FIFO levels and thresholds beyond the tested depths and bit 0 of both AXI response codes. Only `OKAY` and `SLVERR` are emitted, so those response bits stay low. The other two unhit bins belong to RX `timer(31)`. For very large divisors the tests reset during the start bit, before the receiver loads the full-bit countdown. No full-length transfer at either 32-bit extreme is claimed. The small-divisor loopback tests also do not establish asynchronous hardware margins.

## Additional checks outside the passing regression

- For this wrapper revision, forcing the RX timeout source low in a separate simulation caused the default AXI bench to fail its four-character check at 27,426 ns. Questa returned exit code 1.
- In the earlier native-only run, inverting the TX parity bit in an isolated copy caused the quick run to fail at tick 153 for byte `0x00`, mode `10`, divisor 17. The invalid generics `C_CLK_FREQ = 114999` and `C_SYNC_STAGES = 0` each triggered the intended diagnostic.
- For v1.0.1, eight isolated copies of the RTL each received one fault: inverted TX parity, a missing TX stop bit, a stuck TX data bit, ignored RX parity, ignored RX stop level, a late RX sample point, a disabled RX timeout and a disabled overrun event. The quick Questa run rejected all eight with exit code 1. The XSim script was tried on the inverted parity and disabled timeout copies and rejected both with exit code 1.

## Tested source snapshot

SHA-256 prefixes identify the source bytes used for this run. The customer archive includes a complete file manifest.

| File | First 16 hexadecimal digits |
| --- | --- |
| `rtl/anl_uart_pkg.vhd` | `518D757969611583` |
| `rtl/anl_uart_tx.vhd` | `E0B73AE956FD1950` |
| `rtl/anl_uart_rx.vhd` | `D79A5910CB39B439` |
| `rtl/anl_uart_fifo.vhd` | `B0B4B4A518AE1954` |
| `rtl/anl_uart_axil.vhd` | `8B2BB8022B481695` |
| `tb/uart_model_pkg.vhd` | `FD2464DCF8202D77` |
| `tb/tb_uart_link.vhd` | `C33531CB4F5AF03C` |
| `tb/tb_uart_rx.vhd` | `BFB5F350C0E10CDF` |
| `tb/tb_uart_axil.vhd` | `F0E76A4947FD55AD` |
| `tb/tb_uart_fifo.vhd` | `0F43951915313B55` |
| `tb/tb_anl_uart.vhd` | `A2D4571C8301A757` |
| `sim/run.do` | `AEF7E7E5C61683A2` |
| `sim/xsim.tcl` | `94BEF25C886F1DFE` |
| `tb/tb_nexys_uart.vhd` | `11CE7593DB5048E2` |
