\# IEEE 1149.1 JTAG TAP Controller in Verilog



!\[Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

!\[HDL](https://img.shields.io/badge/HDL-Verilog-blue)

!\[Standard](https://img.shields.io/badge/Standard-IEEE%201149.1-lightgrey)



A Verilog implementation of an \*\*IEEE 1149.1 JTAG Test Access Port (TAP) Controller\*\*. This project models the serial test interface used in ASICs and SoCs for boundary-scan testing, silicon debug, and Design-for-Test (DFT) infrastructure.



\---



\## Core Architecture



\### TAP Interface Pins

\* \*\*`TCK`\*\* — Test Clock (drives synchronous state transitions)

\* \*\*`TMS`\*\* — Test Mode Select (controls FSM transitions on `posedge TCK`)

\* \*\*`TDI`\*\* — Test Data In (serial input data)

\* \*\*`TDO`\*\* — Test Data Out (serial output data)

\* \*\*`TRST`\*\* — Optional asynchronous active-low reset



\### 16-State TAP Controller FSM

The controller implements the standard IEEE 1149.1 16-state machine covering both the \*\*Data Register (DR)\*\* and \*\*Instruction Register (IR)\*\* scan paths (`Select` $\\rightarrow$ `Capture` $\\rightarrow$ `Shift` $\\rightarrow$ `Exit1` $\\rightarrow$ `Pause` $\\rightarrow$ `Exit2` $\\rightarrow$ `Update`), including the 5-cycle `TMS = 1` synchronous reset rule back to `Test-Logic-Reset`.



\### Registers \& Instructions

| Register | Width | Purpose |

| :--- | :---: | :--- |

| \*\*Instruction Register (IR)\*\* | 4-bit | Captures and decodes the active JTAG instruction |

| \*\*Bypass Register\*\* | 1-bit | Single-cycle serial path (`TDI` $\\rightarrow$ `TDO`) |

| \*\*IDCODE Register\*\* | 32-bit | Hardcoded device identification register |

| \*\*Boundary Scan Register\*\* | Chain | Serial scan chain for pin-level I/O testing |



\*\*Target Instruction Set:\*\* `BYPASS` · `IDCODE` · `EXTEST` · `SAMPLE/PRELOAD`



\---



\## Development Roadmap



\- \[ ] \*\*Phase 1 — Study \& Architecture:\*\* IEEE 1149.1 state transition mapping and module partitioning

\- \[ ] \*\*Phase 2 — TAP FSM:\*\* 16-state Verilog FSM with `capture`, `shift`, and `update` control signals

\- \[ ] \*\*Phase 3 — Registers \& Decode:\*\* Bypass, IDCODE, IR decoder, and basic boundary-scan cell

\- \[ ] \*\*Phase 4 — Integration \& Verification:\*\* Top-level integration, self-checking testbench, and waveform captures

