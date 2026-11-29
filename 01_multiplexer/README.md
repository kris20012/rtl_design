# 2:1 Multiplexer

## 1. Overview
A 2:1 multiplexer is a combinational logic circuit that selects one of two inputs based on a select signal.

- sel = 0: y = a
- sel = 1: y = b

## 2. Design Specification

| Signal | Direction | Bit Width | Description |
|--------|-----------|-------|-------------|
| a      | Input     | 1     | Input 0 |
| b      | Input     | 1     | Input 1 |
| sel    | Input     | 1     | Select signal |
| y      | Output    | 1     | Output |

## 3. Simulation Waveform

![MUX Simulation](waveform/waveform.png)