# MAC-Forge — Systolic Array Architecture

**A Verilog-based "Tiny TPU" implementing a 4×4 Weight-Stationary Systolic Array for accelerating matrix multiplication.**

MAC-Forge demonstrates hardware-level parallelism and dataflow principles used in modern AI accelerators (Google TPU, NVIDIA Tensor Cores). It combines synthesizable RTL with a cycle-accurate visualization dashboard that turns simulation logs into an interactive web UI.

---

## Features

- **4×4 Weight-Stationary Systolic Array**
  - Stationary weights locked in each Processing Element (PE)
  - Activations flow left → right
  - Partial sums flow top → bottom
- **32-bit signed datapath** with 64-bit accumulators
- **Simple controller** that automatically handles Load (N cycles) → Compute phases
- **Cycle-accurate simulation logging** → interactive HTML dashboard
- Fully synthesizable SystemVerilog (Vivado-ready)

---

## Repository Structure

```
MAC-Forge---Systolic-Array-Architecture/
├── Verilog Code/
│   ├── proc_element_sw.sv      # Processing Element (Weight-Stationary MAC)
│   ├── systolic_array_ws.sv    # 4×4 Systolic Array top-level
│   ├── Controller.sv           # Load / Compute phase controller
│   └── Neural Network.sv       # Higher-level wrapper (optional)
├── Simulation/
│   └── build_dashbord.py       # Python script → interactive HTML dashboard
└── README.md
```

---

## Architecture Overview

### Processing Element (`proc_element_ws`)

Each PE contains:
- A local **weight register**
- Multiply-Accumulate logic
- Pass-through paths for activations (right) and partial sums (down)

```verilog
// Compute mode
out_down <= in_up + (weight * in_left);
out_right <= in_left;
```

### Systolic Array (`systolic_array_ws`)

- Parameterized `N=4`, `WIDTH=32`
- Uses `generate` blocks to instantiate a full 2-D grid of PEs
- Clean boundary handling for left inputs, top inputs, and bottom outputs
- Controlled by a lightweight FSM-style controller

### Controller

- Asserts `load = 1` for exactly `N` cycles after `start`
- Then switches to compute mode while keeping the array enabled

---

## Getting Started

### Prerequisites
- Xilinx Vivado (2020.2 or later recommended)
- Python 3.8+ (for dashboard generation)
- Any Verilog simulator (Vivado XSim, ModelSim, Icarus, etc.)

### Simulation Flow (typical)

1. Open the project in Vivado or compile the SystemVerilog sources.
2. Run the testbench (you may need to add / adapt one that dumps PE states to CSV).
3. Generate the interactive dashboard:

```bash
cd Simulation
python build_dashbord.py
```

The script produces a self-contained HTML file that lets you step through every cycle and watch the diagonal wavefront of computation fill the 4×4 grid.

---

## Key Design Parameters

| Parameter       | Value     | Description                      |
|-----------------|-----------|----------------------------------|
| Array size (N)  | 4         | 4×4 Processing Elements          |
| Input width     | 32 bits   | Signed activations & weights     |
| Accumulator     | 64 bits   | Signed partial sums              |
| Dataflow        | Weight-Stationary | Weights stay, data moves    |
| Clock (example) | 10 ns     | 100 MHz theoretical              |

---

## Results & Verification

- Correct MAC results verified against software golden model
- Propagation delays and diagonal dataflow confirmed via waveform and dashboard
- Zero mismatches observed on randomized and structured test vectors (identity, negative values, etc.)



Future Plans for this project :-

- [ ] Integration with a simple RISC-V or soft-core SoC


## References

1. H. T. Kung, “Why systolic architectures?,” *Computer*, vol. 15, no. 1, 1982.
2. Google TPU architecture & Weight-Stationary dataflow papers.
3. Related open-source projects: [cameronshinn/tiny-tpu](https://github.com/cameronshinn/tiny-tpu), systolic matrix multiplier repositories.
4. IEEE NITK Virtual Expo 2026 – Project D09 (MAC-Forge team report).

---

## Team / Contributors

Originally developed as part of the IEEE NITK Virtual Expo (Envision Diode track) by:

- Advait Aniket Kuvalekar  
- Shobhit Butola  
- G Hemesh Rao Pole  
- Sanath  
- Aditya Bhagat  
- Sai Sharan SK  
- Pranay Saha  

Mentors: Chetan S K, Shamit Hoysal, Shridhar Bhat



## License

This project is released for educational and research purposes.  
Feel free to use, modify, and build upon it. Attribution is appreciated.

