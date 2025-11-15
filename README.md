# Smart Parking Controller

# Abstract

This project implements a Smart Parking System using Verilog HDL. 
It manages two categories of parking slots—General Parking and Reserved Parking—by detecting vehicle entry/exit, controlling gates, and updating real-time parking availability on 7-segment displays. 
A complete simulation testbench verifies system correctness.

# Introduction
Smart parking systems are crucial for modern automated infrastructure. Traditional manual parking lacks automation, real-time availability tracking, and intelligent control.
This project designs a digital Smart Parking Controller using Verilog HDL that:
* Tracks vehicles in general and reserved slots
* Automatically increments/decrements slot counts
* Controls gate signals
* Displays available slots on 7-segment displays
* Provides fully simulated verification

# Objectives
* Implement a parking slot counter system in Verilog
* Provide automatic gate control
* Display real-time slot availability
* Write a testbench to simulate various parking events
* Verify outputs using waveform simulation

# Block Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/bc4d713b-89e6-4640-bd8f-3a27742a8573" />

# System Description
## Inputs
* entry_general – Car arriving at general parking.
* exit_general – Car leaving general parking.
* entry_reserved – Car arriving at reserved parking.
* exit_reserved – Car leaving reserved parking.
* clk – System clock.
* reset – Clears the counts to zero.

## Outputs
* gate_open_general – Controls gate for general parking.
* gate_open_reserved – Controls gate for reserved parking.
* seg_general – 7-segment output for general slot count.
* seg_reserved – 7-segment output for reserved slot count.

# Verilog Implementation
## Smart Parking Module
```verilog
module smart_parking(
    input clk,
    input reset,
    input entry_general,
    input exit_general,
    input entry_reserved,
    input exit_reserved,
    output reg gate_open_general,
    output reg gate_open_reserved,
    output reg [6:0] seg_general,
    output reg [6:0] seg_reserved
);

parameter TOTAL_GENERAL = 8;
parameter TOTAL_RESERVED = 4;

reg [3:0] general_count;
reg [3:0] reserved_count;

always @(*) begin
    if (entry_general && (general_count < TOTAL_GENERAL))
        gate_open_general = 1;
    else if(exit_general && (general_count > 0))
        gate_open_general = 1;
    else
        gate_open_general = 0;

    if (entry_reserved && (reserved_count < TOTAL_RESERVED))
        gate_open_reserved = 1;
    else if(exit_reserved && (reserved_count > 0))
        gate_open_reserved = 1;
    else
        gate_open_reserved = 0;
end

always @(posedge clk or posedge reset) begin
    if (reset) begin
        general_count <= 0;
        reserved_count <= 0;
    end
    else begin
        if (entry_general && (general_count < TOTAL_GENERAL))
            general_count <= general_count + 1;
        else if (exit_general && (general_count > 0))
            general_count <= general_count - 1;

        if (entry_reserved && (reserved_count < TOTAL_RESERVED))
            reserved_count <= reserved_count + 1;
        else if (exit_reserved && (reserved_count > 0))
            reserved_count <= reserved_count - 1;
    end
end

always @(*) begin
    case(general_count)
        0: seg_general = 7'b1000000;
        1: seg_general = 7'b1111001;
        2: seg_general = 7'b0100100;
        3: seg_general = 7'b0110000;
        4: seg_general = 7'b0011001;
        5: seg_general = 7'b0010010;
        6: seg_general = 7'b0000010;
        7: seg_general = 7'b1111000;
        8: seg_general = 7'b0000000;
        9: seg_general = 7'b0010000;
        default: seg_general = 7'b1111111;
    endcase
end

always @(*) begin
    case(reserved_count)
        0: seg_reserved = 7'b1000000;
        1: seg_reserved = 7'b1111001;
        2: seg_reserved = 7'b0100100;
        3: seg_reserved = 7'b0110000;
        4: seg_reserved = 7'b0011001;
        5: seg_reserved = 7'b0010010;
        6: seg_reserved = 7'b0000010;
        7: seg_reserved = 7'b1111000;
        8: seg_reserved = 7'b0000000;
        9: seg_reserved = 7'b0010000;
        default: seg_reserved = 7'b1111111;
    endcase
end

endmodule
```
## Testbench
```verilog
`timescale 1ns/1ps
module tb_smart_parking;
reg clk;
reg reset;
reg entry_general;
reg exit_general;
reg entry_reserved;
reg exit_reserved;
wire gate_open_general;
wire gate_open_reserved;
wire [6:0] seg_general;
wire [6:0] seg_reserved;
smart_parking uut(
    .clk(clk),
    .reset(reset),
    .entry_general(entry_general),
    .exit_general(exit_general),
    .entry_reserved(entry_reserved),
    .exit_reserved(exit_reserved),
    .gate_open_general(gate_open_general),
    .gate_open_reserved(gate_open_reserved),
    .seg_general(seg_general),
    .seg_reserved(seg_reserved)
);
initial begin
    clk = 0;
    forever #5 clk = ~clk;
end
initial begin
    reset = 1;
    entry_general = 0;
    exit_general = 0;
    entry_reserved = 0;
    exit_reserved = 0;
    #20 reset = 0;
    #20 entry_general = 1; #10 entry_general = 0;
    #20 entry_general = 1; #10 entry_general = 0;
    #20 exit_general = 1;  #10 exit_general = 0;
    #20 entry_reserved = 1; #10 entry_reserved = 0;
    #20 entry_reserved = 1; #10 entry_reserved = 0;
    #20 exit_reserved = 1;  #10 exit_reserved = 0;
    #40 $finish;
end
endmodule
```
# Output Waveform


<img width="1919" height="1078" alt="Screenshot 2025-11-15 223127" src="https://github.com/user-attachments/assets/259ed40f-eae0-45bc-b7e3-f42e28ef17ea" />

# Conclusion

A Smart Parking System was successfully implemented using Verilog HDL. 
The system includes separate tracking of general and reserved parking zones, gate automation, and real-time count display using 7-segment outputs. 
Simulation results confirm correct functionality in counting, gate triggering, and display decoding. 
The design is modular, scalable, and suitable for FPGA implementation.












