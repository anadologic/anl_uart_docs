# UART reproducibility

Version 1.0.1 leaves every RTL, driver, firmware, constraint and board design file of v1.0.0 unchanged. It adds the checks below. The [v1.0.0 rebuild](#v100-independent-rebuild) remains the record for the FPGA images, which were not rebuilt for v1.0.1.

## v1.0.1 package checks

Run on 30 December 2026 with QuestaSim 10.7c, Vivado 2023.2 and Python 3.13.5 on the development PC.

| Check | Result |
| --- | --- |
| Full Questa regression and board fixture | Passed with zero errors and warnings. Code coverage by file was 99.05%, with the same test counts and end times as v1.0.0. |
| Full Vivado XSim regression and board fixture | Passed with the same test counts as Questa. |
| Fault detection | The updated benches rejected eight RTL copies, each with one injected fault. See the [verification report](verification.md#additional-checks-outside-the-passing-regression). |
| File integrity | All 58 listed files matched the manifest in a fresh extraction of the customer ZIP. |

### IP Catalog package

The IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. Its catalog entry was instantiated and synthesized out of context for one part in each listed family, with default FIFO depths and a 12-bit address.

| Family | Part | LUTs | Flip-flops | Setup slack at 100 MHz |
| --- | --- | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 735 | 438 | +2.156 ns |
| Spartan-7 | `xc7s50csga324-1` | 735 | 438 | +1.585 ns |
| Kintex-7 | `xc7k70tfbv676-1` | 735 | 438 | +4.583 ns |
| Virtex-7 | `xc7vx485tffg1157-1` | 735 | 438 | +4.569 ns |
| Zynq-7000 | `xc7z020clg484-1` | 735 | 438 | +1.556 ns |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 725 | 438 | +6.133 ns |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 725 | 438 | +7.818 ns |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 725 | 438 | +7.545 ns |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 725 | 438 | +7.545 ns |

These are post-synthesis estimates of the peripheral alone. They are not routed results and make no claim about hardware behavior. Only the Artix-7 design ran on a board, using the same VHDL as a module reference.

The MicroBlaze example was also assembled with the catalog IP in place of the module reference. The block design validated, and the unchanged v1.0.0 firmware ran on it in Vivado XSim. The trace checker verified 1,061 frames, six interrupt-handler entries, IRQ mask `0x47` and a 34,720-clock receive timeout, matching v1.0.0. This is a behavioral simulation. The supplied board example still uses the module reference.

## v1.0.0 independent rebuild

On 28 December 2026 both Nexys A7-100T projects were regenerated in a separate Windows directory using Vivado 2023.2 and Vitis 2023.2. The inputs came from a clean extraction of the release candidate. The RTL, testbenches, software, scripts, constraints and example designs are checked byte for byte against the final customer package. The extracted project contained no prebuilt IP cache, mapped simulation library or copy of the original build results.

### Independent implementation

| Build | Native setup / hold | AXI system setup / hold | AXI UART LUTs / flip-flops |
| --- | --- | --- | --- |
| Original images used on the board | +4.063 / +0.100 ns | +1.029 / +0.045 ns | 711 / 438 |
| Clean source rebuild | +4.063 / +0.100 ns | +0.814 / +0.041 ns | 713 / 438 |

Both builds met 100 MHz. The complete MicroBlaze system used 3,690 LUTs and 3,213 flip-flops in each implementation. The AXI peripheral count includes the two 16-byte FIFOs. Results are specific to these implementations and do not guarantee a particular placement or maximum frequency.

The separate MicroBlaze build regenerated the hardware platform, standalone BSP, executable and boot bitstream. The ELF files had different hashes. The load images produced by `mb-objcopy -O binary` matched byte for byte across all 8,888 bytes.

| Rebuild artifact | SHA-256 |
| --- | --- |
| Native image | `caf149214155f00a69dd3f55fb9568cb6563823340a624be7a608dccb5533de0` |
| AXI base image | `e32fa01c31f15ddc8da7ca14bc458b023c852bf412e9ce49df62ad601d43a4cc` |
| AXI image with firmware | `bdac9ed262ca9fb619c8d59eb3eb596853a3e57bb17e676ce8f4fd5fea4e99db` |
| Firmware ELF | `6b3d4ce8ed57da755aa491568617260b77c3f6d33e66668c8c927ef0dbf74c53` |
| Firmware load image, both builds | `69f718db66048654906163bb599d100d3c2f269cf65264d3959df14c76d76bed` |

Rebuilding can change image hashes. The [physical results](validation.md) and original image hashes refer to the earlier board runs. The rebuild is separate evidence and adds no new physical cases.

### Simulation and package checks

| Check | Result |
| --- | --- |
| MicroBlaze simulation from the clean rebuild | The regenerated ELF reached READY. The independent XSim trace decoder verified 1,061 frames, six interrupt-handler entries, IRQ mask `0x47` and a 34,720-clock receive timeout. |
| Full QuestaSim regression in an extracted customer package | Passed with zero errors and warnings. Code coverage by file was 99.05%, matching the [original regression](verification.md). |
| Nexys board fixture in QuestaSim | Passed with zero errors and warnings. |
| C driver | Compiled for MicroBlaze in C99 mode with `-Wall -Wextra -Werror`. |
| File integrity | All 49 files listed for v1.0.0 matched the manifest. The checker rejected a deliberately modified copy of the receiver source. |

## Reproduce from the customer ZIP

1. Extract the ZIP into a short, writable Windows path. With Python 3.9 or later, run `python verify_package.py` in the extracted root. The checker compares files with the supplied SHA-256 manifest.
2. With Vivado 2023.2 on the path, run `vivado -mode batch -source sim/xsim.tcl` and look for `UART XSIM PASS`. With QuestaSim 10.7c on the path, run `vsim -c -do "do sim/run.do"` and `vsim -c -do "do sim/nexys_a7.do"`. Look for `UART REGRESSION PASS full=true` and `NEXYS UART PASS`.
3. Run the native build from the customer README. For the processor example, run `python build/axil.py --simulate` with the vendor tools installed. The simulation drives the MicroBlaze firmware and checks serial transitions, mailbox state and interrupt timing.
4. For physical tests, follow the board procedures in the customer package. Those tests require a powered Nexys A7-100T, the USB-JTAG/UART cable and pySerial 3.5. Programming replaces the current volatile design.

The project builds used a separate directory on the development PC with the installed tools and licenses. A customer machine and an online checkout were outside this reproduction check.
