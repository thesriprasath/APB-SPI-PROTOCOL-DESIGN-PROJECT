# slave_control_select

## Overview

`slave_control_select` is the transfer-control block of the SPI master. When the APB side requests a transmission (`send_data_i`), it:

1. Pulls the slave-select line `ss_o` low for the duration of one 8-bit transfer.
2. Raises `tip_o` (transfer in progress) while `ss_o` is low.
3. Produces a one-cycle "data received" flag, `receive_data_o`, at the end of the transfer.

The length of a transfer is set by the baud-rate divisor from `baudrate_generator`: one byte takes `8 x baud_rate_divisor_i` `pclk` cycles (8 bits, each lasting one divisor period).

The block only operates when the SPI is a master (`mstr_i = 1`), not in stop-in-wait (`spiswai_i = 0`), and in mode `2'b00` (`RUN`) or `2'b01` (`WAIT`). Otherwise `ss_o` is held high, `receive_data_o` stays low and the counter is parked.

## Ports

| Port | Direction | Width | Description |
|------|-----------|-------|-------------|
| `pclk` | input | 1 | System / APB clock |
| `presetn` | input | 1 | Active-low asynchronous reset |
| `mstr_i` | input | 1 | Master mode enable |
| `spiswai_i` | input | 1 | SPI stop-in-wait mode |
| `spi_mode_i` | input | 2 | SPI mode (`00` = RUN, `01` = WAIT are the active modes) |
| `send_data_i` | input | 1 | Pulse that starts a new transfer |
| `baud_rate_divisor_i` | input | 12 | Baud-rate divisor from `baudrate_generator` |
| `receive_data_o` | output reg | 1 | One-cycle flag when the transfer has completed and data can be read |
| `ss_o` | output reg | 1 | Slave select, active low |
| `tip_o` | output wire | 1 | Transfer in progress (`~ss_o`) |

## Parameters and Internal Signals

| Name | Width | Description |
|------|-------|-------------|
| `RUN` | 2 | Parameter, `2'b00` (declared but not used by name in the logic) |
| `WAIT` | 2 | Parameter, `2'b01` (declared but not used by name in the logic) |
| `count` | 16 | Cycle counter for the current transfer; idle value is `16'hFFFF` |
| `target` | 8 | Transfer length in cycles: `baud_rate_divisor_i * 8` |
| `rcv` | 1 | Registered "end of transfer" pulse, delayed by one more cycle into `receive_data_o` |

## Functional Description

### Enable condition
All three processes use the same condition: `spiswai_i == 0`, `spi_mode_i` is `2'b00` or `2'b01`, and `mstr_i == 1`. If it is false, `count` is set to `16'hFFFF`, `ss_o` to 1 and `rcv` to 0.

### Counter (`count`)
- Reset value is `16'hFFFF` (idle).
- On `send_data_i`, `count` is cleared to 0 and starts counting up by 1 each clock.
- It keeps counting while `count <= target - 1`. After that it returns to `16'hFFFF`.

### Slave select (`ss_o`)
- Reset value is 1 (not selected).
- On `send_data_i`, `ss_o` goes low.
- It stays low while `count <= target - 1`, then returns high when the count is finished.

### Receive flag (`rcv` and `receive_data_o`)
- `rcv` is cleared when `send_data_i` is asserted.
- `rcv` is set to 1 for one cycle when `count == target - 1`, which is the last cycle of the transfer.
- `receive_data_o` is `rcv` registered once, so it pulses one clock after `rcv`, just as `ss_o` is returning high.

### Transfer in progress (`tip_o`)
`tip_o = ~ss_o`, so it is high for the whole time the slave is selected.

## Timing Summary

| Event | Condition |
|-------|-----------|
| Transfer starts | `send_data_i` high: `count` = 0, `ss_o` goes low |
| Transfer in progress | `count <= target - 1`: `ss_o` low, `tip_o` high |
| End of transfer | `count == target - 1`: `rcv` set |
| After transfer | `count` = `16'hFFFF`, `ss_o` high, `tip_o` low, `receive_data_o` pulses for one cycle |

Example: with a divisor of 4, `target = 32`, so `ss_o` stays low for about 32 `pclk` cycles (8 bits x 4 cycles per bit).

## Notes on the Code

- `target` is declared as `wire [7:0]`, but `baud_rate_divisor_i * 8` can need up to 15 bits (the divisor reaches 2048 for `sppr = 7`, `spr = 7`). Divisors of 32 or more therefore overflow the 8-bit `target` (a divisor of 32 gives 256, which wraps to 0). Widening `target` to 16 bits would avoid this.
- The `RUN` and `WAIT` parameters are not referenced; the mode check uses the literals `2'b00` and `2'b01`.
- `send_data_i` restarts the counter at any time, even in the middle of a transfer.

## Source Code

```verilog
module slave_control_select(
    pclk,
    presetn,
    mstr_i,
    spiswai_i,
    spi_mode_i,
    send_data_i,
    baud_rate_divisor_i,
    receive_data_o,
    ss_o,
    tip_o
);

input pclk;
input presetn;
input mstr_i;
input spiswai_i;
input send_data_i;

input [1:0] spi_mode_i;
input [11:0] baud_rate_divisor_i;

output reg receive_data_o;
output reg ss_o;
output wire tip_o;

parameter RUN  = 2'b00;
parameter WAIT = 2'b01;

reg rcv;
reg [15:0] count;

wire [7:0] target;


// Receive data output

always @(posedge pclk or negedge presetn)
begin
    if (!presetn)
        receive_data_o <= 1'b0;
    else
        receive_data_o <= rcv;
end


// Receive generation

always @(posedge pclk or negedge presetn)
begin
    if (!presetn)
        rcv <= 1'b0;
    else
    begin
        if ((spiswai_i == 0) &&
            ((spi_mode_i == 2'b00) || (spi_mode_i == 2'b01)) &&
            (mstr_i == 1))
        begin
            if (send_data_i)
                rcv <= 1'b0;

            else if (count <= target - 1'b1)
            begin
                if (count == target - 1'b1)
                    rcv <= 1'b1;
                else
                    rcv <= 1'b0;
            end

            else
                rcv <= 1'b0;
        end

        else
            rcv <= 1'b0;
    end
end


// Slave select signal generator

always @(posedge pclk or negedge presetn)
begin
    if (!presetn)
        ss_o <= 1'b1;

    else
    begin
        if ((spiswai_i == 0) &&
            ((spi_mode_i == 2'b00) || (spi_mode_i == 2'b01)) &&
            (mstr_i == 1))
        begin
            if (send_data_i)
                ss_o <= 1'b0;

            else if (count <= target - 1'b1)
                ss_o <= 1'b0;

            else
                ss_o <= 1'b1;
        end

        else
            ss_o <= 1'b1;
    end
end


// Counter

always @(posedge pclk or negedge presetn)
begin
    if (!presetn)
        count <= 16'hffff;

    else
    begin
        if ((spiswai_i == 0) &&
            ((spi_mode_i == 2'b00) || (spi_mode_i == 2'b01)) &&
            (mstr_i == 1))
        begin
            if (send_data_i)
                count <= 16'b0;

            else if (count <= target - 1'b1)
                count <= count + 1'b1;

            else
                count <= 16'hffff;
        end

        else
            count <= 16'hffff;
    end
end


// Target count
// Baud rate divisor = 4
// Target = 4 * 8 = 32

assign target = baud_rate_divisor_i * 8;


// TIP signal

assign tip_o = ~ss_o;

endmodule
```
