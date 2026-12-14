# Intel 8085: Gate-Level Microprocessor from Scratch ⚙️🔌

![Simulator](https://img.shields.io/badge/Digital-H._Neemann-02569B?style=for-the-badge&logo=openjdk&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-8--Bit_CISC-FF6F00?style=for-the-badge)
![Verification](https://img.shields.io/badge/Core_Modules-8%2F9_Passing-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active_Development-success?style=for-the-badge)

**Intel 8085 (Digital)** is a modular, gate-level implementation of the classic Intel 8085 8-bit microprocessor built from scratch in [Digital by H. Neemann](https://github.com/hneemann/Digital). Every subsystem is engineered from discrete logic gates, audited at the netlist level, and paired with automated `Testcase` verification suites on the path toward running a custom assembler and minimal OS execution environment.

> *Understanding hardware means building the silicon up from individual logic gates, not treating the CPU as a black box.*

---

## 📊 Current Project Status

**Active Milestone:** Core datapath, register architecture, 8-bit ALU, flag restore paths, clock/halt logic, and internal bus decoding are complete and passing automated verification. Currently debugging the multiplexed memory subsystem (`mem_sys.dig`) before moving into the control unit and full CPU integration.

| Module | File | Function | Test Status |
| :--- | :--- | :--- | :---: |
| **8-bit Register** | `reg8.dig` | Fundamental 8-bit load and tri-state output-enable register cell | ✅ Passing |
| **Register File** | `reg_file.dig` | `B, C, D, E, H, L, W, Z` registers with 16-bit pair selection (`BC`, `DE`, `HL`, `WZ`) | ✅ Passing |
| **Program Counter** | `pc16.dig` | 16-bit PC with increment and jump/branch load paths | ✅ Passing |
| **Stack Pointer** | `sp16.dig` | 16-bit SP with increment and decrement support for stack ops | ✅ Passing |
| **8-bit ALU** | `alu8.dig` | Arithmetic, bitwise logic, rotates, and `S, Z, AC, P, CY` flag logic | ✅ Passing |
| **Flags Register** | `flags.dig` | Flag latching with `BUS_IN` restore path for `PUSH/POP PSW` in ISRs | ✅ Passing |
| **Clock & Halt Logic** | `clock.dig` | Master clock distribution with `HLT` gating and D-FF/MUX sync | ✅ Passing |
| **Bus Decoder** | `bus_dec.dig` | Internal bus routing and register/subsystem control decoding | ✅ Passing |
| **Memory Subsystem** | `mem_sys.dig` | `ROM`, `RAM`, `ALE` address latch, and multiplexed `AD0-AD7` bus | 🛠️ Debugging |
| **Control Unit** | `ctrl_unit.dig` | Instruction decoder, T-state timing, and micro-control matrix | ⏳ Planned |
| **Top-Level CPU** | `cpu_8085.dig` | Full 8085 integration and end-to-end machine code execution | ⏳ Planned |

---

## 📸 Circuit & Architecture Gallery

| **System Architecture** | **8-Bit ALU (`alu8.dig`)** |
|:---:|:---:|
| <img src="asset/architecture.jpg" width="400" height="225" alt="8085 System Architecture" /> | <img src="asset/alu8.png" width="400" height="225" alt="8-Bit ALU Circuit" /> |
| *Top-level datapath & bus layout* | *Arithmetic, logic & flag generation* |

| **8-Bit Register (`reg8.dig`)** | **Clock & Halt Logic (`clock.dig`)** |
|:---:|:---:|
| <img src="asset/reg8.png" width="400" height="225" alt="8-Bit Register Circuit" /> | <img src="asset/clock.png" width="400" height="225" alt="Clock and Halt Logic" /> |
| *Load & tri-state output-enable register cell* | *HLT gating & clock synchronization* |

---

## 🚀 Key Features

- **Pure Gate-Level Datapath:** Built from fundamental logic gates, multiplexers, and flip-flops without black-box CPU primitives.
- **Faithful 8085 Bus Model:** Implements the multiplexed `AD0-AD7` address/data bus using an explicit `ALE` (Address Latch Enable) latch separating lower address lines from bidirectional data.
- **Interrupt-Ready Flag Architecture:** Includes a dedicated `BUS_IN` path into `flags.dig` so `PUSH PSW` and `POP PSW` preserve and restore processor state cleanly across Interrupt Service Routines.
- **Verification-First Workflow:** Every module carries embedded Digital `Testcase` vectors validating edge cases such as carry propagation, auxiliary carry, parity, two's complement arithmetic, and bus tri-state isolation.
- **CLI Regression Ready:** All passing circuits can be verified headlessly from the command line using Digital's built-in CLI runner.

---

## 🏗️ Technical Architecture

The processor separates data flow, state storage, timing, and external memory access into clean subcircuits:

```text
                 +-------------------+       +-------------------+
                 |   Program Counter |       |   Stack Pointer   |
                 |     (pc16.dig)    |       |     (sp16.dig)    |
                 +---------+---------+       +---------+---------+
                           |                           |
            ===============+===========+===============+===============  16-Bit Address Bus (A0-A15)
                                       |
+------------------+       +-----------+-----------+       +-------------------+
|   8-Bit ALU      |<----->|  Internal 8-Bit Bus   |<----->|   Register File   |
|   (alu8.dig)     |       |    (bus_dec.dig)      |       |  (reg_file.dig)   |
+--------+---------+       +-----------+-----------+       +-------------------+
         |                             |
         v                             v
+------------------+       +-----------------------+       +-------------------+
|  Flags Register  |       |   Memory Subsystem    |<----->|  Clock & HLT Ctrl |
|   (flags.dig)    |       | (mem_sys.dig / ALE)   |       |    (clock.dig)    |
+------------------+       +-----------------------+       +-------------------+
```

### Bus & Execution Flow

1. **Fetch Timing (`clock.dig`):** Generates synchronized system clock pulses with glitch-free `HLT` gating via D-FF/MUX synchronization.
2. **Address Presentation (`pc16.dig`, `sp16.dig`, `reg_file.dig`):** Drives a 16-bit address onto the address lines; lower byte (`A0-A7`) shares the multiplexed `AD0-AD7` bus.
3. **Address Latching (`mem_sys.dig`):** `ALE` pulses high during `T1` to latch `A0-A7`, freeing `AD0-AD7` for bidirectional opcode/data transfers during `T2` and `T3`.
4. **Execution (`alu8.dig` & `flags.dig`):** Performs 8-bit arithmetic, logical, and rotate operations while updating `S`, `Z`, `AC`, `P`, and `CY` flags simultaneously.
5. **Bus Arbitration (`bus_dec.dig`):** Enforces single-driver tri-state control across the internal 8-bit bus to prevent bus contention.

### Architecture Specifications

| Parameter | Specification | Notes |
| :--- | :--- | :--- |
| **Data Bus Width** | 8-bit | Internal bus + multiplexed `AD0-AD7` |
| **Address Bus Width** | 16-bit | 64 KB addressable memory space (`ROM` + `RAM`) |
| **General Registers** | `B, C, D, E, H, L` (+ `W, Z`) | Supports 16-bit pair operations (`BC, DE, HL, WZ`) |
| **Special Registers** | `PC` (16-bit), `SP` (16-bit), `Flags` (8-bit) | Includes `BUS_IN` path for `PSW` save/restore |
| **Status Flags** | `S`, `Z`, `AC`, `P`, `CY` | Standard Intel 8085 flag bit layout |
| **Simulator Engine** | Digital (H. Neemann) | JRE 8+ GUI and headless CLI `Testcase` runner |

---

## 💻 Getting Started

### Prerequisites

- **Java Runtime Environment (JRE 8 or newer)**
- **[Digital by H. Neemann](https://github.com/hneemann/Digital/releases)** (latest release `.zip`)
- **Git**

### 1. Clone the Repository

```bash
git clone [https://github.com/mehrishisarthak/8085-microprocessor-digital.git](https://github.com/mehrishisarthak/8085-microprocessor-digital.git)
cd 8085-microprocessor-digital
```

### 2. Run in Digital GUI

1. Launch Digital:
   ```bash
   java -jar /path/to/Digital.jar
   ```
2. Open any module from `circuits/` (for example, `alu8.dig` or `reg_file.dig`).
3. Click **Start Simulation** to probe signals interactively, or click **Run Tests** (green checkmark play icon) to run the embedded verification vectors.

### 3. Run Automated Verification via CLI

Verify an individual circuit from your terminal:

```bash
java -cp /path/to/Digital.jar CLI test circuits/alu8.dig
```

Run the full regression suite across all passing core modules:

```bash
for mod in reg8 reg_file pc16 sp16 alu8 flags clock bus_dec; do
  echo "Testing ${mod}.dig..."
  java -cp /path/to/Digital.jar CLI test "circuits/${mod}.dig"
done
```

**Expected CLI Output:**

```text
Testing alu8.dig...
Testcase: passed (all vectors verified)
Testing reg_file.dig...
Testcase: passed (all vectors verified)
```

---

## 🔍 Active Debugging & Troubleshooting

### Current Blocker (`mem_sys.dig`)

The memory subsystem is currently undergoing netlist and timing debug to resolve edge-case failures across the multiplexed `AD0-AD7` bus and `ALE` latching sequence. Once `mem_sys.dig` passes its full read/write `Testcase` suite, work transitions directly to the instruction decoder and control unit.

### Common Simulation Issues

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Subcircuit not found on open** | Relative `.dig` paths changed after moving files | Keep subcircuit `.dig` files in the same directory or update custom component paths in Digital |
| **Burn / Bus Contention error** | Two tri-state drivers enabled on the 8-bit bus simultaneously | Audit `bus_dec.dig` output enables and confirm inactive registers stay in High-Z |
| **Stale address on `AD0-AD7`** | `ALE` pulse overlaps with `RD`/`WR` data phase | Verify `ALE` latches on the falling edge before memory output enable asserts |
| **CLI test fails to launch** | Wrong `Digital.jar` classpath or outdated JRE | Confirm `java -version` is JRE 8+ and pass the exact path to `Digital.jar` |

---

## 🗺️ Roadmap

- [x] Core register blocks (`reg8.dig`, `reg_file.dig`, `pc16.dig`, `sp16.dig`)
- [x] 8-bit ALU and 8085 status flag logic (`S, Z, AC, P, CY`)
- [x] Interrupt-ready `PSW` bus restore path in `flags.dig`
- [x] Clock gating (`HLT`) and internal bus decoder
- [x] Netlist audit and automated `Testcase` suites for all 8 core modules
- [ ] Resolve `mem_sys.dig` (`ALE` latch and `AD0-AD7` read/write timing)
- [ ] Design instruction decoder and T-state control unit
- [ ] Integrate top-level 8085 CPU and run full instruction-set verification
- [ ] Build custom 8085 assembler (Python) to compile assembly into ROM hex images
- [ ] Run a minimal OS / monitor loop on the simulated processor

---

## 🤝 Contributing

Suggestions, netlist optimizations, and verification edge cases are welcome.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/ControlUnit`)
3. Run the Digital CLI tests on your modified `.dig` files
4. Commit your Changes (`git commit -m 'Add control unit T-state decoder'`)
5. Push to the Branch (`git push origin feature/ControlUnit`)
6. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 🔗 Resources

- [Digital Logic Designer & Simulator (H. Neemann)](https://github.com/hneemann/Digital)
- [Intel 8080/8085 Assembly Language Programming Manual](https://archive.org/details/bitsavers_intel80859grammingManualMay81_13049547)
- [Intel 8085A Microprocessor Datasheet](https://www.alldatasheet.com/view.jsp?Searchword=8085A)

---

**Developed with ❤️ by Sarthak Mehrishi**