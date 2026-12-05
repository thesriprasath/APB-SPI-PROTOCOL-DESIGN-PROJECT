# APB Slave Interface -- SPI Controller

## Overview

This module implements an APB slave interface for configuring and
accessing SPI controller registers. It includes APB transaction control,
SPI control/status/data registers, an SPI operating-mode state machine,
transmit-data control, read-data selection, and interrupt-request logic.

## Module

`apb_slave_interface`

## Main features

-   APB setup/access state machine.
-   Write and read access to SPI registers.
-   SPI control registers: CR1, CR2, and BR.
-   SPI status register and data register.
-   SPI run, wait, and stop mode state machine.
-   MOSI transmit-data output control.
-   APB read-data multiplexer.
-   SPI interrupt-request generation.

## Port summary

  ---------------------------------------------------------------------------
  Signal group            Signals                     Purpose
  ----------------------- --------------------------- -----------------------
  APB clock/reset         `pclk`, `presetn`           APB clock and
                                                      active-low reset

  APB control             `paddr_i`, `pwrite_i`,      Address, transfer
                          `psel_i`, `penable_i`       direction, select, and
                                                      enable

  APB data                `pwdata_i`, `prdata_o`      Write data and read
                                                      data

  APB response            `pready_o`, `pslverr_o`     Transfer-ready and
                                                      slave-error outputs

  SPI inputs              `ss_i`, `miso_data_i`,      SPI select, received
                          `receive_data_i`, `tip_i`   data, receive
                                                      indication, and
                                                      transfer status

  SPI configuration       `mstr_o`, `cpol_o`,         SPI configuration
                          `cpha_o`, `lsbfe_o`,        outputs
                          `spiswai_o`, `sppr_o`,      
                          `spr_o`                     

  SPI data/control        `send_data_o`,              Transmit-data control,
                          `mosi_data_o`, `spi_mode_o` MOSI data, and SPI mode

  Interrupt               `spi_interrupt_request_o`   SPI interrupt-request
                                                      output
  ---------------------------------------------------------------------------

## Register address map

  Address           Register    Description
  ----------------- ----------- -------------------------------------
  `3'b000`          `spi_cr1`   SPI Control Register 1
  `3'b001`          `spi_cr2`   SPI Control Register 2
  `3'b010`          `spi_br`    SPI Baud Rate Register
  `3'b011`          `spi_sr`    SPI Status Register
  `3'b101`          `spi_dr`    SPI Data Register
  Other addresses   ---         Read as zero in this implementation

## Source code

``` verilog
module apb_slave_interface(pclk,presetn,paddr_i,pwrite_i,psel_i,penable_i,pwdata_i,ss_i,miso_data_i,receive_data_i,tip_i,prdata_o,mstr_o,cpol_o,cpha_o,lsbfe_o,spiswai_o,sppr_o,spr_o,spi_interrupt_request_o,pready_o,pslverr_o,send_data_o,mosi_data_o,spi_mode_o);

input pclk,presetn,pwrite_i,psel_i,penable_i,ss_i,receive_data_i,tip_i;
input [2:0] paddr_i;
input [7:0] pwdata_i,miso_data_i;

output mstr_o,cpol_o,cpha_o,lsbfe_o,spiswai_o,pready_o,pslverr_o;
output reg send_data_o,spi_interrupt_request_o;
output [1:0] spi_mode_o;
output reg [7:0] prdata_o,mosi_data_o;
output [2:0] sppr_o,spr_o;

wire wr_enb,rd_enb;

reg [7:0] spi_cr1,spi_cr2,spi_br,spi_sr,spi_dr;

parameter spi_run=2'b00,
          spi_wait=2'b01,
          spi_stop=2'b11;

reg [1:0] SPI_state,SPI_ns;

wire spif,sptef,spie,spe,sptie,modfen,ssoe,modf;

// APB FSM
parameter idle=2'b00,
          setup=2'b01,
          enable=2'b10;

reg [1:0] state,ns1;

always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        state <= idle;
    else
        state <= ns1;
end

always @(*) begin
    case (state)
        idle: begin
            if (psel_i && !penable_i)
                ns1 = setup;
            else
                ns1 = idle;
        end

        setup: begin
            if (psel_i && penable_i)
                ns1 = enable;
            else if (!psel_i)
                ns1 = idle;
            else
                ns1 = setup;
        end

        enable: begin
            if (psel_i)
                ns1 = setup;
            else
                ns1 = idle;
        end

        default: ns1 = idle;
    endcase
end

assign pready_o = (state == enable);
assign pslverr_o = (state == enable) ? tip_i : 1'b0;
assign wr_enb = pwrite_i && (state == enable);
assign rd_enb = !pwrite_i && (state == enable);

// Control Register 1 (CR1)
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        spi_cr1 <= 8'h04;
    else if (wr_enb && (paddr_i == 3'b000))
        spi_cr1 <= pwdata_i;
end

// Control Register 2 (CR2)
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        spi_cr2 <= 8'h00;
    else if (wr_enb && (paddr_i == 3'b001))
        spi_cr2 <= pwdata_i & 8'b00011101;
end

// Baud Rate Register (BR)
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        spi_br <= 8'h00;
    else if (wr_enb && (paddr_i == 3'b010))
        spi_br <= pwdata_i & 8'b01110111;
end

// Data Register (DR)
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        spi_dr <= 8'b0;
    else if (wr_enb) begin
        if (paddr_i == 3'b101)
            spi_dr <= pwdata_i;
    end
    else if ((spi_dr == pwdata_i) &&
             (spi_dr != miso_data_i) &&
             ((spi_mode_o == spi_run) || (spi_mode_o == spi_wait))) begin
        spi_dr <= 8'b0;
    end
    else if (((spi_mode_o == spi_run) || (spi_mode_o == spi_wait)) &&
             receive_data_i) begin
        spi_dr <= miso_data_i;
    end
end

// Status Register (SR)
always @(*) begin
    if (!presetn)
        spi_sr = 8'b00100000;
    else
        spi_sr = {spif,1'b0,sptef,modf,4'b0};
end

// SPI mode FSM
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        SPI_state <= spi_run;
    else
        SPI_state <= SPI_ns;
end

always @(*) begin
    case ({spe,spiswai_o})
        spi_run: begin
            if (!spe)
                SPI_ns = spi_wait;
            else
                SPI_ns = spi_run;
        end

        spi_wait: begin
            if (!spe)
                SPI_ns = spi_wait;
            else if (spe)
                SPI_ns = spi_run;
            else if (spiswai_o)
                SPI_ns = spi_stop;
            else
                SPI_ns = spi_run;
        end

        spi_stop: begin
            if (!spiswai_o)
                SPI_ns = spi_wait;
            else if (spe)
                SPI_ns = spi_run;
            else
                SPI_ns = spi_stop;
        end

        default: SPI_ns = spi_run;
    endcase
end

assign spi_mode_o = (SPI_state == spi_run)  ? 2'b00 :
                    (SPI_state == spi_wait) ? 2'b01 : 2'b10;

// Send-data control
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        send_data_o <= 1'b0;
    else if (!wr_enb) begin
        if ((spi_dr == pwdata_i) &&
            (spi_dr != miso_data_i) &&
            ((spi_mode_o == spi_run) || (spi_mode_o == spi_wait)))
            send_data_o <= 1'b1;
        else
            send_data_o <= 1'b0;
    end
end

// MOSI data register
always @(posedge pclk or negedge presetn) begin
    if (!presetn)
        mosi_data_o <= 8'b0;
    else if ((spi_dr == pwdata_i) &&
             (spi_dr != miso_data_i) &&
             ((spi_mode_o == spi_run) || (spi_mode_o == spi_wait)))
        mosi_data_o <= spi_dr;
end

// Mode fault flag
assign modf = (!ss_i && mstr_o && modfen && !ssoe);

// APB read-data mux
always @(*) begin
    if (rd_enb) begin
        case (paddr_i)
            3'b000: prdata_o = spi_cr1;
            3'b001: prdata_o = spi_cr2;
            3'b010: prdata_o = spi_br;
            3'b011: prdata_o = spi_sr;
            3'b100: prdata_o = 8'b0;
            3'b101: prdata_o = spi_dr;
            3'b110: prdata_o = 8'b0;
            3'b111: prdata_o = 8'b0;
            default: prdata_o = 8'b0;
        endcase
    end
    else
        prdata_o = 8'b0;
end

// SPI interrupt request
always @(*) begin
    if (!spie && !sptie)
        spi_interrupt_request_o = 1'b0;
    else if (spie && !sptie)
        spi_interrupt_request_o = spif || modf;
    else if (!spie && sptie)
        spi_interrupt_request_o = sptef;
    else
        spi_interrupt_request_o = spif || modf || sptef;
end

// Register and status-bit assignments
assign mstr_o    = spi_cr1[4];
assign cpol_o    = spi_cr1[3];
assign cpha_o    = spi_cr1[2];
assign lsbfe_o   = spi_cr1[0];
assign spiswai_o = spi_cr2[1];
assign sppr_o    = spi_br[6:4];
assign spr_o     = spi_br[2:0];

assign spif  = (spi_dr != 8'b0);
assign sptef = (spi_dr == 8'b0);
assign spie  = spi_cr1[7];
assign spe   = spi_sr[6];
assign sptie = spi_cr1[5];
assign modfen = spi_cr2[4];
assign ssoe  = spi_cr1[1];

endmodule
```

## Notes

-   `presetn` is an active-low reset.
-   `pready_o` is asserted when the APB FSM is in the access state.
-   The register write enable is generated when the FSM is in the access
    state and `pwrite_i` is high.
-   The register read enable is generated when the FSM is in the access
    state and `pwrite_i` is low.
-   Review the SPI mode FSM and status-register bit definitions against
    the SPI specification used by your project.
-   This file documents the RTL as supplied; it does not claim that the
    design has been simulated or formally verified.
