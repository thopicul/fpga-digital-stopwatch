
# FPGA-Based Digital Stopwatch

## Overview

A digital stopwatch designed in Verilog and implemented on an Artix-7 FPGA using Vivado.

## Features

- Start, stop, reset, and lap-time capture
- Six-digit seven-segment display
- Push-button synchronization and debouncing
- Finite state machine control
- Self-checking Verilog testbench

## Technical Specifications

| Parameter | Specification |
|---|---|
| FPGA | Artix-7 XC7A100T |
| Clock Frequency | 100 MHz |
| Timing Resolution | 10 ms |
| FSM States | 2 |
| BCD Counter | 24-bit |
| Display Digits | 6 |
| Verification Checks | 5 |
| Maximum Displayed Time | 99:59.99 |

## System Architecture

Push Buttons → Synchronization and Debouncing → FSM and BCD Counter → Seven-Segment Display

## Technologies

- Verilog
- AMD Xilinx Vivado
- Artix-7 FPGA
- RTL Design
- Functional Verification

## Results

The design was successfully synthesized in Vivado and deployed on a physical FPGA board. All four stopwatch control functions operated successfully.

## Demonstration

[Watch the demonstration video] [here](https://github.com/thopicul/fpga-digital-stopwatch/blob/8fbd7b24016626088b45573d19519d4e19eef529/video/stopwatch.md)

## Project Context

Developed as a team project for Digital Logic Design at NYU Tandon School of Engineering in December 2026.

Source code is maintained in a private repository due to academic coursework and team collaboration considerations.
