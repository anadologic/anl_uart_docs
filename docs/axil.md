# AXI4-Lite UART integration

The anl_uart_axil peripheral uses one rising-edge clock, `s_axi_aclk`. Hold the synchronous active-low `s_axi_aresetn` low for at least one rising edge. Connect the serial pins to `rx_i` and `tx_o` and the active-high level interrupt to `irq_o`.

| Generic | Default | Meaning |
| --- | ---: | --- |
| `C_CLK_FREQ` | 100,000,000 | Clock frequency in Hz, at least 115,200 |
| `C_SYNC_STAGES` | 2 | RX input register stages, minimum 1. Use at least 2 for an asynchronous input. |
| `C_TX_FIFO_DEPTH` | 16 | TX capacity in bytes, 1–65,535 |
| `C_RX_FIFO_DEPTH` | 16 | RX capacity in bytes, 1–65,535 |
| `C_S_AXI_ADDR_WIDTH` | 6 | Local byte address bits, 6–32 |
| `C_S_AXI_DATA_WIDTH` | 32 | This version supports 32-bit transfers only |

The [native interfaces](native.md) remain available separately. The AXI wrapper uses the same TX engine and the shared RX logic in `anl_uart_rx.vhd`, including its internal busy and error signals.

![AXI4-Lite wrapper with independent TX and RX data paths and a level interrupt](images/architecture.svg)

## Vivado IP Catalog

The customer package includes this peripheral in its `ip/` folder as `anadologic.com:ip:anl_uart_axil:1.0`. Add that folder as an IP repository in Vivado. The configuration dialog sets `C_CLK_FREQ`, `C_SYNC_STAGES` and both FIFO depths. `C_CLK_FREQ` does not follow the connected clock, so enter the actual `s_axi_aclk` rate. The packaged IP fixes the address width at 12 bits and the data width at 32 bits. Accesses in the 4 KiB page beyond the register map return `SLVERR`.

## Register map

Use word-aligned byte offsets from the peripheral base. Reset values below assume the default generics and an idle line. Reserved read bits return zero. Reserved write bits are ignored. RW means read/write, RO means read-only and WO means write-only.

| Offset | Register | Access | Reset | Fields and side effects |
| --- | --- | --- | --- | --- |
| `0x00` | `CONTROL` | RW | `0x03` | Bit 0 TX enable, 1 RX enable, 3:2 parity, 4 internal loopback |
| `0x04` | `STATUS` | RO | `0x45` | Bit 0 TX empty, 1 TX full, 2 RX empty, 3 RX full, 4 TX busy, 5 RX busy, 6 TX idle |
| `0x08` | `CLK_PER_BIT` | RW | 868 | Unsigned clocks per bit shared by TX and RX. A zero result leaves the previous setting intact. |
| `0x0C` | `TX_DATA` | WO | — | Enqueue bits 7:0 when byte lane 0 is enabled. |
| `0x10` | `RX_DATA` | RO | 0 | Pop one byte. Bit 31 indicates valid, bits 7:0 contain the byte. An empty read returns zero. |
| `0x14` | `FIFO_LEVEL` | RO | 0 | Bits 31:16 TX count, 15:0 RX count. The active TX character is outside the FIFO. |
| `0x18` | `FIFO_THRESHOLD` | RW | `0x00080001` | Bits 31:16 TX low watermark, 15:0 RX high watermark |
| `0x1C` | `FIFO_COMMAND` | WO | — | Write 1 to bit 0 to flush TX, bit 1 to flush RX. Both can be set together. |
| `0x20` | `IRQ_ENABLE` | RW | 0 | Bits 6:0 enable the corresponding sources. |
| `0x24` | `IRQ_STATUS` | RO | `0x02` | Live conditions and retained events, including masked sources |
| `0x28` | `IRQ_CLEAR` | WO | — | Write ones to clear sticky bits 5:2. Live conditions ignore this command. |
| `0x2C` | `IRQ_PENDING` | RO | 0 | Bitwise AND of `IRQ_STATUS` and `IRQ_ENABLE` |

### Configuration and data handling

- **TX.** A write enqueues one byte. An enabled transmitter starts the oldest queued byte as soon as it can. Clearing TX enable pauses new launches and lets the active stop bit finish. A TX flush discards queued bytes and cancels a launch coincident with the command. Poll `STATUS[6]` for wire idle. The FIFO can be empty throughout the final frame.
- **RX.** Clearing RX enable aborts reception and resets the input synchronizer. Existing unread bytes remain available. An RX flush discards queued bytes and any byte arriving on the flush edge. It leaves an in-progress serial frame and any AXI read response already issued intact.
- **Parity and baud.** Parity codes `00` and `11` select none, `01` odd, and `10` even. Write the actual integer clock count, rounded from clock Hz divided by target baud. A nonzero write with active byte lanes loads the native engines automatically. Each direction captures settings at frame start. When changing several settings, pause traffic so a start cannot fall between the writes.
- **Loopback.** Bit 4 routes TX to the receiver through its synchronizer. The external TX pin continues to drive. Change the selection while both directions are idle.
- **Thresholds.** Set TX from zero to TX depth minus one, and RX from one through RX depth. Defaults are half the TX depth rounded down and one RX byte. An invalid merged pair rejects the entire write.

## Interrupts

`irq_o` stays high while any bit of `IRQ_PENDING` is set. Masking an event leaves its latched state intact. Reading status does not acknowledge it. Simultaneous hardware set and software clear leave that event set.

| Bit | Mask | Source | Condition or acknowledgement |
| --- | --- | --- | --- |
| 0 | `0x01` | RX threshold | Live while RX count is at least the RX watermark. Drain below it. |
| 1 | `0x02` | TX threshold | Live while TX count is at or below the TX watermark, including when idle. Refill or mask it. |
| 2 | `0x04` | TX complete | Sticky when the native completion pulse is sampled with no further bytes queued. Clearing or flushing an idle FIFO cannot generate this event. |
| 3 | `0x08` | RX overrun | Sticky when a valid incoming byte cannot fit. The newest byte is discarded. |
| 4 | `0x10` | Parity error | Sticky on a parity mismatch. The byte is discarded. |
| 5 | `0x20` | Framing error | Sticky on a low stop sample. The byte is discarded. Both error bits can be set for one frame. |
| 6 | `0x40` | RX timeout | Live after four quiet character periods with unread data below the RX threshold. Service the remaining bytes. |

The timeout counts **40 bit periods without parity or 44 with parity**. The interval starts over on RX activity, a FIFO pop, a flush, a valid divider load, or a parity change. An empty FIFO or a count at or above threshold inhibits it. With the reset RX threshold of one, every received byte already meets the threshold. Select a threshold above one to use the timeout.

For example, write `0x00080008` to `FIFO_THRESHOLD` and `0x79` to `IRQ_ENABLE` for the default FIFOs. This enables RX threshold, overrun, parity error, framing error, and timeout. If three bytes arrive and traffic stops, the timeout fires 34,720 clocks after the last enqueue in the reset 8N1 configuration. At 100 MHz this is 347.2 µs. Drain valid bytes, record any pending errors, then write the observed sticky mask to `IRQ_CLEAR`. Recheck pending before returning. Multiple occurrences of a sticky event can coalesce.

## AXI transaction rules

The slave handles one outstanding read and one outstanding write independently. It accepts AW and W in either order or together. A write takes effect once on the clock after both have been captured. `WSTRB` selects byte lanes. For low-byte registers, an inactive lane 0 has no side effect. Both protection inputs are accepted and ignored.

A read snapshots the pre-update value at the AR handshake. A valid `RX_DATA` read removes the byte then, even if `RREADY` is delayed. Response data and response codes remain stable until accepted. A full FIFO can replace a byte on the same edge it is popped. A read from an empty queue concurrent with an arrival reports empty and retains the arriving byte.

Successful accesses return `OKAY`. Unmapped or unaligned offsets, wrong access directions, invalid threshold pairs, and an enabled byte write to a full TX FIFO without a simultaneous dequeue return `SLVERR`. Failed reads return zero data. A full TX FIFO never blocks the AXI bus waiting for serial progress.

## Polling self-test

Start with an idle peripheral at reset settings. Use bounded software timeouts for all waits.

1. Write `0x13` to `CONTROL` to enable both directions and loopback with no parity.
2. Write `0xA5` to `TX_DATA`.
3. Read `RX_DATA` until bit 31 is set. Check that the returned word is `0x800000A5`. A second read should return zero.
4. Wait for `STATUS[6]` and the TX complete event in `IRQ_STATUS[2]`. Check that bits 5:3 contain no errors.
5. Write `0x04` to `IRQ_CLEAR` and restore `CONTROL` to `0x03`.

## C driver

Compile anl_uart.c with `sw/include` on the include path. The header uses volatile, aligned 32-bit MMIO. Map the register range as uncached device memory. Use one software owner per FIFO and protect interrupt-mask read/modify/write operations if they can run from multiple contexts.

`anl_uart_init` binds an instance without resetting the peripheral. `anl_uart_send` and `anl_uart_receive` return the number of bytes transferred, including zero when blocked. Advance the buffer by that count. Use a deadline if polling. Wait for `ANL_UART_TX_IDLE` when the final stop bit matters.

The MicroBlaze firmware supplies the interrupt handler and connects it to the platform. It drains RX on threshold or timeout, fills TX on the low watermark and masks the TX watermark when no more data remains. `anl_uart_irq_clear` accepts only sticky event bits.
