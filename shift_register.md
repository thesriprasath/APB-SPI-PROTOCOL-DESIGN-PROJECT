# shift_register

## Overview

`shift_register` is the data-path block of an SPI master. It sits between the SPI register interface and the serial pins and does two jobs:

1. **Parallel to serial (transmit):** an 8-bit word loaded from `data_mosi_i` is shifted out one bit at a time on `mosi_o`.
2. **Serial to parallel (receive):** bits sampled from `miso_i` are collected into an 8-bit register and presented on `data_miso_o`.

Bit timing does not come from this module. It uses the one-cycle strobe flags produced by the `baudrate_generator` module (`mosi_send_sclk_i`, `mosi_send_sclk0_i`, `miso_receive_sclk_i`, `miso_receive_sclk0_i`), so the shifting follows the SPI clock phase and polarity.

## Ports

| Port | Direction | Width | Description |
|------|-----------|-------|-------------|
| `pclk` | input | 1 | System/peripheral clock |
| `presetn` | input | 1 | Active-low asynchronous reset |
| `ss_i` | input | 1 | Slave select (active low). While high, shifting is frozen |
| `send_data_i` | input | 1 | Loads `data_mosi_i` into the internal shift register |
| `lsbfe_i` | input | 1 | LSB-first enable: 1 = LSB first, 0 = MSB first |
| `cpha_i` | input | 1 | Clock phase |
| `cpol_i` | input | 1 | Clock polarity |
| `miso_receive_sclk_i` | input | 1 | Sample strobe for MISO (CPOL = CPHA cases) |
| `miso_receive_sclk0_i` | input | 1 | Sample strobe for MISO (CPOL != CPHA cases) |
| `mosi_send_sclk_i` | input | 1 | Shift-out strobe for MOSI (CPOL = CPHA cases) |
| `mosi_send_sclk0_i` | input | 1 | Shift-out strobe for MOSI (CPOL != CPHA cases) |
| `data_mosi_i` | input | 8 | Parallel data to transmit |
| `miso_i` | input | 1 | Serial data from the slave |
| `receive_data_i` | input | 1 | Enables output of the received byte on `data_miso_o` |
| `mosi_o` | output reg | 1 | Serial data to the slave |
| `data_miso_o` | output reg | 8 | Received parallel data (0 when `receive_data_i` is low) |

## Internal Registers

| Register | Width | Purpose |
|----------|-------|---------|
| `shift_register` | 8 | Holds the byte to be transmitted |
| `temp_reg` | 8 | Collects the received bits |
| `count` | 3 | Transmit bit index, LSB-first (counts up from 0) |
| `count1` | 3 | Transmit bit index, MSB-first (counts down from 7) |
| `count2` | 3 | Receive bit index, LSB-first (counts up from 0) |
| `count3` | 3 | Receive bit index, MSB-first (counts down from 7) |

## Functional Description

### 1. Loading the transmit data
On reset `shift_register` is cleared. When `send_data_i` is high, `data_mosi_i` is copied into `shift_register`; otherwise it holds its value.

### 2. Parallel-to-serial conversion (`mosi_o`)
- If `ss_i` is high, `mosi_o` and the counters hold their values.
- If `ss_i` is low, one bit of `shift_register` is driven onto `mosi_o` each time the selected strobe pulses:
  - **CPOL != CPHA** (`cpha=0, cpol=1` or `cpha=1, cpol=0`): strobe is `mosi_send_sclk0_i`.
  - **CPOL = CPHA** (`cpha=0, cpol=0` or `cpha=1, cpol=1`): strobe is `mosi_send_sclk_i`.
- Bit order is set by `lsbfe_i`:
  - `lsbfe_i = 1`: bits 0 to 7 using `count`.
  - `lsbfe_i = 0`: bits 7 to 0 using `count1`.

### 3. Serial-to-parallel conversion (`temp_reg`)
- If `ss_i` is high, the receive registers and counters hold their values.
- If `ss_i` is low, `miso_i` is stored in `temp_reg` on each pulse of the selected strobe:
  - **CPOL != CPHA**: strobe is `miso_receive_sclk0_i`.
  - **CPOL = CPHA**: strobe is `miso_receive_sclk_i`.
- Bit order again follows `lsbfe_i`, using `count2` (up, LSB first) or `count3` (down, MSB first).

### 4. Received data output
`data_miso_o` is combinational: it equals `temp_reg` when `receive_data_i` is high, otherwise `8'h00`.

## Strobe Selection Summary

| CPOL | CPHA | MOSI strobe | MISO strobe |
|------|------|-------------|-------------|
| 0 | 0 | `mosi_send_sclk_i` | `miso_receive_sclk_i` |
| 0 | 1 | `mosi_send_sclk0_i` | `miso_receive_sclk0_i` |
| 1 | 0 | `mosi_send_sclk0_i` | `miso_receive_sclk0_i` |
| 1 | 1 | `mosi_send_sclk_i` | `miso_receive_sclk_i` |

## Notes on the Code

- The counters are 3 bits wide, so `count <= 3'd7` and `count1 >= 3'd0` are always true. The "else" branches that assign `mosi_o <= 3'd0` / `3'd7` (and the matching `temp_reg` branches) are therefore never reached, and the counters simply wrap around after 8 bits.
- The reset branch of the receive block writes `temp_reg[count2]` and `temp_reg[count3]` using counters that are themselves being reset, so `temp_reg` is not guaranteed to be fully cleared on reset. A plain `temp_reg <= 8'b0;` (commented out in the code) would clear it reliably.
- `mosi_o` and `temp_reg` bits are assigned 3-bit constants (`3'd0`, `3'd7`) where a 1-bit value is expected; these are truncated in the assignment.

## Source Code

```verilog
module shift_register(pclk,presetn,ss_i,send_data_i,lsbfe_i,cpha_i,cpol_i,miso_receive_sclk_i,miso_receive_sclk0_i,mosi_send_sclk_i,mosi_send_sclk0_i,data_mosi_i,miso_i,receive_data_i,mosi_o,data_miso_o);
input pclk,presetn,ss_i,send_data_i,lsbfe_i,cpha_i,cpol_i,miso_receive_sclk_i,miso_receive_sclk0_i,mosi_send_sclk_i,mosi_send_sclk0_i,miso_i,receive_data_i;
input [7:0] data_mosi_i;
output reg mosi_o;
output reg [7:0]data_miso_o;

reg [7:0]temp_reg;
reg [7:0]shift_register;
reg [2:0]count1,count2,count3,count;

//shift register logic


always@(posedge pclk or negedge presetn)
begin
        if(!presetn)
                shift_register<=8'b0;
        else if(send_data_i)
                shift_register<=data_mosi_i;
        else
                shift_register<=shift_register;
end

always@(*)
begin
        if(receive_data_i)
                data_miso_o=temp_reg;
        else
                data_miso_o=8'h0;
end


//parallel to serial conversion the data is already available in shift register we need to convert this parallel data to serial to comunnicate with peripherals

always@(posedge pclk or negedge presetn)
begin
        if(!presetn)
        begin
                mosi_o<=1'b0;
                count<=3'd0;
                count1<=3'd7;
        end
        else
                begin
                        if(ss_i)
                        begin
                                mosi_o<=mosi_o;
                                count<=count;
                                count1<=count1;
                       end
                        else
                        begin
                                if((cpha_i==1'b0 && cpol_i==1'b1) || (cpha_i==1'b1 && cpol_i==1'b0))
                                begin
                                        if(lsbfe_i)
                                        begin
                                                if(count<=3'd7)
                                                begin
                                                        if(mosi_send_sclk0_i)
                                                        begin
                                                                mosi_o<=shift_register[count];
                                                                count<=count+1;
                                                        end
                                                        else
                                                                mosi_o<=mosi_o;
                                                end
                                                else
                                                        mosi_o<=3'd0;
                                        end

                                        else
                                                begin
                                                        if(count1>=3'd0)
                                                        begin
                                                                if(mosi_send_sclk0_i)
                                                                begin
                                                                        mosi_o<=shift_register[count1];
                                                                        count1<=count1-1;
                                                                end
                                                                else
                                                                        mosi_o<=mosi_o;

                                                        end
                                                        else
                                                                mosi_o<=3'd7;
                                                end
                                end

                                else
                                begin
                                        if(lsbfe_i)
                                        begin
                                                if(count<=3'd7)
                                                begin
                                                        if(mosi_send_sclk_i)
                                                        begin
                                                                mosi_o<=shift_register[count];
                                                                count<=count+1;
                                                        end
                                                        else
                                                                mosi_o<=mosi_o;
                                                end
                                                else
                                                        mosi_o<=3'd0;
                                        end
                                                else
                                                begin
                                                        if(count1>=3'd0)
                                                        begin
                                                                if(mosi_send_sclk_i)
                                                                begin
                                                                        mosi_o<=shift_register[count1];
                                                                        count1<=count1-1;
                                                                end
                                                                else
                                                                mosi_o<=mosi_o;
                                                        end
                                                         else
                                                                 mosi_o<=3'd7;
                                                end
                              end
                end
        end
end



//serial to parallel conversion

always@(posedge pclk or negedge presetn)
        begin
                if(!presetn)
                        begin
                                temp_reg[count2]<=8'b0;
                                temp_reg[count3]<=8'b0;
                                count2<=3'd0;
                                count3<=3'd7;
                                //temp_reg<=8'b0;
                        end
                        else
                                begin
                                        if(ss_i)
                                                begin
                                                        temp_reg[count2]<=temp_reg[count2];
                                                        temp_reg[count3]<=temp_reg[count3];
                                                        count2<=count2;
                                                        count3<=count3;
                                                end
                                                else
                                                        begin
                                                                if((cpha_i==0 && cpol_i==1) || (cpha_i==1 && cpol_i==0))
                                                                begin
                                                                        if(lsbfe_i)
                                                                                begin
                                                                                        if(count2<=3'd7)
                                                                                                begin
                                                                                                        if(miso_receive_sclk0_i)
                                                                                                        begin
                                                                                                                temp_reg[count2]<=miso_i;
                                                                                                                count2<=count2+1;
                                                                                                        end
                                                                                                        else
                                                                                                                temp_reg[count2]<=temp_reg[count2];
                                                                                                end
                                                                                        else
                                                                                                temp_reg[count2]<=3'd0;
                                                                                end
                                                                        else
                                                                        begin
                                                                                if(count3>=3'd0)
                                                                                begin
                                                                                        if(miso_receive_sclk0_i)
                                                                                        begin
                                                                                                temp_reg[count3]<=miso_i;
                                                                                                count3<=count3-1;
                                                                                        end
                                                                                        else
                                                                                                temp_reg[count3]<=temp_reg[count3];
                                                                                end
                                                                                else
                                                                                        temp_reg[count3]<=3'd7;
                                                                        end
                                                                end

                                                                else
                                                                begin
                                                                                if(lsbfe_i)
                                                                                begin
                                                                                        if(count2<=3'd7)
                                                                                                begin
                                                                                                        if(miso_receive_sclk_i)
                                                                                                        begin
                                                                                                                temp_reg[count2]<=miso_i;
                                                                                                                count2<=count2+1;
                                                                                                        end
                                                                                                        else
                                                                                                                temp_reg[count2]<=temp_reg[count2];
                                                                                                end
                                                                                        else
                                                                                                temp_reg[count2]<=3'd0;
                                                                                end
                                                                        else
                                                                        begin
                                                                                if(count3>=3'd0)
                                                                                begin
                                                                                        if(miso_receive_sclk_i)
                                                                                        begin
                                                                                                temp_reg[count3]<=miso_i;
                                                                                                count3<=count3-1;
                                                                                        end
                                                                                        else
                                                                                                temp_reg[count3]<=temp_reg[count3];
                                                                                end
                                                                                else
                                                                                        temp_reg[count3]<=3'd7;
                                                                        end
                                                                end
                                end
                        end
         end


endmodule
```
