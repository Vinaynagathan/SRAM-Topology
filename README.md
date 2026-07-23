## Project Objectives
- Study the architecture of 6T, 7T, 8T, and 9T SRAM cells.
- Design transistor-level schematics in Cadence Virtuoso.
- Create physical layouts for each SRAM topology.
- Perform DRC and LVS verification.
- Simulate Read, Write, and Hold operations.
- Generate Butterfly Curves for SNM analysis.
- Compare SRAM topologies based on stability, power, area, and performance.
- Calculate and compare layout area for each SRAM cell.

- ## Tools Used
- Cadence Virtuoso (Schematic & Layout)
- Spectre Simulator
- Assura / Pegasus (DRC & LVS Verification)
- CMOS 180nm Technology

- ## Simulation Results

### 6T SRAM
- Schematic Design
- Layout Design
- DRC & LVS Verification
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

### 7T SRAM
- Schematic Design
- Layout Design
- DRC & LVS Verification
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

### 8T SRAM
- Schematic Design
- Layout Design
- DRC & LVS Verification
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

### 9T SRAM
- Schematic Design
- Layout Design
- DRC & LVS Verification
- Read Operation
- Write Operation
- Hold Operation
- SNM Analysis

- ## Key Findings
- Read stability improves as additional transistors are introduced.
- 8T and 9T SRAM cells exhibit better Read Static Noise Margin (RSNM).
- Separate read paths reduce read disturb effects.
- Higher transistor-count SRAM cells provide improved reliability at the cost of increased silicon area.
- Layout area increases with transistor count due to additional routing and devices.
- All layouts were verified using DRC and LVS to ensure manufacturability and schematic-layout consistency.


SRAM-Topology/
├── 6T_SRAM/
│   ├── Schematic/
│   ├── Layout/
│   ├── DRC_LVS/
│   └── Simulation/
├── 7T_SRAM/
│   ├── Schematic/
│   ├── Layout/
│   ├── DRC_LVS/
│   └── Simulation/
├── 8T_SRAM/
│   ├── Schematic/
│   ├── Layout/
│   ├── DRC_LVS/
│   └── Simulation/
├── 9T_SRAM/
│   ├── Schematic/
│   ├── Layout/
│   ├── DRC_LVS/
│   └── Simulation/
├── Butterfly_Curves/
├── Layout_Area_Comparison/
├── Images/
├── Report/
└── README.md


## Future Work
- Extend comparison to 10T and 11T SRAM cells.
- Perform post-layout parasitic extraction (PEX) simulations.
- Analyze power-delay product.
- Study process, voltage, and temperature (PVT) variations.
- Evaluate SRAM performance in advanced technology nodes (90nm, 65nm, and below).
