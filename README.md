# SRAM-Topology

## Overview
This project presents the design, simulation, and comparative analysis of 6T, 7T, 8T, and 9T SRAM cell topologies using 180nm CMOS technology in Cadence Virtuoso. The objective is to evaluate Read, Write, and Hold operations while comparing stability, Static Noise Margin (SNM), power consumption, and overall performance.

## Project Objectives
- Study the architecture of 6T, 7T, 8T, and 9T SRAM cells.
- Simulate SRAM cells using Cadence Virtuoso.
- Analyze Read, Write, and Hold operations.
- Generate Butterfly Curves for SNM analysis.
- Compare SRAM topologies based on stability and performance.

## Tools Used
- Cadence Virtuoso
- Spectre Simulator
- CMOS 180nm Technology

## SRAM Topologies Studied
| Topology | Key Feature |
|-----------|------------|
| 6T SRAM | Conventional SRAM cell |
| 7T SRAM | Improved write ability and reduced leakage |
| 8T SRAM | Separate read path for enhanced read stability |
| 9T SRAM | Isolated read operation with higher SNM |

## Simulation Results
### 6T SRAM
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

### 7T SRAM
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

### 8T SRAM
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

### 9T SRAM
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

## Key Findings
- Read stability improves as additional transistors are introduced.
- 8T and 9T SRAM cells exhibit better Read Static Noise Margin (RSNM).
- Separate read paths reduce read disturb effects.
- Higher transistor-count SRAM cells offer improved reliability at the cost of increased area.

## Repository Structure

SRAM-Topology/
├── 6T_SRAM/
├── 7T_SRAM/
├── 8T_SRAM/
├── 9T_SRAM/
├── Simulation_Results/
├── Butterfly_Curves/
├── Images/
├── Report/
└── README.md

## Future Work
- Extend comparison to 10T and 11T SRAM cells.
- Analyze power-delay product.
- Study process variation effects.
- Implement layouts and post-layout simulations.
