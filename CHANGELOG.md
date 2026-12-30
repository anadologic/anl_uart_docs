# AnadoLogic UART release notes

## 1.0.1 · 30 December 2026

The RTL, C driver, board designs and register map are identical to 1.0.0. Existing designs need no change.

- **Simulation in Vivado.** The self-checking benches now also pass in Vivado XSim 2023.2. The 1.0.0 benches reported false TX failures there because XSim corrupted frame data that the benches held across a `wait`. The UART output was correct. A new script runs the quick or full regression in XSim. See the [verification report](reports/verification.md#vivado-xsim-regression).
- **Vivado IP Catalog.** The AXI4-Lite peripheral is supplied as a packaged IP with a configuration dialog, clock, reset and level-interrupt interfaces. See the [package checks](reports/reproduction.md#ip-catalog-package).
- **License.** Individuals can now purchase the IP as well as organizations. The text states that projects, products, units, sites and locations are unlimited and that redistribution, resale and sharing are prohibited. It adds a limitation of liability and governing law. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

## 1.0.0 · 28 December 2026

The first release provides native TX and RX, a 32-bit AXI4-Lite peripheral, two configurable FIFOs, seven interrupt sources and a C driver. The reference designs target the Nexys A7-100T. The [datasheet](docs/anl_uart_datasheet.pdf) covers configuration, timing diagrams and integration.

### Tested configurations

| Evidence | Scope |
| --- | --- |
| [QuestaSim](reports/verification.md) | VHDL-93 RTL, VHDL-2008 tests. Native clocks of 20, 50 and 100 MHz. AXI FIFO pairs 16/16 and 3/5. |
| [Implementation](reports/timing.md) | Vivado 2023.2, XC7A100T, 100 MHz. [Resource counts](reports/utilization.md) are tied to the reported builds. |
| [Board](reports/validation.md) | Native and MicroBlaze AXI examples, 100 MHz, 115,200 and 921,600 target baud. Two synchronizer stages and 16-byte TX and RX FIFOs in the AXI example. |
| [Reproduction](reports/reproduction.md) | Fresh project builds from the supplied sources and a separate MicroBlaze firmware check. |

### Known limitations

- Frames have eight data bits and one stop bit. The UART does not implement RTS/CTS, DMA or a 16550 register interface.
- Native RX discards invalid frames without an error output. AXI reports error events and discards corrupt data. The software must keep up with the RX FIFO to prevent overrun.
- A legal generic value is not a guarantee of timing or resource fit on every device. Very small bit periods leave little sampling margin. Verify the product configuration on its target hardware.
- Board results cover functional transfers and recovery. TX pin timing has no independent instrument measurement. The eight-hour endurance test was skipped. There is no measured ASIC silicon result.
- Vendor tools, generated projects, firmware binaries and board bitstreams are excluded. Recreate the examples with the documented tools. Build outputs and placement can vary.

Use of the purchased source is governed by the commercial license supplied with the customer package.
