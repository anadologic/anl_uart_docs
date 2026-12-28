# UART v1.0.0 reproducibility

On 28 December 2026 both Nexys A7-100T projects were regenerated in a separate Windows directory using Vivado 2023.2 and Vitis 2023.2. The inputs came from a clean extraction of the release candidate. The RTL, testbenches, software, scripts, constraints and example designs are checked byte for byte against the final customer package. The extracted project contained no prebuilt IP cache, mapped simulation library or copy of the original build results.

## Independent implementation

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

## Simulation and package checks

| Check | Result |
| --- | --- |
| MicroBlaze simulation from the clean rebuild | The regenerated ELF reached READY. The independent XSim trace decoder verified 1,061 frames, six interrupt-handler entries, IRQ mask `0x47` and a 34,720-clock receive timeout. |
| Full QuestaSim regression in an extracted customer package | Passed with zero errors and warnings. Code coverage by file was 99.05%, matching the [original regression](verification.md). |
| Nexys board fixture in QuestaSim | Passed with zero errors and warnings. |
| C driver | Compiled for MicroBlaze in C99 mode with `-Wall -Wextra -Werror`. |
| File integrity | All 49 listed files matched the manifest. The checker rejected a deliberately modified copy of the receiver source. |

## Reproduce from the customer ZIP

1. Extract the ZIP into a short, writable Windows path. With Python 3.9 or later, run `python verify_package.py` in the extracted root. The checker compares files with the supplied SHA-256 manifest.
2. With QuestaSim 10.7c on the path, run `vsim -c -do "do sim/run.do"` and `vsim -c -do "do sim/nexys_a7.do"`. Look for `UART REGRESSION PASS full=true` and `NEXYS UART PASS`.
3. Run the native build from the customer README. For the processor example, run `python build/axil.py --simulate` with the vendor tools installed. The simulation drives the MicroBlaze firmware and checks serial transitions, mailbox state and interrupt timing.
4. For physical tests, follow the board procedures in the customer package. Those tests require a powered Nexys A7-100T, the USB-JTAG/UART cable and pySerial 3.5. Programming replaces the current volatile design.

The project builds used a separate directory on the development PC with the installed tools and licenses. A customer machine and an online checkout were outside this reproduction check.
