# JTAG TAP Controller — IEEE 1149.1

**RTL Design and Functional Verification Using Verilog HDL**

## 1. Project Overview

This project focuses on the RTL design and implementation of a **JTAG (Joint Test Action Group) Test Access Port (TAP) Controller** using Verilog HDL, based on the IEEE 1149.1 Boundary-Scan Architecture.

JTAG provides a standardized serial interface for testing and debugging integrated circuits. It enables access to internal test structures and facilitates board-level interconnect testing without requiring direct physical access to individual circuit nodes.

The TAP Controller serves as the control unit of the JTAG interface. It interprets the TMS input, manages transitions through a 16-state Finite State Machine (FSM), and controls instruction and data register operations.

The objective is to develop a modular, synthesizable RTL implementation supporting fundamental JTAG instructions, serial data operations, and boundary-scan functionality.

## 2. Project Objectives

- Implement the complete 16-state JTAG TAP Controller FSM.
- Understand and implement IEEE 1149.1 state transition behavior.
- Design a 4-bit Instruction Register (IR).
- Implement Bypass and IDCODE registers.
- Develop instruction decoding and data register selection logic.
- Implement basic Boundary Scan Register functionality.
- Implement serial data transfer through TDI and TDO.
- Verify TAP state transitions and register operations using simulation.
- Evaluate RTL synthesizability.

## 3. JTAG Interface

The JTAG interface consists of four primary signals and one optional reset signal.

| Signal | Description |
|---|---|
| TCK | Test Clock – Synchronizes TAP state transitions and scan operations. |
| TMS | Test Mode Select – Controls TAP FSM transitions. |
| TDI | Test Data Input – Serial input to instruction and data registers. |
| TDO | Test Data Output – Serial output from the selected scan register. |
| TRST | Optional active-low asynchronous reset for the TAP Controller. |

**Key operational principle:** TMS is sampled on the rising edge of TCK to determine the next TAP state.

## 4. TAP Controller — 16-State FSM

The TAP Controller consists of 16 states divided into two major scan paths.

### 4.1 State Organization

**Common states:**
1. Test-Logic-Reset
2. Run-Test/Idle

**Data Register (DR) path:**
3. Select-DR-Scan
4. Capture-DR
5. Shift-DR
6. Exit1-DR
7. Pause-DR
8. Exit2-DR
9. Update-DR

**Instruction Register (IR) path:**
10. Select-IR-Scan
11. Capture-IR
12. Shift-IR
13. Exit1-IR
14. Pause-IR
15. Exit2-IR
16. Update-IR

### 4.2 TAP State Transition Diagram

The FSM transitions are controlled by TMS.

```text
                  TMS=0
       ┌─────────────────────────┐
       │                         ▼
 TEST-LOGIC-RESET ─────────► RUN-TEST/IDLE
       ▲                         │
       │                         │ TMS=1
       │                         ▼
       │                    SELECT-DR-SCAN
       │                     /          \
       │                 TMS=0          TMS=1
       │                   ▼              ▼
       │               CAPTURE-DR    SELECT-IR-SCAN
       │                   │              │
       │               SHIFT-DR      CAPTURE-IR
       │                   │              │
       │               EXIT1-DR      SHIFT-IR
       │                   │              │
       │               PAUSE-DR      EXIT1-IR
       │                   │              │
       │               EXIT2-DR      PAUSE-IR
       │                   │              │
       │               UPDATE-DR     EXIT2-IR
       │                   │              │
       │                   └──► IDLE ◄─────┘
       │
       └── TMS=1 for 5 consecutive TCK cycles
```

*The diagram is a simplified representation. The complete implementation follows the TMS-dependent transition table for all 16 states.*

### 4.3 Important TAP FSM Behavior

- TMS determines the next state at every rising edge of TCK.
- Five consecutive TMS = 1 cycles force the TAP Controller into Test-Logic-Reset, regardless of its initial state.
- Capture states load data into the selected scan register.
- Shift states perform serial data transfer.
- Update states commit shifted data into the corresponding active register.
- Pause states allow scan operations to be temporarily suspended.

## 5. Registers and Instructions

The design incorporates the following registers:

| Register | Width | Function |
|---|---:|---|
| Instruction Register (IR) | 4-bit | Stores the currently selected JTAG instruction. |
| Bypass Register | 1-bit | Provides a one-bit serial bypass path. |
| IDCODE Register | 32-bit | Stores device identification information. |
| Boundary Scan Register (BSR) | Configurable | Provides access to boundary-scan cells associated with device I/O pins. |

### 5.1 Supported Instructions

| Instruction | Function |
|---|---|
| BYPASS | Selects the one-bit bypass register. |
| IDCODE | Selects the 32-bit device identification register. |
| EXTEST | Enables external boundary-scan testing. |
| SAMPLE/PRELOAD | Samples pin values or preloads boundary-scan data. |

The instruction decoder determines which data register is connected to the serial scan path.

*The instruction opcodes, capture values, and IDCODE fields are defined according to the selected implementation. IDCODE is optional under IEEE 1149.1, while the applicable mandatory instructions must be supported.*

## 6. RTL Architecture

The design follows a modular architecture with separate functional blocks for TAP control, instruction handling, data registers, and serial output selection.

### 6.1 Block Diagram

```text
                 JTAG INPUTS
               TCK, TMS, TDI
                     |
                     ▼
             ┌───────────────┐
             │ TAP Controller│
             │      FSM      │
             └───────┬───────┘
                     |
             TAP Control Signals
                     |
                     ▼
             ┌───────────────┐
             │ Instruction   │
             │ Register (IR) │
             └───────┬───────┘
                     |
                     ▼
             ┌───────────────┐
             │  Instruction  │
             │    Decoder    │
             └───────┬───────┘
                     |
              DR Selection Logic
                     |
          ┌──────────┼──────────┐
          ▼          ▼          ▼
       BYPASS      IDCODE      BSR
       Register   Register   Register
          │          │          │
          └──────────┼──────────┘
                     |
                     ▼
             ┌───────────────┐
             │ TDO Selection │
             │     Logic     │
             └───────┬───────┘
                     |
                     ▼
                    TDO
```

### 6.2 Functional Modules

| Module | Responsibility |
|---|---|
| `tap_controller.v` | Implements the 16-state TAP FSM. |
| `instruction_register.v` | Implements IR capture, shifting and updating. |
| `instruction_decoder.v` | Decodes the active instruction. |
| `bypass_register.v` | Implements the one-bit bypass data path. |
| `idcode_register.v` | Implements the 32-bit identification register. |
| `boundary_scan_register.v` | Implements basic boundary-scan functionality. |
| `tdo_control.v` | Selects the appropriate serial output. |

The module hierarchy is designed to support independent development, verification, and integration of individual functional blocks.

## 7. Verification Strategy

The design is verified using simulation-based functional testing with directed testbenches.

### 7.1 Test Scenarios

| Test | Expected Result |
|---|---|
| TAP Reset | FSM enters Test-Logic-Reset. |
| FSM Transitions | All 16 states transition correctly. |
| TMS Reset Sequence | Five consecutive TMS-high cycles reach Test-Logic-Reset. |
| IR Capture | Instruction capture value is loaded. |
| IR Shift | Instruction bits shift serially through TDI. |
| IR Update | Active instruction is updated. |
| BYPASS Operation | Serial data passes through the one-bit register. |
| IDCODE Operation | Device identification data is shifted out. |
| EXTEST Operation | Boundary-scan data is applied to the relevant outputs. |
| SAMPLE/PRELOAD | Pin values are sampled or boundary data is preloaded. |
| TDO Selection | Correct serial output is selected. |

### 7.2 Simulation Workflow

The RTL and testbench can be simulated using Icarus Verilog.

```bash
# Compile RTL and testbench
iverilog -g2012 -o jtag_sim rtl/*.v tb/*.v

# Execute simulation
vvp jtag_sim

# Open generated waveform
gtkwave dump.vcd
```

The testbench uses `$dumpfile` and `$dumpvars` to generate waveform data for inspection in GTKWave.

### 7.3 Verification Objectives

- Validate all 16 TAP state transitions.
- Verify correct IR and DR control signal generation.
- Check serial shifting and register update operations.
- Verify instruction decoding and DR selection.
- Validate TDO output behavior.
- Check reset behavior from different TAP states.
- Confirm synthesizability of the RTL.

## 8. Repository Structure

```text
JTAG-TAP-Controller/
│
├── rtl/
│   ├── tap_controller.v
│   ├── instruction_register.v
│   ├── instruction_decoder.v
│   ├── bypass_register.v
│   ├── idcode_register.v
│   ├── boundary_scan_register.v
│   └── tdo_control.v
│
├── tb/
│   └── tb_tap_controller.v
│
├── sim/
│   └── waveforms/
│
├── docs/
│   ├── architecture.md
│   └── tap_state_diagram.png
│
├── README.md
└── LICENSE
```

*The repository structure represents the intended RTL organization and may evolve with the implementation.*

## 9. Design for Testability (DFT) Concepts

This project explores fundamental DFT concepts and their relationship with JTAG architecture.

| Concept | Description |
|---|---|
| Stuck-at Fault Model | Models faults where a signal is permanently stuck at logic 0 or logic 1. |
| ATPG | Automatic Test Pattern Generation for detecting modeled faults. |
| Scan Chain Insertion | Converts sequential elements into controllable and observable scan structures. |
| Boundary Scan | Enables testing of interconnections and access to I/O boundary cells. |
| Test Access Port | Provides the external serial interface for controlling test operations. |
| Instruction Decoding | Determines which test operation and data register are selected. |

## 10. Future Scope

Potential extensions to the design include:

- Integration of a complete boundary-scan chain.
- Support for additional data registers.
- Scan-chain access through JTAG.
- Integration with a larger DFT architecture.
- Development of an automated verification environment.
- Exploration of mixed-signal test access architectures.
- Further investigation of JTAG-based chip debugging and test infrastructure.

## 11. References

1. IEEE 1149.1 — Standard Test Access Port and Boundary-Scan Architecture.
2. IEEE 1149.1 TAP Controller State Machine.
3. Verilog HDL Language Reference.
4. Icarus Verilog Documentation.
5. GTKWave Documentation.

---

**Project:** JTAG TAP Controller  
**Standard:** IEEE 1149.1  
**Language:** Verilog HDL  
**Domain:** Digital VLSI Design | Design for Testability (DFT)  
**Tools:** Icarus Verilog | GTKWave