# Hi, I'm Anish Sai Jaina 👋

Student at **NIT Warangal**, interested in **digital design**, **RTL development** and **FPGAs**.
I like building hardware from the ground up, then proving it works with self-checking testbenches.

## 🛠️ Skills
- **Hardware:** Verilog HDL, RTL design, simulation and verification, memory BIST / design for testability
- **FPGA tools:** Xilinx Vivado (synthesis, implementation, behavioral simulation), Nexys 4 DDR (Artix-7)
- **Programming:** Python, C / C++
- **Embedded:** ESP32 (Arduino), UART / I2C sensors, Bluetooth LE, MIT App Inventor
- **Workflow:** Git, GitHub Actions CI, Icarus Verilog

## 📌 Featured projects
### [Memory BIST with March mSR+ on the Nexys 4 DDR](https://github.com/asj108/Nexys4-Memory-BIST-mSr-Plus)
A Verilog RTL-BIST IP core that tests a 256 × 32 SRAM with 9 March algorithms, including March mSR+ (IEEE TVLSI 2025).
A fault-injectable SRAM model covers 10 fault types; March mSR+ detects all of them, including the dynamic coupling faults CFdrd and CFwd that classic algorithms miss.
Runs on the Nexys 4 DDR, with switches to choose the algorithm and fault, and results on the LEDs and 7-segment display.

[![Simulation](https://github.com/asj108/Nexys4-Memory-BIST-mSr-Plus/actions/workflows/simulate.yml/badge.svg)](https://github.com/asj108/Nexys4-Memory-BIST-mSr-Plus/actions/workflows/simulate.yml)

### [I2C Master-Slave Protocol](https://github.com/asj108/I2C-Protocol)
A synthesizable I2C master and slave in Verilog, supporting 7-bit and 10-bit addressing, clock stretching, repeated-START and multi-byte burst transfers.
A self-checking testbench covers 8 protocol scenarios, including NACK recovery, and runs automatically on every change with GitHub Actions.

[![Simulation](https://github.com/asj108/I2C-Protocol/actions/workflows/simulate.yml/badge.svg)](https://github.com/asj108/I2C-Protocol/actions/workflows/simulate.yml)

### [Fast Adders in Verilog](https://github.com/asj108/Fast-Adders-Verilog)
Ripple-carry, carry-select and Kogge-Stone 16-bit adders, compared side by side and verified against `a + b + cin` (all 4-bit inputs, plus 20,000 random 16-bit ones).

[![Tests](https://github.com/asj108/Fast-Adders-Verilog/actions/workflows/test.yml/badge.svg)](https://github.com/asj108/Fast-Adders-Verilog/actions/workflows/test.yml)

### [RoadEye: LiDAR Pothole Detector](https://github.com/asj108/RoadEye-Pothole-Detector)
An ESP32-S3 device for two-wheelers: a TF Mini Plus LiDAR spots sudden dips in the road, an accelerometer filters out false alarms from the bike's own bouncing, and a buzzer warns the rider.
Each pothole is sent over Bluetooth LE to an MIT App Inventor app, which saves its GPS location for viewing in Google Maps. (Team project; I built the firmware, the app and the wiring.)

[![Compile](https://github.com/asj108/RoadEye-Pothole-Detector/actions/workflows/compile.yml/badge.svg)](https://github.com/asj108/RoadEye-Pothole-Detector/actions/workflows/compile.yml)

## 📚 Fundamentals
**[Verilog Digital Design Basics](https://github.com/asj108/verilog-digital-design-basics):** gates, multiplexers, adders, subtractors, decoders, encoder, comparator, parity, flip-flops, a universal shift register and a serial adder, in gate-level, dataflow and behavioral styles. Every design is checked exhaustively on each push.

## 🌱 Currently
- Learning the open-source RTL-to-GDS flow (LibreLane)
- Exploring more on-chip communication protocols and FPGA designs
- Getting better at verification and clean, well-documented RTL
