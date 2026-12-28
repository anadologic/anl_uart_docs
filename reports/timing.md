# UART timing

The figures below apply to the images used for board validation. See the [independent rebuild](reproduction.md) for the second implementation of the same source.

## Native example

**Met 100 MHz after routing on 28 December 2026.** Vivado 2023.2 build 4029153 implemented nexys_uart for `xc7a100tcsg324-1` with the board constraints. The result applies to the native example, including its test logic, VIO and debug hub. No maximum frequency sweep was performed.

| Post-route check | Worst slack | Failing endpoints | Total endpoints |
| --- | ---: | ---: | ---: |
| Setup | +4.063 ns | 0 | 3,720 |
| Hold | +0.100 ns | 0 | 3,703 |
| Pulse width | +3.750 ns | 0 | 2,127 |

Total negative setup and hold slack are both 0.000 ns. The 100 MHz clock domain alone has +4.063 ns setup and +0.121 ns hold slack. All 2,685 routable nets were routed with zero routing errors. All four debug bus skew checks passed with at least +9.100 ns slack.

### Constraints and clock crossings

- **Clock and reset.** E3 drives `sys_clk` with a 10.000 ns period. The VIO control word is registered on this clock. The native cores reset synchronously while run is low. Vivado found zero unclocked registers and zero unconstrained internal endpoints.
- **RX.** The bridge drives C4 asynchronously. The input false path ends at the first of two `ASYNC_REG` flip-flops. Vivado classified this as CDC-3, depth two. The timed path from stage 1 to stage 2 has +9.262 ns setup slack. The other 11 reported crossings are in the JTAG debug logic. All 12 entries are informational.
- **TX.** The UART has no forwarded sampling clock. A 10.000 ns datapath limit from the system clock to D4 covers the TX output register and pad. The routed delay is 5.881 ns with +4.119 ns slack. This is an implementation bound. A physical baud measurement remains pending.
- **Indicators.** Four LEDs drive no synchronous receivers. They have explicit false paths. The only I/O delay exceptions listed by `check_timing` are these LEDs and asynchronous RX.

### Warnings reviewed

The final implementation has zero errors and zero critical warnings. The bitstream DRC reports three PDCN-1569 warnings about unused LUT equation inputs and one RTSTAT-10 warning for nets with no routable loads. The reported objects are in the generated `dbg_hub`. Four LUTAR-1 methodology warnings concern asynchronous resets in its FIFOs. No warnings were suppressed. The [subsequent board tests](validation.md) exercised this JTAG path.

Vivado used standard synthesis for this small design and requested a separate bus skew report, included above. The power estimator flagged assumed reset activity. No power figure is claimed.

The build writes `timing.rpt`, `check_timing.rpt`, `rx_sync.rpt`, `tx_pad.rpt`, `cdc.rpt`, `bus_skew.rpt`, `route.rpt`, `io.rpt`, `drc.rpt` and `methodology.rpt` under `out/build/`. See the [validation record](validation.md) for the matching image.

## AXI4-Lite MicroBlaze example

**Met 100 MHz after routing on 28 December 2026.** Vivado 2023.2 build 4029153 implemented the MicroBlaze system for `xc7a100tcsg324-1`. The constraints specify a 10.000 ns clock on E3. All 6,314 routable nets were routed. Vivado reported zero routing errors, no unclocked registers and no unconstrained internal endpoints.

| Check | Worst slack | Failing endpoints | Total endpoints |
| --- | ---: | ---: | ---: |
| Setup | +1.029 ns | 0 | 9,591 |
| Hold | +0.045 ns | 0 | 9,590 |
| Pulse width | +3.750 ns | 0 | 3,611 |

Total negative setup, hold and pulse width slack are all zero. The TX register-to-D4 path takes 7.067 ns within its 10.000 ns datapath budget. The RX synchronizer interstage setup slack is +9.272 ns. These margins apply to the routed system at this clock only.

The only input delay exceptions are the asynchronous UART pad C4 and reset button C12. The detailed CDC report shows two stages on RX and four stages on the external reset path into `proc_sys_reset`. Both normal and waiver-disabled CDC reports list 15 informational CDC-3 crossings. The waiver report is empty.

### Review notes

- Bitstream DRC reports zero errors, zero critical warnings and one RTSTAT-10 warning for 30 nets without routable loads. The listed nets are in SmartConnect. Low-area SmartConnect does not handle WRAP bursts on the MDM interface. The tests use ordinary word accesses to the AXI mailbox.
- The methodology report flags two LUTAR-1 asynchronous reset paths in the generated MicroBlaze Debug Module and one TIMING-9 crossing warning. The clock interaction report shows the MDM debug clocks grouped asynchronously to the system clock. The detailed CDC report has no warning or critical entries. The [board tests](validation.md) exercised JTAG mailbox reads and writes. The methodology warning is retained for review.
- Global synthesis emits numerous optimization and unused-port messages, including the six unused UART `ARPROT` and `AWPROT` inputs. The slave accepts all protection attributes. Vivado reports zero critical warnings in the final synthesis and implementation runs. Power estimation used assumed reset activity.

Raw reports are under `out/build/axil/`. Review `timing.rpt`, `check_timing.rpt`, `tx_pad.rpt`, `rx_sync.rpt`, `cdc.rpt`, `all_cdc.rpt`, `clocks.rpt`, `waivers.rpt`, `route.rpt`, `io.rpt`, `drc.rpt` and `methodology.rpt`.
