# vlsi-rtl-design-verification-portfolio
# VLSI RTL Design & Verification Portfolio

A portfolio documenting my learning journey and hands-on projects in Digital RTL Design and Functional Verification using Verilog and SystemVerilog.

## About

I am building practical experience in designing synthesizable RTL, developing self-checking verification environments, and validating hardware behavior through simulation.

**Primary tools:** Verilog · SystemVerilog · EDA Playground · Icarus Verilog · Verilator · GTKWave

## Portfolio Projects

| Project | Description | Tools | Status |
|---|---|---|---|
| ALU | Arithmetic and logic unit supporting basic operations | Verilog, Icarus Verilog | Completed |
| FIFO | Parameterized synchronous/asynchronous FIFO | SystemVerilog | In progress |
| UART | Transmitter and receiver module | Verilog | Planned |

## Skills

- Combinational and sequential RTL design
- FSM and datapath implementation
- Verilog/SystemVerilog coding
- Testbench development
- Assertions and coverage
- Timing and simulation debugging
- RTL synthesis fundamentals

## Verification Approach

Each project aims to include:

- RTL implementation
- Self-checking SystemVerilog testbench
- Directed and randomized testcases
- Assertions for protocol or behavioral checks
- Functional coverage
- Simulation logs and waveforms
- Documented assumptions and limitations

## Repository Structure

```text
.
├── rtl/
├── verification/
│   ├── testbench/
│   └── assertions/
├── scripts/
├── docs/
└── README.md
```

## Running a Simulation

```bash
# Update commands based on the project and simulator
iverilog -g2012 -o sim.out rtl/*.v verification/testbench/*.sv
vvp sim.out
```

## What I'm Learning Next

- UVM fundamentals
- Assertion-Based Verification
- Coverage-driven verification
- APB/AHB protocols
- Synthesis and linting
- Clock-domain crossing concepts
- FPGA prototyping

## Author

**Tarun**

GitHub: [TARUN123-tech](https://github.com/TARUN123-tech)
