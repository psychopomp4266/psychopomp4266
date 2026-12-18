<div align="center">

# Kshitij Kanade

**M.S. Electrical & Computer Engineering (Computer Engineering) · UC San Diego**

Digital hardware and ML acceleration: RTL design, FPGA implementation and PPA analysis, ASIC synthesis, and GPU kernel performance.

[![Portfolio](https://img.shields.io/badge/Portfolio-e68b4c?style=for-the-badge&logo=googlechrome&logoColor=white)](https://psychopomp4266.github.io/kshitij-kanade-portfolio/)
[![Resume](https://img.shields.io/badge/Resume-PDF-0d1312?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://psychopomp4266.github.io/kshitij-kanade-portfolio/resumes/Kshitij_Kanade_Master.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kshitij-kanade/)

</div>

---

### 👋 About me

Graduate student at UC San Diego (expected December 2027 · available for full-time roles from January 2028) focused on digital hardware and machine-learning acceleration. Looking for a **Summer 2027 internship** in hardware-software co-design, hardware implementation and verification, or ML acceleration.

- 👀 **Interests:** digital design and verification, ML accelerators, computer architecture, VLSI, FPGA, GPU performance
- 🌱 **Currently:** M.S. ECE (Computer Engineering) at UCSD
- 🎓 **Previously:** B.Tech EEE, NIT Tiruchirappalli · GPA 9.13/10

### ✨ Highlights

| | |
|---|---|
| **−42% cycles** | Weights loaded through spare partial-sum bits of an 8×8 systolic-array accelerator (team project, ECE 284) |
| **4.3× Fmax** | 4:2 compressor + Kogge-Stone adder vs ripple-carry on FPGA; −22.1% area in TSMC 65 nm (ECE 260A) |
| **3 research labs** | IIT Bombay (EM railgun FEM modelling, Vajra Cybersecurity Lab) and IIT Kharagpur (robotics) |
| **30 min → <7 s** | Backend alert runtime after migrating 1000+ C++ detection rules to SQL at Vajra EDR |
| **AIR 2** | SAEINDIA mBAJA Phase 1, as DAQ & E-Powertrain Head at PSI Racing |

### 🛠️ Featured projects

- **[VGG16 on a Reconfigurable 8×8 Systolic Array](https://github.com/psychopomp4266/systolic-array-vgg16-accelerator)** (ECE 284): Verilog accelerator of 4-bit MACs with a switchable weight-/output-stationary dataflow. I trained the 4-bit VGG16 (92.04% CIFAR-10) and ResNet20 and mapped the design to a Cyclone IV FPGA (134.61 MHz, 179 GOPS/W).
- **[Adder Architecture PPA Study](https://github.com/psychopomp4266/fir-adder-architecture-ppa)** (ECE 260A): seven adder architectures for a 4-tap FIR filter, synthesized with Synopsys Design Compiler in TSMC 65 nm and cross-checked on a Cyclone V FPGA.
- **[Attention Kernel Showdown](https://github.com/psychopomp4266/attention-kernel-showdown)** (ECE 226): naive PyTorch vs `torch.compile` vs a FlashAttention-style Triton kernel on an NVIDIA A100, with my roofline analysis of why fusion turns attention from memory-bound to compute-bound.
- **[Parallel Computation of AXPY](https://github.com/psychopomp4266/parallel-computing-cpp)**: serial and OpenMP versions of `y = αx + y` on 10-million-element vectors, benchmarked with timing statistics, outlier analysis and effective memory bandwidth; SIMD and CUDA phases planned.
- **[Automated Maintenance Script](https://github.com/psychopomp4266/automated-maintenance)**: logon-triggered Windows maintenance in PowerShell and AutoHotkey, with supervised child processes, safe cancellation and 105 automated tests.
- **[Portfolio site](https://github.com/psychopomp4266/kshitij-kanade-portfolio)**: the source for my personal website.

### 🧰 Tech

- **Languages:** C/C++ · Python · Verilog/SystemVerilog · VHDL · SQL · MATLAB · Java · MicroPython · TypeScript
- **Hardware & EDA:** Synopsys Design Compiler · Intel Quartus Prime · ModelSim · Icarus Verilog · FPGA (Cyclone IV/V) · LTSpice · COMSOL · ANSYS
- **Parallel & GPU:** CUDA · Triton · OpenMP · Git · Linux/Windows toolchains
- **ML & numerical:** PyTorch · torch.compile · TensorFlow · Keras · OpenCV · NumPy · SciPy · PARDISO · GMRES/CG/BiCGStab

### 📫 How to reach me

- **Email:** kkanade@ucsd.edu · kjk.nitt@gmail.com
- **LinkedIn:** [linkedin.com/in/kshitij-kanade](https://www.linkedin.com/in/kshitij-kanade/)
- **Phone:** +1 (619) 953-8023 · +91-7774065944
- **Portfolio:** [psychopomp4266.github.io/kshitij-kanade-portfolio](https://psychopomp4266.github.io/kshitij-kanade-portfolio/)
