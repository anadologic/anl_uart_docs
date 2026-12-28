# Native UART interface

Each entity uses the rising edge of `clk`. All inputs except the serial pin `rx_i` must be synchronous to that clock. TX and RX have separate configuration ports. They may share those signals if they use the same settings and clock.

## Frame and configuration

The line idles high. A frame starts low, sends D0 through D7, optionally sends a parity bit, and ends with one high stop bit. Each symbol lasts an integer number of clock periods.

| `parity_i` | Format | Rule | Frame length |
| --- | --- | --- | --- |
| `00` or `11` | 8N1 | Omit the parity bit | 10 bits |
| `01` | 8O1 | Data plus parity contain an odd number of ones | 11 bits |
| `10` | 8E1 | Data plus parity contain an even number of ones | 11 bits |

| Name | Direction or type | Behavior |
| --- | --- | --- |
| `C_CLK_FREQ` | Integer generic, default 100,000,000 | Clock frequency in Hz. Minimum 115,200. Determines the reset period. |
| `clk` | Input | System clock. There is no separate baud clock. |
| `rstn` | Input | Active-low synchronous reset. Overrides all commands, aborts a partial frame, restores the default baud, and clears busy, completion pulses and RX data. TX returns high. |
| `clk_per_bit_i[31:0]` | Input | Unsigned clocks per bit, from 1 through 4,294,967,295. A write of zero is ignored. |
| `set_baud_i` | Input | Pulse high for one clock to load the period. The latest valid write wins. |
| `parity_i[1:0]` | Input, default `00` | Selected at the start of each frame, independently of `set_baud_i`. |

The reset count is `round(C_CLK_FREQ / 115200)` using nearest-integer rounding with ties rounded up. To change rates, compute `N = round(clock_hz / target_baud)` and write **N**, without subtracting one. The resulting baud rate is `clock_hz / N`.

| 100 MHz target | N | Calculated baud | Error |
| --- | ---: | ---: | ---: |
| 9,600 | 10,417 | 9,599.69 | −0.0032% |
| 115,200 | 868 | 115,207.37 | +0.0064% |
| 921,600 | 109 | 917,431.19 | −0.4523% |

TX snapshots the period and parity on the edge accepting `tx_start_i`. RX snapshots both when its state machine first observes the synchronized low start level. A valid baud write on that same edge applies immediately. Later writes apply to subsequent frames. Set up RX before the peer starts, accounting for synchronizer latency. When changing both endpoints together, allow the previous frame to complete on both sides.

## Transmitter

![Timing for 0xA5 in 8N1, with busy high through the entire stop bit](images/timing.svg)

The example sends `0xA5` least significant bit first. The labels along the bottom count rising edges from acceptance.

| Port | Direction | Behavior |
| --- | --- | --- |
| `tx_data_i[7:0]` | Input | Byte captured with an accepted start. |
| `tx_start_i` | Input | One-clock request. Accepted only if `tx_busy_o` is low at the sampling edge. |
| `tx_busy_o` | Output | High from start-bit launch through the full stop bit. |
| `tx_done_o` | Output | High for one clock when the stop bit finishes and busy falls. |
| `tx_o` | Output | Registered serial line. |

For a transfer accepted at edge 0, the start bit occupies clocks 0 through N−1. D0 begins at edge N, D7 at 8N. The stop bit begins at 9N without parity or 10N with parity. Completion occurs at 10N or 11N respectively.

There is no request queue. A one-cycle request while busy, including the edge that ends the stop bit, is ignored. A request high at the following rising edge launches the next frame. Holding start high will request another byte whenever the transmitter becomes idle.

## Receiver

| Name | Direction or type | Behavior |
| --- | --- | --- |
| `C_SYNC_STAGES` | Integer generic, default 2 | Number of input register stages, minimum 1. Use at least two for an asynchronous input. |
| `rx_i` | Input | Serial receive line, idle high. |
| `rx_data_o[7:0]` | Output | Last accepted byte, cleared to zero on reset. |
| `rx_done_o` | Output | One-clock pulse at a valid stop-bit sample. Data updates on the same edge. |

Relative to synchronized start detection, RX checks the start level after `floor(N/2)` clocks, then samples each data, parity, and stop bit at N-clock intervals. A start that has returned high at the check is discarded. At N = 1 the first sample is the entire start bit. Very small counts have little timing margin for an asynchronous peer.

A parity mismatch or a low stop sample produces no completion pulse and leaves the last valid byte unchanged. After a low stop, the receiver waits for high before looking for another start. A continuous break cannot produce a stream of bytes. There are no separate error outputs, FIFO, or backpressure signals. Capture each completed byte before the next one arrives.
