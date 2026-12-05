# top_module

## Overview

`top_module` is the top-level wrapper of an **SPI master controller with an APB slave interface**. It contains no logic of its own; it wires together four sub-modules:

| Instance | Module | Role |
|----------|--------|------|
| `APB_INTERFACE` | `apb_slave_interface` | APB bus front end. Decodes bus accesses and holds the SPI configuration (master mode, CPOL, CPHA, LSB-first, baud-rate settings, wait-mode, SPI mode). Supplies the byte to transmit and returns received data, status and the interrupt request. |
| `SCG` | `baudrate_generator` | Generates the serial clock `sclk_o` from the `sppr`/`spr` settings and produces the timing strobes used to shift data out (MOSI) and sample data in (MISO). |
| `SLAVE` | `slave_control_select` | Generates the slave-select signal `ss_o`, the transfer-in-progress flag `tip_o` and the `receive_data_o` flag, based on mode, master enable and baud-rate divisor. |
| `SHIFT_REG` | `shift_register` | Converts the transmit byte to serial on `mosi_o` and collects serial data from `miso_i` into a received byte. |

A host on the APB bus writes configuration and data through `APB_INTERFACE`. The configuration is distributed to the other blocks, the data is shifted out and in over the SPI pins, and the received byte is returned to the host through the APB read path.

## Top-Level Ports

| Port | Direction | Width | Description |
|------|-----------|-------|-------------|
| `pclk` | input | 1 | APB / system clock |
| `presetn` | input | 1 | Active-low reset |
| `paddr_i` | input | 3 | APB address |
| `pwrite_i` | input | 1 | APB write enable (1 = write, 0 = read) |
| `psel_i` | input | 1 | APB select |
| `penable_i` | input | 1 | APB enable |
| `pwdata_i` | input | 8 | APB write data |
| `miso_i` | input | 1 | SPI serial data in (from slave) |
| `ss_o` | output | 1 | SPI slave select |
| `sclk_o` | output | 1 | SPI serial clock |
| `mosi_o` | output | 1 | SPI serial data out (to slave) |
| `spi_interrupt_request_o` | output | 1 | Interrupt request to the host |
| `prdata_o` | output | 8 | APB read data |
| `pready_o` | output | 1 | APB ready |
| `pslverr_o` | output | 1 | APB slave error |

## Internal Signals

| Signal | Width | Driven by | Used by | Meaning |
|--------|-------|-----------|---------|---------|
| `mstr_i` | 1 | `APB_INTERFACE` (`mstr_o`) | `SLAVE` | Master mode enable |
| `cpol_i` | 1 | `APB_INTERFACE` (`cpol_o`) | `SCG`, `SHIFT_REG` | Clock polarity |
| `cpha_i` | 1 | `APB_INTERFACE` (`cpha_o`) | `SCG`, `SHIFT_REG` | Clock phase |
| `lsbfe_i` | 1 | `APB_INTERFACE` (`lsbfe_o`) | `SHIFT_REG` | LSB-first enable |
| `spiswai_i` | 1 | `APB_INTERFACE` (`spiswai_o`) | `SCG`, `SLAVE` | SPI stop-in-wait mode |
| `sppr_i` | 3 | `APB_INTERFACE` (`sppr_o`) | `SCG` | Baud-rate preselection |
| `spr_i` | 3 | `APB_INTERFACE` (`spr_o`) | `SCG` | Baud-rate selection |
| `spi_mode_i` | 2 | `APB_INTERFACE` (`spi_mode_o`) | `SCG`, `SLAVE` | Current SPI mode |
| `send_data_i` | 1 | `APB_INTERFACE` (`send_data_o`) | `SLAVE`, `SHIFT_REG` | Start / load transmit data |
| `data_mosi_i` | 8 | `APB_INTERFACE` (`mosi_data_o`) | `SHIFT_REG` | Parallel data to transmit |
| `receive_data_i` | 1 | `SLAVE` (`receive_data_o`) | `SHIFT_REG`, `APB_INTERFACE` | Received-data-ready flag |
| `tip_o` | 1 | `SLAVE` | `APB_INTERFACE` (`tip_i`) | Transfer in progress |
| `data_miso_o` | 8 | `SHIFT_REG` | `APB_INTERFACE` (`miso_data_i`) | Received parallel data |
| `baud_rate_divisor_o` | 12 | `SCG` | `SLAVE` (`baud_rate_divisor_i`) | Clock divisor value |
| `miso_receive_sclk_o` | 1 | `SCG` | `SHIFT_REG` | MISO sample strobe (CPOL = CPHA) |
| `miso_receive_sclk0_o` | 1 | `SCG` | `SHIFT_REG` | MISO sample strobe (CPOL != CPHA) |
| `mosi_send_sclk_o` | 1 | `SCG` | `SHIFT_REG` | MOSI shift strobe (CPOL = CPHA) |
| `mosi_send_sclk0_o` | 1 | `SCG` | `SHIFT_REG` | MOSI shift strobe (CPOL != CPHA) |

The output `ss_o` is also fed back as an input (`ss_i`) to `SCG`, `SHIFT_REG` and `APB_INTERFACE`.

## Data Flow

1. **Configuration:** the host writes control and baud-rate settings over APB. `APB_INTERFACE` outputs `mstr_o`, `cpol_o`, `cpha_o`, `lsbfe_o`, `spiswai_o`, `sppr_o`, `spr_o` and `spi_mode_o`.
2. **Clock generation:** `SCG` divides `pclk` using `sppr_i` and `spr_i` to make `sclk_o`, and pulses the four MOSI/MISO strobes at the right points of the clock for the selected CPOL/CPHA.
3. **Transmit:** the host writes a data byte, `APB_INTERFACE` raises `send_data_o` and presents `mosi_data_o`. `SHIFT_REG` loads it and shifts it out on `mosi_o` on the MOSI strobes. `SLAVE` asserts `ss_o` and `tip_o` for the duration of the transfer.
4. **Receive:** `SHIFT_REG` samples `miso_i` on the MISO strobes into its receive register. When `receive_data_i` is set by `SLAVE`, the byte appears on `data_miso_o` and is passed to `APB_INTERFACE`.
5. **Readback:** the host reads the received byte and status through `prdata_o`, and `spi_interrupt_request_o`, `pready_o` and `pslverr_o` handle interrupt and bus handshaking.

## Notes

- This description is based on the connections in `top_module` and the `baudrate_generator` and `shift_register` code shared earlier. The behavior of `slave_control_select` and `apb_slave_interface` is inferred from their port names, since their source was not provided.
- Internal wires keep their sub-module port names (for example `receive_data_i` is driven by an output of `SLAVE`), so the `_i` / `_o` suffixes do not always match direction at the top level.
- A commented-out line, `//output reg pready_o;`, is left in the source; `pready_o` is currently a plain wire output.

## Source Code

```verilog
module top_module(pclk,presetn,paddr_i,pwrite_i,psel_i,penable_i,pwdata_i,miso_i,ss_o,sclk_o,spi_interrupt_request_o,mosi_o,prdata_o,pready_o,pslverr_o);
input pclk,presetn,pwrite_i,psel_i,penable_i,miso_i;
input [2:0]paddr_i;
input [7:0]pwdata_i;
output ss_o,sclk_o,spi_interrupt_request_o,mosi_o,pslverr_o,pready_o;
output [7:0]prdata_o;
//output reg pready_o;
wire spiswai_i,cpol_i,cpha_i,mstr_i,receive_data_i,tip_o,send_data_i,lsbfe_i;
wire [1:0]spi_mode_i;
wire [2:0] sppr_i,spr_i;

wire miso_receive_sclk_o,miso_receive_sclk0_o,mosi_send_sclk_o,mosi_send_sclk0_o;
wire [11:0] baud_rate_divisor_o;
wire [7:0] data_mosi_i,data_miso_o;


//serial clock instantiation

baudrate_generator SCG(.pclk(pclk),.presetn(presetn),.sclk_o(sclk_o),.spiswai_i(spiswai_i),.cpol_i(cpol_i),.cpha_i(cpha_i),.ss_i(ss_o),.spi_mode_i(spi_mode_i),.sppr_i(sppr_i),.spr_i(spr_i),.miso_receive_sclk_o(miso_receive_sclk_o),.miso_receive_sclk0_o(miso_receive_sclk0_o),.mosi_send_sclk_o(mosi_send_sclk_o),.mosi_send_sclk0_o(mosi_send_sclk0_o),.baud_rate_divisor_o(baud_rate_divisor_o));

//slave select instantiation

slave_control_select SLAVE(.pclk(pclk),.presetn(presetn),.mstr_i(mstr_i),.spiswai_i(spiswai_i),.spi_mode_i(spi_mode_i),.send_data_i(send_data_i),.baud_rate_divisor_i(baud_rate_divisor_o),.receive_data_o(receive_data_i),.ss_o(ss_o),.tip_o(tip_o));

//shift_register instatntion


shift_register SHIFT_REG(.pclk(pclk),.presetn(presetn),.ss_i(ss_o),.send_data_i(send_data_i),.lsbfe_i(lsbfe_i),.cpha_i(cpha_i),.cpol_i(cpol_i),.miso_receive_sclk_i(miso_receive_sclk_o),.miso_receive_sclk0_i(miso_receive_sclk0_o),.mosi_send_sclk_i(mosi_send_sclk_o),.mosi_send_sclk0_i(mosi_send_sclk0_o),.data_mosi_i(data_mosi_i),.miso_i(miso_i),.receive_data_i(receive_data_i),.mosi_o(mosi_o),.data_miso_o(data_miso_o));


//APB slave interface instantiation


apb_slave_interface APB_INTERFACE(.pclk(pclk),.presetn(presetn),.paddr_i(paddr_i),.pwrite_i(pwrite_i),.psel_i(psel_i),.penable_i(penable_i),.pwdata_i(pwdata_i),.ss_i(ss_o),.miso_data_i(data_miso_o),.receive_data_i(receive_data_i),.tip_i(tip_o),.prdata_o(prdata_o),.mstr_o(mstr_i),.cpol_o(cpol_i),.cpha_o(cpha_i),.lsbfe_o(lsbfe_i),.spiswai_o(spiswai_i),.sppr_o(sppr_i),.spr_o(spr_i),.spi_interrupt_request_o(spi_interrupt_request_o),.pready_o(pready_o),.pslverr_o(pslverr_o),.send_data_o(send_data_i),.mosi_data_o(data_mosi_i),.spi_mode_o(spi_mode_i));

endmodule
```
